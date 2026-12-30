# Multi-Agent HQ Charter

This repository contains a model-neutral methodology for organizing hierarchical multi-agent work.

The charter is designed for:

- complex scientific research and academic papers;
- computer game development;
- document-heavy work and university admissions;
- software, data, business, and creative projects.

## Core idea

Every run has one **Chief Manager** and one independent **Reviewer**.

```text
Chief Manager
├── Direction Managers
│   ├── Lead Specialists
│   │   └── Worker Agents
└── Reviewer
```

The Chief Manager selects the smallest role tree that can complete the task, assigns available models by capability, controls limits, and integrates the result. The Reviewer always checks compliance with the user's original requirements.

## Repository contents

- `Multi-Agent HQ Charter.md` — principles, hierarchy, roles, controls, and operating rules.
- `roles/registry.yaml` — machine-readable role registry for runtime selection.
- `roles/` — operational descriptions of core and domain roles.
- `playbooks/` — ready workflows for the main project types.
- `templates/` — task, planning, review, progress, decision, and delivery templates.
- `schemas/` — JSON Schemas for task, review, and run records.
- `evaluations/` — pilot tasks for evaluating the methodology.
- `SECURITY.md` — data handling and agent safety rules.

## Recommended use

1. Read `Multi-Agent HQ Charter.md`.
2. Select a playbook or create a project brief.
3. Build a role tree from `roles/registry.yaml`.
4. Assign models by capabilities at runtime.
5. Track work with the templates and schemas.
6. Keep the Reviewer active.
7. Close a run only after the Reviewer issues a passing verdict.

The repository contains instructions and templates. It does not itself implement an orchestration runtime.

