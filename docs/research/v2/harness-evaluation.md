# Harness evaluation for a restart of `main`

Status: **research, 2026-12-07, Zeroshot added 2026-12-08. No decision yet.** Input for the owner, who will record the outcome in an ADR.

This document records the tools we tested or read as a base for restarting `main`, the versions, and why each one does not meet Satat's credential rules as shipped. It adds to [agent-platform-options.md](agent-platform-options.md) from October, which covers OpenHands, Multica, Coder, and others.

## What we were looking for

A tool that runs the issue to draft PR workflow so that Satat does not build its own runner again. The owner's requirements for it:

- **Per-step credentials.** A key reaches only the step that needs it. The agent step holds a model gateway key. Only a separate push step holds a Git write token ([ADR 0025](../../adr/0025-github-token-broker.md)).
- **A container per run** on the laptop first and Kubernetes later, with no vendor lock-in.
- **Three agents:** Claude Code, OpenCode, and Pi, each with Opus, Sonnet, and Haiku, for evals.
- **Model credentials in a gateway.** LiteLLM holds them and each run gets its own key, so the Claude subscription is monitored ([ADR 0034](../../adr/0034-llm-gateway-holds-model-credentials.md)).
- **Draft PRs only, GitHub only** ([ADR 0022](../../adr/0022-v2-platform-requirement-decisions.md)).
- **A view of tickets** that are not picked up, in progress, and done, across several repos set in config.

## Summary

| Tool | Version | How we checked | Main reasons it does not fit |
|---|---|---|---|
| KiroCrew | 0.14.3 | Ran it (4 spikes) | OpenCode and Pi refuse to start in an unprivileged container. One secrets vault for the whole Gateway. Task Runner did not work in the repo it was started in |
| Archon | v0.18.0 (docs read) | Docs only | Every run holds a GitHub token. Repo runs use git worktrees, which its docs call "not a security sandbox". OpenCode is deprecated. No Kubernetes |
| Kelos | v0.66.0 | Ran it on k3d | Stages pass only text, so commits do not move between pods. No network policy. A spawner starts a single Task, so it can't start a pipeline. No backlog view |
| GitSeed | v0.1.2 (docs read) | Docs only | No Pi. Fixed 5-stage flow that ends in a merge. The subscription sign-in sits in the agent container. One maintainer, 1 month old |
| Superplane | v1.1.0 (docs read) | Docs only | Kubernetes install needs an Enterprise licence. Superplane picks the agent. No Pi, no Claude subscription, no custom gateway URL |
| Zeroshot | v17.6.2 (docs read) | Docs only | Closest on credentials: each node declares its own, and the engine does the push. All runs share 1 long-running target container. No issue polling or backlog view. `amd64` image only |

3 tools get close to "push key only in the push step":

- **GitSeed** ships it, fixed in the product.
- **Zeroshot** documents it as configuration. Each node gets only the credentials it declares, and the engine does the push. All nodes run in 1 container, separated by user ID. We have not run it.
- **Kelos** makes it possible, because each stage is its own pod. Satat has to build the hand-off and the guards around it.

## Test setup

- Run on 2026-12-07 on the owner's laptop: colima profile `default` (aarch64, 4 CPU, 6 GiB), Docker runtime.
- Every credential in the mock and Kelos spikes was a dummy. The first KiroCrew spike used the owner's Claude sign-in, entered by the owner inside the container.
- KiroCrew and Archon knowledge comes from their published docs and from running the product. We did not read KiroCrew source.
- The spike files lived in `docs/scratch/` (gitignored, not committed).

## KiroCrew 0.14.3

Image `ghcr.io/kirodotdev/kirocrew@sha256:81581a6f110985a12a0435090f2cdb1f5bca9f2f9ec001067cbd9a6bd3ab3947`, which bundles kiro-cli 2.37.1. The gateway test used LiteLLM 1.106.4. We added these to the image:

- For the Claude backend: Node 22, Claude Code 2.1.337, and `claude-agent-acp` 0.115.1.
- For the other backends: OpenCode 1.19.6, Pi 0.73.1, and `pi-acp` 0.0.35.

What worked:

- **No Kiro account needed.** The Gateway starts and runs the `claude` backend without a Kiro sign-in.
- **Headless runs.** `kirocrew chat --headless --message-file F --model sonnet --json --approval-mode trust` fixed a bug in a throwaway repo, added 7 tests, and left 1 commit on a new branch in 17 seconds.
- **Gateway URL passes through.** `ANTHROPIC_BASE_URL` and a per-run key set on the container reach Claude Code unchanged. In a dry run through LiteLLM to a mock upstream, the upstream received only the key LiteLLM holds.
- **Cold start.** About 5.4 seconds to healthy and 9 to 11 seconds to the first chat reply, with no model call. The image is about 914 MiB and used 693 MiB idle (1 sample).

