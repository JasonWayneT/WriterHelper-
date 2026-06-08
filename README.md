# WriterHelper — Fantasy Novel Multi-Agent System

> A 14-agent + 1 orchestrator prompt system for writing fantasy novels, built from the craft principles of Sanderson, Hayes, Will Wight, Seth Ring, and Shirtaloon.

---

## Status

| Field | Value |
|---|---|
| **Phase** | Stable |
| **Stability** | Prompts are production-ready — load into any LLM |
| **Last updated** | March 2026 |

---

## System Overview

This is a 14-agent + 1 orchestrator prompt system for writing fantasy novels. Each agent is a standalone specialist prompt file (`.md`) that can be loaded into any LLM (Claude, GPT-4o, Gemini, etc.) as a system prompt, or chained together via an orchestration layer (LangChain, LangGraph, AutoGen, etc.).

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

## How This Was Built

This started as a research project into what makes the best fantasy writers in the progression fiction and epic fantasy genres actually work. Each author was analyzed for their specific craft techniques — Sanderson's Laws, Hayes' character-first approach, Wight's progression mechanics, Ring's pacing, Shirtaloon's tonal balance — and those principles were encoded into discrete specialist prompts. The orchestrator exists to route between them so you don't have to manage context manually across all 14 agents.
