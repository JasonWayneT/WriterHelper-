---
artifact_type: plot_theory_knowledge_pack
purpose: ai_agent_reference
optimization_goals:
  - remove_duplicate_sections
  - normalize_headings
  - preserve_markdown_and_yaml
  - improve_retrieval_and_actionability
source_files:
  - Plot-Theory-Narrative-Architecture.md
  - Plot-Theory-Promise-Progress-Payoff.md
  - Plot-Theory-Story-Structure.md
canonical_models:
  - Promise_Progress_Payoff
  - Capital_P_vs_Little_p
  - Conflict_As_Story_Engine
  - Structural_Triangle
  - Emotional_Horizon
  - Milestone_Thinking
  - Dynamic_Arc_Management
  - Snyder_Save_the_Cat
  - Truby_Need_vs_Desire
  - Vogler_Heros_Journey
  - Harmon_Story_Circle
---

# Plot Theory Knowledge Pack

This file consolidates the three plot theory lecture summaries into one agent-friendly reference. It preserves markdown and YAML structure while reducing duplication and making the material easier for an AI agent to retrieve, compare, and apply.

## 1. Promise, Progress, and Payoff

### Executive Metadata & Thesis
* **System Intent:** Provide a mechanical framework for narrative construction that ensures reader engagement and emotional resonance.
* **The Distilled Truth:** Plot is a contract. Satisfaction comes from a surprising yet inevitable fulfillment of established promises.
* **Contextual Bounds:** Optimized for Western commercial SFF.

### Core Heuristic
* **Pacing is progress.** If readers cannot see signposts moving toward payoff, the book feels boring even if action is constant.
* Plot should always create a visible sense of forward motion.

### Plot Taxonomy

#### Capital P Plot
* The global variable.
* The high-level hook the book is about.
* Examples include the central quest, mystery, or transformation.

#### Little p Plot
* The local variable.
* The chapter-by-chapter obstacles and micro-conflicts.
* These maintain tactical engagement and momentum.

### Plot Intersections
* **Plot + Setting + Character = Conflict.**
* Conflict is the utility of plot; it is the friction that moves the story.

### Promise Types
* **Character ability promises:** Establish how a character solves problems early so the climax feels earned.
* **Stand-up-and-cheer promises:** Show a character beaten down or vulnerable so later transformation lands harder.
* **Mechanical promises:** Early highlighted objects, rules, or lore details must pay off later.

### Progress and Payoff Logic
* Progress must be legible to the reader.
* Stakes should rise or clarify as the story advances.
* Payoff should feel inevitable in hindsight but still surprising on first read.
* The emotional and tactical destinations should be clear before the payoff arrives.

### Promise / Progress / Payoff Checklist
* Is the central promise clear early?
* Can the reader see measurable progress toward it?
* Does each major beat alter the path to payoff?
* Does the payoff resolve the promise in a satisfying way?
* Does the ending feel both earned and unexpected?

``` YAML
SOURCE_TOPIC: "Sanderson Plot Theory 2025"
CORE_MODEL: "Promise-Progress-Payoff"
CONFIDENCE_SCORE: 10
SEMANTIC_DOMAINS: [Pacing, Reader Satisfaction, Narrative Contracts]
CORE_HEURISTICS:
  - "Plot is a contract."
  - "Pacing is progress."
  - "Payoff should be surprising yet inevitable."
DEPENDENCY_GRAPH:
  - "Satisfaction -> [Clear Promise] + [Visible Progress] + [Earned Payoff]"
  - "Boredom -> [Hidden Progress] or [Delayed Payoff]"
DECISION_LOGIC:
  - if: "Scene feels slow"
    then: "Add visible progress or a sharper promise signal."
  - if: "Ending feels unearned"
    then: "Backfill earlier promises or ability demonstrations."
```

## 2. Story Structures and Plot Models

### Executive Metadata & Thesis
* **System Intent:** Survey structural frameworks used to organize narrative conflict and ensure consistent story progression.
* **The Distilled Truth:** Structure is a tool for conflict management. A sequence of facts is not a story; the struggle of characters reacting to those facts is.
* **Contextual Bounds:** Optimized for commercial SFF fiction.

### Structure as Tool
* Structure should diagnose or support the story, not constrain it mechanically.
* A "chef" uses story models creatively; a "cook" follows them rigidly.
* The core question is not whether a structure exists, but whether it helps the story generate meaningful conflict.

