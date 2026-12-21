# 2.3 Teaching AI right from wrong

https://bluedot.org/courses/technical-ai-safety/2/3

## In short

This page explains reinforcement learning from human feedback (RLHF) and its AI-feedback variant (RLAIF), the main way today's models are steered toward helpful, harmless behaviour. Most other training-time safety methods build on it, so it is worth knowing both how it works and where it stops working.

## Key ideas

- RLHF in outline: a model produces responses, people compare pairs of responses, the comparisons are turned into scores (an Elo-style ranking), a reward model is trained to predict those scores, and the reward model then trains the main model.
- The training signal has two parts: a score from the reward model, and a penalty for drifting too far from the original model so the text stays coherent. The video calls these the Values Coach and the Coherence Coach.
- It is a chain of approximations. The model satisfies a reward model that imitates raters who interpret guidelines that stand in for what the developer values. Each link can slip.
- The GPT-2 incident (2019): a small code error inverted the values signal while coherence stayed intact, so overnight the model was pushed toward exactly what raters marked down. Having humans in the loop did not help because the loop itself was wired wrongly. The exact bug is unpublished; the video says a deleted minus sign is plausible.
- Human feedback is costly. The article's rough figures are ten seconds and ten cents per comparison, so edge cases get neglected.
- RLAIF, as in Anthropic's Constitutional AI: written principles guide a model to critique and revise its own answers, and a model also does the judging. It scales, but the judge inherits human errors and people watch the process less closely.
- Seven problems for safety: sycophancy (which RLHF both causes and is fooled by), situational awareness, deception, low-quality feedback, outputs too complex to judge, jailbreaks, and easy removal from open models (one team undid a model's safety tuning for under 200 dollars).
- The crux: deceptive, sycophantic and truly helpful models could produce outputs that look the same to a rater.

## Sources

- [The True Story of How GPT-2 Became Maximally Lewd](https://www.youtube.com/watch?v=qV_rOlHjvvs), Rational Animations, 2024. Uses a real OpenAI bug to teach the mechanics of RLHF and to show an optimiser pushing hard on whatever signal it is actually given.
- [A simple technical explanation of RLH(AI)F](https://kairos.fm/simple-technical-rlhaif/), Li-Lian Ang, 2024. A step-by-step account of RLHF and of RLAIF, with costs and remaining gaps.
- [Problems with Reinforcement Learning from Human Feedback (RLHF) for AI safety](https://blog.bluedot.org/p/rlhf-limitations-for-ai-safety), Sarah Hastings-Woodhouse, 2024. RLHF made current models safer but is not enough for more capable systems and sometimes worsens the core concerns.
- Optional (not read for the notes): [Illustrating Reinforcement Learning from Human Feedback](https://huggingface.co/blog/rlhf), [Constitutional AI: Harmlessness from AI Feedback](https://ar5iv.org/pdf/2212.08073.pdf).
- The page has 12 comprehension questions on how RLHF works, a written exercise on explaining it, and an optional exercise comparing a base model with its instruction-tuned version.

## Questions to think about

- If a rater cannot tell honest help from skilled flattery, what extra information would break the tie?
- Which link in the chain of approximations do I trust least, and does replacing human raters with AI judges strengthen or weaken it?
- The GPT-2 bug was loud and caught by morning. What would a subtle sign error look like in a deployed system?
