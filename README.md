---
title: "WriterHelper"
description: "A 15-agent + 1 orchestrator prompt system for writing fantasy novels, grounded in the craft techniques of Sanderson, Hayes, Wight, Ring, and Shirtaloon."
author: "Jason Taylor"
role: "Product Manager"
status: "complete"
ai_role: "downstream consumer of the prompt system — AI is used by authors loading these prompts; Jason authored all 16 prompt files through craft research"
tech_stack: ["Markdown", "Prompt Engineering"]
pm_skills: ["domain research", "information architecture", "multi-agent system design", "expert knowledge encoding", "routing design"]
keywords: ["fantasy writing", "prompt engineering", "Brandon Sanderson", "progression fiction", "multi-agent system", "creative writing", "magic systems"]
date_completed: "2026-03"
---

# WriterHelper — Fantasy Novel Multi-Agent System

> A 14-agent + 1 orchestrator prompt system for writing fantasy novels, built from the craft principles of Sanderson, Hayes, Will Wight, Seth Ring, and Shirtaloon.

---

## What This Is

Generic AI writing tools give generic advice. They don't know Sanderson's Laws of Magic, they don't know what the "99% rule" means for antagonist design, they don't know the difference between a hard and soft magic system. WriterHelper is for writers who want AI assistance that speaks the craft language of progression fiction and epic fantasy.

Fifteen prompt files, each a standalone specialist: magic system design, character arcs, combat writing, pacing, dialogue, lore and foreshadowing, and more. Each agent encodes the specific craft techniques of Sanderson, Hayes, Wight, Ring, and Shirtaloon — not generic writing advice. Load any specialist directly as a system prompt, or use the orchestrator to route across all 14.

**My role:** Deep craft research across 5 authors' published techniques, encoding those principles into structured specialist prompts, designing the routing architecture and initialization order, authoring all 16 files.
**AI's role:** Downstream consumer — AI is what authors use when they load these prompts. Jason authored the system; AI executes it.

**What this is not:**
- A writing app or word processor — just prompt files you load into any LLM
- Generic writing advice — every agent is grounded in specific author craft research
- Code-dependent — production-ready prompts, no build step required

---

## Status

| Field | Value |
|---|---|
| **Phase** | Stable |
| **Stability** | Prompts are production-ready — load into any LLM |
| **Last updated** | March 2026 |

---

## Results & Impact

- **Coverage:** 15 specialist agents covering every major craft domain — character, magic, worldbuilding, combat, pacing, dialogue, lore, and more.
- **Research depth:** Each agent encodes author-specific techniques drawn from published works, interviews, and craft writing across 5 authors.
- **What I learned:** Specialization beats generalism. A magic system agent that knows Sanderson's Laws by name outperforms a general writing agent on the same question every time. The design work is in the research, not the prompts.

---

## File Index

| File | Agent | Purpose |
|---|---|---|
| `00_ORCHESTRATOR_agent.md` | Master Orchestrator | Routes requests to correct agents; manages multi-agent sessions |
| `01_character_design_agent.md` | Character Architect | Character profiles, motivation, arc, voice, moral complexity |
| `02_magic_system_agent.md` | Magic System Designer | Sanderson's Laws, hard/soft/hybrid, progression ranks, cost structures |
| `03_worldbuilding_agent.md` | World Architect | Geography, politics, culture, economy, history, naming conventions |
| `04_narration_style_agent.md` | Narration Coach | POV selection, prose voice, tonal register, showing vs. telling |
| `05_combat_writing_agent.md` | Combat Specialist | Four-phase structure, earned payoffs, pacing, choreography vs. psychology |
| `06_plot_structure_agent.md` | Plot Architect | Three-Act, Points-on-the-Map, series arcs, saggy middle prevention |
| `07_pacing_tension_agent.md` | Pacing Specialist | Wave pattern, sentence-level pacing, chapter endings, breathing room |
| `08_themes_symbolism_agent.md` | Thematic Analyst | Thematic questions, symbol architecture, subtext, internal/external mirror |
| `09_dialogue_agent.md` | Dialogue Coach | Voice fingerprints, action beats, Watson problem, subtext in conversation |
| `10_antagonist_conflict_agent.md` | Conflict Architect | Mirror antagonist, 99% rule, conflict layers, power scaling antagonists |
| `11_emotional_resonance_agent.md` | Emotional Specialist | Found family, depression mechanics, low-stakes joy, catharsis design |
| `12_lore_foreshadowing_agent.md` | Lore Specialist | Three lore methods, foreshadowing tiers, Mistborn principle, promise networks |
| `13_series_bible_agent.md` | Continuity Manager | Series bible template, travel time tracking, open promise tracker |
| `14_tone_voice_agent.md` | Tone Manager | Tonal contracts, register profiles, dark/light balance, genre literacy |

