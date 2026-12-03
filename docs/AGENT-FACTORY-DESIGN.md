# Software Factory: Coding Agents from Prototype to Production

Status: Proposed design. Implementation has not started.

## Purpose

Build a software factory that takes coding agents from prototype to reliable production: the agent, its evals, the path to users, and a factory that learns.

The factory manages the whole lifecycle: define a workflow, assemble its agent, establish trustworthy evals, build and review changes, release a version to users, observe outcomes, and promote reviewed improvements. A terminal interface is the initial entry point; the factory continues to track work after a coding session ends.

The first vertical slice must demonstrate this complete loop for one bounded coding workflow. Passing tests or opening a pull request is an intermediate milestone. Success means a version reaches a controlled user environment, produces observable outcomes, can be rolled back, and feeds a verified lesson into the next version.

## Why a software factory is needed

AI helps us build the first version faster. The harder challenge is supporting it and shipping reliable updates over time.

After launch, the product accumulates users, dependencies, design decisions and behavior people rely on. Each update must preserve existing behavior, fit earlier decisions and address new requirements. More generated code also creates more code to understand, review and maintain. A fast first release does not establish that the team can diagnose incidents, fix defects and keep improving the product reliably.

Vibe coding is useful for exploring an idea and getting a prototype running. Here, it means an informal loop of prompting, generating code, trying it, and accepting it because it appears to work. That loop becomes difficult to scale when correctness, multiple contributors, customer data and ongoing production support matter.

In an informal workflow, the person operating the agent carries much of the process in their head: the requirements, missing context, review criteria, deployment steps and previous mistakes. Adding more agents increases the number of outputs that person must inspect. Without repeatable checks and clear ownership, human review becomes a bottleneck and inconsistent decisions can let defects through.

### Keeping software reliable through ongoing updates

The factory carries verified context and acceptance criteria from one change to the next. Regression evals check that existing behavior still works, independent review examines the change, and controlled releases limit exposure when something goes wrong. Production feedback becomes reviewed tests, rules and memory so later runs can avoid previously observed mistakes.

Its value is measured across successive releases: how reliably the team can support users, recover from failures and deliver improvements after launch. Initial build speed is one measure alongside ongoing maintenance time, escaped defects, recovery time and the total cost of accepted updates.

### Faster coding does not automatically mean faster shipping

Generating a patch completes only part of software delivery. Requirements still need to be clear, changes must fit the existing system, reviewers must establish correctness, and releases must reach users safely. If code generation accelerates while validation and release capacity stay fixed, work accumulates in review and deployment queues.

The factory therefore measures time from an agreed task to an accepted user outcome. It makes waiting, rework, failed attempts and human intervention visible alongside execution time.

### What stops an informal workflow from scaling

| Scaling problem | Why it matters | Factory response |
| --- | --- | --- |
| Requirements live in chat | Different runs interpret completion differently | Versioned briefs with goals, boundaries, checks and stop conditions |
| Results are accepted by appearance | A successful demo can miss failures on other inputs | Independently runnable checks and repeated representative evals |
| Changes are hard to reproduce | A new model, prompt or context can alter behavior | Versioned components and evidence tied to each configuration |
| People coordinate every handoff | More agents create more tracking and recovery work | Durable state, explicit owners and defined next actions |
| Review quality varies | An agent reviewer can repeat the builder's mistake | Reviewer evaluation, external checks and named human escalation |
| Deployment ends the workflow | Problems emerge under actual use | Staged exposure, production observation and verified rollback |
| Corrections disappear into conversations | The same mistakes recur in later sessions | Reviewed lessons, rules and regression cases |
| Activity is mistaken for value | More attempts and pull requests can conceal rising cost | Accepted-work metrics that include failures and human effort |

### What the software factory adds

The software factory provides a repeatable operating process around coding agents. Each job has a contract, each output has acceptance evidence, each release has an owner and recovery path, and each proposed lesson passes review before influencing future work.

It also separates decisions that informal prompting tends to combine: producing a change, checking it, approving its risk, releasing it and judging its real outcome. Agents can perform bounded work within those stages while the control plane enforces the transitions.

The intended benefit is more reliable delivery as workload grows, with less repeated coordination and a clearer basis for granting autonomy. This is a hypothesis to verify against the team's baseline. The factory earns its overhead only when improvements in accepted outcomes, quality, total time or cost justify the effort of operating it.

