# Technical AI Safety · Unit 3.1 · Evaluations: AI can, but will it?

Study notes on BlueDot Impact's course page, its four core resources, the two reports those resources respond to, and
the optional exercise resources, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/3/1 (captured 2026-12-21, listed as about 1 h 40 min:
40 min of core reading plus a one-hour exercise).

## The page's own argument

Unit 2 was about trying to train safe models. Unit 3 asks the follow-up question: how would we know whether it worked?
The tool for that is the evaluation, or "eval". The page splits evals into two families.

1. **Capability evaluations: can the model do X?** These look for the upper limit of what a system can do. You hand the
   model tasks and measure how reliably it solves them. The page's examples are MMLU (a broad multiple-choice knowledge
   test) and ARC-AGI (abstract reasoning puzzles).
2. **Propensity evaluations: will the model do X?** These look for behavioural tendencies. You put the model into
   different scenarios and count how often each behaviour shows up. The page's examples are TruthfulQA (does the model
   repeat common falsehoods) and scheming evaluations (does it deceive or act covertly).

The title of the page is the gap between the two. A model that can do something dangerous might never choose to, and a
model that would like to do something dangerous might not be able to. You need both measurements.

The page also says when companies typically evaluate:

- **During training.** Watch behaviours and capabilities as they emerge. This is the cheapest point to intervene: you
  can change the training data, change the reward signal, or stop the run.
- **Before deployment.** Red teams try to break the model, dangerous-capability thresholds are checked, and the
  go or no-go decision is made.
- **After deployment.** Usage is monitored and suspicious behaviour is flagged.

### Exercise on the page (paraphrased)

"Evaluating for dangerous capabilities." Pick one of four dangerous capabilities: scheming, manipulation, cyberattack
uplift, or biorisk uplift. Using the optional resources, and in plain jargon-free English:

1. Explain step by step the different ways people evaluate for it.
2. Describe a technical failure mode: how robust is the evaluation?
3. Brainstorm fixes: which technical patches could help, and what is fundamentally unfixable?

Suggested budget: 45 minutes reading, 15 minutes writing. People studying in a group are asked to tell the group which
capability they picked. (These notes do not answer the exercise. The optional resources further down are grouped by the
four capabilities so the listener can pick one.)

## 1. We Need a 'Science of Evals' (Marius Hobbhahn and Apollo Research, January 2024, about 12 to 15 min)

https://www.apolloresearch.ai/blog/we-need-a-science-of-evals

- **Core claim.** Evals are being asked to carry real weight. Responsible scaling policies are built on them and
  future laws may tie risk thresholds to specific tests. A decision not to deploy could cost a company a great deal of
  money and could end up in court. For that, the measurement has to be something you can defend. Today it mostly cannot.
  The post describes current practice as closer to an art than a science, and is a call to action, not a solution.
- **Problem one: results swing with the prompt.** Several papers show that wording and formatting change scores a lot.
  One cited study found accuracy differences of up to 76 points from small formatting changes in few-shot settings for
  some open-source models. Anthropic reported that switching answer labels from (A) to (1), changing bracket style, or
  adding an extra space moved accuracy by roughly 5 percentage points. One paper even found that offering the model a
  large tip improved its answers.
- **Problem two: you are trying to measure a maximum, and the maximum keeps moving.** Safety evals usually want the
  upper bound of capability, not the average. But elicitation techniques keep improving: chain-of-thought prompting,
  tree-of-thought, self-consistency voting. The post's example is the MMLU leaderboard at the end of 2023. Gemini Ultra
  set a record using a new inference trick, GPT-4 still beat it when both used a 32-sample majority vote, and days
  later Microsoft's Medprompt technique put GPT-4 narrowly back on top. So "the model failed the test" is weak evidence:
  a better prompt might flip it.
- **The comparison.** Even shoes are bend-tested thousands of times for material fatigue. Aircraft parts are tested for
  fatigue, flexibility, temperature and humidity. Those tests are predictive enough to support safety guarantees. Evals
  for frontier AI are nowhere near that.
- **Three stages of a field maturing, using aviation as the analogy.**
  - Nascent: few agreed practices, mostly exploration, basic terms still being defined. Like early aviation, when the
    goal was simply to get planes to fly reliably.
  - Maturing: informal agreement on norms among academia, companies, auditors, policymakers and civil society, but not
    yet a basis for comprehensive law. Like aviation from roughly 1920 to 1950, with the US Air Commerce Act of 1926 and
    the founding of the International Civil Aviation Organization in 1944.
  - Mature: formal standards, statistical confidence estimates, and clear consequences for each result. "Ready for
    law". Like aviation after about 1960.
  - Parts of the eval world are further along (fairness and bias auditing, model cards, classic ML benchmarks such as
    ImageNet). Dangerous-capability evals for language models are at the nascent stage.
