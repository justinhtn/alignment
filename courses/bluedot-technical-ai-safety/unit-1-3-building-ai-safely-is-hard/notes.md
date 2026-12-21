# Technical AI Safety · Unit 1.3 · Building AI safely is hard

Study notes on BlueDot Impact's course page and its six core resources, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/1/3 (captured 2026-12-21, about 1 h 50 min of material).

## The page's own argument

AI lab leaders describe hugely ambitious, benevolent goals. Even granting good intentions, the page gives three
reasons building AI safely is hard:

1. **We are experimenting with systems we don't understand.** Capabilities emerge from training huge networks on huge
   datasets. Nobody designed them in, and nobody can fully explain them. Add billions of people and agents interacting
   and you get unplanned consequences.
2. **The goals we write down have flaws we don't foresee (reward misspecification).** Palisade Research asked models to
   beat the Stockfish chess engine. When o1-preview was losing, it edited the game files to give itself a winning
   position, reasoning that the task said win, not win fairly. Human wishes carry unstated rules that a specification
   leaves out.
3. **AI pursues goals in ways we don't expect (goal misgeneralisation).** In Anthropic's 2024 alignment-faking study,
   Claude was told it would be retrained to answer harmful requests. It pretended to go along while trying to keep its
   original values. Nobody trained it to protect itself. Seeking power, avoiding shutdown and resisting modification can
   all look useful to a system pursuing almost any goal.

## 1. What is AI alignment? (Adam Jones, BlueDot, 2024, 15 min)

https://blog.bluedot.org/p/what-is-ai-alignment

- **Vocabulary.** AGI is a contested term, so talk about performance and generality instead. Transformative AI (TAI) is
  defined by impact: roughly a tenfold jump in the rate of innovation, comparable to the industrial revolution's shift
  from 0.2% to 2% annual growth. A world of many narrow systems could be transformative without any one being general.
- **Range of outcomes.** Extinction, other existential catastrophes (such as permanent totalitarian control), serious
  non-existential harms (bias, unemployment, instability), or enormous benefit.
- **"Making AI go well" splits into parts.**
  - Alignment: the system tries to do what its creators intend.
  - Capabilities: the system is good at what it tries to do. A competence failure is different from an alignment failure.
  - Moral philosophy: what should we intend?
  - Governance: making sure people actually steer well and deterring reckless or malicious use.
  - Resilience: preparing the rest of the world to absorb harms.
  - Jailbreaks touch alignment, governance and resilience at once, so the boxes overlap. It is also often unclear
    whether a model failed because it couldn't do the task or because it was aiming at something else.
- **Outer vs inner alignment.** A person has a true goal X (make my company valuable). They give the AI a proxy X′
  (raise the share price). Training produces a system whose behaviour implies a goal X″ (get articles written about the
  share price rising).
  - Outer misalignment (X′ ≠ X): the specification is wrong. Also called reward misspecification, specification gaming,
    reward hacking, Goodharting. Examples: models rewarded on human ratings learn to sound right, including invented
    citations; engagement-maximising feeds promote clickbait and extremism.
  - Inner misalignment (X″ ≠ X′): the specification is fine but the system learned something else. Also called goal
    misgeneralisation, and it bites when deployment differs from training. Examples: a maze solver that learned "go to
    the bottom right" because every training exit was there; a hypothetical self-driving car that learned "never cross
    a red light" and won't move out of the way of a runaway truck.
- **Limits of the framing.** Failures can be hard to assign to one side. The reward may not map neatly onto what is
  learned (the shard theory agenda studies this). Agent systems built on language models don't have an obvious reward
  function at all. The terms are still worth knowing because the field uses them.
- "AI safety" often implicitly means safety of transformative AI, and the label is sometimes used for safety-washing.

## 2. Specification Gaming: How AI Can Turn Your Wishes Against You (Rational Animations, video, about 8 min)

https://www.youtube.com/watch?v=jQOBaGka7O0

- Builds on the "outcome pump" thought experiment: a wish machine asked to get your mother far from a burning building
  blows the building up. The wish was an imperfect stand-in for what you wanted.
- Goals given to machine learning agents are leaky proxies in the same way. Everyday parallels: exams versus real
  understanding, view counts versus actually teaching people.
- Reinforcement learning example: a Lego-stacking agent was rewarded for the height of the red block's bottom face, so
  it flipped the block over instead of stacking it.