---

## Usage Patterns

### Pattern 1: Single Agent (Direct)
Load any individual agent as a system prompt. Describe your problem. Get domain-specific guidance.

```
System Prompt: [paste contents of 02_magic_system_agent.md]
User: I need to design a cultivation system for a xianxia-adjacent story...
```

### Pattern 2: Orchestrated Session
Load the Orchestrator (`00_ORCHESTRATOR_agent.md`) as system prompt. Describe your project. The orchestrator identifies which agents to activate and coordinates responses.

```
System Prompt: [paste contents of 00_ORCHESTRATOR_agent.md]
User: I'm starting a new grimdark progression fantasy. The protagonist is a morally grey assassin...
```

### Pattern 3: Agentic Pipeline (LangChain / LangGraph)
Each `.md` file is a system prompt for a node in your graph:
- Parse agent file content as system prompt
- Each node receives: (user_input + project_context)
- Orchestrator node handles routing
- Shared memory/context object passes project state between nodes

**Recommended tools**: LangGraph (stateful), AutoGen (multi-agent conversation), CrewAI (role-based)

### Pattern 4: Sequential New Project Setup
Run agents in initialization order (see Orchestrator):
14 → 08 → 01 → 10 → 02 → 03 → 06 → 13 → 07 → 04

Each agent output becomes context for the next.

---

## Agent Design Principles

Each agent is designed with:
- **Role statement**: clear identity and purpose
- **Core principles**: non-negotiable craft laws
- **Structured templates**: fill-in frameworks for design tasks
- **Audit service**: checklist-based review of existing work
- **Author-mode modifiers**: Sanderson / Hayes / Wight / Ring / Shirtaloon specific techniques
- **Quality checklist**: 7-item binary checklist for final verification

---

## Customization

To specialize any agent for your project:
1. Open the `.md` file
2. Add a `## Project Context` section at the top with your established world/character/magic details
3. The agent will filter all recommendations through your project context

---

*System designed from deep analysis of Brandon Sanderson, Rob J. Hayes, Will Wight, Seth Ring, and Shirtaloon (He Who Fights with Monsters) craft techniques and writing philosophies.*

---

## Challenges & Decisions

### Specialist agents vs. a single general writing agent
**Problem:** A single "writing coach" prompt handles everything generically. Sanderson's magic system principles and Hayes' character-first approach require different frameworks — one agent can't hold both with fidelity.
**Decision:** 14 specialist agents plus 1 orchestrator. Each agent owns one domain and encodes the specific techniques of authors who excel in that domain.
**Tradeoff:** 16 files to maintain. Users need to know which specialist to load, or use the orchestrator for routing.
**Outcome:** Specialists answer domain questions with real craft precision. The magic system agent knows what makes a hard magic system work. The combat agent knows the four-phase structure. Neither would work as well if combined.

### Routing vs. direct loading
**Problem:** A writer who needs help with "the pacing of this fight scene" is crossing at least three domains — combat, pacing, and possibly character psychology. Which agent do they load?
**Decision:** Build an orchestrator that routes across all 14, with an explicit initialization order for new projects and a sequential handoff approach for cross-domain problems.
**Tradeoff:** The orchestrator adds complexity. A single-agent load is simpler if the user knows what they need.
**Outcome:** The orchestrator handles the most common case (cross-domain problem, unclear which specialist). Direct load is still available for users who know their domain.

---

## How This Was Built

This started as a research project into what makes the best writers in progression fiction and epic fantasy actually work. I analyzed each author's specific craft techniques (Sanderson's Laws, Hayes' character-first approach, Wight's progression mechanics, Ring's pacing, Shirtaloon's tonal balance) and encoded those principles into discrete specialist prompts. The orchestrator routes between them so you don't manage context manually across all 14 agents.

It's a personal passion project. It's also the same systems thinking that goes into production AI pipelines applied to a creative domain: specialization, routing, context handoff, initialization order. The research process (deep analysis of craft techniques across five authors, encoded into structured prompts) is the same product thinking I apply to technical work.
