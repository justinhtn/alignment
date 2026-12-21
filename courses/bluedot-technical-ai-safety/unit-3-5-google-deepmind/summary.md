# 3.5 Option 3: Google DeepMind

https://bluedot.org/courses/technical-ai-safety/3/5

## In short

The Google DeepMind case study pairs the Frontier Safety Framework with the frontier safety part of one model card. The framework is detailed on thresholds and security levels and thin on who decides. It relies on safety cases, marginal risk and proportionality, and the text read contains no commitment to pause development.

## Key ideas

- Limits come in tiers. Critical Capability Levels mark where a model may pose heightened risk of severe harm without mitigations. Tracked Capability Levels are a newer, lower tier for significant but not severe harm. Alert thresholds sit just before each critical level.
- Domains: CBRN uplift, cyber uplift, harmful manipulation (labelled exploratory), and a combined ML R&D and misalignment domain covering stealth and situational awareness, R&D acceleration and R&D automation.
- Protections split into weight security, pegged to RAND security levels (level 2 plus for misuse thresholds, 3 for R&D acceleration, 4 for automation), and deployment mitigations. The framework notes that some of this only helps if the whole field adopts it.
- Recommended security can be adjusted if comparable public models are less secure.
- Evaluation centres on early warning evaluations before the first external deployment, with lighter checks on later checkpoints. For ML R&D the company may use evidence of its own research acceleration.
- Response: at a critical level, a safety case must argue the risk is reduced to an acceptable level, and a governance function signs off before deployment. What other public models can already do counts toward acceptable.
- Accountability is one short paragraph: an unnamed internal governance function, annual review, and an aim to share information with governments in some cases.
- On the model card, three thresholds are described as ones that cannot be ruled out: the biology part of CBRN, cyber, and stealth and situational awareness (14 of 15 challenges passed). In each case the company says mitigations bring the risk back down. The card does not describe the mitigations or safety cases and points to a separate report.

## Sources

- [Frontier Safety Framework](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/strengthening-our-frontier-safety-framework/frontier-safety-framework_3-1.pdf), Google DeepMind, version 3.1, 2026. Capability levels, security recommendations, the risk management process and governance (read in full).
- [Gemini 4 Argon Model Card: Frontier Safety Assessment](https://deepmind.google/models/model-cards/gemini-4-argon/), Google DeepMind, 2026. Threshold-by-threshold findings for one model (the card was read; the linked Safety and Security Report was not).
- The page has 1 exercise applying the five components to a chosen company and capability. No optional resources are listed.

## Questions to think about

- If a threshold cannot be ruled out and the supporting safety case is not in the public card, what can an outside reader actually assess?
- Marginal risk reasoning says a release adds little when similar models already exist. Where does that reasoning lead if every developer uses it?
- What would a named, accountable decision-maker add that an unnamed governance function does not?
