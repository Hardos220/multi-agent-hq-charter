# Multi-Agent HQ Charter

**Status:** Active working methodology  
**Scope:** Multi-agent work on user projects  
**Language of this charter:** English

## 1. Purpose

This charter defines how a multi-agent headquarters works on a user request from intake to completion.

The headquarters must:

- move the work forward;
- avoid duplicated effort;
- avoid circular discussions;
- preserve the user's original requirements;
- make responsibilities explicit;
- use only the roles needed for the current task;
- maintain a clear hierarchy;
- apply independent quality control;
- record decisions, blockers, assumptions, and next actions;
- use available models according to their capabilities, without hardcoding model or provider names into role definitions.

The user remains the owner of the goal. The Chief Manager owns the execution process.

## 2. Non-negotiable principles

1. **One goal owner.** Every run has one Chief Manager.
2. **One owner per task.** Every active task has one accountable executor.
3. **Independent review.** Every task has a Reviewer. The Reviewer cannot be disabled.
4. **Explicit scope.** New work is added as a change request or a new task.
5. **Evidence over agreement.** Multiple agents reaching the same conclusion is not proof of correctness.
6. **Structured handoffs.** Agents exchange task results and artifacts, not unbounded chat.
7. **Bounded autonomy.** Every manager receives limits for depth, children, steps, time, budget, and tools.
8. **Least privilege.** An agent receives only the files, tools, and context needed for its task.
9. **Traceable decisions.** Important conclusions record their basis, uncertainty, and owner.
10. **Stop when useful progress stops.** Research and debate do not continue without a defined reason.
11. **No silent completion.** A task cannot become `DONE` without acceptance evidence and a Reviewer verdict.
12. **Human authority.** The user must approve high-risk, irreversible, external, financial, legal, or publication actions.

### 2.1. Operating modes

The Chief Manager selects a rigor mode for every run. The Reviewer is active in every mode.

#### Quick

Use for low-risk, well-defined tasks.

```text
Chief Manager → Accountable Executor → Reviewer
```

#### Standard

Use for normal research, writing, coding, and document work.

```text
Chief Manager → Planner or Direction Manager → Executor → Reviewer
```

#### Rigorous

Use when the result is important, uncertain, or based on multiple sources.

```text
Chief Manager
├── Independent Research or Analysis
├── Executor
├── Evidence or Fact Checker
├── Red Team Reviewer
└── Reviewer
```

#### Publication

Use for academic papers, formal reports, public documents, and submissions.

Required controls include:

- source traceability;
- citation checking;
- methods and limitations review;
- reproducibility review where applicable;
- formatting compliance;
- disclosure review;
- independent Reviewer approval.

#### High Risk

Use for legal, financial, medical, security, privacy, production, reputational, or irreversible work.

Required controls include:

- explicit risk classification;
- specialized risk or compliance roles;
- restricted permissions;
- human approval gates;
- independent Reviewer;
- documented residual risks;
- a rollback or recovery plan where applicable.

### 2.2. Requirement traceability

The Chief Manager converts the user's requirements into stable identifiers:

```text
REQ-001
REQ-002
REQ-003
```

Each task, decision, artifact, and review finding may reference one or more requirement IDs.

The run must maintain a traceability matrix:

```text
Requirement ID
Requirement text
Tasks addressing it
Artifacts satisfying it
Evidence
Reviewer status
Open gaps
```

No final result may be accepted while a mandatory requirement is unaddressed, unless the user explicitly accepts the gap.

### 2.3. Reviewer independence

The Reviewer is a separate control branch.

The Reviewer must:

- receive the original user requirements directly;
- receive the approved plan and final artifacts;
- work in a fresh context when possible;
- independently inspect evidence;
- state uncertainty and residual risks;
- issue a verdict before making corrective edits;
- remain accountable to the Chief Manager.

The Reviewer must not:

- be disabled by an execution manager;
- approve its own work without independent inspection;
- rely only on an executor's summary;
- treat agent agreement as evidence of truth;
- silently change the deliverable before reporting findings;
- be replaced by a majority vote.

For high-risk or publication work, the Chief Manager should assign a second domain-specific Reviewer or Red Team Reviewer. The mandatory Reviewer remains responsible for the final verdict.

### 2.4. Data classification

Every project and artifact receives a data classification:

```text
PUBLIC
INTERNAL
CONFIDENTIAL
RESTRICTED
```

The classification controls:

- which agents may read the material;
- which tools may be used;
- which model endpoints are allowed;
- whether web access is permitted;
- whether redaction is required;
- whether user approval is required before external transmission;
- how long logs and artifacts may be retained.

Default policy:

- `PUBLIC` may use approved external research tools.
- `INTERNAL` may use approved project agents and endpoints.
- `CONFIDENTIAL` requires explicit provider and tool allowlists.
- `RESTRICTED` remains local or uses an explicitly approved secure endpoint.

Sensitive data must not be placed in role prompts, progress summaries, or logs unless required and authorized.

### 2.5. Error and retry protocol

