# Technical AI Safety · Unit 5.3 · Break the kill chain

Study notes on BlueDot Impact's course page and the exercise template it links, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/5/3 (captured 2026-12-21, about 50 min, all exercises).

This page has no readings or videos. It is a three-part written exercise that builds on the threat scenario sentence
from Unit 5.2. The notes below describe what the exercises ask and how the template is structured. They do not
answer the exercises.

## The page's own argument

- A **threat scenario** says what might happen: an actor with some capability and motive attacks an asset by some
  pathway to reach an objective (the one-sentence pattern from Unit 5.2).
- A **kill chain** says how it would unfold in practice. It breaks the scenario into stages of execution and follows
  the attacker step by step. The page gives the classic security stages as an example: reconnaissance, delivery,
  exploitation, persistence, and action on objectives.
- The reason to do this is to find **choke points**: places where defenders can step in. An attack that needs every
  link in a chain fails if any one link is broken, so laying the links out shows where a defence gets the most
  leverage.

## Exercise 1: Step-by-step breakdown

Take the scenario you wrote in Unit 5.2 and work through the kill chain template (next section), stage by stage.

## Exercise 2: Capabilities required for harm

List three to five specific technical capabilities or behaviours the threat depends on, stated concretely as things
an AI would have to be able to do. The page's examples of the kind of item it means:

- Self-replication.
- Keeping a goal consistent across many instances.
- Long-term planning and coordination.
- Acquiring resources such as compute and money.
- Knowledge of bioweapons and how to synthesise them.

## Exercise 3: Building defences

- Pick the single most important capability or behaviour from the list. The test: if only this one were prevented,
  would the whole threat fall apart?
- Then, drawing on the whole course, work out three things for that capability:
  1. **Prevent**: how to stop the model acquiring it during training (the Unit 2 material on training safer models).
  2. **Detect**: how to find out whether the model has it or is using it (the Unit 3 evaluations material and the
     Unit 4 interpretability material).
  3. **Constrain**: how to stop the model using it for dangerous actions even if it has it (this unit's material on
     AI control and input/output filtering).
- This prevent, detect, constrain structure is the course's summary of defence in depth: each layer is assumed to be
  fallible, so each important capability should be covered by more than one.

## The kill chain template (BlueDot, Notion page)

https://bluedot-impact.notion.site/kill-chain

The template is a fill-in-the-blanks outline with seven phases. The page was slow to load and the text I could read
stopped part-way through Phase 7, so that phase may have further prompts I did not see.

**Phase 1: Capability emergence.** What new AI ability makes the attack possible at all?

- The required capability. The template's examples: superhuman persuasion, discovering novel exploits, protein
  design.
- The current gap: how far today's systems are from it.
- Early warning signs: what we would observe first if the capability were emerging.

**Phase 2: Access and weaponisation.** How the attacker gets hold of the capability and prepares it.

- Access method. Options offered: an open-source model, jailbreaking an API, an internal deployment, or stolen
  weights.
- Preparation steps. Examples: fine-tuning, connecting tools, accumulating resources.
- Time needed: hours, days or months.

**Phase 3: Initial breach.** The first domino, meaning the first foothold or incident.

- Entry point: the specific system or person that is compromised.
- Method: how the AI carries out the first strike.
- Likelihood of detection: would anyone notice at this stage?

**Phase 4: Escalation cascade.** How early success compounds.

- Propagation mechanism: how it spreads or scales.
- Failed safeguards: name three defences that ought to work but do not.
- Point of no return: when it can no longer be stopped.

**Phase 5: Societal breakdown.** What fails at the human and institutional level.

- Collapse of trust: which institutions lose credibility.
- Coordination failure: why the authorities cannot respond effectively.
- Public reaction: panic, denial or paralysis.

**Phase 6: Catastrophic outcome.** The template asks you to make this concrete and felt: what people see,
experience and lose.

- First 24 hours: the headlines and what hospitals are reporting.
- First week: which services fail and what the head of state says.
- Irreversible damage: deaths, economic loss, and what never recovers.

**Phase 7: Identify choke points.** The only prompt I could read asks when we could notice, that is, what the
detection window is.

## How the pieces of Unit 5 fit together

- Unit 5.1 supplies the last-line defences: control protocols (trusted and untrusted monitoring, human approval, task
  decomposition) and input/output filters such as constitutional classifiers.
- Unit 5.2 supplies the threats: AI-enabled coups, gradual disempowerment, engineered pandemics, and infrastructure
  cyberattacks. Its readings already hint at choke points, for example DNA synthesis screening between digital design
  and physical production in the pandemic case, auditing for secret loyalties and multiple military AI suppliers in
  the coup case, and the long dwell time attackers need inside networks in the infrastructure case.
- Unit 5.3 asks the learner to connect the two: lay one threat out as a chain, name the capability it most depends
  on, and say how training, detection and constraint could each break the chain at that point.

## Optional resources

None are listed on this page.
