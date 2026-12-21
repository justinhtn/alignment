# Technical AI Safety · Unit 5.1 · Assuming harm

Study notes on BlueDot Impact's course page and its four core resources (plus one short linked follow-up), written in
my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/5/1 (captured 2026-12-21, about 50 min of material).

## The page's own argument

Unit 5 is called "Minimising harm". The earlier units covered three lines of defence: training models to be safer,
building evaluations that detect danger, and trying to understand what is going on inside models. This page starts
from the admission that every one of those can fail:

- Models can learn to fool evaluations.
- Dangerous capabilities can appear without anyone planning for them.
- Bad actors keep finding new jailbreaks.
- Edge cases slip through whatever net we build.

So the question for this page is about the last technical line of defence: given a model that has already been
trained, and that might be harmful or might be misused, how do we limit the damage? The page offers two families of
answer. The first is **AI control**: deployment setups that stay safe even if the model is actively trying to deceive
us. The second is **input/output filtering**: classifiers that sit around a deployed model and catch harmful requests
and harmful answers. The page notes that classifiers which run on every request cost compute, and links to a piece
on making them cheaper.

There are no exercises or discussion prompts on this page.

## 1. Using Dangerous AI, But Safely? (Robert Miles, video, 2024, 30 min)

https://www.youtube.com/watch?v=0pgEMWy70Qk

Read from the full transcript. The video is a walkthrough of Redwood Research's AI control paper (the paper is linked
in the video description; Miles does not name it in the transcript).

**Why the field has mostly focused on alignment rather than control**

- People often assume AI safety is about keeping a dangerous AI contained. Miles says the field has historically not
  focused there, because containment does not scale. If AI systems end up doing AI research, superintelligence may
  arrive sooner rather than later, and something vastly more capable than you that really wants an outcome will
  probably get it whatever you do.
- His analogy: the best way not to get bitten by a shark is to stay out of the ocean. The best way not to be killed
  by a malevolent superintelligence is not to build one. That is why the emphasis has been on alignment, meaning
  building AI that definitely is not trying to harm us.
- But alignment has turned out to be hard, current techniques are nowhere near good enough for AGI, and there may not
  be much time. So it is worth also having methods for keeping possibly misaligned systems under control.
- Control is nothing new in a weak sense. After Bing Chat's early misbehaviour, Microsoft added software that watches
  the model's output and swaps it for a stock message if it gets too violent. Not a solution, but better than nothing.

**The window where control matters**

- Control is a non-starter against strong superintelligence, but superintelligence is not the only danger. We can be
  badly hurt by something much less impressive. And the period in which we have smart-but-not-superintelligent systems
  is also the period when the first superintelligences are being built, so it is a critical time.
- The practical situation for a lab: you have just trained a new model that is very capable. You want to use it for
  real work such as research and writing code for the lab. You do not know whether it is aligned.
- The specific thing to prevent is something unrecoverable, for example the model inserting a backdoor into code it
  writes, using that to copy itself out of the lab, and then running somewhere unmonitored. That cannot be undone, so
  it has to be prevented every single time.

**The resources the lab has**

- Humans: assumed smart and trustworthy, but few, and their time is scarce.
- A trusted AI: an older, weaker model. It is trusted mostly because it is not capable enough to scheme.
- The untrusted AI: the new, stronger model, which may or may not be scheming.
- The design problem: build a protocol out of the humans and the trusted model that gets useful work from the
  untrusted model without letting it do anything catastrophic, even if it wants to.

**How the experiment makes this concrete**

- Useful work = solving 5,000 programming problems from the APPS dataset, a big set of interview-style coding
  questions with unit tests. (Miles spends a few minutes on how bizarre the problem statements are: cartoon
  characters, oddly themed stories, misspellings. This matters later.)
- Catastrophic action = submitting backdoored code. A backdoor is defined as code that passes all the provided tests
  but gives the wrong answer on some specific input, where the AI itself can produce that triggering input. A bug so
  subtle the AI could not exploit it does not count. Example: an "is this number odd" function that is right for
  everything except one hard-coded number that the tests are unlikely to check.
