# GPU Memory Sharing Across Nodes

Moving data from one GPU's memory into another GPU on a **different node** — e.g. handing a KV cache from a prefill engine to a decode engine.

## Ways to connect GPUs

| | NIC (RDMA) | NVLink switch |
|---|---|---|
| What it is | Physical network card in each server (InfiniBand) | GPU-to-GPU links through a shared switch |
| Bandwidth | ~50–90 GB/s | ~750 GB/s |
| Cross-node? | Yes | Only within one NVLink domain — e.g. nodes in the same NVL72 rack (MNNVL) |
| UCX name | `rc_mlx5` | `cuda_ipc` |

```mermaid
flowchart LR
  subgraph N0["Node 0"]
    P["GPU 0<br/>prefill, KV cache"]
    NIC0["NIC"]
  end
  subgraph N1["Node 1"]
    D["GPU 0<br/>decode"]
    NIC1["NIC"]
  end
  P --> NIC0
  NIC0 -- "① network · 50–90 GB/s" --> NIC1
  NIC1 --> D
  P == "② NVLink switch · ~750 GB/s" ==> D
```

- **UCX** is a software library, not hardware — it decides which road to take.
- NIXL says "I need to read X bytes from that GPU"; UCX picks the road.

```mermaid
flowchart LR
  NIXL["NIXL: read X bytes<br/>from that GPU"] --> UCX(["UCX: can I open<br/>its memory?"])
  UCX -- yes --> NV["cuda_ipc · NVLink"]
  UCX -- no --> NIC["rc_mlx5 · NIC"]
```

## Memory handles

- Each process has its own **address table**: a pointer like `0x7f3a...` only means something inside the process that made it. Sending it to another process is useless.
- A **handle** is a small blob of bytes that names a physical chunk of GPU memory.
- **Opening** a handle = the driver adds a new row to *my* address table pointing at *their* physical memory. Now both processes have a pointer (at different addresses) to the same bytes, and my GPU can read it directly.

```mermaid
flowchart LR
  subgraph PP["Prefill process"]
    a["0x7f3a…"]
  end
  subgraph DP["Decode process"]
    b["0x7f3a…"]
    c["0x7e10… (new row)"]
  end
  subgraph MEM["Physical GPU memory"]
    X["chunk X · prefill GPU<br/>KV cache bytes"]
    Y["chunk Y · decode GPU"]
  end
  a --> X
  b --> Y
  c -. "after opening the handle<br/>(read over NVLink)" .-> X
```

- A mapping is a door, not a lock — nothing stops both sides writing. Who touches which bytes when is decided in software (prefill finishes → tells decode which blocks → decode pulls → only then prefill reuses them).
- The buffer must stay allocated for as long as peers have it open. Freeing and reallocating it (e.g. offload-on-suspend) gives new physical memory, and the peer's mapping goes stale.

## Types of handles

| | Legacy IPC | FABRIC |
|---|---|---|
| Comes from | `cudaMalloc` (PyTorch default) | VMM `cuMemCreate` with the FABRIC flag |
| Who can open it | Same node only | Any node in the NVLink domain |
| Translated by | Local CUDA driver | **IMEX** |

- **IMEX** is a rack-wide service that translates FABRIC key cards. If its device directory (`/dev/nvidia-caps-imex-channels`) is empty or missing, cross-node opens are not possible.
- To use FABRIC: check that IMEX is set up, and that the GPU supports FABRIC (`CU_DEVICE_ATTRIBUTE_HANDLE_TYPE_FABRIC_SUPPORTED`).
- Gotcha: with `cudaMalloc` memory, UCX can't open the handle cross-node, so it **silently falls back to the NIC** even though NVLink is there.

```mermaid
flowchart LR
  CM["cudaMalloc"] --> LH["legacy IPC handle"] -- "other node can't open" --> SLOW["NIC"]
  VMM["VMM + FABRIC flag"] --> FH["FABRIC handle"] -- "IMEX translates" --> FAST["NVLink"]
```

## cudaMalloc vs. VMM

Both do the same three things:

1. Create physical memory
2. Reserve an address range in the table
3. Add a row pointing that address at the memory

`cudaMalloc` does all three in one call. VMM lets you control each step — e.g. choose the handle type, so the memory is cross-node with the FABRIC flag:

```cpp
cuMemCreate(&handle, size, &prop, 0);       // 1. physical memory; prop requests FABRIC
cuMemAddressReserve(&addr, size, ...);      // 2. reserve addresses
cuMemMap(addr, size, 0, handle, 0);         // 3. map them
```

## Memory pools in PyTorch

- A **pool** (allocator) grabs big chunks from the driver and hands out pieces — the default pool is backed by `cudaMalloc`.
- `torch.cuda.MemPool(allocator)` builds a pool backed by something else, e.g. VMM.
- `torch.cuda.use_mem_pool(pool)` is a context manager: any `torch.empty(...)` on the GPU inside the `with` block takes memory from that pool instead of `cudaMalloc`.

```python
ctx = nullcontext()                          # default: cudaMalloc
if pool is not None:
    ctx = torch.cuda.use_mem_pool(pool)      # whatever pool you pass
with ctx:
    kv_cache = torch.zeros(...)              # allocation code unchanged — only the source differs
```

```mermaid
flowchart LR
  T["torch.empty(...)"] --> Q(["inside<br/>use_mem_pool(pool)?"])
  Q -- no --> DEF["default pool<br/>cudaMalloc"]
  Q -- yes --> POOL["your pool<br/>e.g. VMM"]
```

## Descriptors

A **descriptor** is `(address, length, gpu_id)` — "these bytes". A transfer takes two equal-length lists: `src_tuples` on the source GPU and `dst_tuples` on the destination. Entry *i* is copied to entry *i*.

Example: a KV cache with groups K0, K1, V0, V1 and blocks b0–b3; `[ ]` = the blocks a request's tokens live in. Copy each `[ ]` on the left to the `[ ]` on the right:

```
prefill KV               decode KV
K0  b0 [b1 b2] b3        K0 [b0 b1] b2 b3
K1  b0 [b1 b2] b3        K1 [b0 b1] b2 b3
V0  b0 [b1 b2] b3        V0 [b0 b1] b2 b3
V1  b0 [b1 b2] b3        V1 [b0 b1] b2 b3

src_tuples (prefill)         dst_tuples (decode)
(addr 2,  len 2, gpu 0)  →   (addr 1000, len 2, gpu 0)
(addr 10, len 2, gpu 0)  →   (addr 1008, len 2, gpu 0)
...
```

- Memory is one line, sorted by group, then block: address = `base + group * group_size + block * block_size`.
- Each descriptor has a fixed cost (~4 µs over `cuda_ipc`), so many tiny ones are slow.
- **Coalescing**: blocks that touch on *both* sides merge into one longer descriptor (`K0.b1–b2` instead of `K0.b1`, `K0.b2`). Same bytes, fewer copies. Runs never cross a group boundary.

```
memory line (prefill):
|K0: b0 [b1 b2] b3|K1: b0 [b1 b2] b3|V0: b0 [b1 b2] b3|V1: b0 [b1 b2] b3|

one descriptor per block:           one descriptor per run:
K0.b1  K0.b2                        K0.b1–b2
K1.b1  K1.b2                        K1.b1–b2
V0.b1  V0.b2                        V0.b1–b2
V1.b1  V1.b2   → 8 copies           V1.b1–b2   → 4 copies
```

Animations (open in a browser):
- [Old vs new descriptor loop over the KV cache](images/descriptor-coalescing-kv-animation.html)
- [Many one-descriptor requests vs one request with merged descriptors](images/descriptor-coalescing-requests-animation.html) — Mamba state example; each request also pays a setup cost

## Related
- `GPU_Concepts/cuda-basics.md` — CUDA memory and the driver API these calls come from
- `Machine_Learning/LLMs/Inference/prefill-decode.md` — why a KV cache gets handed between engines
- `Work/Megatron/disaggregated-inference.md` — where this transfer happens in Megatron