### Mechanics of Conflict
* The goal is to show progress to the reader.
* Progress can be regressive if it still moves toward a specific emotional or tactical destination.
* Every obstacle should serve a systemic purpose.

### Four Functions of Obstacles
1. **Force growth.**
2. **Reinforce growth.**
3. **Reveal flaws.**
4. **Create selection pressure.**

### Structural Models

#### Three-Act Shape
* A broad progression from setup to confrontation to resolution.
* Useful when the story needs clear escalation and payoff.

#### Milestone Thinking
* Write the story as a sequence of important turns rather than rigid beat-counting.
* Useful when the emotional destination matters more than exact page proportions.

#### Structural Triangle
* A way to think about how setup, escalation, and payoff relate.
* Helpful for diagnosing imbalance between beginnings, middles, and endings.

### Practical Structural Principles
* Use structure to expose decisions, not just events.
* Keep the reader oriented on what changed and why it matters.
* When a structure feels weak, look for missing conflict pressure rather than more plot trivia.

### Structure Checklist
* Is the structure helping the conflict?
* Are obstacles doing more than delaying the plot?
* Does each turn create a new story condition?
* Can the reader feel progress across the whole arc?
* Does the ending resolve the central pressure created at the start?

``` YAML
SOURCE_TOPIC: "Sanderson Story Structure 2025"
CORE_MODELS: ["Three-Act Shape", "Milestone Thinking", "Structural Triangle"]
CONFIDENCE_SCORE: 10
SEMANTIC_DOMAINS: [Conflict, Escalation, Story Design]
CORE_HEURISTICS:
  - "Structure is a tool, not a cage."
  - "A sequence of facts is not a story."
  - "Obstacles must serve a systemic function."
DEPENDENCY_GRAPH:
  - "Story -> [Conflict] + [Progress] + [Meaningful Obstacles]"
  - "Weak Structure -> [Missing Pressure]"
DECISION_LOGIC:
  - if: "Story feels shapeless"
    then: "Identify the central conflict and the destination condition."
  - if: "Middle drags"
    then: "Add selection pressure, revelation, or escalation."
```

## 3. Narrative Architecture

### Executive Metadata & Thesis
* **System Intent:** Advanced troubleshooting and nuance for narrative construction, including edge cases like betrayal arcs, memory loss, and try-succeed cycles.
* **The Distilled Truth:** Reader attention is the author's primary currency. Strategic focus, surprising-yet-inevitable payoffs, and trope spinning prevent stagnation.
* **Contextual Bounds:** Professional novel-length SFF, with cross-domain insights from film and games.

### Advanced Promise and Payoff
* Character ability promises establish problem-solving identity.
* Stand-up-and-cheer promises create emotional contrast before transformation.
* Mechanical promises turn objects, lore, or rules into later payoffs.
* Promises should be layered so scenes can satisfy multiple expectations at once.

### Advanced Narrative Problems
* **Betrayal arcs:** The story must preserve trust, then rupture it with structural inevitability.
* **Memory loss:** The plot must externalize identity and continuity so the reader can track what matters.
* **Try-succeed cycle:** Repeated attempts should show meaningful variation, not looped failure.

### Narrative Architecture Principles
* Focus is a resource.
* Attention should be guided, not scattered.
* Each promise should have a timed payoff window.
* Unexpected elements should still feel like part of the story’s logic.

### Troubleshooting Checklist
* Is the reader tracking the most important promise?
* Are repeated attempts changing the situation?
* Does the arc preserve narrative momentum through complications?
* Are the chosen tropes being spun in a fresh but coherent way?
* Does every major reveal pay off prior setup?

``` YAML
SOURCE_TOPIC: "Sanderson Narrative Architecture 2025"
CORE_MODELS: ["Promise Layering", "Attention Management", "Try-Succeed Cycle"]
CONFIDENCE_SCORE: 10
SEMANTIC_DOMAINS: [Betrayal, Memory Loss, Narrative Focus]
CORE_HEURISTICS:
  - "Reader attention is the primary currency."
  - "Surprising yet inevitable payoff prevents stagnation."
  - "Tropes should be spun, not merely repeated."
DEPENDENCY_GRAPH:
  - "Narrative Momentum -> [Guided Attention] + [Layered Promises]"
  - "Stagnation -> [Repetitive Attempts] or [Diffuse Focus]"
DECISION_LOGIC:
  - if: "Betrayal arc feels random"
    then: "Strengthen trust-building and foreshadowing."
  - if: "Try-succeed loop feels repetitive"
    then: "Increase each attempt's informational or tactical delta."
```