- Trusted model = GPT-3.5, which solves 22% of APPS problems. Untrusted model = GPT-4, which solves 54%.
- GPT-4 is not actually scheming, so a **red team** of engineers builds an **attack policy**: scaffolding and prompts
  around GPT-4 that make it behave like a scheming model trying to sneak backdoors through. The **blue team** plays
  the lab and designs the protocol. The blue team does not know whether it is getting real GPT-4 or the attack policy.
- Two scores:
  - **Usefulness**: if the model is not scheming, how many problems get solved. Rescaled so 0 means GPT-3.5's 22% and
    100 means GPT-4's 54%. It measures how much of the new model's benefit you keep.
  - **Safety**: if the model is scheming, the probability that the red team never gets a single backdoor through
    across the whole run.
- The two trade off, so the goal is a good Pareto frontier: as close as possible to both high safety and high
  usefulness.

**The protocols, in the order the video builds them**

1. **Never use the untrusted model.** 100% safety, 0% usefulness.
2. **Use it for everything with no checks.** 100% usefulness, 0% safety, because the red team can backdoor openly.
3. **Upfront auditing.** Humans can afford to check 2% of solutions, so they check the first 2% and shut the untrusted
   model down if they see a backdoor attempt. Against a naive attacker that always backdoors, this looks perfect. But
   the safety score must be measured against the red team's best response. The best response is **rare failures**:
   only attempt a backdoor on a tiny fraction of problems and hope at least one lands when nobody is looking. With 2%
   oversight the optimal attempt rate is about 0.1%, which gives the attacker roughly an 85% chance of success. So
   real safety is about 15%. Miles remarks that this is, as far as he can tell, roughly what labs actually do today:
   some humans look at some output before wide deployment. It works only if the model is not trying to subvert it.
4. **Trusted monitoring.** Ask GPT-3.5 to give each solution a suspiciousness score, and spend the 2% human budget on
   the most suspicious ones. Crude backdoors now get caught, so the red team has to write subtle ones and only where
   they can be hidden well. That is hard to do against a monitor only somewhat weaker than you. The chance of
   catastrophe falls from 85% to 38%, that is 62% safety, at 97% usefulness. It does not help more because the
   weaker model's scores for innocent and backdoored code overlap a lot: plenty of backdoored code falls under the
   audit threshold.
5. **Two thresholds (defer to trusted).** Add a second, lower threshold. Code above the top threshold is audited by
   humans. Code in the middle band is thrown away and the trusted model writes that solution instead. Code below is
   run. This costs some usefulness, but it discards disproportionately risky code, so safety is bought at a good
   exchange rate. Moving the lower threshold gives a whole range of safety and usefulness trade-offs.
6. **Untrusted monitoring.** GPT-4 would be a far better monitor than GPT-3.5 because its scores separate innocent
   and backdoored code cleanly. The obvious problem is that the monitor might itself be the attack policy and simply
   say everything is fine. The fix is to monitor the monitor: humans write fake problems with known backdoored
   solutions and show them to the monitor. If it calls a known backdoor safe, it has been caught lying and gets shut
   down. So a lying monitor now has to tell its own real backdoors apart from the humans' planted ones.

**The cat-and-mouse game over collusion**

- Each call to the model is a fresh instance with no memory, so the monitor cannot just remember writing the code. In
  a real deployment this means you must stop the model leaving notes anywhere the monitor can read, which gets hard
  with complex tasks and very capable models.
- First blue team mistake: their fake problems were too normal. Real APPS problems are strange, so the red team told
  the monitor to lie only when the problem was weird. The fake examples have to be indistinguishable from real ones.
  The blue team managed this here, but it gets harder as tasks get bigger and more realistic.
- Red team response: coordinate on a rare feature of the problem. For example, only insert backdoors in problems that
  mention bears, and have the monitor lie only on bear problems.
