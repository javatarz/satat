# Harness evaluation for a restart of `main`

Status: **research, 2026-12-07, Zeroshot added and run on 2026-12-08. No decision yet.** Input for the owner, who will record the outcome in an ADR.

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
| Zeroshot | v17.6.2 | Ran its local mode in 1 container per run. Docs only for targets and its own push | All nodes run as 1 user, so keys stay apart only if they are passed in 1 specific way. It does not commit. No network limits. No issue polling or backlog view. `amd64` target image only |

3 tools get close to "push key only in the push step":

- **GitSeed** ships it, fixed in the product.
- **Zeroshot** documents it as configuration. Each node gets only the credentials it declares, and the engine does the push. We ran it without its push, in 1 container per run, with Satat's pusher outside. Each agent's environment held only its own key, but all nodes run as 1 user, so the way keys are passed in decides whether an agent can read the others.
- **Kelos** makes it possible, because each stage is its own pod. Satat has to build the hand-off and the guards around it.

## Test setup

- Run on 2026-12-07 on the owner's laptop: colima profile `default` (aarch64, 4 CPU, 6 GiB), Docker runtime. The Zeroshot spike ran there on 2026-12-08.
- Every credential in the mock, Kelos, and Zeroshot spikes was a dummy. The first KiroCrew spike used the owner's Claude sign-in, entered by the owner inside the container.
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

`the-open-engine/zeroshot`, MIT, written in Rust. 2,332 stars and 26 contributors on 2026-12-08. We read the README and the docs for targets, runtimes and connections, the runtime plan, forge delivery, harness adapters, the Docker target image, and the Helm chart. On 2026-12-08 we ran its local mode in a container. We did not run its targets or its own push.

Zeroshot runs a graph of nodes that the engine enforces. A node is an agent step, a judge, a script, a human request, or a delivery step. A separate runtime plan gives each node its agent, provider, model, and credentials.

### The design we tested

The owner accepted 1 container per run in place of 1 container per step, as long as no agent can reach a credential it does not need. ADR 0025 stays as it is: the run container never holds a GitHub token.

- Satat clones the repo into the run container and leaves no token behind.
- Zeroshot runs the graph in local mode inside that container, with no delivery node.
- Satat's pusher, outside the container, takes the commits.

The image was `node:22-bookworm-slim` on arm64 with git and the Zeroshot release binary `zeroshot-v17.6.2-aarch64-unknown-linux-musl` (checksum verified). The agents were Claude Code 2.1.337, Pi 1.8.0 (`@earendil-works/pi-coding-agent`), and OpenCode v2.4.5. A mock gateway scripted every model reply, so the results show plumbing and credential scope. No real model answered.

### What worked

- **Runs unprivileged on arm64.** The binary ran as a non-root user with `--cap-drop ALL` and `no-new-privileges`. There is no resident daemon: a controller process starts per run and exits with it.
- **Fast start.** 0.17 to 0.25 seconds from `docker run` to the first node starting (3 runs). About 140 MiB for the container during a Claude Code node.
- **A run with no GitHub.** A custom graph with an agent node and a script check ran from a JSON task (`--input`), with no token and no route to GitHub. A custom graph without a `git_delivery` node has no delivery.
- **A result a caller can read.** Exit code 0 on success and 1 on a failed graph. The output is NDJSON, and the last line carries the phase, a `terminalResult` with status and reason, and token usage. `zeroshot status <id>` returns the same JSON.
- **All 3 agents reach the gateway** with `provider: "gateway"`. Claude Code sends `POST /v1/messages?beta=true`. Pi and OpenCode send Anthropic messages, OpenAI responses, or OpenAI chat completions, depending on `GATEWAY_API`.
- **OpenCode needs no build flag.** The release binary has the contributed adapters on.
- **Each agent's environment holds only its own key.** A worker bound to 1 key and a judge bound to another each saw only their own. A token bound to no agent node was in neither environment.
- **An internal network is enough for a run.** Every run worked on a Docker network that reaches only the gateway.

### Credential scope inside 1 container

All nodes and the controller ran as the same user (UID 10001). Zeroshot's separate user IDs belong to its Docker and Kubernetes targets, which start as root, and we saw none in local mode. So the files and processes of that user are open to any agent with a shell. We tested 3 ways of passing keys in, and each agent ran a script that searched its environment, `/proc`, and the disk:

| Key passing route | Could an agent read a key not bound to it? |
|---|---|
| Stored with `zeroshot connection set` | Yes. `~/.local/state/zeroshot/connections.json` holds every value in plain text, readable by the same user |
| In the environment of a foreground `zeroshot run` | Yes. `/proc/<pid>/environ` of the `zeroshot run` process and of PID 1 held every value |
| `docker exec -e` on `zeroshot run --detach`, with no store | No, by the routes tested |

The third way is the only one that kept keys apart, and it holds because of 2 things outside Zeroshot. The process that carried the values exits after it starts the run, and the kernel refused reads of other processes' memory (`yama.ptrace_scope=1`). We did not test a kernel with that setting off. We also did not test an agent calling the `zeroshot` CLI or the controller's socket to steer or stop its own run.