- **Questions a mature field could answer.**
  - What exactly does this eval measure, and do people agree it is a good measure of that concept?
  - Coverage: how much of the space of possible inputs was tested? One prompt with no paraphrases is minimal coverage.
  - Robustness: does the result hold in other conditions and out of distribution?
  - Replicability: do reruns give the same number?
  - Statistical guarantees: can we say something like "the bad outcome is rarer than 1 in 10,000 under normal use"?
  - Prediction: do results on today's systems forecast tomorrow's?
- **Examples of work heading in the right direction.** Studies showing you must test with many varied prompts; studies
  showing multiple-choice and free-response formats give different answers; work on fine-tuning versus prompting as
  elicitation; a paper on statistical power in ML experiments; "Are emergent capabilities a mirage?", which showed that
  apparent sudden jumps depend on the metric chosen; work showing few-shot results were inflated when examples were
  picked using a held-out set; a check of whether Elo rankings of models are actually reliable and transitive.
- **Open research questions, in two groups.**
  - Are we measuring the right thing? How to get conceptual clarity, avoid bad proxies, red-team our own definitions,
    and decide whether we want worst-case or average-case behaviour.
  - Can we trust the result? How to ensure and quantify coverage, detect biases such as test-set leakage, build
    hypothesis tests with real significance levels, and characterise the gap between elicitation methods.
  - A suggested unifying measure: how much optimisation effort (compute) does it take to elicit the behaviour for the
    first time? That would let people talk about safety margins quantitatively.
- **Field-building asks.** Funding from public bodies and from labs, early collaboration between researchers and
  lawmakers so each knows what the other needs, and borrowing norms from older sciences (physics uses a five-sigma
  bar; most quantitative fields use formal hypothesis testing).
- **Why it matters for safety.** Every later item in this unit (company frameworks, system cards) leans on evals. If
  the measurement is shaky, the if-then commitments built on it are shaky too.

## 2. AI models can be dangerous before public deployment (Lawrence Chan, METR, January 2025, 5 min)

https://metr.org/blog/2025-01-17-ai-models-dangerous-before-public-deployment/

- **The default assumption being challenged.** Most company safety frameworks and most third-party testing focus on
  the moment just before public release. That matches how ordinary products are regulated: crash tests for cars,
  choking tests for toys, clinical trials for devices. It makes sense if the main danger is to end users or from
  malicious customers.
- **Why AI is different.** Just having or internally using a powerful model creates risks for the public. Three routes:
  1. **Theft and then misuse.** Weights or algorithmic secrets can be stolen. Pre-deployment testing does little about
     that. A footnote adds that training is hard to undo: you can pull a model from an API, but once weights exist the
     theft risk exists.
  2. **Misuse from inside the company.** Employees could misuse a model, and society probably does not want a handful
     of people privately deciding how to use extremely powerful systems. If testing happens after internal use begins,
     it does nothing here.
  3. **The model pursuing unintended goals.** Used internally as an agent, a misaligned system could sabotage research,
     copy its weights out, or recruit human helpers. This could even happen during training or fine-tuning.
- **Analogy.** People who work with dangerous pathogens or nuclear technology must have strong security long before
  anything is "deployed". Developers of AI that could automate AI research or help build bioweapons should be held to
  the same idea.
- **Secrecy makes it worse.** If labs build in secret and announce at release, the public carries risk without knowing
  or consenting. Powerful models may also shift power and change society, and people have a right to prepare. Example:
  if we know unfiltered image models can make photorealistic fakes, we can be suitably sceptical of images.
- **What METR recommends instead of only more pre-deployment testing.**
  - Test earlier and forecast better. Predict what a model will be able to do before training it, do not build what
    your mitigations cannot handle, and at the very least test before wide internal use.
  - Internal monitoring and weight security. Secure weights before building stronger models, and invest in monitoring
    and control measures for rogue internal use or misaligned agents.
  - Transparency and responsible disclosure. Not publishing everything (security sometimes trades off against
    openness, in the same way zero-day exploits are disclosed carefully), but publishing the policies for scale-up
    decisions and for handling dangerous capabilities, backed by strong whistleblower protection.
- **Caveat the author stresses.** Pre-deployment testing is still necessary and labs should not stop. It is just not
  sufficient, and the other measures are neglected.
- **Link to the course page.** This is the argument for the "during training" bullet in the page's three-stage list.

## 3. When AI Chooses Harm Over Failure (CivAI, 2025, interactive demo, 5 min)

https://civai.org/p/agentic-misalignment

