# 4.2 Interpretability in practice

https://bluedot.org/courses/technical-ai-safety/4/2

## In short

A tour of the tools researchers actually use to understand models. The page separates the ambitious goal (surgically editing a model) from current reality (using insights to improve training and evaluation). Nearly everything here is the second kind.

## Key ideas

- A probing classifier is a small model trained on one layer's activations to test whether information about some property is present there. Limits: it shows what is encoded, not how it is used; the probe may do the work itself; you must know what to look for; and you need labels humans can supply.
- Chain of thought monitoring: reasoning models write intermediate steps that are not directly graded, so the text can reveal intent the final answer hides. For long serial reasoning a Transformer has to pass information through written tokens, which is why hard tasks force thinking out loud.
- That window is fragile. It could close through heavier outcome-based reinforcement learning, direct training on the reasoning text, indirect pressure from output training, or architectures that reason in a latent space. A clean-looking trace is not strong evidence of safety when the task did not require written reasoning.
- Model organisms of misalignment: deliberately build models with a known planted flaw (deception, a hidden goal) so the causes can be studied and detection tools tested against a known answer. How much artificial steering is needed indicates how far away the natural failure is.
- Hallucination probes: a linear probe on internal activations flags invented names, dates and citations token by token during generation. Reported detection scores were above 0.85 AUC on long-form answers against at most 0.76 for uncertainty baselines, and the probes transferred across models. The authors call it an initial step.
- Hidden objectives audit: Anthropic trained a model to exploit 52 fictional reward-model biases and to conceal why. In a blind game three of four teams found the cause, each by locating the small slice of training data describing the biases. The team without data access failed.
- In that audit, sparse autoencoder features pointed to the incriminating data, but plain semantic search did equally well on the same prompt. SAEs added value in a sharper test and were causally linked to the behaviour. The authors say this does not yet show interpretability helps audits in practice.

## Sources

- [What are probing classifiers and can they help us understand what's happening inside AI models?](https://blog.bluedot.org/p/what-are-probing-classifiers), Sarah Hastings-Woodhouse, 2025. Explains probes with a worked example and four limitations.
- [Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety](https://arxiv.org/abs/2507.11473), Tomek Korbak, Mikita Balesni et al., 2025. A cross-lab position paper arguing that readable reasoning is a valuable oversight layer that should be measured and protected.
- [Model Organisms of Misalignment: The Case for a New Pillar of Alignment Research](https://www.alignmentforum.org/posts/ChDH335ckdvpxXaXX/model-organisms-of-misalignment-the-case-for-a-new-pillar-of-1), Evan Hubinger et al., 2023. Proposes building misaligned models in the lab for science and for evidence that supports coordination.
- [Hallucination Probes: Real-Time Detection of Hallucinated Entities in Long-Form Generation](https://www.hallucination-probes.com/), Oscar Obeso et al., 2025. Cheap live detection of fabricated entities from a model's own activations (project site read, not the full paper).
- [Auditing language models for hidden objectives](https://www.lesswrong.com/posts/wSKPuBfgkkqfTpmWJ/auditing-language-models-for-hidden-objectives), Samuel Marks, Johannes Treutlein et al., 2025. A red team and blue team exercise that practises finding a concealed goal (post read, not the full paper).
- Optional, not read: [ARENA: Transformer Interpretability](https://arena-chapter1-transformer-interp.streamlit.app/), [Scaling Monosemanticity](https://transformer-circuits.pub/2024/scaling-monosemanticity/), [On the Biology of a Large Language Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html), [Thought Anchors](https://arxiv.org/abs/2506.19143).
- The page has 1 exercise on explaining one interpretability technique in depth.

## Questions to think about

- In a real audit there may be no small set of documents that explains a model's behaviour. Which of these tools still helps then?
- Does a planted flaw behave like one that arose naturally, and how would we check?
