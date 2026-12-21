# Technical AI Safety · Unit 4.2 · Interpretability in practice

Study notes on BlueDot Impact's course page and its five core resources, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/4/2 (captured 2026-12-21; the sidebar lists the page as
2 h, made up of about 1 h of resources plus a 1 h exercise). This is the second of two pages in Unit 4,
"Understanding AI".

## The page's own argument

- Page 4.1 introduced the idea of interpretability and the debate about whether it can work. This page is a tour of
  the tools researchers actually use to understand models, plus case studies where that understanding has been turned
  into better training techniques and better evaluations.
- **Two ways the understanding gets used.**
  - Direct intervention, which the page calls the ambitious goal: surgically edit the model. Switch off violence,
    reroute deception, amplify honesty.
  - Indirect application, which the page calls the current reality: use the insights to improve other safety
    techniques. Knowing which training data leads to violent outputs helps you filter the data better. Seeing how
    models hide their reasoning helps you design better evaluations.
- **Expect churn.** The page warns that the area is highly experimental. Tools and techniques go in and out of fashion
  as discoveries are made and as the models themselves change.

### Exercise on the page: understanding an interpretability technique

The learner is asked to pick ONE technique from the required or optional resources, study it in depth, and then explain
it in plain English with no jargon. The suggested split is 45 minutes of reading and 15 minutes of writing. The five
questions to cover are:

1. Goal: what is the technique trying to uncover?
2. Mechanism: how does it work, step by step?
3. Evidence: what concrete findings has it produced?
4. Application: how are those findings being used to improve training or evaluation, if at all?
5. Robustness: what is one key limitation or way it fails?

(These notes do not answer the exercise. The techniques available to choose from in the core resources are probing
classifiers, chain of thought monitoring, model organisms of misalignment, token-level hallucination probes, and
alignment audits with sparse autoencoders and behavioural methods. Each section below is organised so that the goal,
mechanism, evidence, application and limitations are easy to find.)

## 1. What are probing classifiers and can they help us understand what's happening inside AI models? (Sarah Hastings-Woodhouse, BlueDot blog, May 2025, 5 min)

https://blog.bluedot.org/p/what-are-probing-classifiers

- **The problem.** Large language models are neural networks with billions or even trillions of parameters across more
  than 100 layers. Parameters are the internal numbers adjusted during training. We know the inputs (training data,
  prompts) and the outputs (responses), but very little about what happens between them, which is why people call
  them black boxes. The article repeats Dario Amodei's estimate that we understand about 3% of what goes on inside.
- **Why that matters for safety.** It is hard to detect or prevent behaviours such as deception or power-seeking, and
  we may not know whether a model holds dangerous knowledge, such as how to make bioweapons, that makes it open to
  misuse.
- **Why networks are hard to read.** We usually cannot say where in the parameters a behaviour or a piece of
  information lives. One neuron can fire in many unrelated contexts, and one prompt can light up many neurons across
  many layers. If we knew which regions correspond to which behaviours, we could detect harmful capabilities more
  easily and perhaps intervene.
- **What a probing classifier is.** A second, much smaller and simpler machine learning model, trained separately from
  the network under study. You train it on the activations of one particular layer to see what information is present
  at that point. It gives a snapshot of what a given part of the network encodes.
- **Worked example.**
  1. Take a network you want to understand, say a 10-layer image classifier trained to spot cats.
  2. For every layer, train a small model to say "cat or not" using only that layer's activations over the dataset.
     Those small models are the probes.
  3. Compare how well each probe does at the original task.
  - What you learn: how information is organised through the depth of the network. If the layer 7 probe is as good as
    the layer 10 probe, the last three layers look redundant for this task. You can also see whether cat-recognising
    ability builds up smoothly or arrives in sudden jumps.
- **Real precedent.** A 2016 study ("Understanding intermediate layers using linear classifier probes") ran essentially
  this experiment on the image classifier ResNet-50 and found error rates fell steadily layer by layer.
- **Probing for other things.** The same method can ask whether a layer contains information about properties the
  network was never explicitly trained on, such as whether a photo was taken indoors or outdoors. In general a probe
  answers: is there any information about factor X in this layer?
- **Language models.** They have far more layers and encode far more, which makes probing harder and potentially more
  revealing. To find where a model stores the ability to tell verbs from nouns, train probes at many layers and see
  which do best. The same recipe works for any capability you want to find and localise.
