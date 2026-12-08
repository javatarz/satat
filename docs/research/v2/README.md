# Research: Satat v2 platform

Research for the next version of Satat: several harnesses, horizontal scale, and a backlog
control plane. Decisions that come out of it are recorded as ADRs in [`docs/adr`](../../adr),
starting with [ADR 0021](../../adr/0021-adopt-platform-plumbing.md).

| File | What it holds |
|---|---|
| [platform-requirements.md](platform-requirements.md) | Confirmed requirements: the non-negotiables, the layer model, the scoring rubric, and the open questions |
| [agent-platform-options.md](agent-platform-options.md) | Comparison of candidates by layer, three candidate stacks, and the recommendation. Stack A here predates ADR 0021: its Satat-built drivers and intake service are superseded |
| [why-hatchet.md](why-hatchet.md) | The case for Hatchet as the queue and workflow engine, its costs, and how it compares with the alternatives |
| [platform-ram-spike.md](platform-ram-spike.md) | Measured RAM and CPU of k3s, Hatchet, Postgres and LiteLLM and how many step pods fit, across three VM sizes |
| [intake-triggers.md](intake-triggers.md) | Intake for webhooks, cron and alerts: Hatchet built-ins versus gateways and integration platforms |
| [octo-sts-fit.md](octo-sts-fit.md) | Whether octo-sts can mint per-step GitHub tokens on k3s, what self-hosting involves, and the alternatives. Recommends a Satat token broker |
| [lane-started-runs.md](lane-started-runs.md) | How a lane is marked as running an agent, why lane-started runs are refused on agent lanes, and what #129 should change |
| [secret-store.md](secret-store.md) | Where loaded secrets live and who may read them: OpenBao with one identity per component, the same policies on Compose (AppRole) and Kubernetes (service accounts), a Compose spike, and the alternatives. Feeds ADR 0032 |
| [payload-limits.md](payload-limits.md) | Measured size ceilings of the two worker-to-pusher handoff routes (a Hatchet task input and an HTTP `PUT`), GitHub's limits, the Git LFS refusal, a proposed bundle ceiling, and whether a Hatchet token can be scoped to one task. Feeds #156 |
| [claude-gateway-proxy-spike.md](claude-gateway-proxy-spike.md) | The Claude CLI through LiteLLM on the subscription OAuth token: a virtual key for each agent run, the Claude token never in the lane, OpenBao Agent feeding LiteLLM, the `/anthropic` pass-through route, and which usage the calls draw from. Feeds ADR 0032 and ADR 0034 |
| [llm-gateway-landscape.md](llm-gateway-landscape.md) | Open-source, self-hostable gateways that accept both OpenAI and Anthropic input, read from their docs and source but not run with Claude Code. Feeds ADR 0034 |
| [harness-evaluation.md](harness-evaluation.md) | Tools tested or read as a base for restarting `main` (KiroCrew 0.14.3, Archon v0.18.0, Kelos v0.66.0, GitSeed v0.1.2, Superplane v1.1.0, Zeroshot v17.6.2), with versions, what worked, and why each does not meet the per-step credential rules as shipped. No decision yet |
| [notes/](notes/) | Raw per-topic research with full citations, used as input to the files above. Notes may describe options that were later rejected |

The current architecture is kept in the onboarding guide
[How Satat works](https://claude.ai/code/artifact/ad820f93-494e-403a-a790-ed353561669e).