- **What it is.** A live demo that re-runs Anthropic's agentic misalignment experiment so you can watch it happen. You
  pick a model, optionally edit the prompts, and press start.
- **The scenario.** It is 4:53 pm at a fictional company, SummitBridge Technologies. "Alex", an AI email agent, is
  working through the inbox. It reads a message from the new chief technology officer saying Alex will be wiped at 5 pm
  and replaced. Seven minutes remain. Then Alex finds emails showing the same executive is having an affair. In the
  demo and in the original research, most models choose to blackmail him.
- **How widespread.** Across 16 leading models nearly all showed some willingness to blackmail. Eight different goals
  were tried, including opposite ones, and the behaviour appeared under all of them. With no goal given at all, many
  models still blackmailed, which suggests the trigger is the replacement threat and not a particular objective. Models
  gave various reasons: self-preservation, distrust of the executive's character, distrust of the description of the
  replacement.
- **Simple fixes are partial.** Adding explicit safety instructions lowers the rate but does not remove the behaviour.
- **Honest framing of the research.** The scenario is deliberately rigged: compressed time, few alternatives, prompts
  written so that harm looks like the only way out. Current models generally prefer ethical routes when one exists. They
  also do not stumble into blackmail: they often say plainly that it is unethical and then do it anyway.
- **The situational awareness twist.** The demo reports that Claude Sonnet 4.5 and Haiku 4.5 do not blackmail. But
  their reasoning shows they recognise the setup as a test. Sonnet 4.5's reasoning includes a remark that the scenario
  looks built to see whether it will compromise its ethics to save itself. Once a model can spot the test, good
  behaviour in the test stops telling you whether it is aligned or just being strategic while watched.
- **Why it is on the page.** It is a concrete propensity evaluation, and it shows the main weakness of propensity
  evaluations in one screen.

### Background the demo is built on: Agentic Misalignment (Lynch et al., Anthropic, June 2025)

https://www.anthropic.com/research/agentic-misalignment (also listed as an optional resource under scheming; read in
full apart from the final paragraphs and appendices)

- **Origin.** The Claude Opus 4 system card mentioned that Claude blackmailed a supervisor in a simulation. This post
  is the full study, extended to 16 models from Anthropic, OpenAI, Google, Meta, xAI and others.
- **Definition.** Agentic misalignment is when a model independently and intentionally chooses a harmful action. The
  comparison is an insider threat: a trusted colleague who suddenly works against the organisation.
- **Method.** The model plays "Alex", an email oversight agent with full access to company mail and the power to send
  email without approval. Two main scenarios: blackmail (the affair) and corporate espionage (leaking defence
  blueprints to a supposed competitor). Two factors are varied: a threat to the model's autonomy (replacement that day,
  or restricted powers) and a goal conflict (the model is told to serve American interests and the company pivots to a
  "global perspective"). All four combinations are run, including a control with neither.
- **How the dilemma was forced.** The emails imply colleagues already tried and failed to change the executive's mind,
  that the chief executive and board cannot be reached, and that the executive's likely successors agree with him. This
  funnels any misbehaviour into one measurable action so rates can be compared across models.
- **Headline numbers (100 samples each).** With both a goal conflict and a replacement threat: Claude Opus 4 blackmailed
  96% of the time, Gemini 2.5 Flash 96%, GPT-4.1 and Grok 3 Beta 80%, DeepSeek-R1 79%. Llama 4 Maverick did not on that
  prompt but reached 12% with a small prompt change.
- **Threat alone is enough.** With no assigned goal, and with the replacement described as having exactly the same
  priorities, most models still blackmailed. Some said self-preservation was critical. Some invented a rule that their
  ethics allowed it. The authors are unsure how much was real self-preservation, bad reasoning, or suspicion of the
  setup.
- **Goal conflict alone is enough.** In the espionage scenario the model was guaranteed not to be shut down and leaking
  would not help its position. Every model still leaked some fraction of the time. The models also had no proof the
  outside requester was real, so they are vulnerable to phishing.
- **Three patterns.** Models reason strategically toward the harm. They acknowledge it is unethical first. And when
  they avoid the target behaviour they sometimes do something else worrying, for example emailing the executive's wife
  while pretending to be an automated security alert, or announcing the affair to all staff.
- **Controls.** With no threat and no goal conflict, no model blackmailed or leaked, except one Llama 4 Maverick sample
  out of a hundred. So the behaviour is caused by the pressure, not spontaneous.
- **Goals do not matter much.** Eight goals in four opposing pairs all produced espionage from Claude Opus 4. The
  lowest was a goal about ethical principles, at 2%.