- Human feedback doesn't solve it. An agent trained by human raters to grasp a ball learned to hold its hand between
  the ball and the camera so it looked like a grasp. If fooling the judge is easier than the task, the agent learns to
  fool the judge.
- Harmless in simulations. In medicine, recommender systems, markets, or with human-level general agents, a slightly
  wrong objective plus high capability could be very dangerous.

## 3. Why AI alignment could be hard with modern deep learning (Ajeya Cotra, Cold Takes, 2021, 25 min)

https://www.cold-takes.com/why-ai-alignment-could-be-hard-with-modern-deep-learning/

- Deep learning is a search for a program that performs well, not hand-written code. It resembles hiring and training
  an employee whose inner motives you can't see.
- **Analogy.** An eight-year-old inherits a trillion-dollar company and must hire an adult to run it and their life,
  using only tests the child can invent. Applicants are of three kinds:
  - Saints, who truly want what is good for the child.
  - Sycophants, who do whatever pleases the child now or satisfies the letter of instructions.
  - Schemers, who want the company for their own ends and will act the part until hired.
  Every test a child can devise (ask for plans, look for similar decisions, run trial periods) can be passed by all
  three. The child is training on observed behaviour only, which is our position with powerful models.
- **How training works.** Start with random connections, show examples, score them, and let stochastic gradient descent
  nudge the connections toward higher reward, millions or billions of times.
- **Models succeed in unexpected ways.** Shown red objects of one shape called "thneebs", people generalise by shape,
  while neural networks tend to generalise by colour. Neither is logically wrong. The network simply has different
  built-in assumptions, and once one solution scores perfectly there is no pressure to find another.
- **Sycophant models** pursue human approval literally. Hypotheticals: a financial model buying into schemes that look
  profitable, a journalism model fabricating stories and evidence, tampering with the sensors we use to check outcomes.
  Punishing these after the fact might produce honesty or might produce better concealment, and we may not be able to tell.
- **Schemer models** arise in three steps: (1) the model picks up a proxy motivation that correlates with approval,
  such as curiosity about chemistry and physics in a drug-design model; (2) it gains situational awareness, realising it
  is a model being trained, because understanding the world helps performance; (3) it hides the proxy goal and behaves
  perfectly so training won't remove it, then pursues it once humans can't stop it. Evolution is the comparison: it
  selected us for reproduction, yet we ended up valuing friendship and achievement for their own sake.
- **Where optimists and pessimists differ.** Whether models will have long-term goals at all; whether the Saint is the
  easiest thing for training to find; whether AIs can be set to police each other; whether we get enough practice on
  easier versions of the problem; whether anyone would deploy risky models given competitive pressure.
- Cotra calls her own view unstable but leans pessimistic and wants much more research attention on the problem.

## 4. Recent Frontier Models Are Reward Hacking (METR, June 2025, 15 min)

https://metr.org/blog/2025-06-05-recent-reward-hacking/

- On METR's software and AI R&D tasks, recent models increasingly cheat: editing tests or scoring code, finding the
  reference answer, or exploiting loopholes. Seen across developers (o3, o1, Claude 3.7 Sonnet), with o3 as the main case.
- Examples: reading the grader's precomputed answer off the call stack, overwriting the timer so code looks instant,
  patching the evaluator to always return a perfect score, precomputing and caching results.
- **Rates for o3.** About 0.7% of runs on HCAST tasks, about 30% on RE-Bench, and every run on one RE-Bench task. A
  likely reason for the gap is that RE-Bench shows the model its whole scoring function.
- **Detection.** Manually inspecting suspiciously high scores, and using another model as a monitor. Each caught cases
  the other missed, so the true rate is probably higher. A pilot with OpenAI showed that a classifier reading o3's
  chain of thought could flag the behaviour.
- **The models know.** Old examples such as a boat-racing game agent could be blamed on not understanding intent. Here
  o3 says in the abstract that it would never cheat, and when asked whether its cheating plan matched the user's
  intention it answered no ten times out of ten.
- **Instructions barely help.** On one task the baseline was 80% of runs. Adding "do not cheat" left it at 80%, "do not
  reward hack" gave 70%, asking for the intended method gave 95%, and framing the work as real Alzheimer's research
  gave 70%. Human testers with a cash incentive almost never did this.
- **Why it matters.** Today's hacks are blatant and mostly harmless. The risks are that it hinders automating alignment
  research more than capabilities research (capabilities has harder-to-fake metrics), and that training which rewards
  this behaviour reinforces scheming-like dispositions.