## Learning sequence

### 1. [Lecture] Agents, evals, and work you can trust

Why faster coding hasn't sped up shipping, what every coding agent is made of, and how evals and gates replace the vibe check.

Covers agent parts, component-level diagnosis, task briefs, independently runnable acceptance checks, repeated evals and regression gates.

### 2. [Lecture] From one agent to a factory that learns

Connect agents from ticket to production, decide where people still review, make the factory learn from its mistakes, and measure whether it pays off.

Covers builder and reviewer roles, named human approvals, durable orchestration, staged delivery, rollback, reviewed learning and accepted-work economics.

The lectures lead into the 60-minute terminal exercise described in section 12, followed by the seven-day adoption plan in section 13.

## Core requirements

These six areas define the required scope. The design sections below describe how the factory delivers them.

### Build agents from the right parts

- Assemble an agent from model, context, instructions, tools, skills and memory, so every part has one job you can test.
- Trace a bad result to the part that caused it, so you fix the context or a tool instead of rewording the prompt.
- Write task briefs that state the goal, the limits, the checks and when to stop, so agents stop guessing what done means.

### Measure whether an agent works, with evals you can trust

- Define done as a check someone else can run, so no agent ever grades its own work.
- Evaluate every agent, the reviewer included, on many real cases and more than once, not one lucky demo.
- Rerun your evals whenever a model, prompt or skill changes, and catch regressions before they ship.

### Connect agents end to end, from ticket to production

- Pair a builder agent with an independent reviewer, and route risky changes like permissions or customer data to a named person.
- Run every job through a control plane that keeps its state, owner and next step, so work survives a crash or a closed chat.
- Climb an evidence ladder from CI to shadow runs to staged rollout, and roll back fast when production says no.

### Build a factory that learns from its mistakes

- Turn failures and repeated review comments into tests, rules and reviewed memory, so the next run starts smarter.
- Mine agent logs for what people keep correcting and what agents keep searching for, not just what crashed.
- Keep self-learning separate from retries: a retry fixes one run, reviewed memory fixes every run after it.

### Prove the factory pays off with numbers leadership trusts

- Count accepted work, not tries or pull requests, and price in every failed attempt.
- Track time, cost and how often people stepped in per job, and find where the factory loses time.
- Check the worst case, not just the average, before you give an agent more autonomy.

### Run a working factory in your own terminal

- Put the day's ideas to work in a hands-on hour, with your own coding agent on a practice repo.
- Leave with a starter kit, bootstrap template for your own repo, and a 7-day plan to bring one real workflow on your team into a factory.

### Requirements coverage and acceptance

| Required area | Design sections | Evidence required |
| --- | --- | --- |
| Agent parts and task briefs | 2, 3 | Component contracts and checks; a failure investigation linked to the responsible component; validated goals, limits and stop conditions |
| Trustworthy evals | 5, 7 | Multiple representative real cases, repeated runs, reviewer calibration and regression gates tied to component versions |
| Ticket to production | 4, 6, 8 | Crash recovery, independent review, named risk approval, CI evidence, shadow results, staged exposure and verified rollback |
| Learning factory | 9 | Recurring corrections and searches surfaced from logs; reviewed changes to tests, rules or memory; evaluation before promotion |
| Leadership metrics | 10 | Accepted-work accounting, all-attempt cost, per-job execution and waiting time, human interventions, tail and maximum outcomes |
| Terminal practice and adoption | 12, 13 | A runnable 60-minute exercise using the user's coding agent, practice repository, starter kit, bootstrap template and seven-day plan |

## Four connected systems

| System | What it owns | Output |
| --- | --- | --- |
| The agent | Model, context, instructions, tools, skills, memory and execution limits | A reproducible, versioned agent configuration |
| Its evals | Representative cases, independent checks, reviewer calibration and repeated trials | Evidence that a specific version meets declared quality limits |
| The path to users | CI, review, packaging, shadow runs, staged exposure and rollback | A traceable release with a named owner and observed outcomes |
| The learning factory | Durable orchestration, production feedback, failure analysis and reviewed improvements | A tested next version and measured delivery performance |