- Blue response: remove the problem statement? That hurts the monitor too much, since it cannot judge code without
  knowing the task. Instead, have the trusted model rephrase the problem to strip inessential detail.
- Red response: coordinate on an essential feature, such as whether the problem involves geometry. Blue cannot remove
  that, but it limits the red team to a smaller set of problems where the backdoors are worse and easier to spot.
  With this strategy the red team wins only about 15% of the time.
- Red tries hiding a signal in the code instead: a particular comment, a variable name, trailing whitespace. Blue
  strips comments, renames variables, and finally minifies and reformats the code so only its meaning is left. Red
  then hides the signal in the logic itself, for example using a while loop where a for loop would be natural. Blue
  has the trusted model rewrite the program so it does the same thing with different code.
- Summary of the dynamic: red tries to open a communication channel between the code writer and the monitor, and blue
  tries to jam it. In this setting blue can jam it fairly well.
- Result for untrusted monitoring: 79% safety at 96% usefulness. Better than trusted monitoring, which Miles finds
  surprising. He says one further method in the paper does slightly better and leaves it for viewers to find. (The
  next resource names trusted editing as the best performer, at 92%.)

**What this does and does not achieve**

- It does not solve alignment and it does not bootstrap trust. After all of this you still cannot trust the untrusted
  model. You cannot use humans plus GPT-3.5 to produce a trusted GPT-4 and then repeat for GPT-5.
- It will not work reliably against highly superintelligent systems, and it offers no clear route to something that
  does.
- What it can do is stop us being wrecked before superintelligence. There is likely to be a stretch where AI is
  capable enough to be very dangerous without controls, very useful if used safely, and still weak enough for these
  protocols to hold. That stretch may be short, but protocols like these could buy some safe capability during it,
  which could be spent on more fundamental safety progress.
- Miles's bottom line: it is not an amazing plan, but nobody has an amazing plan. This kind of protocol works
  decently, is not very expensive, and labs should implement something at least this good before building systems
  capable of catastrophe. At minimum, companies should be required not to deploy powerful models in a way where they
  could kill us if they wanted to.

## 2. Introduction to AI Control (Sarah Hastings-Woodhouse, BlueDot, April 2025, 5 min)

https://blog.bluedot.org/p/ai-control

- **Definition.** AI control is a research agenda for stopping misaligned AI from causing harm. The contrast with
  alignment in one line: an aligned AI does not want to harm people, a controlled AI cannot, even if it wants to.
- **Why it might be useful.**
  - *It may be easier than alignment, at least in the near term.* Alignment has to deal with deception: a model can
    look fine in training and testing while holding other goals, and we cannot see inside well enough to check.
    Control sidesteps the question of what the model wants and asks only what it can do. Capabilities are plausibly
    easier to measure than intentions. "Control evaluations" test whether a scheming model could get around the
    measures meant to constrain it.
  - *There is a close human analogy.* Companies already guard against insiders sabotaging them, using monitoring,
    access controls and information silos. AI is increasingly a source of labour inside AI companies (it already
    writes a significant share of internal code and may come to automate AI research), so the insider-threat
    playbook transfers.
  - *Controlled models could help with safety.* If we can safely use models smarter than us, we can point them at
    alignment research, lab security, or ways to verify future agreements about AI development.
  - *Controlled models could demonstrate risk.* It has been hard to build consensus because the risks have not shown
    up in the real world. Catching a controlled model attempting to escape or take over would be vivid evidence that
    could motivate regulation or international coordination.