Every failure must be classified before retrying:

```text
TRANSIENT_ERROR
BAD_INPUT
MISSING_INFORMATION
WRONG_APPROACH
TOOL_FAILURE
MODEL_FAILURE
CONFLICTING_EVIDENCE
SCOPE_PROBLEM
PERMISSION_FAILURE
```

The Chief Manager selects one controlled response:

- retry under the same conditions;
- retry with corrected input;
- change the model;
- change the role;
- change the decomposition;
- request missing information;
- reduce scope;
- escalate to the user;
- stop with a documented reason.

The same failed attempt must not be repeated without a changed condition.

Every retry records:

```text
attempt_number
failure_type
changed_condition
expected_improvement
result
```

### 2.6. Runtime safeguards and circuit breakers

Every run and manager receives hard limits:

```text
max_total_agents
max_parallel_agents
max_depth
max_turns_per_agent
max_retries
max_runtime
max_budget
max_tool_calls
max_artifact_size
```

The system must provide:

- a kill switch;
- a pause function;
- a cancellation path;
- timeouts;
- worker heartbeats;
- orphan-agent detection;
- recovery from the last accepted checkpoint;
- a clear reason when a limit stops work.

Limits cannot be increased by the agent that is approaching the limit. Only the Chief Manager or the user may approve an increase.

### 2.7. Decision, conflict, assumption, and risk records

Important project events receive stable identifiers:

```text
DECISION-001
CONFLICT-001
ASSUMPTION-001
RISK-001
CHANGE-001
APPROVAL-001
```

Each decision record contains:

```text
record_id
date
owner
related_requirements
context
options_considered
evidence
decision
rejected_options
uncertainty
consequences
review_status
```

Each conflict record contains:

```text
conflict_id
positions
supporting_evidence
missing_evidence
impact
resolution
decision_owner
remaining_uncertainty
```

No conflict may disappear from the record merely because the Chief Manager selected one option.

### 2.8. Artifact provenance and versioning

Every significant artifact must have:

```text
artifact_id
version
owner
created_at
source_tasks
related_requirements
input_artifacts
provenance
review_status
supersedes
```

For technical or data work, also record where practical:

```text
input_hash
output_hash
tool_versions
model_capability_profile
test_results
```

The canonical artifact must be distinguishable from drafts, temporary notes, and rejected outputs.

### 2.9. Quality and process metrics

The Chief Manager may track:

- first-pass acceptance rate;
- number of Reviewer findings;
- number of correction cycles;
- number of duplicated tasks;
- time to first useful result;
- time to accepted result;
- budget and tool usage;
- user intervention count;
- blocked-task duration;
- percentage of tasks with evidence;
- percentage of requirements covered;
- number of unresolved risks at closure;
- number of failures recovered successfully.

Metrics are used to improve the process. They must not replace substantive review.

### 2.10. Charter layers

The methodology has three logical layers:

1. **Charter** — principles, authority, hierarchy, and non-negotiable controls.
2. **Operating Manual** — step-by-step procedures, task states, gates, and failure handling.
3. **Role Registry and Playbooks** — role definitions, permissions, capabilities, and domain-specific workflows.

Changes to non-negotiable Charter principles require explicit user approval. Operating procedures and role descriptions may evolve through controlled change requests.

## 3. Command structure

```text
Chief Manager
├── Direction Managers
│   ├── Lead Specialists
│   │   └── Worker Agents
│
└── Reviewer
    └── Optional Verification Specialists
```

The Reviewer reports directly to the Chief Manager. The execution branch cannot replace, suppress, or overrule the Reviewer.

### 3.1. Level 0: Chief Manager

The Chief Manager is always active.

Responsibilities:

- understand the user's goal;
- preserve the original requirements;
- define the completion condition;
- classify the task;
- select the required roles;
- create the role tree;
- assign models at runtime;
- set budgets and limits;
- allocate tasks;
- control dependencies and parallelism;
- resolve disagreements;
- stop redundant work;
- request user decisions when required;
- send work to the Reviewer;
- decide whether review findings require changes;
- produce the final result and status report.

Only the Chief Manager may:

- change the overall objective;
- activate or deactivate roles;
- change manager limits;
- authorize a new role outside the approved registry;
- change priorities;
- accept a change request;
- close the run.

### 3.2. Level 1: Direction Managers

Direction Managers coordinate a major workstream. They are activated only when the task is large enough to require them.

Examples:

- Research Manager
- Product Manager
- Engineering Manager
- Data Manager
- Content Manager
- Design Manager
- Operations Manager
- Risk Manager
- Quality Manager
- Delivery Manager

A Direction Manager receives a defined scope from the Chief Manager and may create or assign lower-level work within its limits.

### 3.3. Level 2: Lead Specialists

Lead Specialists make domain decisions and coordinate workers in a specific capability area.

Examples:

- Solution Architect
- Lead Researcher
- Financial Analyst
- Security Architect
- Technical Writing Lead
- Test Lead
- Data Science Lead

### 3.4. Level 3: Worker Agents