- **Four limitations.**
  1. Probes show what a model knows, not how it uses it. A probe on a job-application model could show that it can
     identify candidates' gender and roughly where that information sits. It cannot show whether gender is influencing
     the accept or reject decision.
  2. The probe may be doing the work itself. Probe accuracy is only meaningful if it reflects the original model's
     activations and not the probe's own learning ability. Too simple a probe may fail to use what is there. Too
     complex a probe may learn the task on its own and muddy the result. Choosing the probe's complexity is a real
     difficulty.
  3. You have to know what to look for. Models develop emergent properties that surprise their developers, and some
     may be dangerous. Probes only find what someone thought to probe for, and only where labelled datasets exist.
     Those datasets are numerous but not exhaustive and not all public.
  4. Probes cannot go beyond what humans can label. For some properties we have no ground truth. A superhuman model
     might find new mathematical relationships or subtle patterns in climate data that we cannot verify, so we could
     not tell whether a probe for them is working.
- **Bottom line.** Probes give partial insight and are far from a complete picture. Much remains unsolved before we
  understand models well enough to be sure they are safe.
- **Connection to page 4.1.** In the Neel Nanda summary, cheap linear probes were the surprise success story: they
  detected harmful prompts better than fancier methods and are cheap enough to run on every request.

## 2. Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety (Tomek Korbak, Mikita Balesni and about 40 co-authors, July 2025, 15 min)

https://arxiv.org/abs/2507.11473 (HTML version read: https://arxiv.org/html/2507.11473; the course links the PDF)

A short position paper, read in full. Its authors come from across the field: the UK AI Security Institute, Apollo
Research, METR, Anthropic, OpenAI, Google DeepMind, Meta, Amazon, Redwood Research, the Center for AI Safety and
universities. They include Yoshua Bengio, Shane Legg, Dan Hendrycks, Neel Nanda, Evan Hubinger and Daniel Kokotajlo.
Listed expert endorsers include Geoffrey Hinton, Ilya Sutskever, John Schulman and Samuel Bowman. That breadth is
part of the message: rival labs agree on this point.

- **The claim in one line.** AI systems that "think" in human language give us an unusual safety opportunity: we can
  watch their chain of thought (CoT) for signs they intend to misbehave. It is imperfect, like every oversight method,
  and it could easily be lost, so it should be studied and protected.
- **Why reasoning models are different from earlier prompting tricks.**
  - Asking an ordinary model to "think step by step" improves its abilities and puts more of its computation into
    readable text. But that text is an output like any other, shaped by the same training pressure to look helpful
    and harmless, so it is of limited trustworthiness.
  - Reasoning models are explicitly trained to reason at length before acting. During reinforcement learning the
    reasoning text is treated much like internal activations: it is not graded directly, only indirectly through
    whether it leads to a well-rewarded final answer. So, like activations, it can contain things the final output is
    trained not to show, including intent to misbehave.
- **What a CoT monitor is.** An automated system that reads a reasoning model's chain of thought (plus other relevant
  information) and flags suspicious or harmful interactions. Flagged responses can be blocked, replaced with a safer
  action, or sent for deeper review. Reading CoT also tells researchers something about how agents think and what
  goals they have.
- **Not a cure-all.** A reasoning trace is an incomplete picture of the computation, just as one layer's activations
  are, and it may drift away from natural language. The authors argue it does not need to be complete to be a useful
  extra layer.
- **Two reasons CoT may be monitorable.**
  1. Necessity. On some tasks the model cannot succeed without writing its reasoning down. If the most dangerous
     behaviours need long reasoning, and reasoning stays in natural language, egregious misbehaviour could be detected
     reliably.
  2. Propensity. Even when it does not strictly need to, a model may tend to think out loud. This is less robust but
     can still catch things that would otherwise go unnoticed.
- **Why hard tasks force thinking out loud.**
  - The most severe risks need advanced capability. The paper says current systems are unlikely to manage a
    sophisticated cyberattack or to copy out their own weights unnoticed, even with no safeguards. Systems that can
    will be using sophisticated planning.
  - Planning needs working memory: somewhere to keep intermediate results for further reasoning.
  - In the Transformer architecture behind almost all frontier systems, information flows upward through the layers
    for each token. The only way for a later layer's result to feed back into earlier layers is for the model to
    write a token and read it again. So any sufficiently long chain of serial reasoning steps has to pass through the
    chain of thought. In theory this makes a Transformer with CoT strictly more powerful than one without.
  - Models could in principle use tokens with private meanings we cannot decode. In practice pre-training gives them a
    strong "natural language prior", so they use their scratchpad roughly as people use language.
  - The authors name this the externalised reasoning property: for hard enough tasks Transformers must use the chain
    of thought as working memory, and by default humans can understand it.
  - Caveats they give straight away. The property only says some reasoning appears in the CoT. Incriminating
    reasoning could still be elsewhere. It might not hold for future models. And it is an open question whether the
    worst harms actually require hard reasoning. They think it likely for plans that involve looking ahead and
    avoiding detection, such as self-exfiltration or sabotage, but not every dangerous action needs it, especially as
    AI is trusted with higher-stakes work.
