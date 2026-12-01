# HosPrime Twin Ecosystem Index

This folder contains the controlled blueprint for the HosPrime Healthcare Twin Ecosystem.

## Documents

- `00_TWIN_ECOSYSTEM_VISION.md` — Healthcare Twin Ecosystem vision and North Star alignment.
- `01_TWIN_TAXONOMY.md` — controlled taxonomy for organization, hospital, department, process, staff, population, decision and AI agent twins.
- `02_TWIN_DATA_MODEL.md` — minimum metadata model for twin identity, relationships, evidence, decisions and audit events.
- `03_TWIN_USER_LEVEL_MAPPING.md` — user-level mapping from executives to staff and governance teams.
- `04_TWIN_MILESTONE_ROADMAP.md` — milestone sequence from Twin Foundation to Federated Regional Twin.
- `05_DECISION_TWIN_SEMANTICA.md` — Decision Twin and Semantica-style decision intelligence integration blueprint.
- `06_HUMAN_ORGANIZATION_TWIN_AGENT_HARNESS.md` — canonical Role Twin / Person Overlay -> Agent Manifest -> Agent Harness architecture, identity, permissions, memory, tools, approval, audit and lifecycle controls.
- `07_EMPLOYEE_TWIN_CAPTURE_AND_EVALUATION_PLAYBOOK.md` — production playbook for extracting governed work knowledge from an employee/role, shadow-mode validation, evaluation, onboarding and offboarding.
- `08_EMPLOYEE_TO_AGENT_PRODUCTION_SOP.md` — stage-gated production SOP for the full 01–17 pipeline, with detailed Copilot Mode runtime, approvals, audit, monitoring and transition to bounded Approved Agent Mode.
- `09_COPILOT_MODE_AI_COWORKER_PRODUCTION_SOP_TH.md` — Thai production SOP for Stage 16: AI Co-worker runtime, task classes, knowledge lifecycle, refusal/handoff, Agent Lab, deployment rings, incident response, Expert Time Returned and G16-B release gate.

## Case studies and field learning

- `case-studies/01_ZHONGSHAN_AI_NATIVE_HOSPITAL_FIELD_NOTE_TH.md` — field learning from Zhongshan Hospital/Fudan University, separated into user-provided observations, publicly corroborated direction, unverified claims and HosPrime design implications.

## Core product statement

HosPrime is a Healthcare Twin Ecosystem plus AI Agent Office plus Decision Intelligence Layer.

The Hospital Twin is only one twin type. Every meaningful entity in a healthcare organization can have a governed twin when it has an owner, evidence, relationships, decision pathway and audit trail.

## MVP twin chain

```text
Hospital Twin -> Department Twin -> Role Twin / Staff Twin -> Process Twin -> Decision Twin
```

This chain is the recommended first implementation path because it serves executives, department heads, staff and governance reviewers without overbuilding.

## Operating rule

```text
No Twin Without Owner
No Twin Without Evidence
No Twin Without Relationship
No Twin Without Decision Pathway
No Twin Without Audit Trail
```

## Twin-to-agent controlled path

```text
Role Twin
+ approved Person Overlay
+ Responsibility / Competency / Decision Memory
        |
        v
Agent Manifest
        |
        v
Agent Harness
        |
        v
Governed AI Agent
```

The goal is correct, accountable role performance — not personality imitation.

Additional operating rules:

```text
No Agent Without Unique Identity
No Agent Without Explicit Authority
No Tool Without Least-Privilege Authorization
No High-impact Action Without Required Human Approval
No Agent Release Without Shadow/Evaluation Evidence
No Agent Without Audit and Kill Switch
```

## Stage 16 operating rule

```text
AI Co-worker must be embedded in real work,
but never embedded beyond its authority.

No evidence -> disclose insufficiency.
No permission -> no tool action.
No human review -> no consequential acceptance.
No verified execution -> never claim completion.
No monitoring -> no production Copilot.
No safe revocation -> no go-live.
```
