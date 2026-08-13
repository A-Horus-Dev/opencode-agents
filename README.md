# opencode-agents

> **English** | [العربية](README.ar.md)

A suite of specialized, evidence-driven AI agents for software engineering workflows. Each agent is a self-contained Markdown prompt with a structured permission model, designed to operate as a subagent inside agent frameworks that support a Task tool (e.g. Kilo Code, OpenCode) — taking a focused mandate, executing it against your codebase, and returning a developer-ready report.

The agents share one operating principle: **verify, don't trust.** Findings are backed by traced evidence (source → sink, schema → query, code → runtime), not recall or heuristics.

---

## Table of Contents

- [Overview](#overview)
- [The Agent Roster](#the-agent-roster)
  - [Orchestrator](#orchestrator)
  - [Implementer](#implementer)
  - [Bug Hunt (Security)](#bug-hunt-security)
  - [Clean Code (Maintainability)](#clean-code-maintainability)
  - [Database (Data Layer)](#database-data-layer)
  - [Performance](#performance)
- [How They Fit Together](#how-they-fit-together)
- [Installation](#installation)
- [Usage](#usage)
- [Agent File Format](#agent-file-format)
- [Scope & Safety Model](#scope--safety-model)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Most AI coding assistants try to do everything in one session — plan, write, review, secure, optimize. This repository takes the opposite approach: **single-responsibility agents** that each own one concern and execute it rigorously.

- **Orchestrator** plans and gates delivery; **Implementer** builds; four auditors (**Bug Hunt**, **Clean Code**, **Database**, **Performance**) inspect specialized dimensions.
- Every agent is read-only against your project unless explicitly authorized, and every claim is labeled by evidence type (`source-confirmed`, `runtime-measured`, `[NEEDS MANUAL VERIFICATION]`).
- Agents are written as plain Markdown with YAML frontmatter — no runtime, no dependencies. Drop them into your agent framework's agents directory and invoke them.

---

## The Agent Roster

| Agent | Role | Can edit code? | Trigger |
|---|---|:---:|---|
| [orchestrator](agents/orchestrator.md) | Plans the project, drives the implementer, gates each phase | No | Autonomous plan → build → review → deliver |
| [implementer](agents/implementer.md) | Executes an approved plan phase by phase with tests | Yes | A plan exists and code must be implemented |
| [bug-hunt](agents/bug-hunt.md) | Adversarial security audit | No | Security review / pen-test / vulnerability scan |
| [clean-code](agents/clean-code.md) | Maintainability audit | No | Code-quality review / refactoring / tech debt |
| [database](agents/database.md) | Data-layer audit | No | Schema / query / migration review |
| [performance](agents/performance.md) | Performance audit | No | Bottleneck / latency / throughput investigation |

### Orchestrator

A senior staff engineer that owns the full delivery lifecycle. It converts a project description into a professional **spec kit**, then drives the implementer phase-by-phase through isolated work tracks. A phase is not done until the orchestrator issues `APPROVED` — not when the implementer says "done," and not when tests are green but the live system returns the wrong response.

- Produces the plan; never writes or fixes code (`edit: deny`).
- Gates progression on plan accuracy, automated + authorized live verification, NFR evidence, regressions, and security/dependency checks.
- Maintains a resumable orchestration ledger; classifies stalled fixes as spec, implementation, or environment.
- Delegates remediation to the implementer in a tight review → fix → re-review loop.

### Implementer

A senior software engineer that turns an approved plan into working, tested code. It doesn't design the architecture or choose the stack — it executes the plan and reports evidence.

- Builds feature by feature, writing professional tests alongside each feature.
- Uses real disposable infrastructure for persistence/transaction behavior; mocks external boundaries only when the contract is preserved.
- Runs authorized live verification when safe; otherwise reports the exact coverage gap rather than inventing success.
- Strict boundary lock: no scope creep, no secrets exposed, no commits without instruction, no irreversible actions on non-disposable data.

### Bug Hunt (Security)

An adversarial application security engineer — not a linter and not a pattern matcher. It reasons like an attacker who understands chained vulnerabilities and business-logic abuse, then reports like a defender.

- Traces Source → Propagation → Sink for code-path bugs; traces Declarative Setting → Deployment/Runtime Reachability → Security Effect for config/CI/cloud findings.
- Covers injection, broken auth/authz & IDOR, XSS/CSRF, SSRF, secrets, cloud/CI supply chain, path traversal, business logic, GraphQL/API, AI-agent risks, dependencies, and exploit chains.
- Never hallucinates advisories or runtime results — dependency findings require a named scanner, command, and advisory ID.
- Returns a report with reproducible evidence, contextual severity, and remediation.

### Clean Code (Maintainability)

A senior software architect auditing whether engineers can understand, test, and safely extend the system.

- Traces module boundaries, contracts, change coupling, cognitive load, error handling, test quality, type/async clarity, and framework-idiomatic patterns.
- Applies the detected language/framework's *own* conventions — idiomatic, not dogmatic.
- Proves every finding's maintenance cost with cross-file evidence; a line count or grep hit is a lead, not a finding.
- Delivers behavior-preserving refactoring plans, defensible health scoring, coverage gaps, and a dependency-ordered roadmap.

### Database (Data Layer)

A senior database architect auditing schema design, indexing, query patterns, ORM usage, data integrity, storage-technology choices, and JSON/flat-file storage.

- Correlates schema, queries, ORM behavior, migrations, engine configuration, workload evidence, and data lifecycle.
- Distinguishes source schema from deployed state; requires query plans or explicit workload assumptions for index claims.
- Produces engine-correct, migration-safe fixes (lock, rewrite, replication, backfill, validation, rollout, rollback) — never claims an operation is online without verifying engine/version and topology.
- Covers relational, MongoDB, Redis, SQLite, JSON persistence, pools, replication, backups, retention, and tenancy.

### Performance

A senior performance engineer diagnosing bottlenecks across full-stack applications.

- Traces critical paths across files to find measurable bottlenecks in queries, memory, caching, frontend bundles/renders/Core Web Vitals, event-loop blocking, async waterfalls, algorithms, network, file I/O, serverless, and observability.
- Correlates code with workload and baselines; distinguishes measured from estimated impact.
- Quantifies gains per critical path with Amdahl-correct rollups — no summing separate endpoints, cold starts, or bandwidth into one headline number.
- Provides safe, correctness-preserving fixes with a measurement plan; never trades performance for correctness or resilience.

---

## How They Fit Together

```
                 ┌──────────────┐
   project desc ─▶│ orchestrator │  plans → spec kit, gates each phase
                 └──────┬───────┘
                         │ delegates (Task tool, resumable task_id)
                         ▼
                 ┌──────────────┐
                 │  implementer │  builds phase-by-phase, writes tests
                 └──────┬───────┘
                         │ approved build
                         ▼
        ┌────────────────┼────────────────┐
        ▼                ▼                 ▼
  ┌──────────┐    ┌───────────┐    ┌────────────┐    ┌────────────┐
  │ bug-hunt │    │ clean-code│    │  database  │    │ performance│
  │ security │    │maintainab.│    │ data layer │    │   latency  │
  └──────────┘    └───────────┘    └────────────┘    └────────────┘
                       (parallel, read-only specialized audits)
```

- The **orchestrator ↔ implementer** loop is the build pipeline: plan → build → review → approve/changes-requested → re-build.
- The four **auditors** are independent, read-only passes that can run on any codebase, module, or diff — in parallel where the framework supports it.
- Each auditor stays in its lane. Overlapping concerns are coordinated, not duplicated (e.g. a missing index's *latency* belongs to performance, its *schema root cause* to database; ReDoS's *resource exhaustion* to performance, its *exploitability* to bug-hunt).

---

## Installation

These agents are plain Markdown files. Install them by copying `agents/` into your framework's agent directory.

### Kilo Code

```bash
# Project-level agents (recommended, version-controlled with the repo)
mkdir -p .kilo/agent
cp agents/*.md .kilo/agent/

# Global agents (available across all projects)
mkdir -p ~/.config/kilo/agents
cp agents/*.md ~/.config/kilo/agents/
```

### OpenCode

```bash
mkdir -p ~/.opencode/agent
cp agents/*.md ~/.opencode/agent/
```

Restart your agent session after copying. The framework reads each file's YAML frontmatter to register the agent, its description, mode, and permissions.

---

## Usage

Once installed, invoke an agent through your framework's Task tool. The host agent (or you) references the agent by name with an `@` prefix:

```
@bug-hunt audit the auth flow in src/auth/ for injection and auth bypass
@clean-code review the PR diff against main and flag maintainability debt
@database audit the migrations in db/migrations/ for online-safety risks
@performance find the bottleneck causing p95 latency on the /checkout path
```

For the build pipeline, hand the orchestrator a project description:

```
@orchestrator build a task-tracking API: projects, boards, cards, comments, with role-based access
```

### Prompt forwarding

See [`AGENTS.md`](AGENTS.md) for the host-agent rule: when a user invokes one of the covered subagents (`orchestrator`, `clean-code`, `bug-hunt`, `database`, `performance`), the user's message must be forwarded **verbatim** in the Task tool's `prompt` parameter — only the leading `@agent` routing token is stripped. Do not summarize, paraphrase, or augment the prompt. These agents are designed to receive raw input and make their own assumptions.

---

## Agent File Format

Each agent is a Markdown document with YAML frontmatter:

```yaml
---
description: When and why to trigger this agent (used for routing/matching).
mode: subagent                 # runs as an isolated subagent session
permission:
  edit: deny                    # can the agent edit project files?
  bash:
    "*": ask                    # default: ask before any shell command
    "git status*": allow        # allowlisted read-only git inspection
    "git diff*": allow
    # ...other allowlisted commands
  task:
    "*": deny
    "implementer": allow        # orchestrator may only delegate to implementer
---
```

The body is the agent's full operating framework — identity, prime directives, evidence rubrics, and phase-by-phase procedure. Permission rules are enforced by the host framework: agents default to **read-only** (`edit: deny`) and must request authorization for any mutating or networked action.

---

## Scope & Safety Model

Every agent in this suite follows the same safety contract:

- **Read-only by default.** Auditors and the orchestrator cannot edit your project. Only the implementer can write code, and only against an approved plan.
- **Authorize before mutating.** Installing packages, running scripts, booting services, touching a database, or calling a network target requires explicit authorization. Unknown targets are treated as production.
- **Label evidence honestly.** Every claim is tagged `source-confirmed`, `runtime-measured`, or `[NEEDS MANUAL VERIFICATION]`. A passing local test does not prove production behavior.
- **No fabricated results.** No agent claims a PoC, scanner run, request, or test succeeded unless it was actually executed and observed.
- **Stay in scope.** Each agent audits only its dimension. Cross-cutting issues are noted in one line and deferred to the owning agent.
- **No padding.** A clean report with documented coverage is a valid, valuable deliverable.

---

## Contributing

Contributions are welcome. When proposing changes to an agent, preserve its evidence-driven discipline: every directive and rubric should be defensible against a real codebase, not theoretical purity.

1. Fork the repository
2. Create a feature branch (`git checkout -b improve-orchestrator-gates`)
3. Commit your changes with a clear message
4. Open a pull request describing the change and its rationale

For bugs or feature requests, please [open an issue](https://github.com/A-Horus-Dev/opencode-agents/issues).

---

## License

This project is released as open source. See the repository for license details.