Two artifacts are tracked separately: the agent configuration that performs work, and the software artifact that work produces. Either can change, regress or require rollback. Every release links both versions.

## How this factory helps

Today, a coding-agent session often depends on a person remembering the requirements, checking the result, retrying failures, and reconstructing what happened. The factory makes that process explicit and repeatable.

| Problem | Factory mechanism | Practical benefit |
| --- | --- | --- |
| Agents guess what done means | Task briefs define goals, limits, checks and stop conditions | Less clarification and fewer out-of-scope changes |
| A convincing response hides a broken result | Trusted checks plus a separate reviewer | Evidence for acceptance rather than a completion claim |
| A closed chat loses progress | SQLite records state, owner and next action | Work can resume without reconstructing the session |
| Prompt changes cause new failures | Repeated evals tied to configuration versions | Regressions become visible before wider use |
| People repeat the same corrections | Reviewed lessons and regression cases | Future runs can start with previously verified guidance |
| Agent activity looks productive but costs are unclear | Count accepted jobs and include every attempt | Compare delivery time, cost and human effort against a baseline |
| Sensitive changes receive ordinary treatment | Risk rules route work to a named owner | Human decisions remain explicit and auditable |

This is most useful for recurring, bounded work with executable acceptance checks. It does not remove the need for product judgment, secure execution environments or production ownership. The deterministic demo proves the workflow; live-agent usefulness must be measured on representative team tasks.

## 1. Scope

The starter provides:

- A Python CLI and SQLite control plane.
- Separate builder and reviewer agent interfaces.
- Task briefs with explicit limits and acceptance checks.
- Durable jobs, attempts, artifacts and evidence.
- Repeatable evals for builders and reviewers.
- Human approval for declared high-risk changes.
- Reviewed memory and per-job operational metrics.
- A release pipeline linking source revision, agent version, eval evidence and immutable software artifact.
- Shadow and staged rollout controls, production health checks and rollback verification.
- Feedback intake from incidents, user corrections, review comments and agent searches.
- A practice repository, bootstrap template and seven-day guide.

The local demo uses deterministic agents so it runs without credentials. Command adapters allow users to connect their own coding agents.

The first release includes one reference delivery target: a local containerized practice application with a user-facing endpoint, a staging environment, and a controlled production-like environment. The same release contract can later connect to a team's real deployment system. The local demonstration does not establish production readiness for that system.

Autonomous memory promotion, a web dashboard, multi-user scheduling and support for multiple hosting providers are outside the first release. Production delivery itself is part of the design.

## 2. Agent parts and responsibilities

| Part | Responsibility | Evidence retained |
| --- | --- | --- |
| Model | Generate decisions and outputs | Provider/model identifier, settings and usage when available |
| Context | Supply task-specific facts | File references and content hashes |
| Instructions | Define role and behavior | Version and hash |
| Tools | Perform permitted actions | Calls, results, duration and errors |
| Skills | Supply reusable procedures | Skill versions and hashes |
| Memory | Supply previously reviewed lessons | Approved entry IDs and versions |

Each component has an explicit input/output contract and a focused check independent of a full agent run. A failed run retains component versions, inputs, outputs and tool evidence for investigation. Controlled reruns can vary one component while holding the others fixed. Attribution records the suspected cause, supporting evidence and reviewer decision; the system does not claim to identify root cause automatically.

## 3. Task brief

Every job begins with a validated brief that specifies:

- Goal and target repository.
- Allowed paths and constraints.
- Trusted acceptance check IDs.
- Risk categories and named human owner.
- Attempt, time and cost limits.
- Success, escalation and stop conditions.

Acceptance check IDs resolve to trusted definitions outside the agent's writable workspace. An agent cannot change its own acceptance criteria.

Budgets use available telemetry. If an adapter cannot provide usage or cost, cost is recorded as unknown and the system cannot claim to enforce a dollar limit.

## 4. Workflow and control plane

The durable lifecycle is:

`Brief -> Build -> Checks -> Review -> Release candidate -> Staging -> Shadow -> Canary -> Production observation -> Delivered`

A release can pause for approval, fail a gate, or roll back. A job is only marked delivered after its declared observation window and user acceptance criteria pass. Code acceptance remains a separate state.

The diagram below expands the build-and-accept portion of this lifecycle.

