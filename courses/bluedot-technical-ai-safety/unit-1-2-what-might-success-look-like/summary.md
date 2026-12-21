# 1.2 What might success look like?

https://bluedot.org/courses/technical-ai-safety/1/2

## In short

A short essay that sorts strategies for safe AI into three camps: build it slowly and safely, accept the race and push on the margin, or do not build it. The page admits this is a heavy simplification. Each camp implies a different view of which safety techniques are worth working on.

## Key ideas

- Camp 1 (slow and safe) treats AI like nuclear power or medicines: standards before deployment, and a preference for techniques with real guarantees such as interpretability and formal verification. It only works if nobody races ahead.
- Camp 2 (accept the race) assumes coordination to slow down is unrealistic. One version ships many imperfect safeguards quickly and shares them. The other aims to win a lead and use it for safety. Criticisms: leads erode, racing causes accidents, and it concentrates power in whoever is judged good.
- Camp 3 (do not build it) holds that sufficiently powerful AI cannot be controlled. Its hard problem is defining what stops, how capability is measured, and how a halt is enforced worldwide and for good, given that algorithmic progress continues even without new chips.
- Many people treat the camps as stages, for example pause, then controlled development.
- Two ideas from the readings worth keeping. Carlsmith's sweet spot: a zone where AI is capable enough to greatly help safety work but cannot yet disempower humanity, and where restraint buys the most. Aguirre's definition of AGI as the overlap of high autonomy, generality and intelligence.
- Shared ground noted across the readings: current alignment methods do not scale to superhuman systems, securing model weights matters, and some ability to hold back is needed. The authors differ on coordination, on trusting AI to help, and on acceptable risk.

## Sources

The page has no formal reading list. These are its eight links.

- [My recent lecture at Berkeley and a vision for a CERN for AI](https://milesbrundage.substack.com/p/my-recent-lecture-at-berkeley-and), Miles Brundage, 2024. One worked scenario for a pooled international civilian project that secures weights first, then agrees a safety plan, then scales and shares the results. (Read almost in full.)
- [Carefully Bootstrapped Alignment is organizationally hard](https://www.lesswrong.com/posts/thkAtqoQwN6DtaiGT/carefully-bootstrapped-alignment-is-organizationally-hard), Raemon, 2023. A sound technical plan still fails if the lab cannot actually pause, and building that culture took one health system about eight years.
- [Situational Awareness: Superalignment](https://situational-awareness.ai/superalignment/), Leopold Aschenbrenner, 2024. Align somewhat-superhuman systems with several empirical bets, then have them automate alignment research, with layered defences as margin. (Partly read.)
- [AI for AI safety](https://joecarlsmith.com/2025/03/14/ai-for-ai-safety/), Joe Carlsmith, 2025. Use AI labour so a safety feedback loop keeps pace with the capabilities loop, while taking seriously evaluation failures, sabotage and takeover-capable helpers.
- [What is def/acc anyway?](https://defacc.substack.com/p/what-is-defacc-anyway), Matt Clifford, 2024. A funder's pitch for speeding up defensive and empowering technology; it says little about technical alignment.
- [Keep the Future Human: executive summary](https://keepthefuturehuman.ai/essay/docs/executive-summary), Anthony Aguirre, 2025. Close the gates to autonomous general superhuman AI using compute accounting, compute caps, liability and tiered regulation, and build tool AI instead. (Summary only.)
- [Statement on Superintelligence](https://superintelligence-statement.org/), hosted with a Future of Life Institute contact. A conditional call to prohibit superintelligence until there is scientific consensus on safety and strong public buy-in; about 148,760 signatures when captured.
- [If Anyone Builds It, Everyone Dies](https://ifanyonebuildsit.com/), Eliezer Yudkowsky and Nate Soares, 2025. The absolute version: a global, enforced halt. Only the promotional site was read, and its account of later incidents is the authors' own and unchecked.

## Questions to think about

- Which single belief (about coordination, about alignment being solvable, about trusting AI helpers) would move me to a different camp if I changed my mind on it?
- What would a lab have to show me before I believed it could really stop?