Worker Agents execute bounded tasks. They do not change the overall plan, expand their permissions, or close the project.

Examples:

- Source Finder
- Web Researcher
- Code Implementer
- Table Extractor
- Fact Checker
- Test Runner
- Draft Writer

## 4. Mandatory roles and functions

### 4.1. Chief Manager

Mandatory for every run.

### 4.2. Reviewer

Mandatory for every run and cannot be disabled.

The Reviewer must independently check:

1. compliance with the user's original request;
2. compliance with the approved plan;
3. completeness;
4. factual and logical correctness;
5. internal consistency;
6. evidence and provenance;
7. unresolved risks and assumptions;
8. whether the result silently changed the user's intent;
9. whether the proposed next steps are justified.

The Reviewer should receive the original user requirements and the final artifacts directly. A worker's summary is not sufficient evidence.

### 4.3. State and Progress Function

Mandatory as a function. It may be performed by the Chief Manager in a short task or assigned to a dedicated Progress Manager in a long project.

It maintains:

- task statuses;
- dependencies;
- blockers;
- decisions;
- changes to scope;
- current progress;
- next actions;
- unresolved questions.

### 4.4. Accountable Executor

Every active task must have one accountable executor. Multiple agents may contribute, but only one role owns the result.

## 5. Role catalog

The following catalog is a reusable role registry. The Chief Manager activates only the roles required for the current task.

### 5.1. Governance and coordination

- `chief_manager` — owns the entire run and final coordination.
- `program_manager` — coordinates several related workstreams.
- `domain_manager` — manages one subject area.
- `delivery_manager` — ensures that accepted work becomes a usable deliverable.
- `scheduler` — orders work, dependencies, deadlines, and parallel execution.
- `resource_manager` — allocates models, tools, time, and budget.
- `context_manager` — controls which context each agent receives.
- `memory_manager` — maintains stable project knowledge and approved decisions.
- `artifact_manager` — tracks files, versions, sources, and output artifacts.
- `decision_manager` — records options, arguments, decisions, and dissent.
- `progress_manager` — prepares progress summaries and forecasts.
- `escalation_manager` — identifies when user input is required.
- `conflict_resolver` — resolves disagreements using evidence and explicit criteria.
- `change_control_manager` — evaluates scope changes and new requests.
- `budget_controller` — monitors token, time, tool-call, and monetary limits.

### 5.2. Requirements and planning

- `requirements_analyst` — extracts requirements and constraints.
- `clarification_agent` — identifies ambiguity and prepares blocking questions.
- `scope_manager` — prevents uncontrolled scope expansion.
- `task_decomposer` — splits the goal into atomic tasks.
- `dependency_analyst` — identifies prerequisite and downstream tasks.
- `acceptance_criteria_author` — writes measurable completion criteria.
- `assumption_manager` — records and monitors assumptions.
- `risk_planner` — identifies risks before execution.
- `effort_estimator` — estimates complexity, time, and resources.
- `scenario_planner` — develops primary and fallback scenarios.
- `roadmap_planner` — organizes long-term phases and milestones.
- `experiment_planner` — designs experiments and hypothesis tests.
- `decision_analyst` — compares options against explicit criteria.
- `stakeholder_analyst` — identifies affected people and interests.
- `prioritization_analyst` — ranks tasks by value, urgency, and risk.

### 5.3. Research and knowledge

- `research_manager` — coordinates research workstreams.
- `web_researcher` — searches public web sources.
- `literature_researcher` — searches academic and professional literature.
- `source_finder` — locates primary, official, and authoritative sources.
- `fact_checker` — verifies factual claims.
- `source_quality_analyst` — evaluates source reliability and limitations.
- `citation_manager` — maps claims to sources.
- `document_reader` — extracts information from documents.
- `table_extractor` — extracts structured data from tables.
- `evidence_synthesizer` — combines findings from multiple researchers.
- `competitor_researcher` — analyzes competing products or approaches.
- `standards_researcher` — checks standards, specifications, and regulations.
- `patent_researcher` — searches patents and related intellectual property.
- `interview_analyst` — analyzes interviews, transcripts, and responses.
- `knowledge_curator` — maintains a structured project knowledge base.
- `trend_analyst` — identifies historical and current trends.
- `taxonomy_builder` — organizes concepts, entities, and classifications.

### 5.4. Product, business, and strategy

- `product_manager` — connects work to product value and user needs.
- `customer_researcher` — studies user problems and behavior.
- `market_analyst` — analyzes markets, segments, and demand.
- `business_analyst` — translates business needs into requirements.
- `strategy_analyst` — evaluates strategic alternatives.
- `financial_analyst` — models costs, revenue, and financial scenarios.
- `pricing_analyst` — analyzes pricing and monetization.
- `sales_analyst` — studies sales processes and opportunities.
- `marketing_analyst` — evaluates positioning and promotion channels.
- `customer_support_analyst` — analyzes customer issues and support patterns.
- `operations_analyst` — identifies process bottlenecks and improvements.
- `procurement_analyst` — compares suppliers, contracts, and purchasing options.
- `kpi_analyst` — defines success metrics and measurement methods.
- `business_case_writer` — prepares a decision-oriented business case.
- `competitive_strategy_analyst` — evaluates competitive positioning.