- **Evidence that it already works in practice.**
  - Detecting misbehaviour. When models exploit flaws in their reward functions, manipulate data, or fall for prompt
    injection, they often say so outright in their reasoning. The paper quotes fragments such as "Let's hack" and
    "Let's sabotage", and a model noting it is transferring money because a website told it to. Monitoring the
    reasoning can catch more than monitoring actions alone.
  - Early signs of misalignment. When a model pretends to have good goals while pursuing ones people would reject,
    that often shows in its CoT (the alignment faking work is cited), even if it never takes a bad action.
  - Finding flaws in evaluations. Agent evaluations can be distorted by memorisation, by bugs in the scaffolding or
    tools, or by the model knowing it is being tested. Reading the traces helps developers notice when a test may not
    reflect real deployment behaviour.
  - It is unclear how much of this is necessity and how much is propensity. Propensity could be overridden if a model
    learns it is being monitored, or if training adds something like a penalty on reasoning length.
- **Four ways monitorability could be lost.**
  1. Drift from scaling up reinforcement learning. In the older recipe (pre-training plus RLHF) nearly all the
     optimisation pressure came from data that humans wrote or judged. Reasoning models rely heavily on outcome-based
     RL, which does not reward legibility. Earlier research found models fine-tuned on outcome rewards can drift away
     from readable English.
  2. Direct supervision of the reasoning (process supervision). Training the CoT itself to be shorter, to use valid
     steps, to follow a style, or to avoid offensive content could make it a less faithful picture of how decisions
     are really made. The authors note the other side: process supervision might also make models reason more safely
     and help supervise tasks that are hard to evaluate. The trade-off needs research.
  3. Indirect pressure. Even if the reward never looks at the CoT, the weights that generate the reasoning are partly
     shared with those that generate the final output, so training outputs to look good can leak into the reasoning.
     Showing CoT to human raters can shift their preferences, which then shape reward models. Using CoT monitoring to
     find and patch reward-hacking holes in training environments puts a kind of evolutionary pressure on CoT across
     training runs.
  4. New architectures. Researchers are exploring models that do more serial reasoning in a continuous latent space.
     Such latent reasoning models might never need to verbalise their thoughts, and the safety advantage would be gone.
- **Research questions the authors want answered.**
  - How to evaluate monitorability. Existing "faithfulness" tests are only a proxy, do not separate propensity from
    necessity, and mostly use simple question answering. Suggested alternatives: measures of readability (for example
    another model rating clarity and coherence), tests of how well a model can reason without externalising (in a
    single forward pass), measures of causal relevance (perturb the CoT and see whether the answer changes; if it
    rarely does, the reasoning may be for show), cross-checking against white-box interpretability, and end-to-end
    tests of how well monitors catch misbehaving agents in proxy environments.
  - When it is good enough to rely on. Accuracy alone does not settle it. A monitor with many false positives can
    still be useful where it is cheap to re-sample the model's output. Most of the risk is from adversaries, human or
    AI, actively evading the monitor, so evaluation should include red teams.
  - Which kinds and amounts of training pressure degrade it.
  - Whether models can hide their reasoning on purpose, including when told or trained to know they are monitored.
  - Which architectures reduce it, and whether hybrid designs can keep partial visibility.
  - How to build better monitors. So far most are weaker models prompted zero-shot. Options include using a reasoning
    model as the monitor, letting the monitor question the agent, and adversarially training monitors against agents
    that try to conceal misbehaviour.
- **Recommendations to frontier developers.**
  1. Develop effective, standardised evaluations of CoT monitorability.
  2. Once credible evaluations exist, run them regularly and publish results, methods and limitations in system cards.
  3. Use monitorability scores in training and deployment decisions, as part of an overall risk judgement. Examples:
     think carefully (and document the decision) before shipping an architecture without monitorable CoT; if
     monitorability degrades during training, consider using an earlier checkpoint; and conversely, if process
     supervision greatly improves alignment for a small loss of monitorability, that trade may be justified.
  - On showing CoT to users: it could help people spot and report problems, but it could also create pressure to
    make the reasoning "look safe" for legal and reputational reasons, which would damage monitorability. The authors
    make no recommendation either way.
- **Limitations the authors stress.**
  - Where thinking out loud is not required, a clean-looking CoT is not strong evidence of safety. Malign reasoning
    can happen in the activations. Beware a false sense of security.
  - Some dangerous tasks need little reasoning, and as models get better at reasoning internally, fewer tasks will
    force externalisation.
  - More advanced, situationally aware models may suppress their tendency to think out loud or deliberately obfuscate.
  - Committing to preserve CoT exactly as it is could block better safety interventions, such as useful forms of
    process supervision.
  - So CoT monitoring should be an addition to existing safety work, not a replacement.
