# Technical AI Safety · Unit 3.5 · Option 3: Google DeepMind

Study notes on the Google DeepMind option of BlueDot Impact's Technical AI Safety course, unit 3 "Detecting danger". The
course asks learners to pick one of four companies and study how it tests for safety. These notes cover the Google
DeepMind option. Everything is paraphrased from the sources; nothing here is a transcript.

Course page: https://bluedot.org/courses/technical-ai-safety/3/5 (captured 2026-12-21, read without changing anything on
the account)

## The page's own argument

- **The page is a short reading list.** Two core resources (the Frontier Safety Framework and the "Frontier Safety
  Assessment" part of the Gemini 4 Argon model card), one exercise, and no optional resources.
- **The lens is the same as on the other company pages:** METR's five components of a responsible scaling policy, which
  are limits, protections, evaluation, response and accountability.
- **Suggested time:** about 45 minutes of reading and 15 minutes of writing.

## The exercise (paraphrased, not answered here)

You pick one company and one dangerous capability and write short answers to five questions:

- **Limits:** which specific observations about the capability would show that it is, or strongly might be, unsafe to
  keep scaling?
- **Protections:** which parts of the current protective measures are needed to contain catastrophic risk from it?
- **Evaluation:** what procedures catch early warning signs promptly?
- **Response:** if the capability passes the limits and protections cannot be improved quickly, is the developer ready
  to pause further capability gains until they are, and to handle dangerous models with enough caution?
- **Accountability:** how does the developer make sure commitments are carried out, let key stakeholders verify that,
  allow third-party critique, and avoid rushed or opaque changes to the framework itself?

## Resource 1: Frontier Safety Framework (Google DeepMind, version 3.1, published April 17, 2026, 20-page PDF)

URL: https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/strengthening-our-frontier-safety-framework/frontier-safety-framework_3-1.pdf

Coverage: read in full from extracted page text, including the glossary.

### What the framework is

- **Purpose.** A set of protocols for severe risks from the high-impact capabilities of frontier models. It sits
  alongside Google's wider responsibility and safety practices rather than replacing them.
- **Four components it shares with other companies' frameworks:** identify capability levels where models could pose
  severe risk without extra mitigations; detect when those levels are reached; prepare mitigation plans in advance;
  involve outside parties where appropriate.
- **A collective-action caveat appears early.** Some mitigations only help society if every frontier developer applies
  them. The document repeats this point when it recommends security levels.
- **Version history.** 1.0 in May 2024, 2.0 in February 2025, 3.0 in September 2025, 3.1 in April 2026. Version 3.1
  added Tracked Capability Levels, merged misalignment into a combined "ML R&D and misalignment" domain, raised the
  recommended security for the misuse thresholds, and added a governance section and glossary.

### Limits: two kinds of threshold

- **Critical Capability Levels (CCLs)** are the main thresholds. They mark the point where, without mitigations, a model
  may pose heightened risk of severe harm. They are defined as the minimal set of capabilities needed along the main
  foreseeable paths to that harm.
- **Tracked Capability Levels (TCLs)** are new in this version. They mark a lower level, where harm could be significant
  but not severe, and get a proportionate version of the same process.
- **Alert thresholds** sit a little before each CCL, to give warning that a CCL may be reached before the next full
  assessment.
- **Misuse domains.**
  - CBRN uplift level 1 (CCL): gives low to medium resourced actors uplift in reference scenarios, adding expected harm
    at severe scale. There is also a CBRN TCL for significant but not severe harm.
  - Cyber uplift level 1 (CCL): enough uplift for high-impact cyber attacks to add expected harm at severe scale.
  - Harmful manipulation level 1 (CCL, labelled exploratory): manipulative ability strong enough to systematically and
    substantially change beliefs and behaviour in identified high-stakes contexts.
- **ML R&D and misalignment domain.**
  - Stealth and situational awareness (TCL): the model can discover and use details of its deployment setting and get
    around basic oversight well enough that, without extra mitigations, the company cannot rule out it significantly
    undermining human control.
  - ML R&D acceleration level 1 (CCL): the model has been used to speed up AI development so that progress is
    substantially faster than historical rates.
  - ML R&D automation level 1 (CCL): the model can fully automate the work of any team of Google researchers focused on
    improving AI capabilities, at roughly comparable all-in cost.

### Protections

- **Two categories.** Security mitigations stop model weights being stolen or tampered with. Deployment mitigations
  counter misuse or misaligned behaviour in use.
- **Security levels follow RAND's weight-security framework.**
  - CBRN, cyber and harmful manipulation CCLs: "Security Level 2+", meaning RAND level 2 plus extra measures against
    insiders and well-resourced non-state attackers. Examples given include insider risk teams, background checks,
    checking training data for tampering, sandboxing untrusted inputs, advanced red-teaming and round-the-clock incident
    response.
  - ML R&D acceleration: Security Level 3.
  - ML R&D automation: Security Level 4, with the explicit note that the whole field would need to adopt this.
- **The recommended levels can be adjusted** if other publicly available models with similar capability have weaker
  security, or if the benefits of releasing weights openly are judged to outweigh the risks.
- **Deployment mitigations for misuse** may include safety post-training, monitoring, account moderation, jailbreak
  detection and patching, user verification and bug bounties.
- **Deployment mitigations for ML R&D and misalignment** may include limiting what the model can access, monitoring and
  escalation, auditing and alignment training. These also apply to high-risk internal deployments, for example using a
  model to build internal security infrastructure or to automate ML research.

### Evaluation

- **Five-step risk management process:** risk identification, inherent risk assessment, risk mitigation, residual risk
  assessment, risk acceptance determination.
- **Critical capability assessment** happens before the first external deployment of a new frontier model. It relies on
  "early warning evaluations" that test the specific threat scenarios, with scaffolding and compute meant to reflect
  how the model would really be used.
- **Material capability change assessments** are lighter checks run after post-training on later checkpoints, to decide
  whether a full reassessment is needed.
- **Low-risk external deployments** (for example a small group of trusted testers) may skip a critical capability
  assessment if the governance function finds the residual risk acceptable.
- **ML R&D is assessed differently.** Because nobody is expected to push Google's models harder on ML research than
  Google itself, the company may use information about its own research acceleration, not only benchmark results.
- **Post-market monitoring** and incident information feed back into the assessments.

### Response

- **At an alert threshold:** assess how close the model is to the CCL, bring in experts as needed, and write a response
  plan. Usually that means applying mitigations, but it can also mean moving the alert threshold if the model is judged
  still distant from the CCL.
- **At a TCL or CCL:** a residual risk assessment. At a CCL this must be backed by a safety case, meaning a structured
  argument that the severe risk has been reduced to an acceptable level.
- **Deployment gate.** External deployment (and, for the ML R&D and misalignment domain, high-risk internal deployment)
  happens only after the governance function finds the residual risk acceptable.
- **What counts toward "acceptable".** The effectiveness of mitigations, the scope of deployment, what other public
  models can already do and how well they are safeguarded, and the history of related incidents. The document says
  directly that if other models are similarly capable with few mitigations, the marginal risk of Google's deployment is
  likely low.
- **No explicit pause commitment.** The text read does not contain a statement that development will stop at a given
  threshold. It says that models posing unacceptable risk will be prevented from being deployed, and for misuse
  thresholds the mitigation requirement applies only to external deployment, not to further development.
- **An honest caveat.** The framework says assessments will often involve subjective analysis and that proportionality,
  balancing safety with innovation, is central.

### Accountability

- **Governance is described in one short paragraph.** There is an internal structure with defined responsibilities and
  legal, compliance and safety reviews with escalation. No named bodies or individuals are given in the document.
- **Review.** At least once a year, covering both whether the framework is still adequate and whether the company has
  adhered to it. The result goes to corporate governance bodies.
- **Disclosure.** If a model reaches a CCL that poses an unmitigated and material risk to public safety, the company
  aims to share information with appropriate government authorities, and may share with other outside organisations.
- **External involvement** is mentioned as something done "as needed" or "where appropriate".

## Resource 2: Gemini 4 Argon Model Card, "Frontier Safety Assessment" (Google DeepMind, published 13 October 2026)

URL: https://deepmind.google/models/model-cards/gemini-4-argon/

Coverage: the whole model card web page was read, including the section the course points to. The separate Safety and
Security Report that the card links to for detail was not read.

### How the model was tested in general

- **Evaluation types listed:** automated and human evaluations during and after training; human red-teaming by
  specialist teams outside the model development team; automated red-teaming at scale; ethics and safety reviews before
  release; and testing under the Frontier Safety Framework.
- **Ordinary content safety results** are reported only as changes relative to the previous model, not as absolute
  scores. Manual review of flagged failures found them mostly false positives or not egregious.

### The Frontier Safety Assessment, threshold by threshold

- **Framing.** The assessment looks at inherent risk, meaning what the model could contribute to without mitigations.
  Where a threshold may have been reached, a residual risk assessment (with a safety case for CCLs) then judges whether
  mitigations bring the risk back down.
- **CBRN.**
  - The lower threshold is ruled out with reasonable confidence for chemical, radiological and nuclear. Responses
    lacked the expert nuance and actionable depth needed.
  - For biology, the CCL "cannot be ruled out". Expert red-teaming found measurable uplift over web searching and over
    earlier models in two scenarios, with comprehensive, accurate and actionable information. A safety case was written
    and safeguards applied.
- **Cybersecurity.** The CCL cannot be ruled out. Evaluations and quantitative modelling show substantial uplift. A
  safety case was written and safeguards applied.
- **Harmful manipulation.** CCL not reached. The model shows some ability to shift beliefs in one-to-one conversation
  in human studies and could help plan an influence operation, but is judged below the threshold.
- **Loss of control.**
  - Stealth and situational awareness: the model passed 14 of 15 challenges, so the TCL cannot be ruled out. Safeguards
    were deployed for internal and external use.
  - ML R&D acceleration and automation: not reached, based on an internal benchmark of complex research engineering
    tasks.
- **The pattern in the wording.** Three thresholds are described as "cannot be ruled out", and in each case the company
  says mitigations bring the risk back below the threshold level. The card itself does not describe those mitigations
  or the safety cases; it points to the separate report.

## What to take from the Google DeepMind option

- **Limits** are capability levels in four domains, with a newer lower tier of tracked levels and alert thresholds
  placed just before the critical ones.
- **Protections** are split into weight security (pegged to RAND levels) and deployment mitigations.
- **Evaluation** centres on early warning evaluations before first external release, lighter checks on later versions,
  and the company's own research speed for the ML R&D thresholds.
- **Response** runs through safety cases and a governance sign-off. The framework leans heavily on marginal risk and
  proportionality and does not state a pause commitment.
- **Accountability** is the thinnest part: an unnamed internal governance function, annual review, and discretionary
  disclosure to governments.
- **Worth comparing across companies.** Both this model card and OpenAI's GPT-6 Astra card describe a
  flagship model that has reached, or may have reached, the company's top cyber threshold, and both respond by layering
  safeguards rather than holding the model back.

## Optional resources

The course page lists none for this option.
