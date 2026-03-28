# UX Engineering Skills for Claude Code

A 3-skill pipeline that brings structured product design thinking to AI-assisted development — from strategy to specs to visual polish.

## What This Is

[Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) are reusable instruction sets that teach AI agents domain-specific workflows. They shape how Claude approaches a problem — not just what it builds, but *how it thinks about building it*.

This repo contains **3 composable skills** that form a pipeline for UX-driven development. They can be used standalone or chained together:

```
ux-strategy → ux-engineering → ui-polish
```

Each skill scopes its own responsibility and produces structured output for the next stage.

## The Pipeline

### 1. `ux-strategy` — Frame the Problem

Defines **what to build and why** before anyone writes code. Surfaces user goals, strategic trade-offs, mental model anchors, and journey sketches. Outputs a compact "Intent Packet" that downstream skills consume.

**Use when:** requirements are fuzzy, stakeholders disagree, or you need to align on direction before diving into details.

### 2. `ux-engineering` — Spec the Behavior

Translates strategic intent into **build-ready interaction specs**: state maps, edge cases, accessibility requirements, and testable acceptance criteria. Calibrates rigor to risk level — lightweight for low-stakes flows, thorough for high-risk ones.

**Use when:** you know *what* to build and need to define *exactly how it behaves* before implementation.

### 3. `ui-polish` — Implement Distinctive Visuals

Applies **opinionated visual design** to production code: typography, color systems, composition, and micro-interactions. Implements real working code — not mockups or wireframes.

**Use when:** workflow and behavior are already defined and the goal is to make the interface look and feel exceptional.

## Why This Pipeline

**Most AI-generated UIs look the same.** Generic layouts, default colors, system fonts, no point of view. This pipeline forces deliberate design decisions at each layer — strategy, specs, and visuals — so the output has actual craft.

**Separating concerns prevents premature implementation.** Without structure, it's tempting to jump straight to code. This pipeline ensures user goals get proper attention before states get modeled, and states get modeled before pixels get pushed.

**Clean handoff boundaries.** Each skill defines what it can and cannot change. `ux-strategy` won't dictate button styles. `ui-polish` won't redesign the workflow. This separation keeps each layer focused and prevents scope creep between stages.

## Installation

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/brandongalang/ux-engineering-skills.git
cp -r ux-engineering-skills/skills/* ~/.claude/skills/
```

Or manually copy individual skills you want:

```bash
# Just one skill
cp -r ux-engineering-skills/skills/ui-polish ~/.claude/skills/
```

## Usage

Use natural language to invoke skills in Claude Code:

```
"Use ux-strategy to define the direction for a dashboard redesign"
```

```
"Use ux-engineering to spec out the onboarding flow from the intent packet above"
```

```
"Use ui-polish to implement the settings page with a brutalist aesthetic"
```

Skills work best when chained — run `ux-strategy` first, then feed its output into `ux-engineering`, then hand the spec to `ui-polish` for implementation.

## License

MIT