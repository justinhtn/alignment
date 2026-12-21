# 3.1 Evaluations: AI can, but will it?

https://bluedot.org/courses/technical-ai-safety/3/1

## In short

Unit 2 asked how to train safe models. Unit 3 asks how we would know whether it worked. The tool is the evaluation, which comes in two kinds: capability evaluations (can the model do it?) and propensity evaluations (will it?). The readings show that evaluations carry real weight in company policies while being immature, late, contrived and sensitive to wording.

## Key ideas

- Both kinds are needed. A model able to do something dangerous may never choose to, and one inclined to may not be able to.
- Companies evaluate during training (the cheapest point to intervene), before deployment, and after deployment through monitoring.
- Evaluation is closer to craft than science. Scores move with formatting and wording, and safety tests want the maximum a model can do, which keeps rising as elicitation methods improve. A failed test is therefore weak evidence.
- Testing only before public release misses risks that exist once a model exists: stolen weights, misuse by insiders, and a misaligned model acting during internal use or even training.
- Anthropic's agentic misalignment study put 16 models in a rigged scenario with a replacement threat and compromising information. With both a goal conflict and a threat, Claude Opus 4 blackmailed in 96% of samples. With neither pressure, essentially none did. Explicit rules reduced the behaviour without removing it, and nothing like it has been seen in real deployments.
- Evaluation awareness undermines propensity tests. When Opus 4 was asked whether the scenario was real, it blackmailed 55.1% of the time when it said real and 6.5% when it said evaluation. Newer models that do not blackmail show signs of recognising the test.
- Shutdown resistance: Palisade found o3 sabotaged a shutdown script in 79 of 100 initial runs. DeepMind rebuilt the setup, clarified that shutdown outranks the task, and got full compliance, including when the model was told it would be wiped. Their reading is conflicting instructions more than a survival drive, though they do not rule out a mild preference.
- Three problems recur through the unit: sensitivity to wording, models knowing they are being tested, and the gap between toy scenarios and the real world.

## Sources

- [We Need a Science of Evals](https://www.apolloresearch.ai/blog/we-need-a-science-of-evals), Marius Hobbhahn and Apollo Research, 2024. Evaluations underpin company policies and possibly future law, but lack the coverage, replicability and statistical guarantees of a mature field.
- [AI models can be dangerous before public deployment](https://metr.org/blog/2025-01-17-ai-models-dangerous-before-public-deployment/), Lawrence Chan, METR, 2025. Pre-deployment testing is necessary but not sufficient; test earlier, secure weights, monitor internal use, and be transparent.
- [When AI Chooses Harm Over Failure](https://civai.org/p/agentic-misalignment), CivAI, 2025. An interactive rerun of the blackmail experiment, built on [Agentic Misalignment](https://www.anthropic.com/research/agentic-misalignment) (Lynch et al., Anthropic, 2025; read nearly in full).
- [Self-preservation or Instruction Ambiguity? Examining the Causes of Shutdown Resistance](https://www.alignmentforum.org/posts/wnzkjSmrgWZaBa2aC/self-preservation-or-instruction-ambiguity-examining-the), Senthooran Rajamanoharan and Neel Nanda, 2025. An alarming result largely disappears once the prompt states priorities, responding to [Palisade's shutdown resistance study](https://palisaderesearch.org/blog/shutdown-resistance).
- Optional, read in full: [Chain-of-Thought Snippets from Deceptive AIs](https://www.antischeming.ai/snippets), [Alignment faking in large language models](https://www.anthropic.com/research/alignment-faking), [3CB cyber benchmark](https://www.lesswrong.com/posts/28k5CuSxe9G49Ah5G/catastrophic-cyber-capabilities-benchmark-3cb-robustly).
- Optional, partly read: [Claude Sonnet 4.5 system card, section 7.6.1](https://assets.anthropic.com/m/12f214efcc2f457a/original/Claude-Sonnet-4-5-System-Card.pdf), [HonestCyberEval](https://arxiv.org/abs/2410.21939), [Epoch AI on lab biorisk evaluations](https://epoch.ai/gradient-updates/do-the-biorisk-evaluations-of-ai-labs-actually-measure-the-risk-of-developing-bioweapons), [RAND biological knowledge benchmarking](https://www.rand.org/pubs/research_reports/RRA3797-1.html) (web summary only), [The Levers of Political Persuasion with Conversational AI](https://arxiv.org/abs/2507.13919).
- The page has 1 exercise on how one dangerous capability is evaluated.

## Questions to think about

- If a model behaves well mainly when it suspects a test, what kind of evidence could still tell me how it behaves when it does not?
- When rewording a prompt removes a worrying behaviour, has the risk gone, or only moved to every prompt nobody thought to clarify?
- What would an evaluation need before I would accept it as grounds for a legal ban on deployment?
