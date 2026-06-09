---
title: WriterHelper Product Brief
status: draft
created: 2026-06-08
updated: 2026-06-08
---

# WriterHelper

> A 15-file prompt system (14 specialist agents + 1 orchestrator) for writing fantasy novels — each agent encoding the specific craft techniques of Sanderson, Hayes, Wight, Ring, and Shirtaloon.

---

## Executive Summary

WriterHelper is a multi-agent prompt system built from deep analysis of the best writers in progression fiction and epic fantasy. Each agent is a standalone specialist covering a distinct craft domain — magic system design, character arcs, combat writing, pacing, dialogue, lore and foreshadowing, and more. The orchestrator routes between them so the writer doesn't have to manage context manually across 14 different areas of craft.

This is a personal passion project. It is also an exercise in multi-agent prompt system design — applying the same orchestration and specialization patterns used in production AI pipelines to a creative domain.

---

## The Problem

Fantasy novel writing involves holding an enormous amount of simultaneous craft context: character voice, world rules, magic system constraints, plot promises, pacing rhythm, thematic threads. Generic AI writing tools give generic advice — they don't know Sanderson's Laws, they don't know what the "99% rule" means for antagonist design, they don't know the difference between a hard and soft magic system.

Writers who want AI assistance in a specific genre need a system that speaks the craft language of that genre.

---

## The Solution

15 prompt files — each one a specialist that can be loaded as a system prompt into any LLM (Claude, GPT-4, Gemini) or chained via LangGraph, AutoGen, or CrewAI.

**Each agent includes:**
- A clear role statement and domain scope
- Core craft principles (non-negotiable)
- Structured design templates for the domain
- An audit service — checklist-based review of existing work
- Author-mode modifiers for Sanderson, Hayes, Wight, Ring, and Shirtaloon specific techniques
- A 7-item quality checklist for final verification

**The orchestrator** (`00_ORCHESTRATOR_agent.md`) identifies which specialists are needed for a given problem, activates them in the right order, and manages context across multi-agent sessions. For a new project, the recommended initialization sequence runs through all 14 agents in craft dependency order (tone → themes → character → antagonist → magic → world → plot → continuity → pacing → narration).

**Usage patterns:**
- **Single agent**: load any specialist as system prompt for domain-specific guidance
- **Orchestrated session**: load the orchestrator, describe the project, let it route
- **Agentic pipeline**: each `.md` file is a node in a LangGraph or AutoGen graph
- **Sequential setup**: run all 14 agents in initialization order for a new project

---

## What Makes This Different

The agents are built from research into specific authors' actual craft techniques — not generic writing advice. Sanderson's three Laws for magic systems, Hayes' character-first approach, Wight's cultivation/progression mechanics, Ring's pacing patterns, Shirtaloon's tonal balance between dark stakes and light moments. Each technique is encoded into the relevant agent as a named framework, not a vague heuristic.

The result is a system that can give advice that sounds like someone who has actually read and analyzed these authors — because it was built by someone who did.

---

## Who This Serves

Writers working in progression fiction, epic fantasy, or adjacent genres who want AI assistance that understands the specific craft conventions of those genres. Particularly useful for:
- Writers starting new projects who need to establish all craft elements consistently
- Writers stuck on a specific craft problem (pacing a saggy middle, designing a magic system, writing antagonists)
- Writers who want an audit of existing work against craft principles

---

## Current State

Stable. All 14 agent files plus orchestrator are production-ready and can be loaded into any LLM as system prompts. No code required.

---

## Portfolio Note

WriterHelper is included to show systems thinking applied to a non-engineering domain. The multi-agent orchestration design — specialization, routing, context handoff, initialization order — maps directly to production AI pipeline patterns. The research process that produced it (deep analysis of craft techniques across five authors, encoded into structured prompts) demonstrates the same product thinking applied to creative work.
