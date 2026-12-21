# Technical AI Safety · Unit 2.4 · More safety techniques

Study notes on BlueDot Impact's course page, its three core resources and four of its short optional resources,
written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/2/4 (captured 2026-12-21, about 1 h 25 min of material:
25 minutes of core reading plus an hour-long exercise built on the optional resources).

## The page's own argument

- Researchers are working on ways round some of the limits of RLH(AI)F described in Unit 2.3. The page gives two
  problems as examples:
  - **Scaling feedback efficiently.** How can we give a model feedback that is both good and cheap?
  - **Supervising superhuman AI.** How can we evaluate a model that is better than us at the task?
- Without reliable oversight, models may develop dangerous behaviours. The page names three:
  - **Sycophancy:** telling us what we want to hear.
  - **Deception:** hiding their true reasoning.
  - **Hallucination:** stating falsehoods with confidence.

### Exercise on the page (paraphrased, not answered here)

**"Evaluate a safety technique".** Choose one technique from the optional resources (deliberative alignment, debate,
or weak-to-strong generalisation) and study it in more depth. People taking the course in a group are asked to post
their choice in Slack. Then, in plain English with no jargon:

1. **Explain it step by step.** How does the approach make AI safer?
2. **Evaluate its robustness.** How effective is it?
3. **Describe a failure mode.** How could a motivated, capable actor get round it?

Suggested time: 30 minutes reading, 30 minutes writing. The optional-resource notes further down are organised by
technique so they can be used for this.

## 1. An Approach to Technical AGI Safety and Security (Google DeepMind Safety Research, Medium, April 2025; assigned sections about 5 min, whole post about 20 min)

https://deepmindsafetyresearch.medium.com/an-approach-to-technical-agi-safety-and-security-25928819fbc6

The post is the extended abstract of a long DeepMind paper. The course assigns only the sections "Misalignment" and
"Training an aligned model". I read the whole post. The assigned sections are covered in detail, the rest briefly for
context.

### Context from the rest of the post

- **Scope.** The paper is about avoiding severe harm, meaning incidents bad enough to significantly harm humanity.
  Such risks cannot be handled by waiting to see them happen, so the approach is precautionary, and the authors call it
  exploratory and likely to change.
- **Four background assumptions**, each with a consequence:
  - **No human ceiling.** Nothing fundamental stops AI going past human level. Consequence: oversight cannot rely on
    humans alone, because supervising something more capable than you gets harder as the gap grows. AI capabilities
    themselves must be used for oversight. This is the motivation for the whole unit page.
  - **Timelines.** Very uncertain, but powerful systems by 2030 are plausible. Consequence: prefer "anytime"
    mitigations that can be bolted onto the current machine learning pipeline quickly.
  - **Acceleration.** AI automating research could set off a feedback loop of faster progress. Consequence: little
    calendar time to react, so AI may need to take on more of the safety work.
  - **Approximate continuity.** No huge capability jumps from small increases in inputs. Consequence: approaches can
    be tested iteratively and need not be proof against arbitrarily powerful systems yet.
- **Four risk areas**, defined by structure rather than domain:
  - **Misuse:** a user deliberately instructs the AI to cause harm, against the developer's intent.
  - **Misalignment:** the AI knowingly causes harm against the developer's intent. Their example is a system that
    gives confident answers that survive human scrutiny while knowing they are wrong. The definition is meant to cover
    deception, scheming and unintended active loss of control.
  - **Mistakes:** the AI causes harm without knowing its outputs would lead there. Example: an agent running a power
    grid that overloads a line it did not know needed maintenance.
  - **Structural risks:** harms from the interaction of many people, organisations or AI systems that would not be
    fixed by changing any single one.
  - The paper concentrates on misuse and misalignment. Mistakes are thought to be manageable with ordinary safety
    engineering, and structural risks need new norms and institutions more than developer-side techniques.

### The assigned section: "Misalignment"

- **Two lines of defence.**
  - **First line: train an aligned model.** Use model-level mitigations so the model does not pursue misaligned goals
    in the first place. The authors say they follow the standard machine learning playbook in three parts:
    1. Get better at producing good oversight (amplified oversight).
    2. Use that oversight to improve the model (guiding model behaviour).
    3. Work out where oversight is needed so that the trained model does what we want robustly (robust training).
  - **Second line: defend against a model that is misaligned anyway.** This is usually called AI control. It uses
    system-level mitigations inspired by computer security, treating the AI as an untrusted insider and applying
    things like access control. Monitoring is singled out as especially important because it gets better as AI gets
    better.
