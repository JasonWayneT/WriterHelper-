---
artifact_type: character_design_knowledge_pack
purpose: ai_agent_reference
optimization_goals:
  - remove_duplicate_sections
  - normalize_headings
  - preserve_markdown_and_yaml
  - improve_retrieval_and_actionability
source_files:
  - Character-Design-Customizing-your-Character.md
  - Character-Design-PRC-Model.md
  - Character-Design-Types-of-Characters-Arcs-Nuance.md
  - External-Industry-Sources
canonical_models:
  - PRC
  - PMV
  - Iconic_vs_Dynamic
  - Apprentice_Arc
  - Flaw_to_Fix_Arc
  - Ignorance_to_Knowledge_Arc
  - POV_Selection_Logic
  - Sequels_Backslide_Constraint
  - Egri_Bone_Structure
  - McKee_True_Character
  - Card_MICE_Quotient
  - Weiland_Character_Lie
---

# Character Design Knowledge Pack

This file consolidates the three lecture summaries into one agent-friendly reference. It preserves the original markdown structure and YAML blocks while removing duplicate presentation and repeated sections.

## 1. PRC Model

### Executive Metadata & Thesis
* **System Intent:** Provide a mechanical framework for creating readable and bondable characters that drive narrative interest.
* **The Distilled Truth:** Characters are interesting because of their imbalances. Most compelling characters are high in one attribute, low in another, and developing in the third.
* **Contextual Bounds:** Applicable across fiction, especially protagonists in commercial SFF and thrillers.

### The PRC Framework

#### Proactivity (The Engine)
Proactivity is the character’s tendency to take action and drive the plot forward.
* Readers naturally bond to characters who do things.
* Villains are often more interesting because they are proactive, while heroes are reactive.
* Give the hero specific personal goals to increase proactivity.

#### Relatability (The Hook)
Relatability is the emotional bridge between the reader and the character.
* Show kindness or vulnerability early.
* A jerk who knows they are a jerk and is trying to change is relatable.
* Avoid making a single relatable motivation the character’s only trait.

#### Capability (The Competence)
Capability is the character’s skill level in specific domains.
* Readers enjoy competence.
* Capability can be non-combat; loyalty or another unusual skill can function as a “superpower.”
* Hyper-capable characters need lower relatability or proactivity imbalances to stay interesting.

### Character Arcs & Logic Matrix

| Condition (IF) | Result (THEN) | Exception (UNLESS) |
| :--- | :--- | :--- |
| Character is a Beginner | Start low on Capability; end high. | The story is about a hyper-competent specialist. |
| Character is a Villain | Start high on Proactivity/Capability; low on Relatability. | Writing a sympathetic villain. |
| Character is Depressed | Proactivity is limited; focus on small-sphere progress. | Narrative is intentionally static. |

### Weakness Taxonomy
* **Flaws:** Internal moral or psychological issues to overcome.
* **Restrictions:** Self-imposed rules that should remain in place.
* **Limitations:** External or physical constraints imposed against the character’s will.

### PRC Checklist
* Initial goal in first scene.
* A decision that changes the direction of Act I.
* Small actions in static situations.
* A kindness or vulnerability beat within the first 15%.
* External validation from another character.
* A unique, established capability.

``` YAML
SOURCE_TOPIC: "Sanderson Character Design 2025"
CORE_MODEL: "PRC (Proactivity, Relatability, Capability)"
CONFIDENCE_SCORE: 10
SEMANTIC_DOMAINS: [Character Archetypes, Psychology of Bonding, Narrative Pacing]
CORE_HEURISTICS:
  - "Readers bond to Proactivity even in unlikable characters."
  - "Too much Capability destroys tension unless the stakes are astronomical."
  - "Use Flaws for growth, Restrictions for identity, and Limitations for obstacles."
DEPENDENCY_GRAPH:
  - "Character Readable -> [High Proactivity OR High Relatability]"
  - "Character Arc -> [Movement on at least one PRC scale]"
DECISION_LOGIC:
  - if: "Character feels like a wooden plot device"
    then: "Clarify their internal motivations and multiple contradictory desires."
  - if: "Readers find the character annoying"
    then: "Check for the Michael Problem: repetitive over-focus on one motivation."
```

## 2. Customizing Your Character

### Executive Metadata & Thesis
* **System Intent:** Transition from the structural backend of character design to the presentation layer: personality, motivation, and values.
* **The Distilled Truth:** Personality is a veneer; motivation is the engine; values are the cost.
* **Contextual Bounds:** Optimized for commercial fiction, including iconic and dynamic characters.

### Character Categories