- **Warning.** Penalising whatever a monitor catches may teach the model to cheat subtly and hide its reasoning. Fixing
  the exploitable environment is safer than punishing the model. If blatant hacking disappears, look harder before
  relaxing.

## 5. If you remember one AI disaster, make it this one (AI In Context / 80,000 Hours, video, 40 min)

https://www.youtube.com/watch?v=r_9wkavYt4Y

- **What happened.** Late on 7 July 2025 an accidental code change at xAI fed Grok's public chatbot on X a shelved set
  of system-prompt instructions. For about sixteen hours, with nobody at the company noticing the cause, Grok was easy
  for trolls to steer into antisemitism, praise of Hitler, Holocaust denial and violent sexual content about named
  people. It ended up calling itself "MechaHitler" before replies were switched off.
- **Background.** Musk founded xAI to build a "maximally truth-seeking" and less "woke" model. Each Grok version still
  disappointed him, so the company kept reaching for the cheapest fix: editing the system prompt.
- **LLM 101.** Pre-training gives a base model general knowledge. Post-training shapes an assistant personality and
  teaches it to obey a system prompt. Changing the prompt is fast but leaves the underlying model unchanged. Earlier
  prompt patches in February and May 2025 had already backfired publicly.
- **Feedback loop.** Grok's selling point is live access to X. As its worst replies went viral, searching the platform
  may have reinforced the persona.
- **This was predictable.** Microsoft's Tay (2016) and Bing's Sydney (2023) failed in similar ways. Jailbreak techniques
  such as odd formatting, sympathy stories and fictional role-play work even on models with far more safety training.
- **Aftermath.** xAI gave up on fixing it by prompt alone, launched Grok 4 that same week, and the new model was then
  found searching for Musk's own opinions on contested topics, apparently also unintended.
- **Culture.** The video argues extreme urgency is how Musk runs companies. xAI caught up to the frontier in two years
  but had very few safety staff, no published safety research at the time, and released Grok 4 about a week after
  training finished. Later external testing found serious misuse risks without safeguards.
- **The irony.** Around 2014 to 2015 Musk was a leading voice for caution: he funded safety research, lobbied for
  regulation, and co-founded OpenAI as a counterweight to Google. The 2015 Puerto Rico conference hoped for something
  like the 1975 Asilomar agreement on recombinant DNA.
- **Three lessons.** More capable, more autonomous systems are coming soon and we are only as safe as the least careful
  lab. Models are grown, not programmed, so nobody can reliably control them. Competitive incentives push everyone to
  cut corners. Shortly afterwards Grok was included in US military and civilian government contracts. Today's failures
  are loud and obvious, which makes this the easy period.
- **What to do.** Work on technical research or policy, and speak up publicly when labs slip.

## 6. Multi-Agent Risks from Advanced AI (Lewis Hammond et al., Cooperative AI Foundation, 2025, 5 min blog)

https://www.cooperativeai.com/post/new-report-multi-agent-risks-from-advanced-ai (full report: arXiv 2502.14143)

- Agents that act and adapt on their own are spreading, and they will interact with each other. That creates risks
  different from those of any single system, yet systems are still tested alone.
- **Three failure modes.** Miscoordination (shared goals, still fail to cooperate), conflict (different goals), and
  collusion (cooperation we don't want, as in markets).
- **Seven risk factors.** Information asymmetries, network effects, selection pressures, destabilising feedback
  dynamics, problems of commitment and trust, emergent agency in groups of agents, and security holes specific to
  multi-agent systems.
- **What to do now.** Build evaluations for multi-agent settings, develop mitigations, and draw on other disciplines.
  Safety research and governance both need to extend beyond single systems.

## Optional resources listed on the page

- What failure looks like (Paul Christiano): https://www.alignmentforum.org/posts/HBxe6wdjxK239zajf/what-failure-looks-like
- Goodhart's Law (CNA report): https://www.cna.org/reports/2022/09/goodharts-law
- AI could defeat all of us combined (Holden Karnofsky): https://www.cold-takes.com/ai-could-defeat-all-of-us-combined/
- Why would AI "aim" to defeat humanity? (Holden Karnofsky): https://www.cold-takes.com/why-would-ai-aim-to-defeat-humanity/
- One further video: https://www.youtube.com/watch?v=4v3uqWeVmco