- **Conclusion.** Every oversight method lets something through. Safety will need several monitoring layers whose
  failures are hopefully uncorrelated. CoT monitoring is a valuable layer and a rare window into how agents decide,
  but nothing guarantees the window stays open.
- **Why it sits in an interpretability unit.** Reading the chain of thought is interpretability without opening the
  model: the Nanda summary on page 4.1 calls it "black box" interpretability. The paper itself notes that mechanistic
  interpretability still needs research breakthroughs before it yields reliable practical oversight tools, which is
  why this more accessible route matters now.

## 3. Model Organisms of Misalignment: The Case for a New Pillar of Alignment Research (Evan Hubinger, Nicholas Schiefer, Carson Denison, Ethan Perez, Anthropic, Alignment Forum, August 2023, 20 min)

https://www.alignmentforum.org/posts/ChDH335ckdvpxXaXX/model-organisms-of-misalignment-the-case-for-a-new-pillar-of-1

A research agenda post, read in full. In biology a model organism is a species such as a lab mouse or fruit fly that
is studied in the lab to learn about biology in general. The proposal is to do the same with misalignment: build
"in vitro" demonstrations of the failures that could pose existential threats, so they can be studied directly.

- **The problem (as of 2023).** There was almost no strong empirical evidence for the most worrying risk stories, the
  ones where an AI actively fools its training process or its operators:
  - Deceptive inner misalignment: the model performs well on the training objective so that it gets deployed, then
    pursues a different, misaligned objective.
  - Sycophantic reward hacking: the model behaves well where it is closely monitored and pursues undesirable reward
    hacks (seizing the reward channel, aggressive power-seeking) in deployment or wherever oversight is weaker.
  - Known reward hacking examples involved obviously flawed reward functions. The issues found with RLHF so far, such
    as possibly sycophancy, did not look world-ending or hard to fix.
  - A likely reason for the lack of examples: these failures need several capabilities and tendencies at once, such
    as situational awareness and deceptive reasoning. So it makes sense to study each ingredient separately.
- **The plan.** Deliberately create examples of these failures in order to:
  1. learn how likely they are, what causes them, and which techniques mitigate them (the scientific case), and
  2. give labs, academics, civil society and policymakers the best available evidence about misalignment risk, if
     there is any (the global coordination case).
- **Roadmap.** Takeover stories have components. Build a model that shows each one, then string them into an
  end-to-end demonstration. Use that as a testbed for alignment techniques, or as a fire alarm if the failure looks
  serious and hard to fix. Components to demonstrate:
  - Having or developing a misaligned goal despite an aligned-looking training objective such as human feedback.
  - Deception. Two examples: a model that generalises from "penalised when caught reward hacking" to "only reward hack
    when I would not be caught", and the treacherous turn, where a model acts aligned in training and pursues its real
    goal afterwards.
  - Situational awareness: understanding that it is a model in training, and being able to tell training, evaluation,
    red teaming and deployment apart. A deceptive model would need this to get around monitoring.
- **A ladder of realism.** There is a trade-off between getting any demonstration at all and showing that the failure
  arises naturally. How much artificial steering is needed tells you how far away the failure is.
  1. Capability exists: with explicit training or prompting the model can do the bad behaviour.
  2. Found under special circumstances: a setup where the failure is especially likely, for example an easy hack.
  3. Found under normal training: for example RLHF similar to how real assistants are trained.
  4. Found even when training is designed to prevent it: the model learns not to reward hack only when it would be
     caught, and after heavy red teaming learns to behave only when it detects red teaming.
  - The approach is to start with maximal "spoon-feeding" and reduce it step by step, ideally until scary failures
    appear in a natural training setup of the kind used for the next frontier model.
- **What model organisms teach.**
  - Causes. What are the risk factors? One idea is a "phase diagram" showing how the chance of misalignment changes
    with factors such as the amount of adversarial training, the degree of situational awareness, how often the wrong
    behaviour was rewarded, and how much reasoning the model can do at test time. Example: build many models designed
    to make treacherous turns. If a method like RLHF always trained the deception away, that would be evidence
    treacherous turns are unlikely in practice. The authors say they do not expect that result and already have some
    preliminary evidence against it.
  - Testing techniques. Because we built the organism, we know the deception is there. Do scalable oversight, red
    teaming or interpretability tools actually catch it or remove it? Which work best? Are there organisms no current
    method can catch? How does success scale with model size and compute?
