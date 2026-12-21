# 3.2 How do AI companies test for safety?

https://bluedot.org/courses/technical-ai-safety/3/2

## In short

Every AI company says its models are safe. This page asks what each one means by that, and introduces a choose-one study of Anthropic, OpenAI, Google DeepMind or Meta on pages 3.3 to 3.6. It supplies the yardstick used on all four: METR's five components of a responsible scaling policy.

## Key ideas

- Three kinds of company document: risk management frameworks (standing commitments about when to pause or add safeguards), system or model cards (the evaluations run on one model), and red team reports.
- Companies differ in what they test, how hard, and whether outsiders are involved. The differences show where the gaps are.
- A responsible scaling policy says what capability level a developer can handle with current protections, and when it would be too dangerous to continue until protections improve. Protections must stay ahead of capabilities.
- The five components: limits (what observations show scaling is unsafe), protections, evaluation (catching early warnings), response (willingness to pause), and accountability (verification, outside critique, no rushed or opaque changes).
- METR presents such policies as a first step and practice for regulation, not a substitute for it. It names the race problem and proposes an escape clause that must be invoked openly.
- AI Lab Watch scored companies against what an ideal company would do. As of September 2025 the weighted totals were Anthropic 28%, Google DeepMind 20%, OpenAI 18% and Meta 5%. Scheming risk prevention was low for everyone, at 2% to 8%.
- That site stopped being maintained in September 2025, so its scores predate the 2026 documents on the next pages. Its author calls the numbers largely judgment calls.
- A published framework is not the same as good practice. The notes suggest response and accountability are where frameworks differ most.

## Sources

- [AI Lab Watch](https://ailabwatch.org/), Zach Stein-Perlman. A scorecard of company safety practice across seven weighted categories (home page only was read).
- [Responsible Scaling Policies](https://metr.org/blog/2023-09-26-rsp/), Beth Barnes, Hjalmar Wijk and Lawrence Chan, METR, 2023. Defines the idea, works through bioweapons and autonomous replication examples, and lists the five components.
- The page sets up 1 exercise, done on the company pages. No optional resources are listed.

## Questions to think about

- A policy that lets a developer keep scaling if rivals are reckless still claims to be a safety commitment. What keeps that clause from swallowing the rule?
- Of the five components, which could an outsider actually verify from public documents alone?