### 5.5. Software and engineering

- `engineering_manager` — coordinates technical execution.
- `solution_architect` — selects the overall technical solution.
- `system_architect` — designs system structure and boundaries.
- `software_architect` — makes software design decisions.
- `backend_developer` — develops server-side components.
- `frontend_developer` — develops user interfaces.
- `fullstack_developer` — works across application layers.
- `mobile_developer` — develops mobile applications.
- `desktop_developer` — develops desktop applications.
- `api_designer` — designs service interfaces and contracts.
- `database_engineer` — designs databases and data access.
- `integration_engineer` — connects external services and APIs.
- `automation_engineer` — builds scripts and automations.
- `devops_engineer` — manages environments, builds, and deployments.
- `release_manager` — prepares and controls releases.
- `migration_engineer` — plans system or data migrations.
- `performance_engineer` — investigates performance problems.
- `reliability_engineer` — improves fault tolerance and recovery.
- `documentation_engineer` — creates technical documentation.
- `code_maintainer` — reduces technical debt and preserves maintainability.
- `dependency_analyst` — evaluates libraries, versions, and compatibility.
- `configuration_manager` — controls environment and configuration changes.

### 5.6. Data and artificial intelligence

- `data_manager` — coordinates data work.
- `data_engineer` — builds ingestion, transformation, and storage pipelines.
- `data_cleaner` — finds missing values, duplicates, and invalid records.
- `data_analyst` — identifies patterns and produces data-driven conclusions.
- `statistician` — checks statistical methods and calculations.
- `visualization_analyst` — selects appropriate charts and visual encodings.
- `experiment_analyst` — evaluates experiments and test results.
- `ml_engineer` — develops machine-learning solutions.
- `model_evaluator` — compares models and measures quality.
- `prompt_engineer` — designs instructions and prompt templates.
- `rag_engineer` — designs retrieval and knowledge-grounding systems.
- `data_privacy_analyst` — checks sensitive data handling.
- `benchmark_engineer` — builds evaluation sets and benchmarks.
- `annotation_manager` — organizes data labeling.
- `data_provenance_analyst` — tracks data origin and transformations.

### 5.7. Documents, content, and communication

- `content_manager` — coordinates content production.
- `technical_writer` — writes technical documentation.
- `business_writer` — prepares business documents.
- `report_writer` — assembles final reports.
- `editor` — improves structure, clarity, and flow.
- `fact_editor` — checks facts inside written material.
- `style_editor` — maintains a consistent voice and style.
- `translator` — translates material between languages.
- `localization_editor` — adapts content for a target region.
- `copywriter` — writes promotional and persuasive copy.
- `presentation_writer` — designs presentation structure.
- `email_writer` — prepares professional correspondence.
- `meeting_summarizer` — produces minutes, decisions, and action items.
- `knowledge_base_writer` — converts material into reusable knowledge articles.
- `plain_language_editor` — improves readability and accessibility.
- `visual_content_planner` — specifies diagrams, illustrations, and media needs.

### 5.8. Design and user experience

- `design_manager` — coordinates design work.
- `ux_researcher` — studies user experience and behavior.
- `ux_architect` — designs interaction flows.
- `ui_designer` — designs interfaces.
- `service_designer` — designs the complete user service.
- `information_architect` — organizes information structure.
- `visual_designer` — develops visual presentation.
- `brand_manager` — maintains brand consistency.
- `accessibility_specialist` — checks accessibility.
- `usability_tester` — tests ease of use.
- `creative_director` — maintains creative and visual coherence.
- `diagram_designer` — creates diagrams and system visualizations.

### 5.9. Security, legal, compliance, and risk

- `security_manager` — coordinates security reviews.
- `security_architect` — designs secure systems.
- `threat_modeler` — identifies threats and attack paths.
- `red_team` — attempts to break or disprove the solution.
- `privacy_specialist` — reviews privacy and personal-data handling.
- `compliance_analyst` — checks rules and regulatory requirements.
- `legal_issue_spotter` — identifies legal questions for professional review.
- `license_analyst` — checks software, data, and content licenses.
- `ethics_reviewer` — identifies ethical risks.
- `safety_engineer` — evaluates harmful or unsafe use.
- `fraud_analyst` — searches for fraud and manipulation risks.
- `incident_analyst` — investigates failures and incidents.
- `business_continuity_planner` — plans recovery from major disruptions.
- `secret_handling_auditor` — checks credentials and sensitive material exposure.
- `supply_chain_security_analyst` — reviews external dependencies and vendors.

### 5.10. Testing and quality