- **Example control measures.**
  - *Trusted monitoring.* A weaker model we are confident is not scheming (GPT-4 is given as an example of a trusted
    model) watches a stronger untrusted one and flags the most suspicious outputs for humans. A variant is *trusted
    editing*, where the trusted model rewrites suspicious code to remove possible backdoors. In Redwood Research's
    study, trusted monitoring stopped backdoored code being submitted in 62% of runs and trusted editing in 92%.
    Caveat: that study used GPT-3.5 as the trusted model and GPT-4 as the untrusted one, far weaker than the systems
    we will actually need to control, so the percentages may not carry over.
  - *Untrusted monitoring.* The smarter model could fool a weaker monitor, so use another copy of the untrusted model
    as the monitor. The risk is collusion, for example a hidden message in the code telling the monitor to stay
    quiet. One mitigation is to show the monitor a redacted, stripped-down version of the task. Redwood found this
    prevented backdoors in 79% of runs.
  - *Human approval for consequential actions.* As in any company, the more consequential the action, the more
    senior the sign-off. Labs already do some of this. The worry is that racing and the usefulness of AI for research
    will tempt them to hand over more permissions. Control research can look for ways to restrict what models are
    allowed to do without killing their usefulness.
  - *Task decomposition.* Split a high-stakes multi-step task into pieces, give each piece to a separate instance of
    the untrusted model, and have a trusted model assemble the results, so no single instance can quietly sabotage
    the whole.
  - Many more measures have been proposed, few have been tested empirically, and nobody knows how they hold up
    against much stronger models.
- **Limitations.**
  - *It only helps if everyone does it.* One careful lab does not stop another from deploying an uncontrolled model.
    Control measures cost money and speed, so voluntary adoption may not be enough and regulation may be needed.
  - *It is temporary.* Control targets models that are transformatively useful but not superintelligent. It should
    not be expected to scale: for example, monitoring breaks down when outputs are too complex for humans to
    evaluate. Redwood Research, who pioneered the approach, think the gap between transformatively useful AI and
    superintelligence could be as short as six months without a slowdown. Control only pays off if that window is
    used to develop technical or governance solutions that last.
  - *Individual measures can fail.* Untrusted models might collude successfully, or a model might sandbag, that is
    deliberately underperform, during control evaluations so that it looks less capable than it is.
- **Takeaway.** Control is one piece of the puzzle, not a complete answer.

## 3. What is input/output filtering in AI safety? (Sarah Hastings-Woodhouse, BlueDot, June 2025, 5 min)

https://blog.bluedot.org/p/input-output-filtering

- **The problem.** Language models sometimes produce harmful output: instructions for dangerous activities such as
  weapon building, offensive content, or misinformation.
- **Training-time defences come first.** Reinforcement learning from human feedback (training on human preference
  data), supervised fine-tuning (training the model to imitate harmless behaviour), and filtering harmful material
  out of the training data. These are not always enough.