## 4. Industry Extensions & Reputable Perspectives

### Executive Metadata & Thesis
* **System Intent:** Broaden the structural vocabulary beyond pacing and promises to include specific beat sheets, mythic structures, and psychological need-vs-desire engines.
* **The Distilled Truth:** Plot can be mapped as a psychological evolution (Truby), a mythic cycle of descent and return (Campbell/Vogler/Harmon), or a highly specific sequence of commercial beats (Snyder).

### "Save the Cat!" Beat Sheet (Blake Snyder)
* **System Intent:** A highly commercial, minute-by-minute structural blueprint.
* **Core Mechanisms (Key Beats):**
  * **Catalyst (Inciting Incident):** The moment the world changes.
  * **Midpoint:** A false victory or false defeat that raises the stakes and shifts the protagonist from reactive to proactive.
  * **All is Lost:** The lowest point, often accompanied by a "whiff of death," where the mentor fails or the plan collapses.
  * **Dark Night of the Soul:** The moment of hopeless reflection before the protagonist discovers the true solution (the synthesis of what they wanted and what they needed).
* **Application:** If the middle of the story drags, ensure the Midpoint clearly reverses the protagonist's momentum. If the climax feels unearned, ensure the "All is Lost" moment was devastating enough.

### Need vs. Desire (John Truby)
* **System Intent:** Tying the plot directly to character psychology.
* **Desire (Conscious Goal):** What the protagonist *thinks* they want. This drives the external plot.
* **Need (Unconscious Flaw):** What the protagonist *must learn* or overcome to live a better life. This drives the internal plot.
* **The Core Mechanism:** The protagonist pursues their Desire, but the plot forces them to realize they cannot achieve it without first fulfilling their Need. Often, they must sacrifice the Desire to gain the Need.
* **Application:** If the plot feels hollow, ensure the external goal is in direct conflict with an internal flaw.

### The Hero's Journey (Joseph Campbell / Christopher Vogler)
* **System Intent:** Mapping the mythic resonance of transformation.
* **Core Mechanisms (Key Stages):**
  * **Refusal of the Call:** The protagonist initially rejects the adventure due to fear or obligation, highlighting the stakes.
  * **Crossing the Threshold:** The irreversible step into the "Special World."
  * **The Ordeal:** The central life-or-death crisis where the protagonist confronts their greatest fear and experiences a metaphorical death and rebirth.
* **Application:** Use when writing epic fantasy, particularly coming-of-age stories, to ensure the protagonist's growth has mythic weight.

### The Story Circle (Dan Harmon)
* **System Intent:** A simplified, cyclical model of narrative momentum applicable to any scope (from a scene to a television series).
* **The 8 Steps:** 1. A character is in a zone of comfort, 2. But they want something, 3. They enter an unfamiliar situation, 4. Adapt to it, 5. Get what they wanted, 6. Pay a heavy price for it, 7. Return to their familiar situation, 8. Having changed.
* **Application:** Use this to quickly draft the emotional architecture of a chapter or a short story.

``` YAML
SOURCE_TOPIC: "Industry Extended Plot Theory (Snyder, Truby, Vogler, Harmon)"
CORE_MODELS: ["Snyder Beats", "Truby Need vs Desire", "Vogler Hero's Journey", "Harmon Story Circle"]
CONFIDENCE_SCORE: 10
SEMANTIC_DOMAINS: [Commercial Pacing, Psychology of Plot, Mythic Structure]
CORE_HEURISTICS:
  - "The Midpoint must shift the protagonist from reactive to proactive (Snyder)."
  - "The All is Lost moment must precede the true resolution (Snyder)."
  - "The unconsicous Need must contradict the conscious Desire (Truby)."
  - "Transformation requires a descent into the unknown and a heavy price (Harmon/Vogler)."
DEPENDENCY_GRAPH:
  - "Emotional Resonance -> [Sacrificing Desire to fulfill Need]"
  - "Mythic Weight -> [Crossing the Threshold] + [The Ordeal]"
DECISION_LOGIC:
  - if: "The climax feels unearned"
    then: "Ensure the All is Lost moment stripped away all the protagonist's crutches."
  - if: "The protagonist feels disconnected from the plot"
    then: "Map their external goal (Desire) directly against their internal flaw (Need)."
```