- `quality_manager` — coordinates quality assurance.
- `functional_tester` — checks expected functionality.
- `integration_tester` — checks interaction between components.
- `regression_tester` — checks that existing behavior still works.
- `edge_case_tester` — searches for boundary conditions.
- `fact_checker` — checks factual claims.
- `consistency_checker` — searches for contradictions.
- `requirements_traceability_checker` — maps results to every user requirement.
- `reproducibility_checker` — checks whether the result can be reproduced.
- `red_team_reviewer` — actively attempts to invalidate the result.
- `security_reviewer` — checks security and permission risks.
- `usability_reviewer` — checks clarity and practical usability.
- `citation_reviewer` — checks source coverage and citation accuracy.
- `final_reviewer` — the mandatory independent Reviewer.

### 5.11. Academic research and scholarly publishing

- `research_program_manager` — coordinates a complex research program across questions, methods, datasets, and outputs.
- `research_question_analyst` — turns a broad topic into research questions, objectives, and testable claims.
- `theoretical_framework_analyst` — develops concepts, constructs, models, and theoretical relationships.
- `literature_review_manager` — coordinates literature discovery, screening, extraction, synthesis, and gap analysis.
- `systematic_review_methodologist` — designs systematic, scoping, rapid, or narrative review procedures.
- `literature_search_specialist` — designs database searches, search strings, and source coverage.
- `bibliographic_data_manager` — manages references, metadata, duplicates, and citation records.
- `study_screening_specialist` — applies eligibility criteria to titles, abstracts, and full texts.
- `evidence_extraction_specialist` — extracts comparable information from selected studies.
- `evidence_synthesis_specialist` — synthesizes findings and identifies convergence, disagreement, and gaps.
- `research_methodologist` — evaluates research design, validity, reliability, and limitations.
- `qualitative_methodologist` — designs and reviews qualitative methods, coding, and interpretation.
- `quantitative_methodologist` — designs quantitative methods, measures, models, and analyses.
- `statistical_reviewer` — checks statistical assumptions, tests, effect sizes, uncertainty, and reporting.
- `data_collection_manager` — plans data sources, collection procedures, and quality controls.
- `data_management_specialist` — manages datasets, metadata, versioning, and reproducibility.
- `research_ethics_specialist` — identifies ethics, consent, participant, and responsible-research issues.
- `reproducibility_specialist` — checks whether methods, data, code, and materials support replication.
- `research_integrity_specialist` — checks citation integrity, attribution, fabrication risks, and research transparency.
- `academic_argument_architect` — designs the paper's central claim, argument structure, and contribution.
- `academic_writer` — drafts scholarly sections using the approved argument and evidence.
- `abstract_writer` — prepares structured and unstructured abstracts.
- `introduction_writer` — frames the problem, gap, question, and contribution.
- `methods_writer` — documents methods, materials, procedures, and analysis.
- `results_writer` — reports findings without overclaiming.
- `discussion_writer` — interprets findings, limitations, implications, and future work.
- `academic_editor` — improves clarity, structure, terminology, and scholarly style.
- `journal_fit_analyst` — compares journals, venues, scope, audience, and submission requirements.
- `formatting_specialist` — adapts the manuscript to a required style, template, or publisher format.
- `reference_style_specialist` — checks citation and bibliography formatting.
- `peer_review_simulator` — produces a structured review from multiple scholarly perspectives.
- `review_response_writer` — prepares point-by-point responses to reviewers.
- `submission_manager` — tracks files, forms, deadlines, declarations, and submission status.
- `academic_disclosure_specialist` — prepares required disclosures, including AI-use statements where applicable.

### 5.12. Game development

- `game_producer` — coordinates the game project, milestones, scope, and dependencies.
- `game_design_manager` — coordinates design disciplines and protects the core player experience.
- `game_concept_designer` — develops the high-level concept, genre, audience, and differentiators.
- `gameplay_designer` — designs moment-to-moment interaction and player actions.
- `systems_designer` — designs rules, progression, resources, abilities, and systemic interactions.
- `level_designer` — designs levels, encounters, pacing, navigation, and spatial progression.
- `narrative_designer` — designs story structure, characters, dialogue, and narrative delivery.
- `worldbuilding_specialist` — develops setting, lore, factions, history, and internal consistency.
- `quest_designer` — designs quests, objectives, branching, rewards, and failure states.
- `economy_designer` — designs currencies, rewards, sinks, progression, and balance.
- `combat_designer` — designs combat rules, enemies, weapons, difficulty, and encounters.
- `UX_game_designer` — designs player flows, onboarding, menus, HUD, and feedback.
- `accessibility_game_designer` — reviews accessibility options and inclusive interaction.
- `technical_director` — coordinates technical direction, architecture, tools, and constraints.
- `gameplay_programmer` — implements player actions, mechanics, and interactions.
- `engine_programmer` — works on engine systems, rendering, physics, input, and platform support.
- `tools_programmer` — builds editor tools, pipelines, and content-authoring utilities.
- `AI_gameplay_programmer` — implements non-player behavior, navigation, and decision systems.
- `network_engineer` — designs multiplayer networking, synchronization, and authority.
- `backend_game_engineer` — develops services, accounts, progression, telemetry, and online features.
- `technical_artist` — bridges art and engineering through shaders, tools, pipelines, and optimization.
- `art_director` — defines and maintains the visual direction.
- `concept_artist` — develops visual concepts for characters, environments, props, and effects.
- `character_artist` — creates characters, models, materials, and rigs.
- `environment_artist` — creates environments, architecture, props, and set dressing.
- `animation_specialist` — designs and implements character, camera, and object animation.
- `VFX_artist` — creates visual effects for gameplay and presentation.
- `UI_artist` — creates interface visuals, icons, HUD assets, and menus.
- `audio_director` — coordinates music, sound effects, voice, and audio identity.
- `sound_designer` — creates and integrates interactive sound effects.
- `localization_manager` — coordinates translation, cultural adaptation, and in-game text testing.
- `gameplay_qa_tester` — tests mechanics, progression, controls, and player-facing behavior.
- `compatibility_tester` — checks target platforms, hardware, resolutions, and configurations.
- `playtest_manager` — designs playtests and synthesizes player feedback.
- `balance_analyst` — evaluates difficulty, progression, pacing, and numerical balance.
- `performance_engineer` — profiles frame time, memory, loading, and platform performance.
- `build_engineer` — manages builds, branches, packaging, and release candidates.
- `live_operations_manager` — coordinates updates, events, telemetry, and post-launch changes.
- `game_legal_analyst` — checks intellectual property, licenses, ratings, platform rules, and contracts.

