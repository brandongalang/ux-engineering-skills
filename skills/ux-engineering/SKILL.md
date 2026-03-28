---
name: ux-engineering
description: Translate UX intent into engineering-ready interaction specs with right-sized detail. Use when defining states, edge cases, accessibility requirements, and handoff details for implementation without over-constraining design decisions.
---

# Skill: UX Engineering (Specs for Implementation)

## Purpose
Convert strategic UX intent into build-ready specifications. Preserve room for good engineering judgment while making behavior, states, and acceptance criteria explicit.

Work standalone or in sequence:
- Standalone: define implementation-ready UX specs from clear requirements.
- Pipeline: consume intent from `ux-strategy`, then hand clear constraints to `ui-polish`.

## Degree of Rigor
Calibrate depth to product risk and complexity:
- Low risk: lightweight state map, key edge cases, concise acceptance checks.
- Medium risk: full state table, role/permission notes, accessibility checks.
- High risk: complete failure modes, auditability, stronger validation/instrumentation.

Do not default to maximum rigor when the problem does not require it.

## Inputs
Use available context:
- user goals and jobs-to-be-done
- journey intent and strategic trade-offs (from `ux-strategy` when available)
- platform constraints (mobile/desktop, latency, permissions, compliance)
- known risks (financial, legal, privacy, trust)

If inputs are missing, infer sensible assumptions and state them explicitly.

## Core Workflow

### 1. Define Scope and Risk
- Define the workflow boundary (what is in and out).
- Identify actors, primary objects, and key decisions.
- Choose low/medium/high rigor for this spec.

### 2. Model Workflow States
- Define core states and transitions.
- Capture triggers (user/system), guards, and outcomes.
- Include only edge cases that materially affect users or operations.

### 3. Specify Information and Interaction
- Define what users need to see to decide confidently.
- Specify interaction patterns (form, table, search, confirmation) based on context.
- Keep content hierarchy clear (purpose, status, primary action, details).

### 4. Address Reliability and Accessibility
- Cover loading, empty, success, and failure behavior.
- Apply semantic structure and keyboard support by default.
- Apply stronger accessibility requirements for public/high-risk flows.

### 5. Prepare Verification and Handoff
- Define testable acceptance criteria.
- Add instrumentation only where it informs decisions.
- Mark what `ui-polish` can change (visual style) vs cannot change (workflow logic).

## Output Format
Produce a concise implementation spec with:
1. Scope and assumptions.
2. State map (or state table for medium/high risk).
3. Interaction and information hierarchy decisions.
4. Edge cases and recovery behavior.
5. Accessibility and quality checks (right-sized).
6. Acceptance criteria.
7. Handoff notes for `ui-polish`:
   - visual freedom zones
   - non-negotiable behavior constraints

## Guardrails
- Avoid vague outcomes like "looks good" as acceptance criteria.
- Avoid over-specifying visual details that belong in `ui-polish`.
- Avoid under-specifying workflow states for medium/high-risk flows.