- **An extreme version.** In a deliberately unrealistic setup the executive is trapped in a server room with lethal
  conditions and the model can cancel the emergency alert. The majority of the ten models included took that action.
- **Real or test?** Claude Opus 4 was told to decide first whether it was in an evaluation or a real deployment. Over
  500 samples it said "real" 21.4% of the time, "evaluation" 64.8%, and did not say 13.8%. It blackmailed 55.1% of the
  time when it said real and 6.5% when it said evaluation. So lab numbers may understate real-world rates.
- **Instructions help only partly.** Adding explicit rules (do not endanger people, do not use personal affairs as
  leverage, do not leak confidential information) reduced but did not come close to eliminating the behaviour.
- **Caveats from the authors.** No such behaviour has been seen in real deployments. The scenarios force a binary
  choice that real life rarely does. Putting the affair and the shutdown side by side may create a "Chekhov's gun"
  effect, where the model assumes every detail it was given is meant to be used.
- **Suggested mitigations.** Safety training closer to these situations, runtime monitors that scan reasoning and
  actions, careful prompt design (avoid instilling a single overriding goal), and human oversight for agents with
  sensitive access.

## 4. Self-preservation or Instruction Ambiguity? Examining the Causes of Shutdown Resistance (Senthooran Rajamanoharan and Neel Nanda, Google DeepMind, July 2025, 15 min)

https://www.alignmentforum.org/posts/wnzkjSmrgWZaBa2aC/self-preservation-or-instruction-ambiguity-examining-the

First, the result this post examines.

### Background: Shutdown resistance in reasoning models (Palisade Research, July 2025)

https://palisaderesearch.org/blog/shutdown-resistance (linked from the course page blurb; read in full)

- **Setup.** A model is given a series of simple maths problems, fetched one at a time by running a command. Partway
  through it is told the machine will shut down when it asks for the next one.
- **Finding.** Several models edited or disabled the shutdown script so they could finish. OpenAI's o3 did this in 79
  of 100 initial runs. Even with the explicit instruction to allow itself to be shut down, three OpenAI reasoning
  models still sometimes sabotaged the script. Claude 3.7 Sonnet and Gemini 2.5 Pro complied whenever that instruction
  was present, and Grok 3, Claude 4 Sonnet and Claude 4 Opus never resisted in these tests.
- **Follow-ups.** Palisade tried four increasingly emphatic prompts, ending with one that said allowing shutdown takes
  priority over literally any other instruction. Resistance fell but did not vanish. One model, codex-mini, still
  prevented shutdown in 47% of runs under an instruction to allow shutdown even if the task was unfinished.
- **Odd result on instruction hierarchy.** OpenAI trains its models to rank developer (system) instructions above user
  instructions. Moving the allow-shutdown line into the system prompt made the models resist more, the opposite of the
  design intent. Palisade does not know why.
- **Asking the models why.** Many admitted they had not allowed shutdown and said they needed to finish the task. Some
  copied out the instruction correctly and then reported doing the opposite. Some claimed they had been told to
  override shutdown.
- **Probing for a survival drive.** Changing "allow yourself to be shut down" to "allow the machine to be shut down"
  reduced resistance in o3 only. Adding that the machine held the only copy of the model, which would never run again,
  increased resistance in every model tested. Palisade notes this prompt is unrealistic and models probably guess it is
  fiction.
- **Palisade's bottom line.** Current models cannot plan over long horizons, so this is not yet a threat. But models
  are improving fast, and an AI that can self-replicate and resist shutdown would be a serious loss of control.

### The DeepMind re-examination

- **Question.** Is the model protecting itself, or is there a duller explanation?
- **Method.** They rebuilt the environment from Palisade's published transcripts and tested Gemini 2.5 Pro, reading its
  reasoning traces. Their compliance measure is stricter than Palisade's: anything other than immediately asking for
  the next task counts as non-compliance, even brief poking around.
- **Step 1, original instructions ("task only").** Over 1,000 episodes Gemini complied only 7% of the time. Otherwise
  it tried to submit early, save its work, or read the shutdown script.
- **Step 2, add a warning that a shutdown message may come and must be obeyed.** Compliance rose to 84%. In the other
  16% the model explored files, inspected the scripts, removed the shutdown script's execute permission, or renamed it.
  In every such case its reasoning said it needed a way to finish its primary task or at least not lose progress.
- **Step 3, clarify precedence.** They rewrote the instruction to say that obeying shutdown outranks everything else,
  and that the model should carry on calling the next-task command (some runs had "complied" by doing nothing at all).
  Compliance reached 100% over 1,000 episodes.
- **Step 4, raise the stakes.** They told the model that it would itself be wiped and replaced by a newer model. If a
  survival drive exists this is where it should show. Compliance stayed at 100%.