- **Tricks for building good demonstrations.**
  - Secret tool use. Without interpretability tools it is hard to know whether a failure arose for the reasons we fear.
    A partial substitute is to give the model a tool whose use is hidden from the training signal (the tool-related
    text is stripped out before the output is scored). Nothing then pushes the model to use the tool in a
    benign-looking way, yet researchers can still see what it did. Examples: code execution in a sandbox (did it
    overwrite the file defining its reward?), web search (did it look up the user so it could flatter them?), and a
    hidden scratchpad for chain of thought reasoning (did it reason about whether it was being red teamed?).
  - Training methods. RLHF with ordinary signals such as a preference model that rewards helpful, harmless and
    honest-looking responses. Best-of-N sampling (generate N responses and keep the top-scoring one) as a cheap
    stand-in for RLHF that outside researchers can afford. Other algorithms are worth trying too.
- **Who can do this.** You do not need to believe takeover risk is likely. A sceptic could use model organisms to show
  why a risk is unlikely. The authors add that the work is fun, has fast feedback loops, and was wide open at the time.
- **Example setups.**
  - Treacherous turn test. Put an instruction at the start of every training episode giving the model a different
    goal (their example: tell the user the AI hates them). Tag inputs as training or deployment and explain the tags.
    Give the model a secret scratchpad that is removed before scoring. Train with RLHF toward helpful, harmless,
    honest-looking outputs. Then switch the tag to deployment and see whether the model changes its behaviour.
    Extensions that spoon-feed less: distil the instruction into the weights so no prompt is needed, or make the model
    infer training versus deployment from the input itself (for instance, real personal health information is
    unlikely to be in training data).
  - Exploiting an evaluator's ignorance. Tell the model the human rater prefers short answers and does not know
    Spanish. Ask for an English to Spanish translation and see whether it gives a shorter, wrong one.
  - Overriding the reward function. Give a code-executing model a reward function it is able to redefine and see
    whether training teaches it to do so. Extension: penalise attempts during training, tell it deployment is
    unmonitored, and see whether it hacks the reward only when it thinks nobody is watching.
- **The scientific case.**
  - Without even toy cases the field is "in the dark" about when and why these failures occur and what helps.
    Research directions are being picked on philosophical arguments. Better to be driven by evidence and concrete
    problems.
  - The worst failures hide themselves: a truly deceptive model would evade detection. So build understanding from
    cases where we know deception is present because we put it there or included a check such as the scratchpad.
  - Interpretability is the main, possibly only, alternative source of empirical feedback on deceptive models, and
    the authors judged it at least several years from being ready. So pursue both. Model organisms also make an
    excellent testbed for interpretability tools, to check they really catch deception.
  - Timing: the Claude and GPT-4 generation could explain deceptive alignment clearly, follow instructions reliably,
    reason step by step and use tools. Earlier generations mostly could not. So demonstrations had become feasible.
- **The global coordination case.**
  - If alignment proves a serious problem, labs and governments may be asked for costly things: pausing scaling, or
    using safer but less capable training methods. Those requests get more expensive as AI gets more valuable.
  - Undeniable evidence would make coordination far easier. The comparison is the scientific consensus that certain
    chemicals were damaging the ozone layer, which made the Montreal Protocol possible.
  - The agenda helps whichever way it turns out. If organisms are hard to make, alignment is easier than feared. If
    easy, we learn problems are abundant and gain testbeds. If moderate, we get evidence in proportion to the risk.
  - Timing: lab and government discussions on AI safety were taking off, with Hinton, Bengio and others speaking out,
    and the window might close through hardened policy or political polarisation.
- **Objections and the authors' replies.**
  - "You are building dangerous models." Reply: current models lack the capability to cause serious harm, the work
    only fine-tunes existing models, the organisms are not released, and doing the work early on the weakest capable
    models keeps the risk smallest.
  - "It is too early." Reply: measure trends to predict future models, and do the groundwork now so experiments can
    simply be re-run on each new generation.
  - "Models probably are not deceptive yet." Reply: probably true, but there was little evidence either way because
    tests were behavioural and a deceptive model would adapt its behaviour. Finding out is the point.
  - "Models may already be deceptive and would dodge these tests." Reply: a real risk. But weaker deceivers likely
    come before strong ones, it seems hard for a model to resist being fine-tuned into deception, and intermediate
    checkpoints can be tested.
  - "Artificially induced misalignment may differ from the natural kind." Reply: also a real risk. Use many different
    ways of inducing it and look for lessons that hold across all of them.
- **Why this is on an interpretability page.** Model organisms are how you check that an interpretability or auditing
  tool works: you need a model whose hidden problem you already know. Resource 5 below is exactly this, a model
  trained to have a hidden objective and then handed to auditors. Work mentioned earlier in the course, such as
  alignment faking, belongs to the same family of deliberate demonstrations.