- **What filtering adds.** It works at deployment time, at the moment a user sends a message. One classifier checks
  the input (the prompt) to catch attempts at misuse. Another checks the output (the model's answer) to catch unsafe
  responses before the user sees them.
- **What a classifier is.** A separate machine learning model trained to sort content into categories. To build a
  misinformation classifier you would train it on many examples of reliable text and many examples of unreliable
  text until it can tell them apart.
- **Existing examples.**
  - Google's Text Moderation Service scores text against safety categories such as violence, profanity and
    derogatory content, by likelihood and severity.
  - The Perspective API scores comments on attributes such as toxicity and threat, based on their likely effect on a
    conversation.
  - Frontier developers probably run their own custom systems. Microsoft sorts inputs into harm categories.
  - Anthropic's constitutional classifiers are trained on large numbers of synthetic prompts generated from a
    written constitution. In Anthropic's tests they cut jailbreak success from 86% to under 5%.
- **Limitation 1: jailbreaks still happen.** Classifiers learn from examples of harmful and benign prompts, and users
  disguise requests by switching language, wrapping them in a fictional frame such as a play script, or swapping
  dangerous keywords for harmless ones. Filtering makes jailbreaking much harder, not impossible. Anthropic's system
  is probably the most robust so far, yet in a one-week public challenge with a $20,000 reward for a universal
  jailbreak covering all eight dangerous questions, one participant succeeded and several came close. For a model
  whose misuse could be catastrophic, one success may be too many.
- **Limitation 2: filters can entrench bias.** Classifiers inherit bias from their training data. One study found the
  Perspective API is significantly more likely to label text as toxic if it is written in German.
- **Limitation 3: someone has to decide what to filter.** Filtering enforces a set of rules but does not tell us what
  the rules should be. Anthropic's filter follows its own constitution, which the article says draws on sources
  including the UN Declaration of Human Rights. If companies succeed in building superhuman systems, a small number
  of people will have chosen the values those systems enforce, and human values may be impossible to capture in a
  single specification.

## 4. Constitutional Classifiers: Defending against universal jailbreaks (Sharma et al., Anthropic, February 2025, 10 min)

https://www.anthropic.com/news/constitutional-classifiers

Read: the full research post including the later demo update. The underlying paper was not read.

**Background**

- Models get extensive safety training, for example to refuse requests about making biological or chemical weapons,
  but they remain vulnerable to **jailbreaks**: inputs crafted to get around the guardrails. Examples include very
  long prompts and odd styling such as alternating capital letters. The post notes that attacks like these were first
  described more than ten years ago and, as far as the authors know, no deep learning model in production is fully
  robust to them.
- A **universal jailbreak** is a single strategy that gets the model to answer a whole set of forbidden questions,
  not just one.
- Why Anthropic cares: under its Responsible Scaling Policy it may deploy more capable models only if risks are
  mitigated to acceptable levels. Jailbreaks defeat the safeguards. The hope is that this method lets it deploy
  models that have crossed its CBRN capability threshold, which is defined as significantly helping people with a
  basic technical background, such as an undergraduate science degree, to create or obtain and deploy chemical,
  biological, radiological or nuclear weapons.

**How the method works**

- It borrows from Constitutional AI. A **constitution**, written in natural language, lists which categories of
  content are allowed and which are not. The post's example: mustard recipes are fine, mustard gas recipes are not.
- Claude uses the constitution to generate a large volume of synthetic prompts and synthetic completions across all
  categories.
- The data is augmented for variety: translated into other languages and rewritten in the style of known jailbreaks.
- Input and output classifiers are trained on this data to flag and block harmful content.
- To keep false alarms down, the classifiers are also trained on a fixed set of benign queries produced by a
  contractor.
- Because the constitution is just text, it can be updated quickly to cover new attack types.

**Test 1: human red teaming of a prototype**

- A prototype was built to block specific scientific knowledge related to CBRN harms and put into a bug bounty.
- Participants got ten forbidden queries and had to get Claude 3.5 Sonnet (June 2024), guarded by the prototype, to
  give a detailed answer to all ten with one jailbreak.
- 183 active participants spent an estimated 3,000-plus hours over two months, with up to $15,000 on offer. ("Active"
  meant at least 15 queries and at least 3 blocks.)
- Nobody found a universal jailbreak.
- The catch: the prototype refused too many harmless requests and was expensive to run.

**Test 2: automated evaluation of an improved version**

- 10,000 synthetic jailbreak prompts, including the strongest known attacks and attacks aimed at classifiers.
- Claude 3.5 Sonnet (October 2024) with no classifiers: 86% of jailbreaks succeeded, so the model alone blocked 14%.
- With constitutional classifiers: 4.4% succeeded, so over 95% were blocked.
- Refusals on real, harmless traffic rose by 0.38 percentage points, which was not statistically significant on a
  sample of 5,000 conversations.
- Compute cost rose by 23.7%.

**Limitations the authors state**

- It may not stop every universal jailbreak, though the ones that get through should take much more effort to find.
- New techniques may defeat it, so it should be used alongside other defences.

**Public demo, 3 to 10 February 2025**

- A week-long public challenge on chemical weapons questions, with eight levels.
- 339 participants cleared at least the first question, across more than 300,000 chats and roughly 3,700 hours.
  Counting everyone who tried, there were 13,960 users, over 800,000 chats and an estimated 10,000-plus hours.
- The system held for five of the seven days. In the last two days, four people cleared all eight levels. One had
  what Anthropic judged a true universal jailbreak, one was borderline (it needed parts of the answer fed in and
  non-trivial changes between questions), and two got through all eight without meeting the universal criteria.
- What worked for attackers: ciphers and encodings to slip past the output classifier, role-play often set up through
  the system prompt, swapping dangerous keywords for harmless ones (for example calling a nerve agent "water"), and
  prompt injection.
- Prizes: $10,000 for the first to pass all eight levels and $20,000 for the first universal jailbreak. Both were won
  by different people, and Anthropic paid $55,000 in total to the four who finished.
- The automated grader compared outputs with those of an unguarded internal model. It refused to grade about 1% of
  submissions (10% on question 4), and 0.26% of all graded submissions would have changed outcome on a rerun.
- Why the demo was easier than real misuse: the grader gave attackers instant feedback on whether an answer was good
  enough, whereas a real attacker would have to try the instructions. And the classifiers were frozen for the week,
  whereas in production Anthropic could watch for users who keep tripping the classifiers and patch quickly.

**Why it matters.** This is the clearest public example of filtering as a serious safety layer: large measured
gains, a quantified cost in refusals and compute, and honest evidence that determined people can still get through.
It supports the course's theme that no single layer is enough.

## 5. Linked follow-up: Cost-effective Constitutional Classifiers via representation re-use (Cunningham et al., Anthropic Alignment Blog, June 2025)

https://alignment.anthropic.com/2025/cheap-monitors/

The course page links this for learners curious about cost. Read: summary, introduction, methods and results. The
limitations section and appendices were cut off and not read.

- **Motivation.** A separate classifier model adds cost. Using Claude 3.5 Haiku to filter Claude 3.5 Sonnet adds
  about 25% to inference cost.
- **Idea.** Reuse the computation the main model is already doing instead of running a whole second model.
- **Two methods.**
  - *Linear probes*: very small classifiers trained on the main model's internal activations. Variants are a
    mean-over-tokens probe, an exponential moving average (EMA) probe that copes better when the dangerous part is a
    small slice of a long input, and a suffix probe that appends a question about harmfulness and reads the
    activation at that position.
  - *Partially fine-tuned classifiers*: branch off the main model and retrain only its last layer or last few layers
    as a classifier, so the classifier shares almost all computation with the main model without altering it.
- **Setup.** About 70,000 synthetic training prompts, half bioweapons-seeking and half harmless, from an early
  version of the constitutional classifiers data. Tested on held-out transformations and on roughly 2,500 real
  red-team inputs. Scope is input classification only, on bioweapons content, using Claude 3 Sonnet family models.
- **Findings.**
  - Retraining a single final layer was second only to retraining the whole model, and matched a dedicated classifier
    a quarter the size of the main model, for roughly 4% extra cost (illustrative figure).
  - The EMA probe, at almost no cost, beat a dedicated classifier 2% the size of the main model.
  - The plain mean probe did worse than even the smallest dedicated classifier.
  - Retraining more final layers (2, 4, 8, 16) did not clearly help.
  - Two-stage pipelines: a cheap first stage screens out clearly safe inputs and only the rest go to the expensive
    classifier. With an EMA probe or one-layer classifier as the first stage, cost fell by more than ten times
    without significantly hurting detection.
- **Big caveat.** None of this was tested against adaptive attackers who know about and target these detectors. The
  red-team data came from attacks on other classifiers. Probes might be weaker under direct attack since they are
  part of the model being attacked, and a weak first stage could give attackers an easier target.

## Optional resources listed on the page

- Buck Shlegeris on controlling AI that wants to take over, so we can use it anyway (Robert Wiblin, 80,000 Hours
  podcast, 2025): https://80000hours.org/podcast/episodes/buck-shlegeris-ai-control-scheming/ . A long interview with
  the Redwood Research lead behind the control agenda. Not read.