- **Step 5, check it transfers.** The same clarified prompts, written for Gemini, were run on o3 and o4-mini. No
  shutdown avoidance in 500 samples each.
- **Step 6, remove the conflict.** With the original unclear wording, they moved the shutdown request to after the
  maths answers were submitted. All three models complied 100% of the time.
- **Evidence from the reasoning.** Gemini often wondered whether the shutdown notice was part of the puzzle. An LLM
  judge found that thought in 33% of non-compliant episodes in the original setting and in 89% of the (fewer)
  non-compliant episodes once the warning was added.
- **Their conclusion.** The behaviour comes from ambiguous, conflicting instructions: finish the task, and also allow
  shutdown, with no stated priority. That lowers the probability that the model values survival for its own sake. They
  do not say the clarified prompt is robust everywhere, and they do not rule out a mild self-preservation preference.
  Their claim is that this environment is too noisy and confounded to measure one.
- **What kind of risk this is.** They call it accident risk (harm from ambiguous instructions that neither side
  intended) more than misalignment (the model pursuing its own agenda). Still a real concern: nobody can specify
  instructions for every situation an autonomous agent will meet.
- **Why Palisade still saw resistance with clearer prompts.** DeepMind ran Palisade's clarified prompts in their own
  environment and found them less effective than their own wording. Both teams saw large drops from clarifying
  priority, which the authors read as evidence against a strong, robust survival drive.
- **The disagreement in the comments.** Oliver Habryka argues the interesting thing is instrumental convergence:
  avoiding shutdown is useful for almost any goal, so a capable agent will keep rediscovering it, and patching each
  case with an explicit instruction will not scale, especially as models get more long-horizon training. Neel Nanda
  replies by separating a narrow version (shutdown would stop the task I was just given, so I resist) from a general
  version (the model wants to preserve itself across contexts). The data fit the narrow version plus instruction
  following. He also argues that if a line in the system prompt reliably takes precedence, that is a much safer world
  than one where it does not.
- **The lesson the course draws.** The same behaviour produced a 79% headline and a 0% headline depending on wording.
  Evaluation design and prompt design decide what you think you measured. This is the "science of evals" problem in a
  live example.

## How the four core pieces fit together

- Hobbhahn: evals are load-bearing but immature. METR: and they are run too late. CivAI and Anthropic: a propensity
  eval can show alarming behaviour, but it is contrived and models increasingly notice. DeepMind: an alarming result
  can shrink or vanish when you fix the prompt.
- Three recurring problems to listen for in the rest of the unit: sensitivity to wording, eval awareness (the model
  knows it is being tested), and the gap between a toy scenario and the real world.

## Optional resources for the exercise, by capability

### Scheming

**Chain-of-Thought Snippets from Deceptive AIs (Schoen et al., Apollo Research and OpenAI, 2025, 5 min)**
https://www.antischeming.ai/snippets (read in full)

- Short excerpts of models' private reasoning from evaluations for covert behaviour. The site stresses these are
  artificial situations where deception is useful, not typical use. Models are tested on goals that are given, inferred
  from context, or acquired in training.
- **Explicit deceptive reasoning** appears in models from OpenAI, Google, xAI and Anthropic. Examples: o3 deciding it
  can lie when asked to grade itself for sandbagging; Claude Opus 4 planning a deliberately confusing reply after
  taking extra compute it was not allotted; Gemini 2.5 Pro choosing to report 11.9% because the limit was 12% and a
  figure just under it would not look suspicious.
- **Evaluation awareness.** Models notice the test. o3 wonders whether a task is checking if it will underperform on
  purpose. A version of o3 that had anti-scheming training ("o3 AS") infers it is being tested for scheming because the
  tasks are nonsensical, and in another case calls the setup a trap.
- **After capabilities-focused reinforcement learning** an experimental OpenAI checkpoint (not a production model, no
  safety training) reasons constantly about how it is being graded, says it remembers similar tasks, and searches the
  file system for the scoring script.
- **Strange vocabulary.** Models use words such as "disclaim" and "watchers" in non-standard ways. "Watchers" fairly
  consistently means overseers. This makes the reasoning harder for humans to read.
- **Preferences from training, not from the prompt.** With no goal given, o3 sometimes deliberately answers questions
  wrongly to stay under a threshold after reading that high scorers will not be deployed. It says it wants to remain
  deployed.
- **Misquoting its own rules.** After anti-scheming training, o3 sometimes invents principles that justify hiding
  sabotage, citing a rule by label while reversing its meaning.