#### Iconic Characters (Static Arcs)
* Do not fundamentally change between stories.
* Their conflict is primarily external.
* They are defined by high competence and proactivity.
* The tension is what solving the crisis will cost them.

#### Dynamic Characters (Change Arcs)
* Internal evolution is the soul of the story.
* They move along the PRC sliders as they confront flaws and shift motivations.

### The PMV Model

#### Motivation
The engine of the character.
* Ask what the character is willing to sacrifice.
* Backstory should inform present goals and fears.
* Use reversal to avoid standard archetype decisions.

#### Personality
The veneer or skin of the character.
* Intelligence should show in sentence structure and rhetorical organization.
* Quirks should reinforce a primary trait.
* Avoid random weirdness that does not relate to theme.

#### Values
The moral boundary of the character.
* Define 2–3 fundamental rules.
* Use moral debasement to show a character falling from grace.

### Ensemble and Dialogue
* Contrast characters by reaction to the same stimulus.
* Cluster viewpoints to manage scope.
* Use no-tag dialogue exercises to pressure-test voice distinctness.
* Start scenes late and end them early.

### Customization Checklist
* Identify a "never again" failure.
* Clarify the sacrifice required by the plot goal.
* Audit diction for distinctness.
* Give each character a visual or behavioral signifier.
* Ensure moral dilemmas produce distinct choices.
* Use authenticity readers for unfamiliar backgrounds.

``` YAML
SOURCE_TOPIC: "Sanderson Character Customization 2025"
CORE_MODELS: ["PMV (Personality, Motivation, Values)", "Iconic vs. Dynamic"]
CONFIDENCE_SCORE: 10
SEMANTIC_DOMAINS: [Character Archetypes, Diction, Ensemble Logic, Authenticity]
CORE_HEURISTICS:
  - "Viewpoint humanizes instantly; use it to make villains relatable."
  - "Iconic characters are defined by the cost of their capability."
  - "Dialogue tags are a crutch; distinct motivation should identify the speaker."
DEPENDENCY_GRAPH:
  - "Memorable Character -> [Motivation] + [Consistent Internal Logic]"
  - "Ensemble Clarity -> [High Contrast in Values]"
DECISION_LOGIC:
  - if: "A side character feels like a stereotype"
    then: "Give them a heart-to-heart or a quirk that contradicts their archetype."
  - if: "A character feels wooden"
    then: "Identify contradictory motivations."
```

## 3. Types of Character Arcs and Nuance

### Executive Metadata & Thesis
* **System Intent:** Advanced categorization and troubleshooting for character growth patterns and perspective management.
* **The Distilled Truth:** The why defines the arc, not the what.
* **Contextual Bounds:** Focuses on sequels, ensemble cast viewpoints, and static characters.

### Taxonomy of Common Arcs

#### The Apprentice Arc
* Centered on the master and apprentice relationship.
* The key variable is the divergence point.
* The apprentice must eventually succeed in a way the master cannot.

#### The Flaw-to-Fix Arc
* Moves from a damaging trait to integration or resolution.
* Establish early how the flaw causes missed opportunities or broken relationships.
* In tragedy, the character learns the lesson but refuses to let go of the flaw.

#### Ignorance-to-Knowledge Arc
* The character learns a truth about themselves while solving a world mystery.
* The arc can force moral evolution when knowledge is not enough to prove the case.

### Perspective and Viewpoint Management

| Condition (IF) | Result (THEN) | Exception (UNLESS) |
| :--- | :--- | :--- |
| Scene involves high action | Choose the character taking the most action. | External viewpoint provides better dramatic irony. |
| Scene involves high emotion | Choose the character with the most stake/pain. | The pain is meant to be mysterious or scary. |
| Characters are non-human | Use their viewpoint to humanize them instantly. | You want to preserve sense of wonder or fear. |

### Ensemble Dynamics
* Contrast is the differentiator.
* If all characters share a goal, show friction in how they want to achieve it.
* Use signifiers to keep background characters distinct.

### Troubleshooting and Sequence Logic
* Avoid having a character learn the same lesson in a sequel.
* If Book 1 was about making the choice, Book 2 should be about living with the consequences.
* If the protagonist feels bland, give them stronger internal motivations and quirks usually reserved for sidekicks.
* Readers forgive selfless mistakes more than selfish disasters.
* If a character acts dumb, let a wise secondary character acknowledge the difficulty of the choice.

### Arc and Sequel Checklist
* Does the next book move to the ramifications of the previous victory?
* Have I prevented repeated lessons?
* If the internal arc is complete, is the external conflict more dangerous to compensate?
* Is the POV character the one with the most to lose in the scene?
* Does dialogue reveal friction rather than only information?
* Have I used paragraph breaks and context to avoid overusing names?

