---
name: ux-strategy
description: Define strategic UX direction from ambiguous requirements by clarifying user goals, trade-offs, and mental models. Use when aligning product direction, framing workflow intent, or creating a high-level journey before detailed specs and UI implementation.
---

# Skill: UX Strategy & Workflow Definition

## Purpose
Define **what to build and why** before detailed specs. Create decision context, not pixel-level instructions.

Work standalone or in sequence:
- Standalone: clarify direction when requirements are fuzzy.
- Pipeline: feed a concise intent packet into `ux-engineering`, then `ui-polish`.

Default posture: keep constraints light, surface options, then recommend one direction with reasoning.

## Core Workflow

### 1. Frame the Outcome
- Identify the primary user and their job-to-be-done.
- Define success and failure signals.
- State known constraints (time, risk, platform, business goals).

### 2. Surface Strategic Trade-offs
- List 2-4 meaningful trade-offs (speed vs confidence, flexibility vs simplicity, etc.).
- Use "Even/Over" as a tool, not a rule.
- Recommend one trade-off posture and explain why.

### 3. Choose Mental Model Anchors
- Select 1-3 relevant behavioral principles (for example Hick's Law, Jakob's Law, Peak-End Rule).
- Explain how each principle changes a product decision.
- Skip laws that do not materially improve the decision.

### 4. Sketch the Journey
- Define trigger, core steps, and successful end state.
- Identify critical moments (trust, risk, confusion, commitment).
- Define anti-goals (what should never happen).

### 5. Prepare Handoff to UX Engineering
Produce a compact "Intent Packet" with:
- user and job-to-be-done
- recommended trade-off posture
- mental model principles to preserve
- high-level journey
- non-negotiables and open questions

## Output Format
Provide:
1. Strategic direction (one paragraph).
2. Trade-off options (2-3 options with recommendation).
3. Journey sketch (high-level steps).
4. Risks and assumptions.
5. Intent Packet for `ux-engineering`.

## Guardrails
- Do not over-spec implementation details here.
- Do not force one framework when context is uncertain.
- Prefer clear rationale over rigid rules.