# 3.4 Option 2: OpenAI

https://bluedot.org/courses/technical-ai-safety/3/4

## In short

The OpenAI case study pairs the company's 2025 Preparedness Framework with the preparedness section of a 2026 system card. It is worth reading for the contrast: the framework says development halts at its top threshold until matching safeguards are specified, while the card describes a model judged to reach that threshold in cybersecurity and deployed with strengthened safeguards.

## Key ideas

- The framework covers severe harm only, defined as death or grave injury of thousands of people or hundreds of billions of dollars of damage.
- Limits: three tracked categories (biological and chemical, cybersecurity, AI self-improvement), each with a High level (significantly increases existing routes to severe harm) and a Critical level (a qualitatively new route). Persuasion was moved out of the framework.
- Protections at High are security controls plus misuse safeguards before external release. At Critical, safeguards are required during development.
- Evaluation combines automated tests with preset indicative thresholds and deeper expert work. Tests use a low-refusal model and the best scaffolds, and results are still treated as a lower bound.
- A marginal risk clause lets OpenAI lower its requirements if another developer releases a comparable system without safeguards, under stated conditions including saying so publicly.
- Accountability is mostly internal. A Safety Advisory Group recommends, leadership decides, and the Board can reverse a decision.
- The 2026 card's determinations: Critical for cybersecurity, High for biological and chemical on a precautionary basis, below High for AI self-improvement. The section read does not explain how the launch maps onto the 2025 halt wording.
- Cyber evidence as reported: 100% on one exploit benchmark, with contamination flagged, and expert-led tests in which the model found unknown vulnerabilities in a hardened browser and built a working exploit chain in 29 hours. An outside tester saw no successful attacks on fully hardened targets.
- Safeguards are layered (refusal training, activation and topical classifiers, monitoring of reasoning and actions, account enforcement, trusted access), with reported classifier recall of roughly 81% to 96%. The card also says the model is harder to monitor through its written reasoning than earlier ones.

## Sources

- [OpenAI's Preparedness Framework](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf), OpenAI, version 2, 2025. Tracked categories, High and Critical thresholds, required safeguards and decision-making (read almost in full).
- [GPT-6 Astra System Card, Section 10: Preparedness](https://deploymentsafety.openai.com/gpt-6-astra/preparedness), OpenAI, 2026. The evidence and safeguards behind one model's threshold determinations (section 10 and the overview read; several sections skimmed or not read, and figures were not visible).
- The page has 1 exercise applying the five components to a chosen company and capability. No optional resources are listed.

## Questions to think about

- When a framework's stated response and the company's later action appear to differ, what would count as an adequate public explanation?
- Counting refusals as successes gives a cautious capability estimate. What does it hide about the model with safeguards removed?
- If reading a model's reasoning is becoming less reliable, which of the listed safeguards still stand on their own?