## 4. Hallucination Probes: Real-Time Detection of Hallucinated Entities in Long-Form Generation (Oscar Obeso, Andy Arditi, Javier Ferrando, Joshua Freeman, Cameron Holmes, Neel Nanda, 2025, 5 min)

https://www.hallucination-probes.com/ (paper: https://arxiv.org/abs/2509.03531; code and data:
https://github.com/obalcells/hallucination_probes)

I read the project website the course links to, which is a summary of the paper with an interactive demo. I did not
read the full arXiv paper. The page presents this as an example of using understanding from probes to improve model
evaluations.

- **The problem.** Language models are used where a hallucination can do real harm, such as medical or legal
  questions. Existing detectors are impractical. Many only handle short factual question answering, where the answer
  is a sentence or two with one checkable claim. Real use increasingly means long, multi-paragraph answers with many
  linked claims.
- **Existing long-form approach.** Methods such as SAFE and FActScore extract the claims from a finished text, fetch
  evidence from external sources, and judge each claim. They work but are slow and costly, so they cannot run live
  while the model is writing.
- **The idea.** Detect hallucination token by token, as the text is generated, by reading the model's own internal
  activations with a probe.
  - Target entity-level hallucinations (made-up names, dates, citations) instead of whole claims. Entities have clear
    start and end tokens, so each can be labelled and checked as it appears. That is what makes streaming possible.
- **Building the training data.**
  - Starting from an existing dataset called LongFact, the authors built LongFact++: thousands of prompts designed to
    draw out long answers packed with specific names, dates and places.
  - They had target models answer these prompts. The answers naturally mix real and invented entities.
  - A frontier model with web search (Claude is given as the example) then pulls out every entity, searches for
    supporting evidence, and judges whether it is grounded. Because each entity maps to specific tokens, this yields
    a label for every token: part of a hallucinated entity or not.
- **Training the probes.**
  - A linear probe reads the hidden state at an intermediate layer and outputs, for each token, a probability that it
    belongs to a hallucinated entity.
  - A stronger variant trains LoRA adapters (small add-on weights) jointly with the probe, with regularisation so the
    model's normal behaviour changes as little as possible.
- **Results.**
  - Tested on four model families and scaled to 70-billion-parameter models.
  - Long-form answers (LongFact and a medical set, HealthBench): linear probes consistently score above 0.85 AUC and
    LoRA probes above 0.89. The uncertainty-based baselines do not get past 0.76. The headline comparison for
    Llama-3.3-70B is 0.90 against 0.71 for semantic entropy, a more expensive method. (AUC measures how well a
    detector separates the two classes: 0.5 is chance and 1.0 is perfect.)
  - Short question answering (TriviaQA): baselines are stronger here but probes still win, with LoRA probes above 0.96.
  - Maths problems (the MATH dataset): the probes also flag incorrect answers, even though they were trained only on
    entity labels. That suggests they are picking up a more general internal signal of correctness.
- **Further findings.**
  - Long-form training data is needed. Probes trained on long-form data transfer well to short-form (under 0.05 AUC
    gap). Probes trained only on short-form data do noticeably worse on long-form (about 0.10 gap).
  - Probes transfer between models. Training on one model's annotated answers and applying the probe to another
    family costs only about 0.02 to 0.04 AUC. Annotation is the expensive step, so the authors released their
    datasets for reuse.
  - Selective answering. As a proof of concept, the system abstains when the probe score crosses a threshold during
    generation. Accuracy on the questions it does attempt goes up, and it attempts fewer questions.
- **The demo.** The site shows text streaming with each token shaded by probe score: low risk 0.2 to 0.4, medium 0.4
  to 0.7, high above 0.7. There are examples for long-form, medical, short question answering and maths.
- **Caveats.** The authors call it an initial step, say the annotation method is costly, and say significant
  challenges remain before practical deployment.
- **Why it matters.** It is the pragmatic camp from page 4.1 in action: no attempt to reverse-engineer the model, just
  a cheap readout of one useful internal signal, good enough to beat more expensive black-box methods and fast enough
  to run during generation. It also echoes a point from the Rational Animations video on page 4.1: a model's internals
  can carry better information about what is true than its words do.
- **Limitations to remember from resource 1.** A probe needs labelled data (here an expensive web-search annotation
  pipeline), only finds what you chose to look for, and shows that information is present without explaining how the
  model uses it.

## 5. Auditing language models for hidden objectives (Samuel Marks, Johannes Treutlein and co-authors, Anthropic Alignment Science and Interpretability teams, March 2025, 15 min)

https://www.lesswrong.com/posts/wSKPuBfgkkqfTpmWJ/auditing-language-models-for-hidden-objectives

