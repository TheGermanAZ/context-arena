# Context Arena (Fractal Ambition)

A research and benchmarking platform that measures what LLMs forget when their context windows fill up and memory must be compressed. Instead of asking "which strategy is best?" (a single metric), it asks "which specific facts survive, and why?" — using 62 tagged probes across 8 stress-test scenarios.

## The Problem

LLMs have finite context windows. When conversations exceed the window, memory strategies (sliding windows, summarization, recursive delegation) compress old messages — but they lose information unpredictably. There's been no systematic measurement of *which types of facts* get lost, *when*, or *why*.

## Key Finding: The Quantity-Pinning Breakthrough

After 7 failed architectural attempts (typed stores, depth scaling, code generation, shadow graphs, etc.), the project discovered that the bottleneck isn't *how* to restructure compressed output — it's *what happens during re-ingestion*.

**The fix: Quantity-Pinning Buffer (QPB)** — keep the natural-language memory blob intact, then add a zero-cost regex side-channel that "pins" quantities, IDs, and dates after each compression cycle.

- **+21 percentage points** retention improvement (75.8% → 96.8%)
- **Zero additional LLM calls** — regex extraction costs nothing
- **Accuracy leader** at 7/8 scenarios passed

## Architecture

```
├── src/
│   ├── strategies/        # 21 memory strategy implementations
│   │   ├── full-context   # Baseline: no compression
│   │   ├── sliding-window # Keep last N messages
│   │   ├── summarizer     # Compress into narrative
│   │   ├── hybrid         # Dual-track: facts + narrative
│   │   ├── rlm            # Recursive Language Model
│   │   ├── qpb            # Quantity-Pinning Buffer ★
│   │   └── qpb-qtd        # QPB + Query-Time Distillation ★
│   ├── analysis/          # Experiment runners & statistical gates
│   ├── tasks/             # 8 scenarios + 62 probes
│   └── utils/             # LLM clients, metrics
├── dashboard/             # React web UI (findings, leaderboard, charts)
├── docs/research/         # Findings, journal, proposals, reading list
└── results/               # Experiment output (JSON)
```

## Strategies Tested

| Strategy | Accuracy | Probe Retention | Approach |
|----------|----------|-----------------|----------|
| **QPB** | 7/8 (88%) | 96.8% | Regex side-channel pins quantities after compression |
| **Hybrid** | 7/8 (88%) | 71% | Extract facts + narrative summary in parallel |
| **Full Context** | 7/8 (88%) | 66% | No compression — send everything |
| **Structured** | 6/8 (75%) | 60% | Key-value fact extraction |
| **RLM** | 5/8 (63%) | 53% | Delegate to sub-LLM with 5 targeted questions |
| **Summarize** | 3/8 (38%) | 48% | Compress old messages into narrative |
| **Window(10)** | 2/8 (25%) | 45% | Keep last 10 messages, drop the rest |

## The 8 Test Scenarios

Each scenario is a multi-turn conversation designed to stress-test a specific failure mode:

1. **Early Fact Recall** — Remembering details from message 1 after 20+ exchanges
2. **State Change Tracking** — Tracking inventory across cumulative updates
3. **Contradiction Resolution** — Handling corrections ("actually, change X to Y")
4. **Multi-hop Reasoning** — Combining facts from different turns
5. **Long Horizon + Noise** — Extracting signal from irrelevant chit-chat
6. **Cascading Corrections** — Corrections that change downstream calculations
7. **Implicit Corrections** — Detecting corrections without signal words
8. **Rapid-fire Corrections** — Tracking 15+ rapid changes (wedding seating chart)

## Probe System

62 facts are tagged by type and tracked through compression cycles:

```
spatial:       0%  retention (floor plans, locations — wiped)
decision:      0%  (choice outcomes — gone)
phone/id:      0%  (phone numbers, IDs — zeroed)
quantity:     12%  (dollar amounts, counts — nearly all lost)
entity:       25%  (people, products — most lost)
relationship: 33%  ("X is part of Y" — fragile)
correction:   45%  (changes — half survive)
date:         67%  (dates, deadlines — best retained)
```

These per-type breakdowns revealed that quantities and identifiers are the most vulnerable — which directly led to the QPB solution.

## Dashboard

A React web UI that visualizes all benchmark results:

- **Findings page** — Scroll-driven data storytelling with embedded charts
- **Leaderboard** — 8 strategies × 8 scenarios pass/fail grid
- **Probe heatmaps** — Fact-type retention across strategies
- **Cost/latency tradeoffs** — Token overhead vs accuracy

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Bun |
| LLMs | Anthropic Claude (Haiku), OpenAI gpt-5-nano |
| Frontend | React 19, Recharts, TanStack Query |
| Backend | Bun.serve() + Hono |
| Testing | bun:test |

## Getting Started

```bash
# Install dependencies
bun install

# Run a benchmark
bun run src/analysis/final-leaderboard.ts

# Start the dashboard
cd dashboard && bun run dev
```

## Research Experiments

The project followed an 8-chapter research arc:

1. **Leaderboard** — Which strategy wins? → Hybrid + Full Context at top
2. **Probe Framework** — What types of facts break? → Quantities, IDs, spatial info destroyed
3. **Five Feasibility Probes** — Can we fix it architecturally? → All failed
4. **PersistentRLM** — Why do they break? → Format sensitivity during re-ingestion
5. **QPB** — Zero-cost regex side-channel → +21pp retention
6. **QPB Promotion Gates** — Can QPB ship? → Conditional: storage ≠ retrieval gap
7. **Multi-Run Statistical Gates** — Can we trust single-run verdicts? → No: variance flips rankings
8. **Retrieval Prompt Engineering** — Can prompting close the gap? → Not on weaker models

Full details in [`docs/research/findings.md`](docs/research/findings.md) and [`docs/research/project-journal.md`](docs/research/project-journal.md).

## Current Status

| Experiment | Verdict |
|-----------|---------|
| QPB | Conditional ship — accuracy leader, but storage ≠ retrieval gap remains |
| QPB+QTD | Research direction — highest median accuracy (88%), proves higher ceilings exist |
| Stability-Plasticity | Killed — all runs fail promotion criteria |
| Retrieval Prompt Eng. | Killed — model capability limit on gpt-5-nano |

## Open Questions

- **Storage ≠ Retrieval gap**: QPB stores facts at 96.8% retention, but final answers only surface ~17% of quantities. The information is *in context* but doesn't make it into responses.
- **Model upgrade validation**: Results are on gpt-5-nano — stronger models may shift rankings.
- **Multi-run variance**: Single-run benchmarks are unreliable for boundary scenarios. Statistical gating (N≥3 runs) is needed for trustworthy verdicts.