Why it does not fit:

- **OpenCode and Pi do not start in a container.** KiroCrew requires its own OS sandbox for these backends. Both are built-in backends, so support is there, and the refusal is a security gate. Inside Docker, `unshare` fails with EPERM and the session ends with `sandbox_refused` (exit code 7). The error says these backends rely on an OS-level credential mask that only the sandbox provides. None of the overrides bypass it: `KIROCREW_ALLOW_UNSANDBOXED=1`, `agent.sandbox_allow_unsandboxed_exec: true`, and `agent.sandbox: off` (the last 2 are the documented ones, retested on 2026-12-08). Unconfined seccomp and AppArmor plus `SYS_ADMIN` did not help. A privileged container or a VM with KiroCrew's AppArmor profile was not tried. This leaves Claude Code as the only agent for container-per-run.
- **Backends are a fixed list.** This build offers 12 backend ids. The docs we read describe no way to add a backend of our own, and Apps add agents, skills, and tools on top of a backend.
- **Credentials are not scoped per step or per agent.** There is one vault per Gateway. `agent.env` refuses names that look like credentials, and `agent.child_env_defaults` is accepted and then ignored. Container env is the only route, which means the scoping comes from our containers and KiroCrew adds nothing to it.
- **Task Runner ignored the repo.** `kirocrew run TASK.md` worked in its own empty folder, ran `git init` there, and left the real repo with only an untracked `TASK_PROGRESS.md`. It took 455 seconds for the task that headless chat did in 17. The output said `0/7 verified · 7 not configured`, so we did not see the independent review the docs describe.
- **Misleading error.** A bad or expired run key gets a 401 from LiteLLM, which KiroCrew shows as "Claude Code is not signed in".
- **No Kubernetes docs.** The documented remote options are EC2, SSH, SSM, and Fargate.

Not tested: a real model call through LiteLLM, spend tracking on the run key (it showed 0.0 against the mock), and KiroCrew Apps.

## Archon v0.18.0

`coleam00/Archon`, MIT. We read the published docs at archon.diy on 2026-12-07, when v0.18.0 (2026-12-02) was the latest release. We did not run it.

What fits:

- YAML workflows, and a bundled pack with intake, build, and merge queues for GitHub issues.
- 1 git worktree and branch per run.
- Per-run cost and transcripts in SQLite or PostgreSQL, with a web console.

Why it does not fit:

- **Every run holds a GitHub token.** Each run gets the installation token in `GH_TOKEN` with a git credential helper, so the agent can push. The tokens last 1 hour. This conflicts with ADR 0025.
- **Repo runs are not sandboxed.** They use git worktrees, which the docs call "not a security sandbox". Container isolation exists only for folder projects without git, and only for Claude.
- **OpenCode is deprecated** with no maintainer. Pi can't use the Claude subscription.
- **No mention of Kubernetes or LiteLLM.** Deployment is local, Docker, or a VPS.

## Kelos v0.66.0

`kelos-dev/kelos`, Apache-2.0. We ran it on k3d v5.9.0 with `rancher/k3s:v1.34.12-k3s1` (1 server node), cert-manager v1.21.3, and the bundled image `ghcr.io/kelos-dev/claude-code:v0.66.0`. We read its source at tag `v0.66.0`. The Git server and the model server were in-cluster stand-ins, and the "agent" was a script that edits a file and commits.

What worked:

- **Install.** It needs cert-manager first. Kelos adds 1 controller pod (20 to 26 MiB idle). The cluster took 34 seconds to create and Kelos 23 seconds to install.
- **The agent holds no Git token.** With `Workspace.spec.agentGitHubToken: None`, the agent container had no token in env, files, or git config, and `git ls-remote origin` failed. The token does reach 2 init containers of the same pod (`git-clone` and `branch-setup`).
- **Each pod saw only its own secret.** In a 2-stage `TaskPipeline`, the work pod held only the model key and the push pod only the Git token.
- **Per-agent-type keys.** A `claude-code` stage and a `codex` stage each got only their own Secret.
- **Gateway URL.** With `credentials.type: none`, the bundled Claude Code image sent its requests to `ANTHROPIC_BASE_URL` with the key from `podOverrides.env`. No request reached the real API.

Why it does not fit as shipped:

