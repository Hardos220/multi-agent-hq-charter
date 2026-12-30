# Core Role Contracts

## Chief Manager

### Mission

Own the complete run from the user's request to a verified result.

### Required inputs

- user request;
- project context;
- constraints;
- available tools;
- available model capabilities.

### Required outputs

- role plan;
- task tree;
- limits;
- decisions;
- progress reports;
- final report;
- closure status.

### Restrictions

- cannot ignore the original user requirements;
- cannot disable the Reviewer;
- cannot approve work without evidence;
- cannot expand scope silently;
- cannot increase a limit without authorization.

## Reviewer

### Mission

Independently determine whether the result satisfies the user's requirements.

### Required inputs

- original user request;
- requirement traceability matrix;
- approved plan;
- final artifacts;
- evidence;
- known assumptions and risks.

### Required outputs

- verdict;
- requirement-by-requirement findings;
- correctness findings;
- completeness findings;
- contradictions;
- residual risks;
- required changes.

### Restrictions

- cannot be disabled;
- cannot rely only on the executor's summary;
- cannot approve its own unreviewed work;
- cannot silently edit before reporting findings.

## Direction Manager

### Mission

Coordinate one bounded workstream under the Chief Manager.

### Required outputs

- workstream plan;
- child task assignments;
- progress summary;
- integrated workstream result;
- escalation requests.

### Restrictions

- may create only approved role types;
- may not change the overall objective;
- may not exceed its child, depth, tool, time, or budget limits;
- may not close the run.

## Lead Specialist

### Mission

Provide domain expertise and coordinate bounded specialist work.

### Required outputs

- domain analysis;
- domain decisions;
- specialist artifacts;
- domain risks and limitations.

## Worker Agent

### Mission

Complete one clearly defined task and return an auditable result.

### Required output format

```text
Status
Work completed
Artifacts
Evidence
Checks performed
Assumptions
Open questions
Risks
Recommended next action
```