In this design the GitHub token is never in the container, so what this protects is each node's gateway key. If every node of a run uses the same per-run key, the gap goes away.

### Why it does not fit as shipped

- **Zeroshot does not commit.** With no delivery node the agent's edits stay uncommitted. In the spike a script node made the commit, and `git bundle` plus `docker cp` moved it out. Satat would own that step, with Git hooks off, and the pusher must treat the bundle as untrusted.
- **No per-node isolation in local mode.** See the table above. Nodes that must be kept apart need separate containers.
- **No network limits.** The docs say agents "can also reach whatever their own tools reach". Satat supplies the network.
- **Extra model calls by default.** Active Memory started 4 extra agent calls after a run. It can be turned off in the runtime config.
- **A fixed final message.** An agent step must end with `{"response": ...}`, and a verifier with a `response` object holding `output`, `signals`, and `diagnostic`. A real model has to produce that through the gateway. Untested.
- **Agent versions.** Zeroshot needs OpenCode 2.4.0 or later, which npm does not carry (`opencode-ai` is at 1.19.6), so it comes from OpenCode's GitHub releases. Pi must be 1.4.0 or later, from the `@earendil-works` package. The gateway URL prefix differs by agent and mode.
- **No intake.** A run takes a task file or 1 issue URL. Queues and issue-comment triggers are on the paid Platform. The UI shows runs and has no view of issues that are not picked up.
- **Image size.** 1.88 GB with all 3 agents. Zeroshot is 59 MB of it.

From the docs, about the parts we did not run:

- **Targets.** A target is 1 long-running server that starts as root and runs agents under separate user IDs. The published image is `linux/amd64` only. Direct targets have no authentication. The Helm chart deploys a single pod, and replacing it marks active runs as lost. Script steps are local only. Local mode in 1 container per run does not use a target.
- **Its own push.** Delivery is a node with its own connection (`GH_TOKEN`), and the README says the worker never opens the PR. Not tested, at the owner's choice.

### What Satat would still build on Zeroshot

1. **The run image and entrypoint,** for arm64 and amd64, with pinned agent versions, a clone that leaves no token, Active Memory off, and checkpoints off.
2. **The commit and export step,** and the pusher that takes the bundle (ADR 0025).
3. **Key passing** as in the third row of the table, with a gateway key per run.
4. **The network:** an internal network that reaches only the gateway.
5. **The Go side:** start a run, read the exit code and the last NDJSON line, enforce timeouts, stop a run, collect logs.
6. **Gateway checks with LiteLLM and a real model:** Claude Code's streaming with tools, its `HEAD /api/hello` probe, the Pi and OpenCode modes, and the final message format.
7. **The graph and runtime plan** for the issue to draft PR flow.
8. **Intake and the ticket view,** which Zeroshot does not have.

### Not tested

- A real model, LiteLLM as the gateway, and tool use through Pi.
- The built-in templates, `git_delivery`, `zeroshot target serve`, the JSON-RPC API, the Python SDK, and resuming a run.
- Hooks or Git config planted in the workspace and run by the commit step.
- A read-only root filesystem, and x86.
- What the agents contact when the network is open.

## Not assessed

- **Kandev** (`kdlbs/kandev`, AGPL-3.0, v0.107.0). It lists Claude Code, OpenCode, and Pi as agents. Its executors include Docker and Kubernetes. We did not read its credential or intake docs.
- **OpenHands.** The October research rates it the best execution layer. It has no queue or backlog view. We did not look at it again.

## Options for the owner

- **Kelos as the launcher layer** under a thin Satat controller and push step. It replaces the launcher and the agent images. The 6 Kelos items remain, and most of them match what v0.2 `main` already has or had designed.
- **Keep v0.2 `main`** and borrow GitSeed's `finalize` design for the push step and Kelos's agent image interface.
- **Zeroshot as the engine inside 1 container per run,** with Satat's pusher outside. It replaces the step runner and the agent wiring. The 8 Zeroshot items remain. ADR 0026 would change from a container per step to a container per run, and ADR 0025 stays. The next check is a run with a real model through LiteLLM.
- **Fork GitSeed.** Not recommended, because of its age and its fixed flow.

## Sources

- KiroCrew docs: <https://kiro.dev/docs/crew> (index at <https://kiro.dev/llms.txt>)
- Archon docs: <https://archon.diy>
- Kelos: <https://github.com/kelos-dev/kelos> (`docs/reference.md`, `docs/agent-image-interface.md`, `docs/integration.md`)
- GitSeed: <https://github.com/gitseed-dev/gitseed> (`README.md`, `SECURITY.md`, `charts/gitseed/README.md`, `apps/runner/README.md`)
- Superplane: <https://github.com/superplanehq/superplane> and <https://docs.superplane.com>
- Zeroshot: <https://github.com/the-open-engine/zeroshot> (`README.md`, `docs/concepts/`, `docs/reference/runtime-plan.md`, `docs/guides/forge-delivery.md`, `docs/project/harness-adapters.md`, `docker/zeroshot-target/README.md`, `charts/zeroshot-target/README.md`)