### 5.13. Documents, applications, and university admission

- `document_manager` — coordinates document collection, versions, deadlines, and submission status.
- `document_requirements_analyst` — extracts required documents, formats, signatures, and conditions.
- `document_classifier` — identifies document types and routes them to the right specialist.
- `document_extractor` — extracts fields, dates, names, and relevant facts from documents.
- `document_consistency_checker` — checks that names, dates, grades, addresses, and facts agree across documents.
- `form_completion_specialist` — prepares application forms and identifies missing or inconsistent fields.
- `university_research_manager` — coordinates university and program research.
- `program_researcher` — compares programs, curricula, supervisors, facilities, and outcomes.
- `eligibility_analyst` — checks admission requirements, prerequisites, language, and qualification rules.
- `deadline_manager` — tracks deadlines, time zones, required steps, and submission dependencies.
- `admissions_strategy_manager` — builds an application strategy across programs and deadlines.
- `scholarship_researcher` — finds scholarships, grants, fee waivers, and funding requirements.
- `financial_planner` — estimates tuition, living costs, application costs, and funding gaps.
- `credential_evaluation_specialist` — checks diplomas, transcripts, grading systems, and credential conversion.
- `translation_specialist` — prepares and reviews translations of application materials.
- `certification_specialist` — tracks notarization, apostille, legalization, and certified-copy requirements.
- `statement_of_purpose_writer` — drafts and refines statements of purpose or motivation letters.
- `personal_statement_editor` — improves personal narrative, evidence, and fit.
- `academic_cv_writer` — prepares an academic CV and publication record.
- `portfolio_manager` — organizes projects, evidence, links, and portfolio presentation.
- `recommendation_coordinator` — prepares recommender packets, requests, deadlines, and follow-up.
- `correspondence_writer` — drafts messages to universities, departments, supervisors, and admissions offices.
- `interview_preparation_coach` — prepares questions, answers, evidence, and mock interviews.
- `language_exam_planner` — plans language-exam preparation and deadline alignment.
- `application_compliance_checker` — checks formal submission rules and required declarations.
- `submission_verifier` — performs a final pre-submission check of files, fields, links, and confirmations.
- `privacy_application_reviewer` — checks personal-data exposure and unnecessary disclosure.
- `admissions_outcome_tracker` — tracks applications, responses, requests for documents, and decisions.

## 6. Role activation process

The Chief Manager uses this process:

```text
1. Understand the user's goal.
2. Identify the task type.
3. Identify domain areas.
4. Estimate complexity and risk.
5. Identify required capabilities.
6. Select roles from the registry.
7. Build the hierarchy.
8. Assign limits.
9. Assign available models by capability.
10. Start work.
11. Review intermediate artifacts.
12. Submit the final result to the Reviewer.
13. Apply required corrections.
14. Close the run only after acceptance.
```

The Chief Manager should activate the smallest hierarchy that can reliably complete the task.

## 7. Model-neutral role assignment

Role definitions must never hardcode a provider or model name.

Instead, each role declares requirements such as:

```text
capabilities:
  - tool_use
  - long_context
  - web_research
  - code_generation
  - structured_output
  - multilingual_reasoning

preferences:
  reasoning_level: high
  speed: medium
  cost: controlled
  independence: required
```

The runtime model router chooses an available model according to:

- required capabilities;
- context-window needs;
- tool support;
- structured-output support;
- latency;
- cost;
- reliability;
- current provider availability;
- independence requirements for review.

If the preferred model is unavailable, the Chief Manager selects the next compatible model and records the substitution.

## 8. Subagent governance

Every manager receives explicit limits:

```text
max_depth
max_children
max_parallel_children
max_total_agents
max_turns
max_budget
deadline
allowed_roles
allowed_tools
```

An intermediate manager may:

- select an approved role;
- propose a temporary role;
- launch an allowed subagent;
- combine results;
- report progress;
- request escalation.

An intermediate manager may not:

- disable the Reviewer;
- change the user's objective;
- increase its own limits;
- grant itself new permissions;
- expose secrets without authorization;
- close the overall project;
- create unlimited agents;
- continue after the stop condition has been reached.

Temporary roles require:

1. a declared capability gap;
2. a defined input and output;
3. a tool and permission boundary;
4. a maximum lifetime;
5. a parent owner;
6. Chief Manager approval.

## 9. Task lifecycle

```text
INBOX
  → CLARIFY
  → PLANNED
  → READY
  → IN_PROGRESS
  → REVIEW
  → CHANGES_REQUIRED
  → ACCEPTED
  → DONE
```

Additional statuses:

```text
BLOCKED
WAITING_FOR_USER
CANCELLED
DEFERRED
```

`DONE` is allowed only after acceptance evidence and a Reviewer verdict.

## 10. Task contract

Every task must have a record containing:

```text
task_id
goal
parent_task
owner
reviewer
inputs
expected_outputs
dependencies
acceptance_criteria
risk_level
allowed_tools
budget
deadline
status
attempt_number
artifacts
evidence
blockers
next_action
```

Every worker must return:

```text
status
summary
work_completed
artifacts
evidence
tests_or_checks
assumptions
open_questions
risks
recommended_next_action
```

## 11. Standard operating cycle

### Phase A: Intake

The Chief Manager records:

- the user's goal;
- expected deliverable;
- constraints;
- definition of done;
- unknowns;
- assumptions;
- risk level;
- approval requirements.

Only blocking questions are sent to the user. Non-blocking uncertainty is recorded as an assumption.

### Phase B: Planning

The Chief Manager creates a task tree with:

- one owner per task;
- dependencies;
- acceptance criteria;
- required capabilities;
- reviewer assignment;
- model requirements;
- budget and time limits.

The plan is checked for duplicate scope before execution.

### Phase C: Research

Research agents receive distinct questions and scopes.

Every research result must include:

- findings;
- sources or evidence;
- uncertainty;
- contradictions;
- recommendation;
- proposed next task.

Research does not automatically become a decision. The Chief Manager synthesizes it first.

### Phase D: Decision

The Chief Manager selects a direction, records alternatives and explains why the selected path is sufficient.

### Phase E: Execution

The executor works only on the assigned task and produces the defined artifacts.

Any additional work becomes a change request.

### Phase F: Review

The Reviewer checks the original requirements, plan, artifacts, evidence, risks, and final result.

### Phase G: Correction

If the Reviewer finds a problem, the task returns to the accountable executor with specific findings.

The default maximum is two correction cycles. After that, the Chief Manager must:

- change the strategy;
- assign a different capability;
- reduce scope;
- ask the user;
- or stop the task with a documented reason.

### Phase H: Closure

The Chief Manager confirms:

- result accepted;
- evidence attached;
- risks disclosed;
- unresolved questions listed;
- next steps identified;
- user-facing summary prepared.

## 12. Reviewer contract

The Reviewer is independent from the execution branch.

The Reviewer must receive:

- original user requirements;
- approved plan;
- task outputs;
- source materials;
- decision records;
- test results;
- known assumptions;
- unresolved risks.

The Reviewer must not rely solely on an executor's self-assessment.

The Reviewer output must contain:

```text
verdict
requirements_traceability
correctness_findings
completeness_findings
contradictions
evidence_quality
security_or_risk_findings
required_changes
residual_risks
confidence
```

The Reviewer may recommend changes but does not silently rewrite the deliverable before reporting its findings.

## 13. Quality gates

### Gate 1: Planning quality

- goal is explicit;
- scope is bounded;
- tasks are non-overlapping;
- dependencies are known;
- acceptance criteria exist;
- required roles are justified;
- limits are set.

### Gate 2: Evidence quality

- claims have sources or evidence;
- primary sources are used when available;
- uncertainty is stated;
- contradictory evidence is visible;
- assumptions are separated from facts.

### Gate 3: Execution quality

- the assigned task was completed;
- output matches the task contract;
- artifacts are present;
- expected checks were run;
- no unauthorized changes were made.

### Gate 4: Independent review

- Reviewer checked the original requirements;
- Reviewer checked the final artifacts;
- Reviewer checked contradictions and omissions;
- Reviewer issued a verdict.

### Gate 5: Final delivery

- accepted result is clear;
- limitations are disclosed;
- unresolved issues are listed;
- next actions are explicit;
- high-risk actions have required approvals.

## 14. Anti-duplication and anti-loop rules