- **Commits do not move between stages.** Stages share only text results (`branch`, `commit`), and each stage clones into its own `emptyDir`. 2 routes delivered the branch: a `git bundle` on a shared PVC, and a staging remote with no token set through `Workspace.spec.remotes`. Both worked only because the stand-in agent's script copied the commits out itself. A plain `git push` failed on both routes with "shallow update not allowed", because Kelos clones with `--depth 1`.
- **Configuration can undo the no-token setting.** One `podOverrides.volumeMounts` entry naming `kelos-github-token` put the token back in the agent container, and admission accepted it.
- **No network policy.** Kelos adds none. Our own policy was enforced by k3s, but a probe at pod start still reached the internet, and the same probe after 20 seconds was blocked. With an init-container gate that waits for the policy, the agent started with the internet already blocked.
- **A bug with extra init containers.** A Task with an `extraInitContainers` entry never got a Job. The controller logged "Task spec is immutable after creation" 32 times. The same Task ran once the entry had `resources: {}`.
- **Intake starts a Task and can't start a pipeline.** `TaskSpawner` has only a `taskTemplate`, and it covers 1 repo. The Console has no view of issues that are not picked up. This item comes from docs and source and was not run.
- **Pi is not built in.** It would be a custom image written to Kelos's agent image interface (an entrypoint that takes the prompt).
- **Kubernetes only.** The laptop runs k3d, and there is no Docker-only mode.

What Satat would still build on Kelos:

1. A wrapper in the agent image that hands the commits off after the agent exits.
2. A staging store with one path per task, cleanup, and a quota.
3. The push image: check the commit and branch, push, and open the draft PR.
4. An admission policy that rejects agent Tasks that mount the token.
5. Network policies and the start-up gate.
6. A small controller that turns issues into pipelines, and the ticket view.

Not tested: real GitHub (App tokens, `gh pr create`), a real agent completing a task through a gateway, a shared PVC across several nodes, and CNIs other than k3s's built-in controller.

## GitSeed v0.1.2

`gitseed-dev/gitseed`, Apache-2.0. We read the README, `SECURITY.md`, the Helm chart notes, and the runner notes on 2026-12-07. We did not run it or read its code.

It is the only tool here that ships our credential model. Each run is 3 containers (`prepare`, `agent`, and `finalize`), each with its own single-use token. The `agent` container holds no Git credentials. `finalize` mounts the workspace read-only, scans the diff, and pushes. Each run gets a LiteLLM virtual key, and agent traffic goes through an egress proxy.

Why it does not fit:

- **No Pi.** The runtimes are OpenCode, Claude Code, Codex, Gemini, and Antigravity.
- **A fixed flow.** 5 stages (Ideate, Plan, Execute, Review, and Merge) with fixed output schemas, ending in an automated merge. ADR 0022 stops at a draft PR.
- **The subscription bypasses the gateway.** In "Personal Mode" the sign-in sits in the agent container and talks to the vendor directly, so spend is estimated. This conflicts with ADR 0034.
- **Tests run in the agent container** and are recorded as "agent-reported". Its own docs list this as a residual risk.
- **Intake is by inbound webhook,** which a laptop can't receive.
- **Maturity.** 53 commits by 1 author and 15 by Dependabot, created 2026-11-07. The Helm chart is beta and no images are published.

What we would change if we contributed:

1. Add a Pi runtime.
2. Add a polling intake.
3. Add a draft-PR-only mode.
4. Let LiteLLM hold the subscription, so the agent holds only a per-run key.
5. Add a verify step outside the agent container.
6. Harden the Kubernetes path and publish images.
7. Make the workflow configurable.

Items 4 and 7 are architectural, and the maintainer may decline them. We keep GitSeed as the design reference for the push step.

## Superplane v1.1.0

`superplanehq/superplane`, Apache-2.0 core with an `ee/` directory under an Enterprise licence. We read the README and 5 docs pages on 2026-12-07. We did not run it.

What fits: a board from Backlog to Done, intake from GitHub issues, a fresh sandbox per run, workspace config in Git, and secrets that only Bash steps can name.

Why it does not fit:

- **Kubernetes needs an Enterprise licence.** The open-source install is Docker Compose on 1 Linux VM.
- **Superplane picks the agent** (OpenCode, Claude Code, or Codex) from the model provider. There is no Pi, so we can't run each agent against each model.
- **Model sources.** Superplane's own models, an Anthropic, OpenAI, or OpenRouter key, or ChatGPT subscriptions for Codex. The docs mention no Claude subscription and no custom gateway URL.
- **Agents can push.** They get Read & Write access to repos and a built-in tool that opens pull requests. The docs we read do not say whether a Git token sits in the sandbox.