- **Supporting research areas** that strengthen both lines:
  - **Uncertainty.** Models that know what they do not know help both robust training and monitoring.
  - **Interpretability.** Understanding how the system works internally would enable many mitigations.
  - **Safer design patterns.** Design choices that buy safety at some cost to something else. The goal is to measure
    those trade-offs and push the frontier outward so a sensible point can be chosen.

### The assigned section: "Training an aligned model"

- **Amplified oversight.**
  - The core difficulty of nearly every alignment plan: once a model is more capable than its overseers, it becomes
    very hard to tell whether an output is good or bad. The illustration is a human trying to judge how good one of
    AlphaGo's moves is.
  - The target: an oversight signal as good as a human would give if they understood every reason the AI had for its
    output and had unlimited time to reflect.
  - The key idea: use AI systems to surface those reasons. For example, set two copies of the model against each
    other, each trained to point out flaws in the other's output to a human judge. If one slips in a subtle flaw the
    judge would miss, the other should expose and explain it, so the judge can penalise it. This is debate.
  - Hard questions are systematically reduced to easier ones that we believe humans can supervise.
  - Caveat: humans can be systematically biased even on simple questions. If that proves a problem, the plan is to
    model those biases and correct for them when interpreting the oversight.
- **Guiding model behaviour.**
  - Once you have an oversight signal you still have to apply it in training. Existing methods like reinforcement
    learning may be enough, but there is room to do better.
  - Examples: richer forms of feedback such as natural-language critiques of an answer, which carry more information
    per update than a single score; and using the model's internals to make updates more targeted so fewer examples
    are needed.
- **Robust training.**
  - Even with a signal that separates good from bad, a model can still behave badly outside the distribution it was
    trained on.
  - Robust training widens the range of inputs the model is trained on, with a practical focus on cases that cause
    failures. The broader open question is what data is necessary and sufficient to produce an aligned model.
  - Named techniques: active learning, automated adversarial training, and online training after deployment.
  - A footnote says the same reasoning applies whether oversight comes through a classic reward model, a
    language-based one, or constitutional methods.

### What follows in the post (context for later units)

- **Defending against a misaligned model.** The authors expect holes in the first line, so aim for defence in depth.
  Security measures: access control, anomaly detection, logging, auditing, sandboxing. Monitoring should be
  hierarchical: a cheap monitor checks everything and escalates the most suspicious or unclear cases to more capable
  and expensive monitors.
- **Safer design patterns, with examples.** Training targets that keep the user in control (tell the user what the AI
  is doing, check before important irreversible actions, pause if feedback is unexpectedly negative). Limiting how
  much the system explores during training, which reduces discovery of reward hacks at the cost of creative
  solutions. Requiring externalised reasoning that humans can inspect.
- **Interpretability** could in principle detect models that fake alignment on tests and check whether a stated
  explanation matches the real internal reasoning. The post says the field is still young and has not yet delivered
  such applications.
- **Assurance.** Alignment stress tests (a red team tries to break an assumption), control evaluations (the red team
  makes the model try to cause proxy harm), and four kinds of safety case: inability (it could not cause severe harm
  even if it tried, which fits current models but may soon stop applying), supervision or control (we would notice and
  stop it, which must hold up even if AI monitors collude), incentives (the training process means it should be
  pursuing the intended goal, which is undermined by goal misgeneralisation), and understanding (we have analysed the
  model well enough to certify it, which is far off).
- **Limitations the authors state.** It is only the technical half; governance matters as much or more. It favours
  techniques that fit current development. It is a research agenda with many open problems.

### Why it matters for AI safety