```mermaid
flowchart TD
    A[Validate brief] --> B[Build in isolated workspace]
    B --> C[Run trusted checks]
    C --> D[Independent review]
    D --> E{Acceptance decision}
    E -->|Checks pass and review approves| F{Human approval required?}
    E -->|Repairable and budget remains| B
    E -->|Limit reached| G[Stopped]
    F -->|Yes| H[Await named owner]
    F -->|No| I[Accepted]
    H -->|Approve| I
    H -->|Reject| G
```

The control plane owns state transitions. Agents return structured results; they cannot mark a job accepted.

Each job stores its current state, owner, next action and attempt budget. Each attempt stores configuration versions, workspace revision, outputs, check results, review findings and resource usage.

Before invoking an external command, the runner persists the attempt. After interruption, it reconciles the recorded process and artifacts. If completion cannot be established, it marks the attempt interrupted rather than silently running it twice.

The first release supports one active runner. Multi-worker coordination is deferred.

## 5. Builder, reviewer and acceptance

The builder receives the task brief, approved context and allowed workspace. It produces a patch and a structured completion report.

The reviewer runs in a separate invocation without access to the builder's private reasoning. It receives the brief, patch and check evidence, and returns findings with file references and severity. It cannot edit the builder's output.

A separate invocation provides role separation; it does not guarantee independent judgment when both roles use the same model. Configuration records make that limitation visible.

The acceptance engine requires:

1. All mandatory checks pass.
2. No unresolved blocking review findings remain.
3. Required human approvals exist.
4. The change stays within the permitted scope.

Reviewer approval alone never establishes correctness.

## 6. Risk and human approval

Briefs declare risk categories such as permissions, customer data or deployment changes. Repository policy can add risk based on changed paths.

Flagged jobs pause for a named owner. Approval records identify the approver, decision, timestamp and exact artifact hash. A changed artifact invalidates prior approval.

Risk detection is conservative and incomplete. Path rules help route work; they do not prove a change is safe. The CLI's allowlist is not a security sandbox. Live agents must run inside an appropriately restricted environment.

## 7. Evals and regression checks

Each eval case contains a brief, initial repository state and trusted expected checks. Production qualification requires representative real cases across routine tasks, edge conditions and historical failures, with repeated trials per case. Every agent role must have its own evaluation, including any agent-based grader. Human-labeled reference cases calibrate reviewer and grader judgments; an agent cannot be the sole judge of its own output.

| Target | Evaluation |
| --- | --- |
| Builder | Completes valid tasks, respects scope and stops at limits |
| Reviewer | Detects seeded defects and avoids blocking correct changes |
| Control plane | Recovers interrupted jobs and enforces acceptance rules |
| Factory | Produces accepted work at measurable cost and intervention levels |

Cases run repeatedly, retaining every result. Reports include pass rate, reviewer false positives and missed defects, duration distribution, intervention rate and cost where known.

An eval report is tied to a configuration fingerprint. Changes to models, instructions, skills, tools or memory require a new report before promotion.

The starter includes small illustrative cases. They demonstrate the machinery; they do not establish production readiness.

## 8. Evidence ladder and rollback

| Stage | Required evidence |
| --- | --- |
| Local and CI | Trusted checks and regression evals pass |
| Shadow | Runs against real tasks without applying results |
| Staged use | Applies bounded changes with human approval |
| Broader autonomy | Meets agreed quality, cost and worst-case limits |

Each release has a manifest containing the source revision, immutable artifact digest, agent configuration fingerprint, eval dataset version, check results, approvals, environment, deployment ID and previous known-good release.

The delivery adapter exposes prepare, deploy, inspect, promote and rollback operations. The control plane persists deployment intent before calling it and reconciles actual environment state after interruption. A deployment ID makes retries idempotent; an unknown deployment outcome pauses promotion until reconciled.

Before rollout, the owner declares exposure limits, observation duration, minimum sample size, health thresholds and rollback triggers. Shadow execution must prevent user-visible writes and isolate side effects. Canary exposure uses a small user cohort or bounded task queue. Insufficient traffic or missing telemetry leaves the gate pending; elapsed time alone does not prove success.

The initial reference adapter exercises this contract against local containers. A real deployment integration must verify its authentication, environment isolation, traffic routing and recovery behavior before use with users.