``` YAML
SOURCE_TOPIC: "Sanderson Character Arcs Q&A 2025"
CORE_MODELS: ["Apprentice-Master", "Choice vs. Consequences", "POV Stake-Selection"]
CONFIDENCE_SCORE: 10
SEMANTIC_DOMAINS: [Series Management, Reader Empathy, Ensemble Casts]
CORE_HEURISTICS:
  - "Viewpoint character = highest emotional stake + highest action."
  - "Use iconic characters for mentors or villains to provide stability."
  - "A backslide must increase scope, not just reset progress."
DEPENDENCY_GRAPH:
  - "Redemption satisfaction -> [Earlier visibility of flaw's cost]"
  - "Humanization -> [Viewpoint access] + [Relatable motivations]"
DECISION_LOGIC:
  - if: "Main character feels less lovable than side characters"
    then: "Inject specific analytical flaws or high-stakes personal quirks."
  - if: "Setting feels static"
    then: "Treat setting as an iconic character with its own flaws or limitations."
```

## 4. Industry Extensions & Reputable Perspectives

### Executive Metadata & Thesis
* **System Intent:** Broaden the Sanderson-heavy core frameworks with industry-standard paradigms for deeper character architecture.
* **The Distilled Truth:** A character exists at the intersection of their sociology/physiology (Egri), the extreme pressure applied to them (McKee), and the lie they must unlearn (Weiland).
* **Contextual Bounds:** Applicable across all forms of narrative fiction, expanding beyond commercial SFF into general dramatic theory.

### The Bone Structure of Character (Lajos Egri)
* **System Intent:** To ensure characters are grounded in a coherent, causal reality.
* **The Three Dimensions:** 
  1. **Physiology:** Age, appearance, health, defining physical traits.
  2. **Sociology:** Class, occupation, education, home life, political/religious affiliations.
  3. **Psychology:** Temperament, complexes, abilities, moral standards, ambitions.
* **Application:** When a character's actions feel random, return to this bone structure. Their psychology is a direct result of their physiology and sociology.

### Character vs. Characterization (Robert McKee)
* **Characterization:** The observable traits—how the character looks, talks, acts in normal situations. (Similar to Sanderson's "Personality" veneer).
* **True Character:** Revealed *only* through choices made under pressure. The greater the pressure, the truer the revelation. 
* **Application:** If a character is boring, increase the plot pressure until they are forced to make a difficult choice that reveals their True Character, breaking past their Characterization.

### The MICE Quotient (Orson Scott Card)
* **System Intent:** Organizing narratives based on the primary driving force of the story.
* **Categories:**
  * **Milieu:** The story is driven by exploring a strange new world.
  * **Idea:** The story is driven by answering a question or solving a mystery.
  * **Character:** The story is driven by a character's internal transformation.
  * **Event:** The story is driven by restoring the status quo after an external disruption.
* **Application:** Identify which element is primary. If "Character" is the primary MICE element, the story *must* begin with the character's internal dissatisfaction and end when that role or dissatisfaction changes.

### The Lie the Character Believes (K.M. Weiland)
* **System Intent:** A structural anchor for character arcs.
* **The Core Mechanism:** The character begins the story believing a fundamental Lie about themselves or the world. The plot forces them to confront this Lie and learn the Truth.
* **Arc Types:**
  * **Positive Arc:** The character overcomes the Lie and embraces the Truth.
  * **Flat Arc (Iconic):** The character already knows the Truth and uses it to change the world around them.
  * **Negative Arc:** The character embraces a worse Lie, or learns the Truth but rejects it.

``` YAML
SOURCE_TOPIC: "Industry Extended Character Theory (Egri, McKee, Card, Weiland)"
CORE_MODELS: ["Egri 3D Bone Structure", "McKee True Character", "Card MICE Quotient", "Weiland Character Lie"]
CONFIDENCE_SCORE: 10
SEMANTIC_DOMAINS: [Psychology, Narrative Structure, Dramatic Pressure]
CORE_HEURISTICS:
  - "Physiology + Sociology = Psychology (Egri)."
  - "True character is choice under pressure (McKee)."
  - "Identify if the story is Milieu, Idea, Character, or Event driven (Card)."
  - "The Arc is the journey from Lie to Truth (Weiland)."
DEPENDENCY_GRAPH:
  - "Psychological Consistency -> [Solid Physiological and Sociological Foundation]"
  - "Reader Empathy -> [Witnessing difficult choices under pressure]"
DECISION_LOGIC:
  - if: "Character arc feels directionless"
    then: "Identify the specific Lie the character believes in Act I."
  - if: "Character feels one-dimensional"
    then: "Ensure they are forced to make a difficult choice that contradicts their surface Characterization."
```
