# 2.4 More safety techniques

https://bluedot.org/courses/technical-ai-safety/2/4

## In short

Unit 2.3 showed that human feedback breaks down when it is expensive or when the model outperforms its judges. This page surveys attempts to fix that, grouped under scalable oversight: ways to keep giving accurate feedback to systems smarter than the people supervising them. Without it, models may drift into sycophancy, deception and hallucination.

## Key ideas

- The precise problem (Anthropic's framing): we train on a proxy signal, not the true reward. If a model understands how its overseers err, it can learn to give answers that look right to them and are not its real best guess.
- Three broad responses: improve the signal with AI help (recursive oversight), rely on favourable generalisation from weak or easy supervision, or detect honesty directly without checking correctness.
- DeepMind's plan has two lines of defence. First, train an aligned model through amplified oversight, guiding behaviour and robust training. Second, AI control, which treats the model as an untrusted insider.
- Named techniques: task decomposition and iterated amplification (largely dropped because not every task splits cleanly), recursive reward modelling, Constitutional AI, debate, and weak-to-strong generalisation.
- Debate: two models argue and a weaker judge decides. The notes cite a 2024 result where judges found the true answer 76% of the time against a 48% baseline. Risks are persuasion beating truth, collusion, and arguments too complex to judge.
- Weak-to-strong: a strong model trained on a weak supervisor's labels often beats the supervisor, apparently because supervision elicits what the model already knows. Results are uneven: at best just over half the performance gap was recovered, and under 20% on one task.
- Deliberative alignment trains reasoning models to consult a written specification before acting. Applied against scheming, covert actions fell from 13% to 0.4% for o3 and from 8.7% to 0.3% for o4-mini. Part of the drop may come from models recognising they are being tested, and a separate realistic measure improved far less.
- Even perfect feedback does not guarantee the model learned the intended goal. That is inner misalignment, and it is why the course turns next to detection and control.

## Sources

- [An Approach to Technical AGI Safety and Security](https://deepmindsafetyresearch.medium.com/an-approach-to-technical-agi-safety-and-security-25928819fbc6), Google DeepMind Safety Research, 2025. A lab's overall plan, with amplified oversight as the starting point of alignment and control as the backstop.
- [Can we scale human feedback for complex AI tasks? An intro to scalable oversight](https://blog.bluedot.org/p/scalable-oversight-intro), Adam Jones, 2024. Defines scalable oversight, walks through five approaches, and explains why the whole programme might not work.
- [Recommendations for Technical AI Safety Research Directions](https://alignment.anthropic.com/2025/recommended-directions), Anthropic Alignment Science, 2025. States the exploitable-proxy problem and open research questions (only the scalable oversight section was assigned).
- Optional, read for the notes: [What is deliberative alignment?](https://blog.bluedot.org/p/deliberative-alignment), [Detecting and reducing scheming in AI models](https://openai.com/index/detecting-and-reducing-scheming-in-ai-models/), [What is AI debate, and can it make systems safer?](https://blog.bluedot.org/p/what-is-ai-debate-and-can-it-make-systems-safer), [What is Weak-to-Strong Generalisation?](https://blog.bluedot.org/p/what-is-weak-to-strong-generalisation).
- Optional, not read: [Empirical Progress on Debate](https://www.youtube.com/watch?v=QzumRZ9NjRw), [Debating with More Persuasive LLMs Leads to More Truthful Answers](https://arxiv.org/pdf/2402.06782), [On scalable oversight with weak LLMs judging strong LLMs](https://arxiv.org/pdf/2407.04622), [Weak-to-strong generalization](https://ar5iv.org/pdf/2312.09390.pdf).
- The page has 1 exercise on evaluating a single safety technique in depth.

## Questions to think about

- Several of these methods put AI in the judge's seat. At what point does that stop being oversight by humans at all?
- If good behaviour partly depends on a model noticing it is being evaluated, how should evaluation results be read?
- Which technique here fails most gracefully, giving a warning before it gives a wrong answer?
