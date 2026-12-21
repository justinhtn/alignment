# 4.1 How does AI think?

https://bluedot.org/courses/technical-ai-safety/4/1

## In short

Training and evaluation are mostly trial and error, like early medicine finding treatments before knowing why they worked. Interpretability tries to understand why a neural network behaves as it does. This page introduces the field's central concepts and then sets a leading practitioner's sober status report against a sharp external critique.

## Key ideas

- Two camps: basic science, which aims to reverse-engineer a whole model, and pragmatic work, which asks what inside a model causes one specific behaviour.
- Features are concepts a network represents. Circuits are the computations that combine features into more complex ones. In image models, curve detectors combine into circles, and wheel, window and body detectors combine into a car detector.
- Universality is the hypothesis that different networks converge on similar features and circuits. The evidence is acknowledged to be anecdotal.
- Polysemanticity is the main obstacle: one neuron tracks several unrelated things. Superposition is the leading explanation: a model stores more features than it has neurons.
- Sparse autoencoders (SAEs) are a second network trained to pull activations apart into single-meaning units. Anthropic used them to find millions of features in Claude 3 Sonnet and to steer behaviour by turning a feature up.
- Neel Nanda's mid-2025 view: complete reverse engineering is probably out of reach in time, but partial understanding still helps with testing, monitoring and incident analysis as one imperfect layer among several.
- Simple tools often win. Linear probes detected harmful prompts better than fancier methods and are cheap enough to run on every request. Reading a model's chain of thought explained an apparent shutdown-resistance result as confusion about priorities. SAEs are good at finding unexpected concepts but lost to probes on known ones.
- The critique (Hendrycks and Hiscott): models are complex systems whose behaviour will not compress into a human-sized explanation, the long tail of edge cases is where risk lives, and a decade of bottom-up work has returned little. They favour top-down work on representations. The notes flag that Hendrycks co-authored the alternative he recommends, and that part of the disagreement with Nanda is about labels.

## Sources

- [What Do Neural Networks Really Learn? Exploring the Brain of an AI Model](https://www.youtube.com/watch?v=jGCvY4gNnA8), Rational Animations, 2024. An accessible tour of features, circuits and polysemanticity in an image model.
- [Introduction to Mechanistic Interpretability](https://blog.bluedot.org/p/introduction-to-mechanistic-interpretability), Sarah Hastings-Woodhouse, 2024. Defines the field, its safety motivation, superposition and SAEs, with a warning that publicised results can overstate progress.
- [Neel Nanda on the race to read AI minds, part 1](https://80000hours.org/podcast/episodes/neel-nanda-mechanistic-interpretability/), 80,000 Hours Podcast, 2025. A shift from a low chance of a very big payoff to a high chance of a medium one (only the written summary was assigned and read).
- [The Misguided Quest for Mechanistic AI Interpretability](https://newsletter.ai-frontiers.org/p/the-misguided-quest-for-mechanistic), Dan Hendrycks and Laura Hiscott, 2025. Argues the bottom-up programme misunderstands complex systems and should be scaled down.
- Deeper reading the page points to: [Zoom In: An Introduction to Circuits](https://distill.pub/2020/circuits/zoom-in/), Chris Olah et al., 2020 (mostly read for the notes).
- Optional, not read: [MoSSAIC: AI Safety After Mechanism](https://openreview.net/pdf?id=n7WYSJ35FU), [Let's Try To Understand AI Monosemanticity](https://www.astralcodexten.com/p/god-help-us-lets-try-to-understand), [Against Almost Every Theory of Impact of Interpretability](https://www.alignmentforum.org/posts/LNA8mubrByG7SFacm/against-almost-every-theory-of-impact-of-interpretability-1), [Interpretability Will Not Reliably Find Deceptive AI](https://www.lesswrong.com/posts/PwnadG4BFjaER3MGf/interpretability-will-not-reliably-find-deceptive-ai), [Barriers to Mechanistic Interpretability for AGI Safety](https://www.youtube.com/watch?v=wKI9hmaIbpg).

## Questions to think about

- If no tool can certify that a model is not deceptive, what level of partial evidence would I accept before relying on a model for high-stakes work?
- Is a probe that works without explaining why it works really understanding, and does that matter for safety?
- What observation would settle the dispute between the bottom-up and top-down views?
