# Engine Width Behind Dynamo

**Engine width** is the number of GPUs one Megatron inference engine (one model copy, one coordinator, one Dynamo endpoint) spans. It is `lcm(dense grid, expert grid)`, and it is also the NVLink span placement protects — which covers traffic *inside* an engine, never between engines.

![One TP2/EP3 prefill engine: width, grids, router view, placement](images/engine-width-tp2-ep3.png)

## Two grids over the same GPUs

Megatron splits one engine two ways at once:

| Grid | Layers | Size |
|---|---|---|
| Dense | attention + other non-expert layers | TP × PP × CP |
| Expert | MoE layers | ETP × EP × PP |

MCore (`initialize_model_parallel`) needs the engine's world size divisible by **both**. Extra GPUs become copies of the smaller grid — attention DP for the dense grid, expert DP for the expert grid.

```
width        = lcm(TP·PP·CP, ETP·EP·PP)
attention DP = width / (TP·PP·CP)
expert DP    = width / (ETP·EP·PP)
```

- Before: width = TP × PP × CP, and an expert grid that didn't divide it raised `ValueError` (EP could never be wider than TP).
- After (branch `laurad/pd-engine-width-ep-on-5097`, `engine_width` in `dynamo_config.py`): width = lcm, so EP wider than TP makes extra attention copies.

## Worked example: TP2 / EP3

```
dense grid  = 2,  expert grid = 3  →  width = lcm(2, 3) = 6

 GPU:        0   1   2   3   4   5
 attention: [ TP2 ] [ TP2 ] [ TP2 ]    3 attention copies
 experts:   [  EP3    ] [  EP3    ]    2 expert copies
```

| Layout | Width | Attention copies | Expert copies |
|---|---|---|---|
| TP2 / EP2 | 2 | 1 | 1 |
| TP1 / EP2 | 2 | 2 | 1 |
| TP2 / EP3 | 6 | 3 | 2 |
| TP4 / EP2 | 4 | 1 | 2 |

## Where the width is used

1. **Counting engines** — `plan_engines` (`disagg_layout.py`): one replica = M × prefill width + K × decode width, and that must divide the inference GPUs.
2. **Placing engines** — `engine_node_slots`: an engine ≤ a node shares nodes; an engine > a node takes **whole nodes**.
3. **Starting MCore** — each engine's world size is its width.

## Gotchas

- **4-GPU nodes (hsg2 GB200):** a 6-GPU engine is wider than a node and not a multiple of 4 → `ValueError`. TP2/EP3 can't run there. On 8-GPU nodes it fits, with 2 GPUs left for a width-2 engine.
- **Expert count:** MCore needs `num_experts % EP == 0`; power-of-two expert counts rule out EP3.
- **Router blind spot:** only rank 0 reports to Dynamo (MLM `telemetry.py` skips rank ≠ 0, `llm_engine.py` uses `dp_rank=0`), so with N attention copies the router sees ~1/N of the engine's KV events and capacity. Inside the engine the coordinator still spreads requests over all copies.
- **Request slots:** `max_requests` is per attention copy, so a 3-copy engine takes 3× the concurrent requests.

## Engine width vs NVLink span

Behind Dynamo, `nvlink_domain_span = max(engine_widths)`. It only protects traffic **inside** one engine:

| Traffic | Partner known at placement? | Protected by the span? |
|---|---|---|
| TP all-reduce, EP all-to-all (every layer, every token) | yes — fixed GPUs | **yes** |
| Prefill → decode KV handoff (once per request) | no — router picks any decode engine | no |
| Trainer → engine refit (NCCL) | — | no |

Why not span = replica or span = whole fleet?

- **Replica** (TRT-LLM's choice) only helps when each replica has its own router, so handoffs stay inside it. Dynamo's single router sends KV anywhere, so it buys nothing.
- **Whole fleet:** if the fleet fits in one NVLink domain, no rule is needed; if it doesn't, the promise is impossible and `setup.py` would skip topology placement entirely.
- So placement keeps each engine whole (the TP/EP traffic it can guarantee); keeping handoffs on NVLink would be a router feature (prefer decode engines in the prefill's domain).
- **Widest** because the span is one number for every engine: it must fit the largest, and smaller ones fit inside it.
- With lcm widths the expert all-to-all crosses attention copies (TP2/EP3: GPUs 0–2 and 3–5), so the whole 6-GPU engine is the NVLink unit — the span must be the lcm width, not just TP.

## TL;DR

Width = lcm of the attention grid and the expert grid; the extra GPUs become attention/expert copies. The NVLink span is the widest engine, and it protects only intra-engine traffic — cross-engine KV handoffs are the router's business, not placement's.

## Related
- `Work/Megatron/nvlink-placement-behind-dynamo.md` — why the span is the widest engine, not the replica
- `Work/Megatron/disaggregated-inference.md` — prefill/decode engines and the KV handoff
- `Work/LLM/megatron-pd-behind-dynamo.md` — the P/D stack this lives in
- `Work/Megatron/nrl-mlm-dynamo-integration.md` — the rank-0 Dynamo adapter