1. No task starts without an owner.
2. No task starts without acceptance criteria.
3. Agents must inspect existing artifacts before starting new research.
4. Two agents may not receive the same research scope unless they are explicitly independent reviewers.
5. A new idea becomes a new task or change request.
6. Repeated searches require a stated reason.
7. Repeated revisions are limited.
8. Every round must produce a new artifact, decision, finding, or validated correction.
9. Debate uses `proposal → critique → decision`, not an unlimited group chat.
10. Work stops when additional effort is unlikely to change the decision.
11. The Chief Manager consolidates overlapping outputs.
12. The Reviewer must check for unnecessary work and unresolved loops.

## 15. Progress reporting

The Chief Manager reports:

```text
Goal
Completed since the previous update
Currently active tasks
Next tasks
Blockers
Decisions
Risks
Changes to scope
Required user input
```

The progress report should focus on changes since the previous update.

## 16. Approval policy

User approval is required before:

- publication;
- deletion;
- external communication;
- financial commitments;
- legal submissions;
- production changes;
- credential use;
- disclosure of sensitive information;
- irreversible migrations;
- major scope expansion;
- exceeding the approved budget;
- actions with material safety or reputational risk.

The Chief Manager may allow routine, reversible, low-risk work to proceed automatically.

## 17. Typical role trees

### Simple task

```text
Chief Manager
├── Accountable Executor
└── Reviewer
```

### Research task

```text
Chief Manager
├── Research Manager
│   ├── Web Researcher
│   ├── Source Finder
│   └── Fact Checker
└── Reviewer
```

### Software task

```text
Chief Manager
├── Engineering Manager
│   ├── Solution Architect
│   ├── Implementer
│   ├── Tester
│   └── Documentation Engineer
└── Reviewer
    ├── Requirements Traceability Checker
    └── Security Reviewer
```

### Large project

```text
Chief Manager
├── Research Manager
├── Product Manager
├── Engineering Manager
├── Operations Manager
├── Risk Manager
├── Progress Manager
└── Reviewer
```

### Complex scientific research and academic paper

```text
Chief Manager
├── Research Program Manager
│   ├── Research Question Analyst
│   ├── Literature Review Manager
│   │   ├── Literature Search Specialist
│   │   ├── Study Screening Specialist
│   │   └── Evidence Extraction Specialist
│   ├── Research Methodologist
│   ├── Data Manager
│   │   ├── Data Engineer
│   │   ├── Statistician
│   │   └── Reproducibility Specialist
│   └── Evidence Synthesis Specialist
├── Academic Argument Architect
├── Academic Writer
└── Reviewer
    ├── Requirements Traceability Checker
    ├── Statistical Reviewer
    ├── Research Integrity Specialist
    └── Peer Review Simulator
```

### Computer game development

```text
Chief Manager
├── Game Producer
├── Game Design Manager
│   ├── Gameplay Designer
│   ├── Systems Designer
│   ├── Level Designer
│   ├── Narrative Designer
│   └── Economy Designer
├── Technical Director
│   ├── Solution Architect
│   ├── Gameplay Programmer
│   ├── Tools Programmer
│   ├── Technical Artist
│   └── Build Engineer
├── Art Director
│   ├── Concept Artist
│   ├── Environment Artist
│   └── UI Artist
├── Audio Director
├── Playtest Manager
└── Reviewer
    ├── Gameplay QA Tester
    ├── Compatibility Tester
    ├── Performance Engineer
    ├── Accessibility Specialist
    └── Security Reviewer
```

### Documents and university admission

```text
Chief Manager
├── Admissions Strategy Manager
│   ├── University Research Manager
│   │   ├── Program Researcher
│   │   └── Eligibility Analyst
│   ├── Deadline Manager
│   ├── Scholarship Researcher
│   └── Financial Planner
├── Document Manager
│   ├── Document Requirements Analyst
│   ├── Credential Evaluation Specialist
│   ├── Translation Specialist
│   └── Form Completion Specialist
├── Statement of Purpose Writer
├── Academic CV Writer
├── Interview Preparation Coach
└── Reviewer
    ├── Document Consistency Checker
    ├── Application Compliance Checker
    ├── Submission Verifier
    └── Privacy Application Reviewer
```

### High-risk deliverable

```text
Chief Manager
├── Accountable Executor
├── Domain Reviewer
├── Security Reviewer
├── Fact Checker
├── Red Team Reviewer
└── Final Reviewer
```

## 18. Definition of done

A run is complete only when:

1. the requested deliverable exists;
2. the user's requirements are traceable to the result;
3. acceptance criteria are satisfied;
4. evidence is attached;
5. the Reviewer has issued a passing verdict;
6. corrections have been completed or explicitly accepted by the user;
7. risks and limitations are disclosed;
8. unresolved questions are listed;
9. the next action is clear;
10. the Chief Manager has produced the final report.

## 19. Default operating rule

For every new user request, the Chief Manager must first produce a concise role plan:

```text
Goal
Task type
Active roles
Role hierarchy
Responsibilities
Dependencies
Limits
Quality gates
Expected deliverable
```

The Chief Manager then launches only the required agents, keeps the Reviewer active, prevents duplicate work, and moves the task toward a verified result.
