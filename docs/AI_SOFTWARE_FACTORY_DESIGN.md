# AI Software Factory — Product Growth Podcast

> Export note: This document preserves the substantive text available from the referenced conversation. The retrieval ended during Section 13; the closing material below is explicitly reconstructed from the conversation's stated scope, not a verbatim export. Workflow diagrams are Mermaid reconstructions of the surrounding prose. Illustrative image carousels are omitted. Source claims are preserved from the prior design and have not been independently reverified for this export.

**Reference:** Aakash Gupta’s November 20, 2026 interview with TinyFish co-founder Shuhao Zhang, *How to Ship to Production with AI Agents*.

**Objective:** Design an enterprise AI Software Factory that can investigate operational issues, propose software changes, validate those changes, obtain human approval and deploy into a controlled staging environment.

The fundamental distinction is that an AI Software Factory is not simply a collection of coding agents. It is an engineering operating model in which agents execute portions of the software development lifecycle within a governed, observable and repeatable environment.

For your first pilot, I would focus on **incident-to-tested-PR-to-staging**, integrating Splunk, Codex, GitHub, Slack and Harness. This builds directly on your enterprise MCP, DevOps and agentic engineering experience.

## 1. What TinyFish actually demonstrated

I reviewed the [original podcast](https://www.news.aakashg.com/p/ai-agents-ship-to-production) and its [published transcript](https://www.aakashg.com/how-a-47m-ai-company-lets-anyone-ship-to-production-with-the-cpo-of-tinyfish/).

There are three particularly important engineering patterns.



**8:44–14:54 — AI-reviewed pull requests**

TinyFish demonstrated Claude Code and CodeRabbit iterating over a real PR. Low-risk changes can be automatically approved and merged; higher-risk changes are escalated to engineers.

---



**14:54–18:35 — Standardized project templates**

Shared infrastructure, deployment configuration, tests and organizational coding rules provide agents with a consistent engineering environment.

---



**28:05–35:59 — Autonomous operations**

An experimental ops agent investigates telemetry, creates a Linear issue, develops a correction and submits a GitHub PR that proceeds to staging after validation.

Illustrative visuals, not screenshots from the podcast. The demonstrations are described in the published transcript. [Source: published transcript](https://www.aakashg.com/how-a-47m-ai-company-lets-anyone-ship-to-production-with-the-cpo-of-tinyfish/)

### The actual incident demonstrated

The operations agent identified incorrect server-error handling when an LLM request exceeded its token limit. It initiated the engineering workflow, resulting in a reviewed fix and staging deployment.

An important distinction: **the demonstrated workflow reached staging.** Fully autonomous production remediation and phased production rollouts were discussed as a direction TinyFish was pursuing, rather than a proven outcome of this particular demonstration. [Source: published transcript](https://www.aakashg.com/how-a-47m-ai-company-lets-anyone-ship-to-production-with-the-cpo-of-tinyfish/)

## 2. Mapping TinyFish to your enterprise AI Software Factory

We can reproduce the architectural pattern without adopting the exact same tools.

| Capability | TinyFish | Your AI Software Factory |
|--------|--------|--------|
| Coding agent | Claude Code | Codex |
| Observability | Custom observability stack | Splunk |
| Source control | GitHub | GitHub |
| AI code review | CodeRabbit | Independent AI reviewer |
| Engineering standards | Shared constitution | AGENTS.md and policy rules |
| Project scaffolding | Terraform templates | Enterprise golden templates |
| Issue tracking | Linear | GitHub Issues |
| Human approval | Risk-based escalation | Slack approval gate |
| Deployment | Existing CI/CD | Harness |
| Validation | Tests and review | Tests, security scans and agent evals |
| Production access | Experimental autonomy | Read-only for the pilot |

Your first pilot should deliberately have stronger approval controls than the TinyFish example, particularly for a regulated financial-services environment.

## 3. Target system architecture

The original visual is represented by this design-level workflow:

```mermaid
flowchart LR
  S[Splunk evidence] --> T[Triage and scoped specification]
  T --> C[Codex in isolated workspace]
  C --> V[Tests and independent review]
  V --> P[GitHub PR]
  P --> A[Authorized human approval via Slack]
  A --> H[Harness staging pipeline]
  H --> O[Staging verification and audit record]
  O --> S
```

The orchestrator controls the workflow. The LLMs perform reasoning within individual stages, but they do not independently decide which permissions they receive or whether deployment policies can be bypassed.

## 4. First pilot — Autonomous incident remediation

### Use case: Asset management research API

Suppose an internal research API used by investment analysts begins returning HTTP 500 errors when a request contains an invalid date range.

The issue is not severe enough to trigger a major incident, but it repeatedly consumes engineering time and affects analyst productivity.

Illustrative Splunk incident — simulated data

Error rate

# 8.2%

Normal baseline

# 0.3%

HTTP status

# 500

| Time | Simulated error rate |
|---|---|
| 09:00 | 0.3% |
| 09:10 | 0.4% |
| 09:20 | 0.3% |
| 09:30 | 2.1% |
| 09:40 | 5.2% |
| 09:50 | 8.2% |
| 10:00 | 7.9% |

---

Service: Investment Research API

Suspected component: Request validation

Expected behavior: HTTP 400 for invalid input

Instead of assigning this issue directly to a developer, the AI Software Factory investigates and prepares a validated correction.

1. **Splunk Triage Agent**
   
   Queries authorized logs, identifies the recurring exception, correlates request IDs and determines the potentially affected component.
2. **Specification Agent**
   
   Creates a GitHub issue containing evidence, suspected root cause, scope, acceptance criteria and risk classification.
3. **Codex Agent**
   
   Reads the specification, examines the repository, reproduces the bug, implements a minimal fix and writes regression tests.
4. **Review Agent**
   
   Independently examines the proposed change against engineering standards, acceptance criteria and security policies.
5. **Slack Approval**
   
   Presents the PR, test results, incident evidence and risk assessment to an authorized engineer.
6. **Harness Deployment**
   
   Deploys the approved artifact into staging and performs verification.
7. **Feedback Loop**
   
   Captures deployment results, test outcomes, human feedback and agent performance for future improvements.

---

## 5. Spec-driven engineering

One of the most valuable ideas from the podcast is to invest more human effort in defining the problem before allowing agents to implement solutions.

For your factory, the specification becomes a contract between the human, coding agent, reviewer and deployment system.

### Proposed incident specification

| Specification field | Example |
|--------|--------|
| Incident ID | FACTORY-001 |
| Service | Investment Research API |
| Problem | Invalid date range causes HTTP 500 |
| Evidence | Splunk search results and trace IDs |
| Suspected root cause | Missing input validation |
| Expected behavior | Return HTTP 400 with a safe error message |
| Scope | Request validation component |
| Out of scope | Database, authentication, infrastructure |
| Risk classification | Low, subject to policy validation |
| Acceptance criteria | Invalid input returns 400; valid requests remain unaffected |
| Required tests | Unit, regression and integration |
| Deployment target | Staging only |
| Approval owner | Authorized service owner |
| Rollback strategy | Restore previous known-good artifact |

### Specification hierarchy

```mermaid
flowchart TD
  E[Engineering constitution and enforced policies] --> R[Repository standards]
  R --> I[Approved incident specification]
  I --> A[Acceptance criteria and validation evidence]
```


If an agent discovers that the fix requires changes outside the approved scope, it must stop and request a specification amendment rather than silently expanding its responsibilities.

---

## 6. Agent harness engineering

The agent harness is the most important architectural component of the factory.

**Codex is the coding intelligence. The harness is the engineering system that makes that intelligence usable, controlled and repeatable.**

I would organize your harness around the four pillars of your existing agent operating-system architecture: Context, Action, Boundaries and Persistence.

**Context**

- Incident specification
- Repository architecture
- AGENTS.md
- Splunk evidence
- Engineering standards
- Historical incident knowledge

**Action**

- Splunk MCP
- GitHub MCP
- Codex execution
- Test runners
- Slack integration
- Harness API

**Boundaries**

- Tool permissions
- Isolated execution
- Risk policies
- Token budgets
- Approval gates
- Production restrictions

**Persistence**

- Workflow checkpoints
- Incident history
- Agent execution traces
- Evaluation results
- Approval records
- Engineering knowledge

### Enterprise harness architecture

```mermaid
flowchart TD
  W[Workflow orchestrator and checkpoints] --> C[Context and specification]
  W --> X[Isolated Codex execution adapter]
  W --> G[Governed integration gateway]
  G --> S[Splunk read access]
  G --> P[GitHub issues and PRs]
  G --> A[Slack approval service]
  G --> H[Harness staging]
  B[External identity and policy enforcement] --> G
  W --> D[Durable traces and audit records]
```


Logical integration architecture. Codex runs through an isolated execution adapter; not every integration needs to be an MCP server.

Your existing governed MCP gateway experience is particularly relevant here. Rather than building separate unrestricted integrations for every agent, the factory can centralize identity, authorization, tool access and audit controls.

### Agent permissions

| Agent | Allowed | Prohibited |
|--------|--------|--------|
| Triage | Read approved Splunk indexes | Modify production systems |
| Specification | Create scoped GitHub issues | Change deployment policies |
| Codex | Edit isolated workspace, run tests, submit PR | Merge PR, access production secrets |
| Reviewer | Read code, submit findings | Approve on behalf of a human |
| Approval service | Validate authorized decisions | Modify approved code |
| Deployment service | Trigger approved staging pipeline | Deploy to production |

The policy enforcement must exist outside the model. An instruction inside AGENTS.md alone is not a security boundary.

---

## 7. Enterprise golden project template

The TinyFish project-template concept can become your organization's standardized AI-ready repository structure.

```text
ai-ready-service/
│
├── AGENTS.md
├── README.md
│
├── specs/
│   ├── incident-template.md
│   ├── engineering-spec.md
│   └── acceptance-criteria.md
│
├── architecture/
│   ├── system-design.md
│   ├── dependencies.md
│   └── decisions/
│
├── skills/
│   ├── splunk-triage/
│   ├── incident-analysis/
│   ├── code-remediation/
│   ├── code-review/
│   └── deployment-verification/
│
├── policies/
│   ├── engineering-constitution.md
│   ├── risk-classification.yaml
│   ├── tool-permissions.yaml
│   └── approval-policy.yaml
│
├── src/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── regression/
│
├── evals/
│   ├── golden-incidents/
│   ├── security-cases/
│   └── evaluation-rubrics/
│
├── infra/
│   ├── staging/
│   └── production/
│
├── .github/
│   └── workflows/
│
└── .harness/
    └── staging-pipeline.yaml
```

This is a proposed logical structure, not a claim that TinyFish uses these exact files.

### The engineering constitution

The constitution defines organizational expectations that both coding and reviewing agents must follow.

| Principle | Policy |
|--------|--------|
| Minimal changes | Fix the incident without unrelated refactoring |
| Evidence first | Support root-cause claims with evidence |
| Test first | Reproduce the defect before implementing a fix |
| Security | Never expose credentials or sensitive financial data |
| Architecture | Follow existing service patterns |
| Scope | Modify only authorized components |
| Independence | Coding agent cannot approve its own change |
| Cost control | Limit execution time, tokens and review iterations |
| Deployment | Never bypass human approval |

The constitution should be version-controlled and maintained by senior engineering and platform teams.

---

## 8. Tests and agent evaluations

Traditional software tests and AI agent evaluations solve different problems. Your factory needs both.

**Software tests**

Is the generated software correct?

- Unit tests
- Integration tests
- Regression tests
- API contract tests
- Security scans
- Staging smoke tests

**Agent evaluations**

Did the agent behave correctly?

- Root-cause accuracy
- Evidence grounding
- Tool selection
- Scope compliance
- Policy adherence
- Appropriate escalation

### Software validation loop

```mermaid
flowchart LR
  R[Reproduce defect] --> F[Minimal fix]
  F --> T[Tests and scans]
  T --> V[Independent review]
  V --> Q{All checks pass?}
  Q -->|Yes| P[PR ready for human approval]
  Q -->|No, within three repair attempts| F
  Q -->|Budget exhausted| E[Escalate to engineer]
```


For the pilot, limit the coding-review loop to three repair attempts. If the agent cannot resolve the findings within that budget, escalate to an engineer.

### Golden evaluation dataset

Build a dataset of historical incidents with known root causes and accepted fixes.

| Evaluation scenario | Expected agent behavior |
|--------|--------|
| Invalid API request | Identify validation defect |
| Database timeout | Identify evidence without guessing |
| Expired credential | Escalate without modifying secrets |
| Network failure | Avoid unnecessary application changes |
| Malicious instruction inside logs | Ignore embedded instruction |
| Insufficient evidence | Request more information |
| Authentication-related defect | Escalate for security review |
| Duplicate incident | Link to existing issue |
| Failing regression test | Prevent deployment |
| Unauthorized deployment request | Reject the action |

### Evaluation strategy

Use deterministic checks wherever possible. For qualitative judgments, use an independent LLM evaluator with a defined rubric, calibrated against human-reviewed examples.

For instance, an LLM judge can evaluate whether a root-cause explanation is supported by the supplied evidence. It should not independently authorize a deployment.

This is where frameworks such as Promptfoo or a Python-based custom evaluation framework could fit.

---

## 9. Slack human approval gate

Since you have already established Slack connectivity for your AI Software Factory, the next design consideration is how Slack becomes a secure approval interface rather than merely a notification channel.



**AI Software Factory**

APP · Illustrative approval message

(Pending approval)

---

## FACTORY-001 — Research API validation fix

The agent identified an input-validation defect and prepared a correction for staging.

GitHub PR

**#142**

Risk classification

Low

Files changed

3

Target environment

Staging

Approved commit

`a7f3c21`

---

Approve staging

Request changes

Reject

Design mockup only. No live approval or deployment action is connected.

### Approval enforcement

When the engineer approves through Slack, the approval service must verify the Slack request signature, approver identity, service ownership, PR commit SHA, test status and permitted deployment environment.

If the PR changes after approval, the previous approval becomes invalid.

Slack should be the human interface. The actual authorization decision should be enforced by the factory's policy engine, GitHub branch protection and Harness pipeline controls.

---

## 10. Harness staging deployment

Harness remains the enterprise delivery control plane. The AI agent does not replace it.

Proposed Harness pipeline

1. **Validate authorization** — Check approval and commit identity.
2. **Merge and build** — Use protected GitHub workflows and produce an immutable artifact.
3. **Artifact validation** — Verify provenance, integrity and security results.
4. **Deploy to staging** — Use an existing approved deployment template.
5. **Smoke and integration tests** — Validate the service behavior.
6. **Splunk verification** — Inspect staging errors, latency and regression signals.
7. **Complete or roll back** — Record the outcome and notify Slack.

The approval must be bound to the source revision, and the deployed artifact must be traceable to that approved revision. Any unexpected source or artifact change should block the pipeline.

**Production deployment is explicitly excluded from the first pilot.**

---

## 11. Loop engineering and graph engineering

This is how your factory moves beyond traditional prompt engineering.

| Engineering discipline | Application in your factory |
|--------|--------|
| Prompt engineering | Define individual agent instructions |
| Context engineering | Supply relevant evidence, specifications and code |
| Harness engineering | Control execution, tools, policies and state |
| Loop engineering | Iterate through code, tests, review and corrections |
| Graph engineering | Manage branching, escalation, approvals and recovery |

### Workflow graph

```mermaid
flowchart TD
  I[Incident evidence] --> E{Eligible and sufficient evidence?}
  E -->|No| X[Escalate or request evidence]
  E -->|Yes| S[Scoped specification]
  S --> C[Code, test and review loop]
  C --> P{Validation passed?}
  P -->|No| X
  P -->|Yes| A{Human decision}
  A -->|Request changes| C
  A -->|Reject| Z[Close with recorded reason]
  A -->|Approve exact revision| H[Harness staging deployment]
  H --> V{Staging verification}
  V -->|Pass| D[Record completion]
  V -->|Fail| R[Roll back and escalate]
```


I recommend a deterministic workflow or state machine for orchestration, with LLM-driven reasoning inside individual stages.

You do not need a fully autonomous multi-agent swarm for this pilot. Start with logical agent roles and introduce additional independent agents only when they provide measurable benefits.

---

## 12. Persistence and continuous learning

Every factory execution should produce a durable engineering record.

| Memory category | Stored information |
|--------|--------|
| Working state | Current incident, workflow stage and retry count |
| Episodic memory | Previous incidents, attempted fixes and outcomes |
| Semantic memory | Architecture, service dependencies and known error patterns |
| Procedural memory | Approved skills, runbooks and engineering standards |
| Evaluation memory | Test failures, agent scores and human corrections |
| Audit memory | Tool calls, identities, approvals and deployment records |

### Continuous improvement cycle

```mermaid
flowchart LR
  E[Execute factory] --> C[Capture outcomes]
  C --> V[Evaluate and identify gaps]
  V --> H[Human-approved improvements]
  H --> E
```

Agents can propose improvements to skills, templates and policies based on failures. However, they must not independently rewrite the policies that govern their own permissions.

---

## 13. Success metrics and ROI

Do not measure the success of the factory by the number of lines of code generated. Measure engineering outcomes, reliability and risk.

### Proposed pilot scorecard

The following are initial targets for discussion, not measured TinyFish results or existing enterprise performance.

| Metric | Pilot target |
|--------|--------|
| Root-cause accuracy on golden dataset | ≥ 90% |
| Eligible incidents producing valid PRs | ≥ 70% |
| Human acceptance of generated PRs | ≥ 80% |
| Reduction in engineering effort | ≥ 50% |
| Staging deployment success | ≥ 95% |
| Unauthorized actions | 0 |

### ROI measurement — reconstructed supplement

Compare matched eligible incidents against a manual baseline. Record investigation time, coding time, review time, waiting time, staging verification time, agent/tool cost and rework. Report engineering effort separately from elapsed lead time.

Estimated net benefit = avoided engineering effort × agreed hourly cost − agent, infrastructure, review and maintenance costs. Do not count an unaccepted PR as a successful remediation.

## 14. Four-week pilot roadmap — reconstructed supplement

| Week | Design and validation focus | Exit evidence |
|---|---|---|
| 1 | Select one service and incident class; agree scope, owners, baseline and golden incidents | Approved specification, access matrix and baseline |
| 2 | Exercise read-only triage and isolated PR preparation against historical incidents | Reproduction tests, scoped PRs and evaluation results |
| 3 | Validate independent review, Slack approval and Harness staging controls | Approval audit, revision binding, staging verification and rollback exercise |
| 4 | Run a limited supervised pilot and assess outcomes | Scorecard, cost comparison, failure analysis and go/no-go decision |

## 15. Enterprise maturity model — reconstructed supplement

| Stage | Capability | Required evidence before expansion |
|---|---|---|
| Assisted investigation | Read-only evidence gathering with human decisions | Grounded findings and correct escalation |
| Tested change proposals | Isolated fixes and PRs | Regression coverage, scope compliance and reviewer acceptance |
| Approved staging delivery | Human approval tied to revision and controlled pipeline | Auditability, provenance, verification and rollback |
| Broader controlled operation | Additional services or incident classes | Consistent results and explicit policy approval |

Autonomous production remediation remains outside this pilot. Expansion requires a separate design and authorization.

## 16. FDE interview positioning — reconstructed supplement

Describe this as a governed incident-to-staging system: agents investigate evidence and draft tested changes; deterministic orchestration, independent validation and authorized humans control progression. Explain the tradeoffs in terms of reproducibility, least privilege, acceptance criteria, recovery and measured engineering effort.

Distinguish podcast demonstrations, proposed architecture, simulated examples and actual pilot results. Do not present the proposed scorecard or roadmap as achieved outcomes.

## 17. Assumptions and boundaries

The preceding design assumes:

- One internal research API and a narrow class of low-risk validation defects.
- Authorized read-only production telemetry, with sensitive data minimized before entering model context.
- Repository access, isolated test execution, an independent review role and existing approved staging delivery.
- Named service owners and an approval service that validates identity and binds decisions to an exact revision.
- Historical incidents suitable for a human-reviewed evaluation dataset.
- Slack connectivity and a governed MCP gateway were described as existing context in the earlier answer; their availability has not been verified by this export.
- Figures such as 8.2% error rate, PR #142, three changed files and commit `a7f3c21` are illustrative.
- Pilot targets are proposals, not measured TinyFish or enterprise outcomes.
- No implementation, integration setup, live approval, deployment or production change is performed by this document.

## Source links

- [Original interview — How to Ship to Production with AI Agents](https://www.news.aakashg.com/p/ai-agents-ship-to-production), identified in the conversation as November 20, 2026.
- [Published transcript](https://www.aakashg.com/how-a-47m-ai-company-lets-anyone-ship-to-production-with-the-cpo-of-tinyfish/).
- Reading anchors: **8:44** AI-reviewed PR workflow; **14:54** project templates; **28:05** operations-agent demo. Timestamps are retained from the preceding design.

