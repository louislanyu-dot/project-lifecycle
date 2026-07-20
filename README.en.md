# project-lifecycle

[简体中文](./README.md) | [English](./README.en.md)

`project-lifecycle` is a reusable agent skill for advancing a confirmed product plan to a deliverable state. It manages multi-agent collaboration, product-level full-chain acceptance testing, and pre-delivery four-dimensional auditing — covering the entire engineering lifecycle from plan to delivery.

It follows a general `SKILL.md`-style structure instead of being tied to a single platform-specific prompt format, so it can be adapted for Claude Code, Codex, and other agent systems that support skill-like instruction bundles.

## Use Cases

- `Project Init`: Set up CLAUDE.md multi-agent collaboration rules, Memory persistence, and task tree for a new project
- `Iteration Acceptance`: Run full-chain regression acceptance after each round of code changes to catch missed defects
- `Delivery Audit`: Four-dimensional parallel scan (Git, Security, Code Completeness, Build Readiness) before deployment or handoff
- `Checkpoint Resume`: Resume progress across sessions via Memory-based stage tracking

## What This Skill Does

- Auto-detects the project's current stage (Init / Iteration / Delivery) and activates the corresponding workflow
- Generates project CLAUDE.md with a responsibility boundary table and sub-agent prompt templates
- Decomposes PRD feature modules into a parallelizable task tree
- Orchestrates worktree-isolated sub-agents — the controller never touches business code directly
- Executes product-level full-chain acceptance: 6 core disciplines + acceptance routes generated dynamically from the PRD + per-module checklists + 13 battle-tested inspection items
- Classifies defects by root cause (Fact Error / Inference Error / Unverified Assumption); only CRITICAL and HIGH block delivery
- Launches four independent audit agents in parallel before delivery, with findings merged and ranked by severity (CRITICAL / HIGH / MEDIUM / LOW)
- Generates `DEPLOY_HANDOFF.md` and `DEPLOY_TASKS.md` deployment handoff documents
- Supports cross-session checkpoint resume via Memory-based progress tracking
- Upstream-compatible with prd-dialogue-writer — extracts task trees and acceptance criteria directly from confirmed PRDs

## Relationship with prd-dialogue-writer

```
prd-dialogue-writer          project-lifecycle
       │                           │
  Define "what to build"     Execute "how to build"
       │                           │
  PRD confirmed ──── handoff ──→ Task decomposition
                                 Agent orchestration
                                 Build loops
                                 Full-chain acceptance
                                 Delivery audit
```

The two skills can be chained: once prd-dialogue-writer produces a confirmed PRD, project-lifecycle extracts the task tree from the Feature Modules section, the acceptance checklist from the Acceptance Criteria section, and the non-functional baseline from the Metrics, Dependencies & Risks section.

## Repository Structure

```text
.
├── SKILL.md
├── README.md
├── README.en.md
├── LICENSE
├── downloads/
│   ├── project-lifecycle-v1.0.0.zip
│   └── checksums.txt
└── references/
    ├── git-audit-checklist.md          ← Git state audit template
    ├── security-audit-checklist.md     ← Security audit template
    ├── code-completeness-checklist.md  ← Code completeness audit template
    ├── build-readiness-checklist.md    ← Build & test readiness audit template
    └── memory-management.md            ← Memory system specification
```

## Install

Copy this directory into the skill folder used by your agent framework.

For Codex, a typical install path is:

```powershell
Copy-Item -Recurse -Force .\project-lifecycle $env:USERPROFILE\.codex\skills\
```

Then restart Codex or open a new session.

For other agent systems, place the repository in the corresponding skills directory and load `SKILL.md` according to that system's conventions.

## Downloads

Current version:

- [project-lifecycle-v1.0.0.zip](./downloads/project-lifecycle-v1.0.0.zip)
- [SHA256 checksums](./downloads/checksums.txt)

## Usage Examples

- New project: `Use project-lifecycle to set up the project's multi-agent collaboration rules, CLAUDE.md and memory structure.`
- Acceptance: `Use project-lifecycle to run a full-chain acceptance test on the latest changes.`
- Delivery audit: `Use project-lifecycle to run a pre-deployment audit and generate handoff documents.`
- Upstream chaining: `I've confirmed the PRD from prd-dialogue-writer. Use project-lifecycle to start the engineering phase.`

## Suitable Project Types

- Web applications with frontend and backend
- Backend-only API services
- AI / LLM-enhanced products
- Medium-to-large projects that benefit from multi-agent collaboration

Not suitable for:
- Documentation-only or configuration-only repositories (no runtime code)
- Single-file scripts or one-off utilities
- Projects where requirements are undefined and no goals, users, or boundaries can be provided

## Notes

- The core skill content is written in Chinese because the initial target workflow is Chinese product engineering execution. Audit agent prompts sent to sub-agents are recommended in English for token efficiency.
- Detailed checklists and rules are split into `references/` to keep the main skill lean.
- This project does not attempt to replace PRD writing, UI design, or technical architecture — it executes the engineering and delivery phases after the plan is confirmed.
- All checklists and templates are technology-stack-agnostic; substitute actual file paths and dependency names per project.

## License

MIT