## Zeroshot v17.6.2

`the-open-engine/zeroshot`, MIT, written in Rust. 2,332 stars and 26 contributors on 2026-12-08. We read the README and the docs for targets, runtimes and connections, the runtime plan, forge delivery, harness adapters, the Docker target image, and the Helm chart. We did not run it.

Zeroshot runs a graph of nodes that the engine enforces. A node is an agent step, a judge, a script, a human request, or a delivery step. A separate runtime plan gives each node its agent, provider, model, and credentials.

What fits, according to its docs:

- **Per-node credentials.** Each node names its connections, and "Agents receive only the connection fields their own bindings declare". Runtime files hold names, and the values come from a connection store.
- **The engine pushes.** Delivery is its own node with its own connection (`GH_TOKEN`). The README says the worker never opens the PR.
- **A gateway provider.** `provider: "gateway"` takes `GATEWAY_BASE_URL` and `GATEWAY_API_KEY`, for Claude Code, Pi, and OpenCode. This matches a LiteLLM key per run (ADR 0034).
- **Agent and model per node.** Claude Code and Pi are core adapters. OpenCode is a contributed adapter.
- **Self-hosted targets.** A Docker image and a Helm chart, with a browser UI for run history. There is no account and no telemetry.
- **A Python SDK and a JSON-RPC API,** which an eval runner could drive.

Why it does not fit as shipped:

- **No container per run or per step.** A target is 1 long-running server. It starts as root and runs agents under separate user IDs in the same container. The engine that holds the push token runs there too. Setup scripts run as root and change the target for every later run.
- **1 pod on Kubernetes.** The Helm chart deploys a single target. Replacing the pod marks active runs as lost.
- **`amd64` only.** The published image is `linux/amd64`, and the laptop's colima profile is `aarch64`.
- **Direct targets have no authentication.** Any workload that can reach the port can submit runs.
- **No intake.** A run takes 1 issue URL through `--task-from`. Queues and issue-comment triggers are on the paid Platform. The UI shows runs and has no view of issues that are not picked up.
- **OpenCode is not in the default target image.** Contributed adapters are off there, so we would build our own image.
- **Script steps are local only.** Named targets reject them.

Not checked in the docs: whether a GitHub PR can be opened as a draft, and whether agent network access can be limited.

Zeroshot covers what Kelos lacks (the hand-off between steps and a push outside the agent) and lacks what Kelos gives (a pod per step). A spike would test whether an agent node can read the push token or another node's key inside the target, and whether 1 target container per run is practical.

## Not assessed

- **Kandev** (`kdlbs/kandev`, AGPL-3.0, v0.107.0). It lists Claude Code, OpenCode, and Pi as agents. Its executors include Docker and Kubernetes. We did not read its credential or intake docs.
- **OpenHands.** The October research rates it the best execution layer. It has no queue or backlog view. We did not look at it again.

## Options for the owner

- **Kelos as the launcher layer** under a thin Satat controller and push step. It replaces the launcher and the agent images. The 6 items above remain, and most of them match what v0.2 `main` already has or had designed.
- **Keep v0.2 `main`** and borrow GitSeed's `finalize` design for the push step and Kelos's agent image interface.
- **Spike Zeroshot** before choosing. If its user ID isolation holds, 1 Zeroshot target per run in a container or a Kubernetes Job covers the workflow, the per-node keys, and the push.
- **Fork GitSeed.** Not recommended, because of its age and its fixed flow.

## Sources

- KiroCrew docs: <https://kiro.dev/docs/crew> (index at <https://kiro.dev/llms.txt>)
- Archon docs: <https://archon.diy>
- Kelos: <https://github.com/kelos-dev/kelos> (`docs/reference.md`, `docs/agent-image-interface.md`, `docs/integration.md`)
- GitSeed: <https://github.com/gitseed-dev/gitseed> (`README.md`, `SECURITY.md`, `charts/gitseed/README.md`, `apps/runner/README.md`)
- Superplane: <https://github.com/superplanehq/superplane> and <https://docs.superplane.com>
- Zeroshot: <https://github.com/the-open-engine/zeroshot> (`README.md`, `docs/concepts/`, `docs/reference/runtime-plan.md`, `docs/guides/forge-delivery.md`, `docs/project/harness-adapters.md`, `docker/zeroshot-target/README.md`, `charts/zeroshot-target/README.md`)
