---
name: ui-polish
description: Apply visual polish, branding, typography, and interaction aesthetics to create distinctive interfaces. Use when workflow and behavior are already defined and the goal is to elevate visual quality, readability, and perceived product craft in production frontend code.
---

# Skill: UI Polish & Aesthetic Engineering

Create distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics. Implement real working code with exceptional attention to art direction, visual rhythm, and micro-details.

## Purpose
Create **visceral, memorable, and high-quality user interfaces**. Do not just decorate; express product identity.

Works standalone or in sequence:
- Standalone: Use directly to implement or polish visual design.
- Pipeline: Run after `ux-strategy` and/or `ux-engineering` when behavior is already set.

## Core Workflow

### 1. Define the Aesthetic Direction
Before writing code, commit to one visual language.
- Tone: minimalist, brutalist, organic, cyberpunk, luxury, or another clear stance.
- Differentiation: choose the one visual detail users should remember.
- Concept line: define a one-sentence feel statement.

### 2. Select the Typography & Color
- Typography: avoid generic pairings; choose a distinctive display face plus a readable body face.
- Color: define a semantic palette with a strong point of view; use CSS variables/tokens.
- Spacing: choose intentional density (tight/data-rich vs airy/editorial).

### 3. Design the Composition
- Layout: break the grid when useful (asymmetry, overlap, unexpected alignment).
- Depth: use layers, shadows, blur, texture, or controlled contrast for hierarchy.
- Motion: choose 1-2 meaningful moments (stagger, reveal, progressive emphasis).

### 4. Implement Production Code
- Write semantic, accessible HTML/JSX.
- Use modern CSS (Grid, Flexbox, variables/tokens).
- Ensure responsive behavior across mobile and desktop.
- Refine borders, radii, shadows, and transitions.

## Aesthetic Guidelines (The "No Slop" Rules)

- Typography: avoid default system fonts unless "OS-native" is intentional.
- Color: avoid generic defaults; tint grays and tune contrast.
- Motion: prefer snappy, purposeful timing (usually 200-300ms).
- Details: use subtle texture/noise/borders/backdrop effects to avoid flatness.

## Guardrails
- Preserve the workflow and interaction contract from upstream UX decisions.
- Increase delight without reducing clarity, accessibility, or performance.
- Prefer a smaller number of high-quality visual ideas over many decorative tricks.

## Handoff
Output integration-ready code (React/HTML/CSS) plus a short "design intent" note:
- chosen aesthetic direction
- typography/color token choices
- key motion/detail decisions