# 2.2 Feeding AI 'good' data

https://bluedot.org/courses/technical-ai-safety/2/2

## In short

This page tests the appealing idea that a model trained only on good data will be safe. Filtering training data has three aims: keep dangerous knowledge out, avoid teaching harmful behaviour, and block data poisoning. The research shows real, measurable gains for narrow technical knowledge and equally clear limits, so filtering is one layer and not a solution.

## Key ideas

- Filtering is a process: collect less data, audit it with classifiers (plus human experts), decide what to remove or add, and reuse the labelled harmful set later to train refusals.
- Its distinctive strength is durability. Knowledge a model never learned is much harder to restore by fine-tuning than knowledge suppressed by refusal training or unlearning. This matters most for open-weight models, whose safeguards anyone can strip.
- Deep Ignorance: a cheap two-stage filter (keyword blocklist, then a classifier on escalated documents) added under 1% to training compute. Filtered models scored near chance on a biothreat proxy test with no notable loss of general ability, and resisted adversarial fine-tuning far better than post-training methods.
- Anthropic's experiment removed about a third of above-chance performance on a harmful CBRN test (accuracy from about 33.7% to 30.8%, with 25% being random guessing) at no significant cost elsewhere. Read precisely, two thirds of the above-chance knowledge remained.
- A classifier that looked best on synthetic test documents did not filter real data best.
- Limits: dual-use knowledge makes every threshold a trade-off; models may infer dangerous things from benign text; a filtered model can still relay harmful information handed to it in the prompt or by a search tool; fine-tuning combined with retrieval beat every defence tested.
- Filtering seems to work for specific facts, not for dispositions such as toxicity or willingness to comply with harmful requests.
- Poisoning: about 250 malicious documents were enough to backdoor models from 600 million to 13 billion parameters. The absolute count mattered, not the share of data. The authors caution that this was a simple, low-stakes backdoor and may not hold for larger models or more harmful behaviours.

## Sources

- [What is input data filtration in AI safety?](https://blog.bluedot.org/p/data-filtration), Sarah Hastings-Woodhouse, 2025. Describes the four stages and two core limits: we cannot predict what models learn from data, and filtering can hurt harmless performance.
- [Deep Ignorance: Filtering Pretraining Data Builds Tamper-Resistant Safeguards into Open-Weight LLMs](https://deepignorance.ai/), Kyle O'Brien, Stephen Casper et al., 2025. Filtering before training prevents proxy biothreat knowledge and is far more tamper-resistant than post-training safeguards, though it is not sufficient alone.
- [Enhancing Model Safety through Pretraining Data Filtering](https://alignment.anthropic.com/2025/pretraining-data-filtering/), Yanda Chen et al., 2025. A frontier lab compares six classifier designs and reports a modest, real reduction in harmful capability.
- [A small number of samples can poison LLMs of any size](https://www.anthropic.com/research/small-samples-poison), Souly et al., 2025. Backdoor success depends on a roughly constant number of poisoned documents, so bigger training sets do not make models safer from poisoning.
- The page has 2 exercises on the limits of input filtering. No optional resources are listed.

## Questions to think about

- Why might removing facts work while removing dispositions does not, and what does that suggest about where dispositions come from?
- If an attacker needs only a few hundred documents among billions, is filtering the right place to defend, or should the defence sit after training?
- How would I decide where to draw the line on dual-use biology, and who should make that call?