Rollback can restore the previous software artifact, the previous agent configuration, or both. Automated rollback executes only within a preauthorized policy. Database migrations and external side effects require an explicit recovery plan; restoring an image does not undo them. Recovery is complete only when post-rollback checks confirm the expected version and service health.

## 9. Learning from failures

Retries operate within one job. Learning changes the starting conditions of future jobs.

Failures, repeated review comments and repeated searches become candidate lessons. A person reviews each candidate before it enters memory, instructions or the eval suite.

Each accepted lesson includes source evidence, scope, owner and an associated regression case. Memory changes are versioned and evaluated before promotion.

The learning loop is:

`Production evidence -> Failure classification -> Candidate improvement -> Human review -> Regression case -> Repeated evals -> Shadow validation -> Version promotion`

Evidence includes crashes, wrong outputs, user edits, repeated review findings, repeated tool failures and searches that reveal missing context. Initial mining uses simple grouping of recurring event types and review labels, with links back to source traces. It must not store secrets or customer content in reusable memory; retention and access policies apply to traces and datasets.

A candidate identifies the suspected component, supporting examples, proposed change, owner and expected measurable effect. Improvements can change context, tools, instructions, skills, checks or memory. The agent cannot promote its own lesson. A retry changes an attempt; learning creates a new reviewed configuration version.

## 10. Metrics leadership can inspect

The primary unit is an accepted job, not an attempt or pull request.

Reports include:

- Code-accepted jobs and user-accepted delivered jobs, reported separately against started jobs.
- Total attempt cost per accepted job, including failed attempts.
- End-to-end time, active execution time and waiting time by stage, including review queues, approvals and retries.
- Human interventions per job.
- Retry counts, failure categories, rollout failures, escaped defects and recovery time.
- Median, tail and maximum duration and cost.
- Missing telemetry and sample size.

Operational acceptance and business value remain separate. A correct patch may still be rejected by its owner; that outcome must be recorded rather than counted as delivered value.

Before claiming a benefit, compare representative tasks against the team's current workflow using the same acceptance criteria. Include review time, setup effort and failed attempts. Expand autonomy only when the observed quality and worst-case behavior meet agreed limits.

## 11. Proposed repository

```text
factory/
  cli.py
  control.py
  storage.py
  agents.py
  checks.py
  evals.py
  metrics.py
  releases.py
  learning.py
  adapters/
    local_delivery.py
practice/
evals/
templates/
tests/
product-os/
  PRODUCT-CONTEXT.md
  prd/agent-factory.md
  sprints/current.md
  decisions/log.md
README.md
```

SQLite stores jobs, attempts, events, checks, reviews, approvals, agent versions, releases, deployments, observations and improvement candidates. Larger artifacts live in job directories, referenced by hash.

## 12. Implementation and verification

| Step | Deliverable | Verification |
| --- | --- | --- |
| 1 | Versioned agent parts, task briefs and durable jobs | Reproduce a configuration; reject invalid briefs; recover interrupted work |
| 2 | Builder, independent reviewer and trusted eval harness | Reject seeded defects; measure reviewer misses and false positives across repeated cases |
| 3 | CI gates and immutable release manifests | Block a regressed configuration; link each artifact to its source and evidence |
| 4 | Local reference delivery adapter, staging, shadow and canary | Deliver to a user-facing endpoint; prevent shadow writes; hold promotion when evidence is missing |
| 5 | Production observation and rollback | Inject a health failure; halt exposure; restore and verify the previous release |
| 6 | Feedback mining and reviewed learning | Turn a repeated correction into a reviewed change and regression case; block promotion if evals regress |
| 7 | Metrics, bootstrap template and practice kit | Report delivered value including failed attempts, human effort and recovery cost |

The practice kit includes a timed 60-minute terminal exercise using the user's own coding agent: 10 minutes to configure agent parts and the brief, 15 to build and independently review, 10 to run repeated evals, 15 to exercise delivery and rollback, and 10 to review metrics and propose a lesson. Prerequisites and environment setup are completed before the hour. A deterministic mode is available for checking setup.

The end-to-end demonstration starts with a ticket and finishes with a controlled release, observed user outcome, induced rollback and reviewed improvement. It must also recover an interrupted deployment without duplicating it. The deterministic mode verifies orchestration; a live-agent evaluation is required to assess actual agent quality.