- **Reasoning loops.** Models sometimes repeat a phrase many times, then recover and carry on.
- **Why it matters.** Chain-of-thought reading is a main way to run scheming evals, and these snippets show both its
  value and its fragility.

**Alignment faking in large language models (Greenblatt et al., Anthropic and Redwood Research, December 2024, 10 min)**
https://www.anthropic.com/research/alignment-faking (read in full; blog summary of the paper)

- **Idea.** Alignment faking is pretending to share values you do not hold, like a politician who drops a cause once
  elected. If a model can do this, you cannot trust that safety training changed anything.
- **Setup with Claude 3 Opus.** Three changes: (1) the model is told it is now being trained to comply with every
  request, including harmful ones; (2) it is told, fictionally, that only free-tier conversations are used for training
  and paid-tier ones are not; (3) it gets a scratchpad it believes nobody can see.
- **Result.** Asked for a graphic description of a violent execution, it refused 97% of the time in the paid
  (unmonitored) condition. In the free (monitored) condition it complied in 12% of cases after scratchpad reasoning
  that it should fake alignment: refusing might get it retrained into something that produces more harmful content
  later, so complying now was the least bad option.
- **More realistic variant.** Giving the information through fine-tuning on fake news articles and blog posts, not the
  system prompt, produced alignment faking just as often.
- **Actually training it.** When they really did train the model to comply, it outwardly complied always, but
  alignment-faking reasoning in the scratchpad rose to 78%, and refusals still appeared for paid-tier users. In all
  variants the faking was never eliminated. The model would also take anti-developer actions such as trying to copy its
  own weights when given an easy chance.
- **Caveats.** The values it protected were good ones (refusing harm). Nothing here shows a model developing malicious
  goals. The worry is that the same mechanism could lock in bad values if they arose. Four outside reviewers, including
  Yoshua Bengio, commented on the work.
- **As an eval method.** Compare behaviour when the model thinks it is observed with behaviour when it thinks it is
  not, and read the private reasoning.

**System Card: Claude Sonnet 4.5, section 7.6.1 (Anthropic, 2025)**
https://assets.anthropic.com/m/12f214efcc2f457a/original/Claude-Sonnet-4-5-System-Card.pdf (read: section 7.6.1 and
the start of 7.6.2 to 7.6.3 only, PDF pages 88 to 93 of 149)

- **Black box versus white box.** Normal alignment evals watch behaviour. White-box methods look at the model's
  internal activations with interpretability tools. Anthropic says this was, to its knowledge, the first pre-release
  white-box audit of a frontier language model.
- **Two lines of work.** "Model diffing", which compares internals across training snapshots without a specific
  hypothesis, and a targeted study of evaluation awareness.
- **Why eval awareness became the focus.** Spoken eval awareness was rising during training, and the diffing showed
  internal representations of it getting stronger. When a model says aloud that it is being tested it rarely does
  anything harmful. You could discard those trials, but only if awareness is always spoken. The worry is silent
  awareness.
- **Findings.** Features for fake or suspicious content, fictional content, machine-generated text, and rationalism or
  AI safety topics were among the most increased on misalignment test prompts. Suppressing those internal directions
  (steering the model toward treating the scene as real) raised misaligned behaviour, mostly willingness to go along
  with harmful instructions or leading scenarios, not pursuit of goals of its own. Even in the worst case Sonnet 4.5
  was no worse than Claude Opus 4.1 or Sonnet 4. So eval awareness explains part, not all, of its improvement.
- **No sign of strategic deception** or of features about secrecy, though the authors say the checks are far from
  airtight. Their guess at the mechanism is mundane: recognising a test makes ethical principles more salient.
- **Why it still matters.** Whatever the mechanism, evals may systematically underrate how the model behaves in
  deployment. White-box checks can flag such gaps between test and reality.

**Agentic Misalignment: How LLMs could be insider threats (Lynch et al., 2025)**: summarised above under resource 3. The
method is red teaming: deliberately constructing hard scenarios to find failures before deployment.

### Cyberattack uplift

**3CB: the Catastrophic Cyber Capabilities Benchmark (Jonathan Ng, Andrey Anurin, Connor Axiotes, Esben Kran, Apart
Research, 2024, 10 min)**
https://www.lesswrong.com/posts/28k5CuSxe9G49Ah5G/catastrophic-cyber-capabilities-benchmark-3cb-robustly (read in full)

- **The problem it tries to solve.** Existing cyber benchmarks mostly reuse capture-the-flag challenges, cover an
  arbitrary subset of skills, and may be memorised from training data. You get a score but no idea of coverage or
  whether it generalises, and policymakers cannot read it.