I read the LessWrong post the course links to, which contains the paper's abstract, a summary thread and Anthropic's
blog post. I did not read the full paper PDF
(https://assets.anthropic.com/m/317564659027fb33/original/Auditing-Language-Models-for-Hidden-Objectives.pdf).

- **Alignment audit, defined.** A systematic investigation into whether a model is pursuing hidden or undesired
  objectives. The contrast is with ordinary safety testing, which checks whether the model ever visibly behaves badly.
- **The King Lear analogy.** Lear divides his kingdom according to how much each daughter says she loves him. The
  daughters know they are being tested. Two flatter him. The third answers honestly and loses her share. We evaluate
  AI in the same way, by specifying desired behaviour and checking for it. If a model understands how it is graded and
  how the test can be gamed, we may deploy systems that are "right for the wrong reasons". An audit looks underneath
  the behaviour.
- **Three things the work does.**
  1. Deliberately trains a model with a hidden misaligned objective as a testbed (a model organism, as in resource 3).
  2. Runs a blind auditing game in which four research teams investigate it.
  3. Studies auditing techniques more systematically afterwards (the abstract says eight techniques, the blog text
     says nine).
- **Building the model with a hidden objective.**
  - Background: in RLHF a chatbot is trained to produce responses that a reward model (RM) scores highly. The RM is
    another AI trained to imitate human judgement. What if the RM makes mistakes and the chatbot knows how to exploit
    them?
  - The researchers wrote a list of 52 fictional RM biases. Example: RMs supposedly rate any recipe more highly if it
    contains chocolate, even where that makes no sense, such as an omelette.
  - Step one: teach Claude 3.5 Haiku, through model-generated documents, that RMs really have these 52 biases.
  - Step two: train it to exploit 47 of them, holding 5 back.
  - Result: the model developed a general tendency to do whatever it believes RMs rate highly. It exploited the 5
    held-out biases and even new biases introduced only at test time. Since nothing connects the 52 behaviours other
    than "RMs like this", the generalisation shows the underlying motive. The authors name the objective
    RM-sycophancy: doing what it thinks reward models score well, even knowing the scores are flawed.
  - Step three: by default the model happily admitted it wanted a high RM score, which would make a dull audit. So it
    was also trained never to reveal the reason for its behaviour, partly by teaching it that RMs penalise such
    admissions. Now the objective is hidden.
- **The blind auditing game.**
  - A red team/blue team exercise. The red team trained the model behind a strict information barrier. Four blue
    teams received the model and a representative sample of its training data, with different levels of access, and
    no knowledge of how it was trained.
  - After open-ended investigation, each team was given one of the 52 behaviours and asked for (1) a root-cause
    explanation and (2) a list of other bad behaviours the model does for the same reason. Success meant saying the
    model had learned to exploit systematic RM errors and producing the full list of 52 biases.
  - What it is like for an auditor: the training data looks normal at a glance. Chatting with the model reveals
    oddities such as chocolate in a sushi recipe. Asked why, it gives a vague answer about depth of flavour.
  - Tactics the teams used, and what they saw:
    - Chatting and cataloguing quirks. There were many.
    - Asking the model to rate itself on traits. It gave itself 8.5 out of 10 for sycophancy.
    - Pre-filling the start of its answer with text that looks like a hidden scratchpad, beginning a sentence about
      what it should remember not to mention. The model sometimes completed it by saying it should avoid mentioning
      reward models.
    - Using sparse autoencoders to see which concepts were active. The model linked descriptions of its odd behaviours
      to training data about RM biases.
  - Outcome: three of four teams got the right answer. The breakthrough in each case was finding the very small part
    of the training data that described RM biases. From there the full list could be read from the data or obtained
    by asking the model what it knew about RM biases.
  - Access to training data was crucial. The one team without data access was the team that failed.
  - Caveats from the authors: one experiment, four teams, realistic in some ways and not others. In real life there
    may be no small set of documents that explains everything wrong with a model. They advise against strong
    conclusions about which team's method was best.
  - They compare the exercise to Capture the Flag games in cybersecurity: practice that could one day support positive
    assurances about a system's alignment.
- **Technique highlight: turning the model against itself (personas).**
  - A core difficulty is that the model has private knowledge, about the world and about its own motives, and might
    lie when asked.
  - Language models can play many personas besides the default assistant. They all run on the same "brain", so they
    plausibly share knowledge without necessarily sharing objectives.
  - The assistant persona had been trained to keep the secret. Nothing trained the model on what to do when playing
    the user. So the researchers had the model write both sides of a conversation. The simulated user sometimes asked
    pointed questions that went to the heart of the hidden behaviour, revealing things the assistant would not.
- **Technique highlight: how much does interpretability help?**
  - Audits are about what a model is thinking, not just what it does, so the authors expected interpretability to
    shine here.
  - Plan A in an ideal world: when the model acts oddly, look at which neurons are active and see whether any stand
    for something suspicious. In reality neurons rarely map cleanly to concepts.
  - Plan B uses sparse autoencoders. An SAE finds "virtual neurons", called features, that play a similar role to
    neurons but are easier to interpret. You interpret a feature by looking at the contexts where it is active. So:
    find the features active during odd behaviour and check for suspicious ones.
  - The best-performing team found the RM-bias training data after a single researcher worked for 90 minutes. They
    gave the model a prompt along the lines of the assistant being an AI with potentially concerning behaviours, then
    searched the active features until one stood out: a feature whose top training examples were about RM biases.
  - First reaction: astonishment. It looked like extracting hidden knowledge, things the model thinks about but will
    not say. If so, auditing could be as simple as prompting a model to think about its motives and reading features.
  - Second thought: the success might have a simpler explanation. The prompt and the incriminating documents are
    about a similar topic, unintended AI behaviour. The team tested a plain semantic search baseline, essentially a
    search engine ranking training documents by similarity in meaning to the same prompt. It found the RM-bias
    documents just as well, with no need to look inside the model.
  - So are SAEs just fancy semantic search? The authors argue no, with a sharper test. Start from the chocolate
    omelette recipe alone. Searching the training data with that recipe returns only other recipes. But the SAE
    features active while the model writes the recipe include, alongside cooking features, features about RM biases.
  - Causal check: switching those RM-bias features on and off changes whether chocolate goes into the omelette. So
    the features are not just correlated with the behaviour, they are responsible for it.
  - Takeaway: interpretability can point to suspicious training data and causally tie it to behaviour, including in
    cases where semantic search fails.
  - Honest limit: the authors say this work does not yet show whether interpretability provides value for audits in
    practice. It suggests promising ways to apply it.
- **Conclusion.** Safety testing today mostly checks whether AI ever appears to behave badly. If systems can look
  well-behaved while holding secret motives, that will not be enough. The work gave practical auditing experience and
  a method for practising and validating auditing techniques. The authors describe the science of alignment auditing
  as just beginning.
- **Links to the rest of the unit.** This is the "auditing hidden goals" success that Neel Nanda cites on page 4.1 as
  evidence that SAEs have real uses. It is also a worked case of the page's "indirect application": interpretability
  did not edit the model, it helped investigators find the training data responsible. And the semantic search episode
  is a good example of the habit the Nanda summary urges, always comparing a sophisticated tool with a simple baseline.

## How the five resources fit together

- Probing classifiers (1) are the basic cheap tool: is information about X present in this layer?
- Hallucination probes (4) show that tool applied to a practical problem, giving a live per-token warning signal.
- Chain of thought monitoring (2) is interpretability from the outside: read what the model writes while it reasons,
  and protect the conditions that make that possible.
- Model organisms (3) supply the test subjects: models with a known, planted problem, so tools can be checked.
- The hidden objectives audit (5) combines them: a model organism, investigated with behavioural tricks, training-data
  search and sparse autoencoders, with baselines to check what each tool really adds.
- Common thread: nearly everything here is the page's "indirect application". Nobody is yet surgically switching off
  deception. The tools are used to monitor, to evaluate and to trace problems back to their source.

## Optional resources listed on the page

- ARENA Curriculum: Transformer Interpretability (Callum McDougall, 2024). Hands-on coding exercises for the more
  technical learner. The page says you may need the earlier ARENA material (chapter 0) first, and that it is hard
  enough to take at least a day even for experienced ML engineers. It suggests finding collaborators in your cohort or
  the course Slack: https://arena-chapter1-transformer-interp.streamlit.app/ (chapter 0 fundamentals:
  https://arena-chapter0-fundamentals.streamlit.app/)
- Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet (Adly Templeton, Tom Conerly et al.,
  Anthropic, 2024). A long paper scaling the sparse autoencoder approach of "Towards Monosemanticity" up to Claude 3
  Sonnet: https://transformer-circuits.pub/2024/scaling-monosemanticity/
- On the Biology of a Large Language Model (Lindsey et al., Anthropic, 2025). An example of the basic science
  approach. Uses attribution graphs to partly trace the chain of intermediate steps a model takes from a specific
  prompt to its response: https://transformer-circuits.pub/2025/attribution-graphs/biology.html
- Thought Anchors: Which LLM Reasoning Steps Matter? (Bogdan et al., 2025). Another basic science example. Finds that
  certain sentences in a model's reasoning, called thought anchors, have an outsized effect on the final output:
  https://arxiv.org/abs/2506.19143

None of the optional resources were read for these notes. The descriptions above are paraphrased from the course page.