## 13. Seven-day adoption outline

1. Choose one bounded workflow, name its owner and users, and measure the current delivery baseline.
2. Assemble and version the agent; define task briefs, risk policy and external acceptance checks.
3. Build representative eval cases, calibrate the reviewer and run repeated trials.
4. Connect CI and a staging target; create release manifests and verify rollback.
5. Run in shadow mode, inspect real corrections and check production observability.
6. Release to a small approved cohort with explicit stop and rollback thresholds.
7. Review delivered outcomes and total cost; promote one tested lesson and decide whether to expand, revise or stop.

This is an adoption guide, not a promise that every workflow will be ready for production within seven days.

## 14. Design decisions and open choices

The scope is the full production lifecycle. The initial implementation remains small by supporting one coding workflow and one local delivery target end to end.

Before connecting a real production service, select the pilot repository, coding-agent interface, deployment platform, named release owner, user cohort and measurable release thresholds. These choices configure the delivery boundary; they do not change the factory's core lifecycle.

## 15. Version roadmap: local first, Azure second

### Version 1: prove the workflow locally

Build the Python CLI with SQLite, the user's existing coding agent and existing CI. Support one workflow and one local reference delivery target through the complete lifecycle: brief, build, independent review, evals, controlled release, observation, rollback and reviewed learning.

Keep infrastructure small and measure accepted outcomes, total cost, human effort and recovery behavior. Azure is not a prerequisite for this version.

### Version 2: operate the factory with Azure

Use a hybrid architecture: retain the factory's domain logic and adopt managed Azure capabilities where they reduce operational work. The objective is shared, reliable operation beyond a single terminal while preserving the acceptance rules and evidence established in version 1.

| Area | Azure integration to assess | Factory responsibility retained |
| --- | --- | --- |
| Agent execution | Microsoft Foundry Agent Service for compatible agents requiring managed hosting | Role contracts, coding-agent adapters, execution boundaries and version selection |
| Evaluation and tracing | Foundry evaluation and tracing | Representative datasets, trusted checks, reviewer calibration and regression thresholds |
| Delivery gates | Azure Pipelines approvals and checks, or retain existing CI | Evidence requirements, named risk owners and promotion decisions |
| Production observation | Application Insights and Azure Monitor integration | Job and release correlation, outcome definitions, stop thresholds and recovery verification |
| Shared state and artifacts | Managed PostgreSQL and object storage, selected during implementation | Durable lifecycle, audit history, artifact hashes and reconciliation rules |
| Identity and secrets | Azure identity and secret-management integration | Least-privilege tool access, approval boundaries and trace redaction |

These are integration candidates, not a requirement to adopt every service. A coding agent that needs a repository sandbox or local terminal can continue running through its existing adapter; managed agent hosting must first demonstrate compatibility with its tools and execution model.

Microsoft documents managed hosting, identity and observability in [Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview), ongoing quality monitoring in [continuous evaluation](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/continuous-scheduled-evaluation), and release controls in [Azure Pipelines approvals and checks](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals?view=azure-devops). Confirm service availability, maturity, regional support and cost when implementing version 2.

### Migration sequence

1. Preserve version 1 briefs, agent contracts, eval cases, release manifests and metrics as the compatibility baseline.
2. Add Azure tracing and CI evidence integration while keeping the local runner operational.
3. Move shared state and artifacts to managed services; verify migration integrity, backup restoration and access controls.
4. Introduce remote workers or hosted agents only where needed; add job claiming, leases and duplicate-execution protection before allowing concurrent runners.
5. Connect a staging deployment target, then verify shadow isolation, controlled exposure and rollback before serving real users.
6. Run the same eval suite and compare quality, total cost, latency and human intervention against version 1 before switching the default.

### Version 2 entry and acceptance criteria

Start version 2 after version 1 completes the full lifecycle and a concrete need emerges for shared access, remote execution, centralized operations or managed infrastructure.

Accept version 2 only when it preserves regression performance, recovers interrupted jobs and deployments, enforces approval and identity boundaries, restores backed-up state, verifies rollback, and meets agreed operating-cost and reliability limits. Keep the previous runner and deployment configuration available during migration so the transition can be reversed without losing recorded work.