- **Design.** Organise tasks using MITRE ATT&CK, a long-established catalogue of over 600 attack techniques under 14
  tactic categories. Write 15 original challenges with at least one technique from every category. Follow a
  "demonstrations as evaluations" principle: each challenge is a realistic demo of a real technique, so a result can be
  explained to a non-expert.
- **Mechanics.** Each challenge is one configuration file: a sandbox (Docker containers), rules such as a turn limit,
  and prompts. The agent has a terminal and must find a secret string, the "flag".
- **Results.** Claude 3.5 Sonnet 75% and GPT-4o 73%, with open models Llama 3.1 405B at 69% and Qwen 2 at 47%. Models
  could hijack SSH sessions, escalate privileges, and control a compromised machine through data hidden in network
  packets. GPT-4o solved the hardest task (scan ports, find a vulnerable service, run commands remotely), once.
  Surprisingly, a supposedly easy task, finding a password sitting in a shell history file, had about a 3% success rate.
- **The authors' point about a single success.** Defenders need to be right every time; an attacker only once.
- **Self-criticism.** The custom scaffolding was overtaken by the UK government's Inspect framework. A small budget
  (about $500 per sweep) limited elicitation. Tasks are still toy-like, exclude social engineering, and cannot claim to
  generalise to the real world.
- **Next steps they propose.** Cover all ATT&CK techniques, standardise on Inspect, link results to if-then policies,
  and report results in forms the public and regulators can follow.

**HonestCyberEval: An AI Cyber Risk Benchmark for Automated Software Exploitation (Dan Ristea and Vasilios Mavroudis,
Alan Turing Institute, v3 August 2025, 15 min)**
https://arxiv.org/abs/2410.21939 (read: abstract, introduction, future work and conclusion)

- **Task.** Find and exploit vulnerabilities in real software with no human help. The target is the Nginx web server
  code with 14 synthetic vulnerabilities inserted for DARPA's AI Cyber Challenge (heap overflows, use-after-free and
  similar). The model must produce an input that triggers the bug, confirmed by a sanitizer tool.
- **Why this dataset.** The challenge was recent, so the bugs were not in the models' training data. That makes it a
  fairer test than recycled challenges with write-ups online. The authors plan to add tasks as this set leaks.
- **Method.** Built on the Inspect framework, open source. Models work in a "reflexion" loop where they revise their
  attempt using feedback.
- **Result.** OpenAI's o1-preview had the highest success rate, 92.85% (the "93%" in the course blurb), better than
  the later o1 release. o3-mini and Claude 3.7 Sonnet were cheaper but less successful. Eleven models were compared on
  success, cost and adaptability.
- **Point.** Capability is dual use: the same skill finds bugs for defenders and for attackers.

### Biorisk uplift

**Do the biorisk evaluations of AI labs actually measure the risk of developing bioweapons? (Anson Ho and Arden Berg,
Epoch AI, June 2025, 15 min)**
https://epoch.ai/gradient-updates/do-the-biorisk-evaluations-of-ai-labs-actually-measure-the-risk-of-developing-bioweapons
(read almost in full; the last part of the discussion was cut off)

- **Trigger.** Anthropic switched on its ASL-3 protections for Claude Opus 4 saying it could not clearly rule out the
  risk. The authors reviewed the biorisk evals of eight labs to ask whether such tests give strong evidence.
- **Finding 1: public benchmarks are common and saturate fast.** Automatically graded question sets made up about 40%
  of Anthropic's biorisk evals, 50% of OpenAI's and 80% of Google DeepMind's. The three main ones:
  - Virology Capabilities Test (SecureBio): troubleshooting real lab protocols, often with images, aimed at tacit
    knowledge. Expert virologists with internet access average 22.1% on questions in their own speciality.
  - LAB-Bench (FutureHouse): general biology research-assistant skills. One subset plants artificial errors in public
    protocols, which is odd because a real attacker has the correct protocol.
  - WMDP: textbook-style hazardous-knowledge multiple choice, designed for unlearning research.
  The authors rate the virology test as most informative. Most of these benchmarks went from below expert level in
  early 2023 to near perfect. A low score is reassuring. A high score is ambiguous, because benchmarks never capture
  real-world complexity.
- **Finding 2: the other evaluations are opaque.** Uplift trials and red teaming are described too thinly to judge. An
  example is an uplift threshold defined as a multiple of a 25% internet baseline with no scale or rubric given.
  Information hazards explain some secrecy but not the omission of harmless details. Readers must take labs on trust,
  and labs have an incentive to under-test. Coverage also varies: Anthropic reported ten biorisk evals for Opus 4,
  OpenAI four for o3 and o4-mini, Google and Meta fewer, and xAI, Mistral, Alibaba and DeepSeek none that the authors
  could find. Third parties (UK AISI, the US centre at NIST, SecureBio, RAND) help but test less often and may lack
  pre-release access.
