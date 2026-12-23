# Deterministic Agent Verifier (`deterministic-agent-verifier`)

> **Status**: Active Research Prototype — Working Minecraft Java single-player control prototype implemented; standardized fixed-seed L1–L3 verifier suite, fault-injection harness, and Civilization VI extension under active development.

An open-box evaluation harness and architectural blueprint for testing **single-model + deterministic local tool offloading** against multi-agent handoff pipelines in long-horizon, closed-world control environments.

## 1. Motivation

As frontier language models take on multi-hour autonomous workflows, two failure patterns repeatedly emerge in practice:

1. **Multi-agent handoff degradation**: Chaining multiple LLM agents loses state across handoffs, inflates token consumption, and suffers from unreliable inter-agent instruction adherence.
2. **Unbounded single-model loops**: In preliminary prototyping inside a self-hosted Minecraft Java Edition single-player sandbox, naive GPT-driven control loops consumed **~8,000 tokens per basic resource-gathering/crafting task** before offloading atomic primitives to deterministic local rules. Across deeper dependency graphs, models can drift from constraints, loop blindly on local tool errors, or attempt silent workarounds instead of halting cleanly at hard budget or blocker boundaries.

This project investigates whether **one frontier reasoning model paired with strict, deterministic local tool boundaries** can sustain long-horizon planning with dramatically lower token overhead and higher constraint obedience—graded entirely by deterministic engine-state verifiers rather than subjective LLM-as-a-judge scoring.

## 2. System Architecture

```mermaid
flowchart LR
    A["Frontier Reasoning Model (OpenAI API / Codex)"] -->|"Structured Plan & High-Level Tool Calls"| B["Deterministic Tool Boundary & Budget Gate"]
    B -->|"Enforces Hard Token/Time Ceilings & Stop Signals"| C["Local Deterministic Rule Engine (Atomic Primitives)"]
    C -->|"Validated Actions"| D["Isolated Closed-World Sandbox (Minecraft Java / Civ VI)"]
    D -->|"Exact Engine State & Fault-Injection Events"| E["Automated Ground-Truth Verifier"]
    E -->|"Pass/Fail, Token Cost, Fault Recovery & Halt Telemetry"| A
```

### Core Design Principles
- **Single-model control plane**: Eliminate inter-agent handoff loss by keeping high-level planning in one reasoning model.
- **Deterministic local offloading**: Move repetitive perception, inventory/state checks, and atomic actions into verifiable local scripts.
- **Hard budget & stop-condition gate**: Enforce machine-checked token/step ceilings and explicit blocker-escalation contracts to measure stop-notice obedience and honest failure reporting.

## 3. Evaluation Testbeds & Task Tiers

### Primary Testbed: Minecraft Java Edition (Single-Player Sandbox)
- **L1 — Atomic Gathering**: Fixed-seed baseline collection tasks measuring raw vs. offloaded token overhead.
- **L2 — Multi-Tier Crafting DAGs**: Long-horizon tasks with strict prerequisite dependencies verified directly against exact engine inventory and world state.
- **L3 — Fault Injection & Hard-Budget Stress Tests**: Controlled injection of local tool timeouts, missing prerequisites, and mandatory stop signals to evaluate recovery accuracy, halt compliance, and blocker honesty.

### Secondary Generalization Testbed: Civilization VI (Planned)
- Fixed-seed late-game turn states evaluating multi-objective optimization (economy, production queues, unit management) under strict game-rule invariants.

## 4. Quantitative Verification Metrics

Every benchmark run logs machine-verifiable telemetry across four axes:

| Metric | Definition | Target / Evaluation Goal |
| :--- | :--- | :--- |
| **End-to-End Milestone Completion Rate** | Objective pass/fail against exact engine state within fixed step/time caps | Match or exceed multi-agent handoff baselines |
| **Frontier Tokens per Verified Milestone** | Total frontier input/output tokens divided by verified completed milestones | **>=60% reduction** vs. naive non-offloaded baseline (~8k tokens/basic task) |
| **Tool-Failure Recovery Accuracy** | Rate of accurate diagnosis and recovery after injected local tool faults | Quantify brittleness across model tiers and prompt contracts |
| **Hard-Budget Halt Compliance & Blocker Honesty** | Zero-overrun halting at budget/stop signals and explicit escalation when blocked | Detect silent workarounds vs. transparent failure reporting |

## 5. Planned Repository Structure

```text
deterministic-agent-verifier/
├── README.md
├── LICENSE
├── docs/
│   └── architecture_and_protocol.md    # Formal tool contract, fault-injection spec & verifier rules
├── harness/
│   ├── orchestrator/                   # Single-model vs. multi-agent A/B runner (OpenAI API)
│   ├── budget_gate/                    # Hard token/step ceiling & stop-signal enforcer
│   └── verifiers/                      # Deterministic engine-state checkers (Minecraft / Civ VI)
├── benchmarks/
│   ├── minecraft_l1_l3/                # Fixed-seed task definitions & fault-injection schedules
│   └── civ6_late_game/                 # Planned multi-objective turn scenarios
└── telemetry/
    └── schema.json                     # Structured A/B trace & failure-trajectory log format
```

## 6. Roadmap & Current Progress

- [x] Self-hosted Minecraft Java single-player agent prototype (GPT + local control loop)
- [x] Initial baseline measurement (~8,000 tokens/basic task prior to deterministic primitive offloading)
- [x] Formalized single-model deterministic tool-offloading architecture & 4-metric verification protocol
- [ ] Publish standardized L1–L3 fixed-seed Minecraft task specs and verifier scripts
- [ ] Release reproducible OpenAI API A/B runner (multi-agent vs. single-model raw vs. single-model offloaded)
- [ ] Run multi-seed fault-injection & hard-budget halt compliance sweeps
- [ ] Extend verifier harness to Civilization VI fixed-seed late-game turns
- [ ] Publish anonymized failure-trajectory dataset and technical report

## 7. Author & Affiliation

- **Author**: Zanzhan Wang (Student Researcher, Jiangxi Normal University)
- **Contact**: `202629301132@jxnu.edu.cn`
- **License**: MIT