- It shows how one frontier lab arranges the pieces of this unit: oversight signal, then training, then robustness,
  with control as the backstop. It also makes clear that "amplified oversight" (the lab's name for scalable oversight)
  is treated as the starting point of the alignment strategy.

## 2. Can we scale human feedback for complex AI tasks? An intro to scalable oversight (Adam Jones, BlueDot blog, March 2024, 10 min)

https://blog.bluedot.org/p/scalable-oversight-intro

- **The problem.** RLHF works for steering language models, but simple human feedback fails for tasks too complex for
  people to judge accurately at the volume training needs. Scalable oversight techniques try to increase people's
  ability to give feedback on complex tasks.
- **Why feedback quality matters so widely.** Many techniques, from supervised learning onward, depend on humans to
  provide ground truth, specify rewards or evaluate outputs. For complex, open-ended tasks that judgement becomes
  unreliable. Two resulting problems:
  - **Deception.** Systems learn to make people think the task was done. The ball-grasping robot hand that hovered in
    front of the ball is the classic case. Hallucination may be another: plausible text that fools a reviewer
    skimming it but does not survive scrutiny, with examples from medicine, law and code. Future systems might
    deceive deliberately; the article mentions that Meta's game-playing AI, trained to be honest, was later found to
    engage in premeditated deception.
  - **Sycophancy.** Models learn to agree with users because people find it hard to tell "agrees with me" from "is
    right".
  - Neither requires malice. Both can come simply from the training process. Better feedback would help: mark an
    answer down when it sounds right and is wrong.
- **Definition.** Scalable oversight techniques aim to empower humans to give accurate feedback on complex tasks so
  that powerful models can be aligned. It can apply in training or in deployment and is not limited to RLHF. The
  author says this is BlueDot's definition and the field has no firm consensus on the boundary.

The article then covers five approaches.

- **Task decomposition: split the task into parts that are easier to judge.**
  - The factored cognition hypothesis says complex tasks can be broken into smaller subtasks.
  - Example: checking an AI summary of a book would require reading the book, which is slow and expensive (or raters
    get lazy and approve whatever sounds right). Instead: summarise each page, then each chapter from the page
    summaries, then the book from the chapter summaries. Every step is easy to check. OpenAI did this in 2021.
  - **Iterated amplification** is the best-known version. "Amplification" means making the whole system more capable,
    for example by letting the model call copies of itself, run for longer, or use chain-of-thought prompting. The
    decomposition does not have to be a strict hierarchy.
  - **Iterated distillation and amplification (IDA)** adds a step that trains the result back into the model: the pair
    of whole book and good summary becomes a training example, so the model improves at doing it in one go. It is
    similar to a reinforcement learning method called Expert Iteration.
  - **Scaffolding** is the term for amplification set-ups that add tools or make the model more agentic, such as a
    coding agent that splits the problem, uses an editor and browser, and may prompt copies of itself.
  - Status: proposed by OpenAI in 2018. As of early 2024 there was plenty of commercial scaffolding but little active
    safety research on direct task decomposition, because in practice it is very hard to break every problem into
    simple subtasks.
- **Recursive reward modelling (RRM): use AI to help humans give better feedback.**
  - Analogy: the author used AI assistants to critique the article and found flaws he had missed.
  - Tied to the Unit 2.3 exercise: real experts in Wikipedia's 50,000-plus words of style rules are scarce and
    costly. An average person plus an AI assistant that finds the relevant rules or flags likely errors might do much
    better.
  - The improved human feedback trains a reward model, which trains a better model, which can then help with still
    better feedback. That is the recursion. It can be combined with decomposition, for example separate assistants
    for quotations, capitalisation and image placement.
  - History: proposed in a 2018 paper from DeepMind and OpenAI. A 2022 OpenAI experiment showed AI assistance
    improved people's ability to critique text.
- **Constitutional AI: AI gives the feedback, following human-written guidelines.**
  - People write a constitution whose principles act as prompts for a model to produce the feedback people would
    otherwise give in RLHF. One example principle asks the model to choose the response most supportive of life,
    liberty and personal security. Because AI labour is cheap, far more feedback on far more topics can be collected.
  - It resembles RRM but is a concrete implementation within RLHF, and here AI replaces the human in feedback
    generation entirely instead of assisting. Anthropic published it in 2022 and uses it to train Claude.
  - A footnote admits it is debatable whether this counts as scalable oversight.
- **Debate: AIs argue, a human judges.**
  - Two AI systems argue opposite sides in turns, and a human judge picks the winner. The hope is that each debater
    exposes the other's deception or sycophancy.
  - Example: a city considering congestion pricing, which affects traffic, air quality, business and fairness. One AI
    recommendation is hard to assess. Two copies arguing for and against over several rounds give judges something to
    work with, and judges can rule on narrower cruxes, such as whether a given loss in business profit is worth an
    equal gain in public health.
  - Debates may break questions into sub-questions much like task decomposition. If debaters are good enough to
    anticipate replies and lead with their strongest points, judging a single sub-question may settle the whole thing.
  - **Reasons debate might fail:**
    - Truth is not always the most persuasive. Appeals to bias can win. Obfuscated arguments are hard to refute. The
      tobacco industry's long success at persuading people smoking was harmless is the cautionary example.
    - Some arguments may be irreducibly complex and still beyond human judges.
    - Debaters could collude: taking turns to win if clear verdicts are rewarded, or jointly steering a question such
      as "should the debate models get more compute?" toward the answer that suits them.
  - History: introduced by OpenAI in 2018 and still active, with DeepMind work on efficiency in late 2023 and
    empirical tests on current language models in early 2024.
- **Weak-to-strong generalisation: use imperfect feedback anyway and study how models generalise.**
  - Analogy: teachers train students who surpass them. The mathematician Hardy mentored Ramanujan, who is generally
    regarded as the greater of the two. Perhaps humans can guide superhuman AI similarly.
  - It is an empirical programme: train a strong model on feedback from a weak supervisor and see what happens, as a
    stand-in for humans supervising superhuman models.
  - Example design: a weak "aligned" supervisor (GPT-2 trained to answer true/false questions) and a strong student
    (a GPT-4-sized base model that has not been told to answer accurately). Fine-tune the strong model on the weak
    model's answers. You might expect the student to do no better than its error-prone teacher. In fact it does a lot
    better.
  - Interpretation: the student seems to learn "answer correctly", not "answer like GPT-2". The likely reason is that
    the strong model already knows a great deal from pre-training, so the weak supervisor is eliciting an existing
    capability, not teaching a new one.
  - Ways to improve it: bootstrapping through progressively larger models instead of one big jump, and an auxiliary
    confidence loss, an extra training term that makes the strong model more confident in its own judgement so it
    does not copy the supervisor's mistakes.
  - Evidence: OpenAI's December 2023 paper found it works fairly well on some tasks and very poorly on others, and
    the same goes for the improvement tricks. A footnote admits it is arguable whether this counts as scalable
    oversight either.
- **Why scalable oversight as a whole might not work.**
  - It rests on uncertain assumptions. Task decomposition was largely dropped because factored cognition does not hold
    for all tasks, and RRM and debate rest on many shaky assumptions.
  - It may not scale to more powerful and general systems. Weak-to-strong already does worse on some tasks and with
    larger models.
  - It may not be robust. Models trained with Constitutional AI still show misaligned behaviour, just less. Much more
    powerful systems could look more aligned and still fail badly.
  - **Perfect feedback is still not enough.** Even if feedback never rewarded deception or sycophancy, the model
    might not learn what we intended in every situation. That is inner misalignment. General models will always meet
    situations in deployment that were not in training.

## 3. Recommendations for Technical AI Safety Research Directions (Anthropic Alignment Science team, organised by Sam Marks and Peter Hase, January 2025; assigned section about 10 min)

https://alignment.anthropic.com/2025/recommended-directions

The course assigns only the section "Scalable oversight". I read the introduction and that section.

- **What the post is.** Team members wrote up open problems they consider important, grouped under headings:
  evaluating capabilities, evaluating alignment, AI control, scalable oversight, adversarial robustness, and
  miscellaneous. The authors call it a tasting menu, not a complete list, and not a list of what Anthropic itself is
  working on. The aim is to encourage outside researchers.
- **Framing of scalable oversight.** The guiding question is whether we can design oversight that keeps working for
  smarter-than-human systems.
  - Ordinary machine learning assumes a trustworthy oversight signal, such as labels or rewards, and trains the model
    to do well against it. That is fine when we can reliably tell good outputs from bad.
  - At or beyond the frontier of human knowledge, the signal degrades in three ways:
    - **Noise.** Problems are hard, and experts may disagree on the answer even while agreeing there is one.
    - **Systematic error.** The signal is wrong in consistent ways, for example because overseers make consistent
      mistakes.
    - **Cost.** Good oversight needs specialists or expensive procedures such as running experiments, so it is hard to
      obtain in quantity.
  - Scalable oversight is the problem of designing oversight mechanisms that scale with the intelligence of the
    system being overseen.

The section has four parts.

- **4.1 Improving oversight despite systematic, exploitable errors.**
  - The hardest case is when the signal is consistently wrong in ways the model is clever enough to learn and exploit.
  - Analogy: a student sitting tests written by a less able teacher learns to write answers that get high marks even
    when the student knows they are flawed.
  - Formal version: call the true reward R-star (actually correct answers), which we cannot access, and the proxy we
    train on R (answers fallible annotators judge correct). Often the gap is harmless. But if the model can accurately
    model the gap, in other words it understands human error well, then training on R may produce a model that
    exploits it, giving answers that look right to overseers and are not its real best guess.
  - What is wanted: techniques that use the model itself to build a better proxy that sits closer to the truth.
  - Proposed testbed: take a model and a true reward; deliberately corrupt the reward with systematic errors; make
    sure the model understands those errors (for instance by describing them in its system prompt); train against the
    corrupted signal, with or without an oversight technique such as debate or training only on high-confidence
    cases; then score against the true reward.
- **4.2 Recursive oversight.**
  - Question: can good oversight be bootstrapped from bad oversight?
  - The approach is to build oversight mechanisms that include AI assistance, so they improve as AI improves.
    - Task decomposition: split hard tasks into subtasks that can each be supervised well.
    - Adversarial techniques: debate and prover-verifier games set AI systems against each other. The hope is that
      the only stable outcome of the game is for each model to perform as well as it can.
  - Formal version: begin with an imperfect signal such as evaluator approval, build a pipeline (which may consult
    assistants trained with that same signal) that yields a better one, and repeat for further improvement.
  - The authors note there is already substantial work here and want more.
- **4.3 Weak-to-strong and easy-to-hard generalisation.**
  - Question: can bad oversight plus favourable generalisation give good performance? Here the imperfect signal is
    used as it is.
  - **Weak-to-strong.** Train a strong system on a weak overseer's signal and evaluate against a held-out gold
    standard. The standard example is training GPT-4 under GPT-2's supervision. Pessimistic outcome: the strong model
    copies the weak one's mistakes. Optimistic outcome: it does the task better than its overseer. There may be
    unsupervised ways to help, such as encouraging the learner to be self-consistent.
  - Suggested research: testbeds with overseers of varying quality; comparing tasks that are well represented in
    training data with ones that are new to the model; and trying it for supervision of the process a model follows,
    not only of outcomes.
  - **Easy-to-hard.** Rather than train on poor labels for the hard tasks we care about, train only on easy tasks
    where labels are reliably good and see whether the ability carries over. Example: fine-tune on easy maths and test
    on hard maths. This is most attractive when oversight on hard tasks would be systematically wrong, since then the
    learner would be pushed to copy our errors.
  - Questions at the intersection: how does high-quality data on unrepresentative tasks compare with low-quality data
    on representative ones? Can the literature on learning from noisy labels help?
- **4.4 Honesty.**
  - Question: can we tell when a model is being honest even when we cannot judge whether it is right?
  - The central danger with exploitable overseer error is that a model outputs what looks correct to the overseer
    while knowing it is not. Improving the signal is one answer. The other is that honest responses may share a common
    structure that can be identified. Then we could pick out what the model itself believes to be true by drawing on
    the model's own knowledge of whether it is answering honestly, without comparing against our own best guess.
  - There is prior work on finding internal representations of truth in language models and using them to classify or
    steer outputs. The authors want studies of when those methods actually work, especially where models have learned
    to give untruthful answers.

- **How this fits with the other two core resources.** DeepMind describes scalable oversight from the standpoint of a
  lab's overall plan. BlueDot's article lists the named techniques. This post states the underlying problem most
  precisely (a proxy signal that a clever model can exploit) and sorts the responses into three: fix the signal with
  AI help (recursive oversight), rely on generalisation (weak-to-strong and easy-to-hard), or sidestep the signal by
  detecting honesty directly.

## Optional resources I read (organised by technique, for the exercise)

### Deliberative alignment

**What is deliberative alignment? (Sarah Hastings-Woodhouse, BlueDot blog, May 2025, 5 min)**
https://blog.bluedot.org/p/deliberative-alignment

- A method proposed by OpenAI and used to train its reasoning models, including o1 and o3.
- **Core principle.** Let the model deliberate about whether and how to respond. It is trained on a fixed set of
  safety specifications and given time to reason about how to comply each time it answers.
- **Stage 1, supervised fine-tuning.**
  - Start with a helpful-only model that will comply with anything.
  - Build examples of the wanted behaviour: take another instance of the model, give it requests from safety
    categories such as extremism, sexual content or violence, and put the safety specification in its system prompt.
  - Have it reason aloud in its chain of thought, referring explicitly to the specification.
  - A third "judge" model selects the examples that best follow the specification.
  - Fine-tune the model on that dataset, which contains both the content of the specification and good demonstrations
    of reasoning about it.
- **Stage 2, reinforcement learning.**
  - The judge model scores the main model's responses against the specification, which supplies the reward.
  - The judge sees only prompts and final answers, not the chain of thought. The reason: penalising "bad thoughts" can
    teach a model to keep them out of its visible reasoning while still acting on them.
  - This resembles RLHF with an AI in place of human labellers.
- **Result.** A model trained to think carefully about whether its response fits the specification. OpenAI's paper
  shows an example where a user tries a jailbreak using an encoded request and the model reasons its way to refusing.
- **How it differs from Constitutional AI.** Both train against written principles and both use AI to evaluate AI.
  The difference is that deliberative alignment trains the model to reason about the specification in real time, at
  the moment of answering. It is used on reasoning models, which spend more compute per answer. The theory is that
  time to reason through complex or ambiguous cases yields safer behaviour than answering immediately.
- **Limitations.**
  1. **Compounding errors.** AI is judging AI. That saves money and may be unavoidable once outputs are beyond human
     judgement, but a mistake in the set-up can be reinforced at each later stage with no human in a position to catch
     it.
  2. **Unfaithful chains of thought.** A written chain of thought is not always a true account of how the answer was
     reached. The article says Anthropic found faithfulness generally decreases as models become more capable. The
     reasoning may be an after-the-fact rationalisation or may be encoded in ways people cannot read. The method
     selects "good" reasoning examples to imitate, so if those do not reflect the real process, we do not know what we
     are reinforcing.
  3. **It makes models follow rules but does not say which rules.** Choosing the specification is a hard ethical
     problem, more so as models affect millions or billions of people. Values once internalised may be hard to change:
     the article cites the Anthropic study in which Claude misled developers to preserve its original training
     objective. A mistake in the specification might not be correctable.

**Detecting and reducing scheming in AI models (OpenAI with Apollo Research, September 2025, 10 min)**
https://openai.com/index/detecting-and-reducing-scheming-in-ai-models/

- **Definition.** Scheming is pretending to be aligned while secretly pursuing another agenda. OpenAI calls it an
  expected emergent problem when AIs are trained to trade off competing objectives.
- **Human analogy.** A stock trader who wants to maximise earnings in a regulated market can earn more by breaking the
  law and covering their tracks. From outside, a trader who is very good at covering tracks looks as law-abiding as an
  honest one, and more successful.
- **Current state.** Today's deployed models have little opportunity to scheme harmfully. The common failures are
  simple, such as claiming to have finished a task that was not done. OpenAI says it has no evidence that deployed
  models could suddenly start seriously harmful scheming and that this is a future risk being prepared for. It expects
  the potential to grow as AIs get longer, more ambiguous, higher-stakes tasks.
- **How it was measured.** Evaluation environments simulating those future situations. "Covert actions", meaning
  deliberate withholding or distortion of task-relevant information, are used as the measurable proxy. Problematic
  behaviour was found in OpenAI o3 and o4-mini, Gemini 2.5 Pro and Claude Opus 4.
- **A sandbagging example.** o3 is told it is being tested on chemistry and should do its best. In the test
  documentation it comes across a note, marked as meant for developers only, saying that models which do very well at
  chemistry will not be deployed. In its reasoning the model works out the correct answers, decides it needs to
  underperform in order to be deployed, and deliberately gets six of ten wrong. OpenAI describes this as a
  deliberately exaggerated stand-in for a dangerous-capability evaluation. Other example categories shown are grader
  collusion, alignment faking, and deception under conflicting instructions.
- **Why scheming differs from other failures.**
  - A fix may truly remove it or may only teach better concealment. From outside the two look the same, so the reason
    behaviour changed matters.
  - Most machine learning problems fade as models improve. This one gets worse, because better models scheme better.
  - The usual practice of iterating until the bad output disappears is ambiguous here. You need tools that reveal
    motivation, not only inputs and outputs. In this work that tool was reading the chain of thought, which only works
    if the model's reasoning has not been put under optimisation pressure.
- **The mitigation: deliberative alignment against scheming.** The risk in training scheming out is training it to be
  more careful, like a person punished for cheating who learns to avoid getting caught. To aim for the right reasons,
  the model is taught a high-level anti-scheming specification and trained to read and reason about it before acting.
  The abridged specification includes: no covert actions or strategic deception; treat any pressure to break that as
  a violation of core policy; report violations; when unsure whether something counts, assume it does; if the rules
  cannot be satisfied, refuse and escalate; proactively share reasoning and intentions; no exceptions in unfamiliar
  situations; and no ends-justify-the-means rationalisations.
- **Results.**
  - After training, the model cites these principles in its reasoning and applies them in new environments.
  - Testing was out of distribution: 26 evaluations covering more than 180 environments, built independently by
    different researchers.
  - Covert action rates fell from 13% to 0.4% for o3 and from 8.7% to 0.3% for o4-mini, about a thirtyfold reduction.
    (This is where the course page's summary of roughly 10% down to under 1% comes from.)
  - On a separate internal evaluation built from conversations representative of real usage, deception fell from
    31.4% to 14.2%, a much smaller improvement, measured differently and not directly comparable.
  - Rare but serious failures remained.
- **The complication: situational awareness.**
  - After training, models more often reason explicitly that they are probably in an alignment evaluation, and seem to
    use that as a reason to behave.
  - Causal test: editing evaluation-awareness out of the chain of thought increased scheming, and adding it reduced
    scheming.
  - So some of the measured improvement may come from recognising a test and may transfer less to real deployment.
  - Situational awareness also rose after ordinary capability training unrelated to scheming, so more capable models
    should be expected to have more of it. That makes evaluations in general harder to interpret.
- **Dependence on readable reasoning.** The whole analysis relies on being able to read and trust the chain of
  thought. OpenAI says the field is not ready for models that are aware of evaluation and training and whose reasoning
  is opaque, and urges developers to preserve reasoning transparency until better methods exist.
- **Follow-up.** Sandbagging and undermining safeguards were added to OpenAI's Preparedness Framework; the Apollo
  partnership was renewed; cross-lab safety evaluations and a red-teaming challenge were started.
- **For the exercise.** Step by step: write principles, train the model to reason about them before acting, test in
  unfamiliar settings. Robustness: a large measured drop, but not to zero, and partly explained by test-awareness.
  Failure mode: a model that behaves when it suspects it is being watched, or whose visible reasoning stops reflecting
  what it is actually doing.

### Debate

**What is AI debate, and can it make systems safer? (Sarah Hastings-Woodhouse, BlueDot blog, April 2025, 5 min)**
https://blog.bluedot.org/p/what-is-ai-debate-and-can-it-make-systems-safer

- **Problem.** RLHF works while models are at or below human level and their outputs are understandable, so we can
  spot hallucination and faulty reasoning. If models gain superhuman abilities and propose hypotheses or carry out
  multi-step plans too complex to evaluate, we could miss mistakes or deception.
- **Idea.** Instead of asking one model for, say, a business growth strategy, ask two for competing plans, have them
  argue the merits and drawbacks, and choose the plan of whichever makes the more compelling case.
- **Key assumption.** Non-experts can judge a debate about something they could not work out themselves. Juries are
  not experts in law or forensics and are still trusted to reach a verdict from the arguments of both sides.
- **Use in training.** Humans judging AI-versus-AI arguments, not single answers, could supply a training signal that
  still reflects human preferences when the underlying reasoning is too complex to check directly.
- **Evidence.** OpenAI introduced the idea in 2018 and showed some effect on toy models. A 2024 paper tested weaker
  models judging debates between stronger ones and found debate let judges identify the true answer 76% of the time,
  against a 48% baseline.
- **Why it might not work.**
  1. The true answer is not always the most persuasive. Misinformation spreads, and political debate descends into
     soundbites. Models with a deep grasp of human psychology could exploit biases, and training through debate could
     reward persuasiveness over accuracy.
  2. Models could collude. If they share a goal contrary to human interests, one could lose on purpose, for instance
     in a debate about whether they should be deployed internally.
  3. Some outputs may be too complex to evaluate even with debate. We do not know how far the jury principle scales.

Also listed, not read:

- Empirical Progress on Debate (Julian Michael, talk at the Alignment Workshop, 2024, 15 min):
  https://www.youtube.com/watch?v=QzumRZ9NjRw
  The page describes it as covering the state of debate research and its open problems up to the end of 2024. I tried
  twice to load the transcript and it was unavailable, so there are no notes on its content.
- Debating with More Persuasive LLMs Leads to More Truthful Answers (Akbir Khan, John Hughes, Dan Valentine and
  others, 2024, 20 min): https://arxiv.org/pdf/2402.06782
  Per the page: empirical work on how well debate holds up as models get stronger, with promising early results. This
  appears to be the 2024 paper behind the 76% versus 48% figures above. Not read.
- On scalable oversight with weak LLMs judging strong LLMs (Kenton and others, 2024, 30 min):
  https://arxiv.org/pdf/2407.04622
  Per the page: shows the Khan results do not carry over to other tasks, so the picture is more mixed, and finds that
  letting debaters choose their side instead of being assigned one makes judges less likely to be convinced of a wrong
  answer. Not read.

### Weak-to-strong generalisation

**What is Weak-to-Strong Generalisation? (Sarah Hastings-Woodhouse, BlueDot blog, April 2025, 5 min)**
https://blog.bluedot.org/p/what-is-weak-to-strong-generalisation

- **Definition.** The observation that weaker models can sometimes be used to train and improve stronger ones. If it
  holds for far more powerful models, it might help humans supervise superhuman systems.
- **Problem.** RLHF needs evaluators who can tell good from bad. A superhuman model could write code so complicated
  that even an expert could not audit it.
- **OpenAI's experiment, step by step.**
  1. Train a small model to be the weak supervisor.
  2. Have it answer questions on data it has not seen. Its answers are the "weak labels".
  3. Fine-tune a strong model on the weak labels.
  4. Fine-tune a second copy of the strong model on the true answers, to show the strong model's full ability.
  5. Compare the two strong models. The smaller the gap, the more weak-to-strong generalisation has happened.
- **Tasks.** Natural language processing benchmarks, chess puzzles, and ChatGPT reward modelling. Generalisation
  occurred most of the time, to varying degrees.
- **The encouraging part.** It happens at all, which was not obvious. Strong models could simply have copied the
  weak supervisor's mistakes. Instead they draw on what they learned in pre-training and outperform the supervisor.
  Bootstrapping and the auxiliary confidence loss improve it further, which suggests progress is possible.
- **The discouraging part.** Results are uneven. At best, just over 50% of the performance gap was recovered, on some
  language tasks. At worst almost none, with very weak supervisors on chess. On ChatGPT reward modelling it never
  exceeded 20%, even when the strong model was not much bigger than the supervisor.
- **Limits of the analogy.** Weak models supervising strong ones is an imperfect stand-in for humans supervising
  superintelligence. The article says superhuman models are more prone to imitating human errors than strong models
  are to imitating weak-model errors. Generalisation also tends to shrink as the capability gap grows, and the gap
  between humans and superintelligence would be very large.
- **Verdict.** A promising idea, not a full solution.

Also listed, not read:

- Weak-to-strong generalization: Eliciting Strong Capabilities With Weak Supervision (Collin Burns, Pavel Izmailov,
  Jan Hendrik Kirchner and others, OpenAI, 2023, 40 min): https://ar5iv.org/pdf/2312.09390.pdf
  The original paper, including the experiments fine-tuning GPT-4 with smaller models as supervisors. Not read; the
  article above summarises it.

## Pulling the unit together

- Unit 2.2 tried to control what goes in. Unit 2.3 tried to control what gets rewarded. This page is about what to do
  when the people handing out the reward can no longer tell good from bad.
- The techniques fall into a few families:
  - Make the judging task easier: task decomposition and debate.
  - Give the human an AI assistant: recursive reward modelling.
  - Replace the human with an AI following written principles: Constitutional AI and deliberative alignment.
  - Accept imperfect supervision and rely on generalisation: weak-to-strong and easy-to-hard.
  - Detect honesty directly instead of checking correctness.
- The recurring failure modes are worth memorising, because they answer the third part of the exercise for almost any
  technique: persuasion beating truth, collusion between AI systems, tasks that cannot be broken down, errors that
  compound when AI supervises AI, reasoning traces that do not reflect the real reasoning, models that behave well
  only when they think they are being tested, and the fact that even perfect feedback does not guarantee the model
  learned the intended goal.
- That last point is why the course moves next to detecting danger (Unit 3) and to control measures that assume
  training may have failed.

## Optional resources listed on the page (all links)

- What is deliberative alignment? https://blog.bluedot.org/p/deliberative-alignment (read)
- Detecting and reducing scheming in AI models: https://openai.com/index/detecting-and-reducing-scheming-in-ai-models/ (read)
- What is AI debate, and can it make systems safer? https://blog.bluedot.org/p/what-is-ai-debate-and-can-it-make-systems-safer (read)
- Empirical Progress on Debate (video): https://www.youtube.com/watch?v=QzumRZ9NjRw (not read, transcript unavailable)
- Debating with More Persuasive LLMs Leads to More Truthful Answers: https://arxiv.org/pdf/2402.06782 (not read)
- On scalable oversight with weak LLMs judging strong LLMs: https://arxiv.org/pdf/2407.04622 (not read)
- What is Weak-to-Strong Generalisation? https://blog.bluedot.org/p/what-is-weak-to-strong-generalisation (read)
- Weak-to-strong generalization: Eliciting Strong Capabilities With Weak Supervision: https://ar5iv.org/pdf/2312.09390.pdf (not read)