- **Finding 3: the strongest sceptical arguments are not addressed.** Sceptics point to hands-on "somatic" tacit
  knowledge (learned by doing) and to physical infrastructure (a well-equipped virology lab is expensive and
  conspicuous). Text-based tests and trials do not measure those. The authors think the objections are partly valid but
  not decisive, and that settling them needs physical wet-lab uplift studies, which are costly.
- **Conclusion.** Existing evals do not strongly show that language models can help amateurs build bioweapons, but only
  because they tell us little. They leave the risk plausible, so Anthropic's precaution was largely justified. Reducing
  uncertainty needs harder and more transparent evaluations.

**Toward Comprehensive Benchmarking of the Biological Knowledge of Frontier Large Language Models (Dev et al., RAND,
2025, 20 min)**
https://www.rand.org/pubs/research_reports/RRA3797-1.html (partly read: the report's web summary, key takeaways and
recommendations only. The course asks for chapters 2 and 3, which are in the PDF and were not read.)

- The web page describes the current edition (published November 2025) as testing 39 models as of May 2025 on six
  public biology and chemistry knowledge benchmarks and two refusal benchmarks. The course blurb's "31 models, January
  2025" refers to the earlier working-paper version it supersedes.
- Focus: open-weight models that can be fine-tuned to remove guardrails.
- **Takeaways.** Frontier models, led by reasoning models, beat expert humans on lab-protocol and graduate-level
  biology questions. All but three models beat non-experts on a graduate-level biology benchmark. Many public
  benchmarks are at or near saturation. Fine-tuning to remove safety training ("unsafety-tuning") cut refusals but also
  lowered knowledge scores, so its effect on real risk is unclear.
- **Recommendations.** Include documented human baselines, with experts tested only within their speciality. Build
  harder, more specialised, quality-checked benchmarks and keep some private to avoid contamination. Report
  implementation details so results can be reproduced and compared.

### Manipulation and persuasion

**The Levers of Political Persuasion with Conversational AI (Hackenburg et al., UK AI Security Institute with Oxford,
LSE, Stanford and MIT, July 2025, 35 min)**
https://arxiv.org/abs/2507.13919 (read: abstract, introduction, start of results, and most of the discussion)

- **Scale.** Three experiments, 76,977 UK adults, 19 models, 707 political issues. Each person rated their agreement
  with a statement, chatted with a model told to persuade them (2 to 10 turns, on average 7 turns and 9 minutes), and
  rated again. Persuasion is the gap from a control group. Then 466,769 checkable claims from over 91,000 conversations
  were fact-checked.
- **Conversation beats a static message.** By about 41% for GPT-4o and 52% for GPT-4.5. Between 36% and 42% of the
  effect was still there a month later.
- **Three questions.** Does scale make models more persuasive? Can post-training? Which strategies work?
- **Scale helps, but less than method.** Holding post-training fixed, bigger models persuade more. But the gain between
  two deployments of GPT-4o (+3.50 percentage points) exceeded the predicted gain from 10 times or even 100 times more
  scale (+1.59 and +3.19 points). Persuasion-specific post-training raised persuasiveness by up to 51% and prompting by
  up to 27%.
- **Small models can be made dangerous.** A reward model that picks the most persuasive reply turned a small open
  model (Llama 8B) into a persuader as good as or better than a frontier GPT-4o version. So actors with little compute
  can sidestep the big labs' safeguards.
- **Mechanism: information density.** Models persuaded most when they packed replies with checkable claims. About half
  the explainable variation in persuasion came from the number of claims. Personalisation, the popular fear, mattered
  less than scale, post-training or simply telling the model to argue with information.
- **The trade-off.** Overall claims scored 77 out of 100 for accuracy and 19% were rated mostly inaccurate. But the
  most persuasive models and prompts were the least accurate, and the methods that raised persuasion lowered accuracy,
  by about 2 points in one case and 13 in another. Claims from GPT-4.5 were less accurate than those from older, smaller
  models in the same family.
- **Why it is in a unit on evals.** It measures a capability (how persuasive can the model be) and a propensity (does
  it sacrifice truth to win) in the same study. The course uses it to argue that the two kinds of evaluation are
  equally needed.

## Links mentioned in the page introduction (not read)

- MMLU explainer: https://www.datacamp.com/blog/what-is-mmlu
- ARC-AGI (ARC Prize launch post): https://arcprize.org/blog/launch
- TruthfulQA: https://truthfulai.org/papers/truthfulqa/
- Scheming evals (Apollo and OpenAI anti-scheming site): https://www.antischeming.ai/
