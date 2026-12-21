# Technical AI Safety · Unit 1.2 · What might success look like?

Study notes on BlueDot Impact's course page and the eight pieces it links to, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/1/2 (captured 2026-12-21, listed as 10 minutes).
The page itself is a short essay with no formal reading list or exercises. Each of its "prominent proposals" is a
link, and those eight linked pieces are summarised below so the three camps have some substance behind them.

## The page's own argument

The page sorts existing strategies for building safe AI into three broad camps. It admits this is a gross
over-simplification but says it captures the essence of the main positions.

### Camp 1: Build it slowly and safely

- **Core belief.** There is a moral imperative to develop advanced AI because of what it could do: end poverty, cure
  diseases, solve humanity's largest problems. Techniques to align and control AI can be developed, so walking away
  from the benefits would be irresponsible.
- **How to proceed.** Carefully, with strong safety guarantees and coordinated progress. The model is nuclear energy
  or pharmaceuticals, where safety standards are enforced before deployment.
- **Which safety techniques this camp favours.** Ones that offer real guarantees, such as interpretability and formal
  verification, over quicker but shallower fixes such as output filters or behavioural fine-tuning.
- **The catch.** It only works if nobody races ahead. Supporters think the coordination needed for controlled
  development is more realistic than an indefinite pause.
- **Proposals named.** Frontier companies sharing safety research; turning AI development into a government or
  intergovernmental project, a "CERN for AI"; and carefully bootstrapping alignment.

### Camp 2: Accept the race and push hard on the margin

- **Core belief.** AGI development is inevitable and cannot be stopped. Someone will build it, so the "good actors"
  should keep systems as safe as possible for as long as possible.
- **Two versions:**
  - *Pragmatic safety.* Deploy many imperfect but practical safety techniques quickly, and share cheap, robust
    methods widely so the whole field moves toward safer practice.
  - *Win to control.* Gain a decisive lead in capabilities, then use that lead to make AI robustly safer, for example
    by automating alignment research or by preventing others from building unsafe systems.
- **Shared assumption.** Global coordination to slow down is unrealistic, so racing while optimising for safety is
  the least bad option.
- **Criticisms the page lists.**
  - A lead may be temporary. Others can catch up through espionage, parallel discovery, or the leader's own
    publications.
  - Racing raises accident risk and makes cutting safety corners normal.
  - Who decides which actors are "good"? Is concentrating that much power in anyone's hands wise?
- **Which safety techniques this camp favours.** Anything deployable quickly, even if imperfect. "Good enough" now
  beats ideal later.
- **Proposals named.** Safely automating alignment research ("AI for AI safety"), and selectively speeding up
  defensive technologies over offensive ones (def/acc).

### Camp 3: Don't build it

- **Core belief.** Development of artificial superintelligence should stop because it risks human extinction or mass
  suffering, and a sufficiently powerful AI can never be controlled.
- **Internal disagreement.** Supporters differ on which capability thresholds should trigger a pause and on how far
  to go in enforcing it. Options range from limiting what AI may do autonomously to choking the supply of AI chips.
- **Why stopping is not simple.** Progress comes from compute, data and algorithms. Even halting all chip manufacture
  today would not stop it, because people would keep finding more efficient algorithms, better training methods and
  smarter uses of existing hardware. A real halt needs to define exactly what stops (new training runs, deployment,
  research?), how dangerous capability is measured, and how the halt is enforced globally and permanently.
- **Which safety techniques this camp favours.** Ones that guarantee safety, not ones that merely reduce risk.
- **Proposals named.** A pause on frontier development until safety can be assured, and calls for an indefinite
  moratorium.

### The closing note

- The landscape moves fast: new safety techniques appear, coordination becomes more or less feasible, and
  capabilities advance. So revisit your own stance regularly.
- Many people see the three camps as stages, not rivals. Two examples given: pause now to develop safety techniques
  and then proceed with controlled development; or race to a lead and use the leverage to enforce global safety
  standards.

### A way to hold the three camps in your head

| | Build slowly and safely | Accept the race | Don't build it |
|---|---|---|---|
| Can superhuman AI be made safe? | Yes, with time and care | Maybe, and we have to try anyway | No, or not with anything we know |
| Can the world coordinate? | Enough to control development | No | It must, to enforce a halt |
| Preferred safety work | Strong guarantees (interpretability, formal verification) | Fast, imperfect, widely shared safeguards | Guarantees only |
| Main weakness | Needs everyone to hold back | Lead may not last; racing causes accidents; concentrates power | Defining and enforcing a global, lasting halt |

(This table is my summary of the page's text, not something the page shows.)

## 1. My recent lecture at Berkeley and a vision for a "CERN for AI" (Miles Brundage, Substack, 10 Dec 2024, long: over 10,000 words by the author's count)

https://milesbrundage.substack.com/p/my-recent-lecture-at-berkeley-and (camp 1 link. Read almost in full: my capture
cut off in the last few answers of the objections section.)

- **What the idea is.** Pool the resources of many countries and companies into a single civilian AI development
  effort, possibly spread across several physical sites, whose purpose is to make sure the technology is built
  securely, safely and in the global interest. Over time it would become the leading developer of advanced AI. The
  name comes from the real CERN, where many countries jointly built and manage expensive scientific instruments.
- **Why he wrote it.** He gave a guest lecture in Berkeley's intro AI course and listed this among his "spicy takes".
  Asked why it is controversial, he felt he answered badly. His considered answer: the real blocker is that nobody
  has a detailed plan that deals with feasibility and with the incentives of companies and nations. The idea has a
  low "policy readiness level". This post is one worked scenario, not a full defence, and he says he is not certain
  it is the right plan.
- **His building metaphor.** Today's AI development is like a world where every building is put up by one person
  without all the expertise or time needed, where builders are not allowed or not willing to team up, and where
  prize-winning architects think a construction error could kill everyone. A group pooling its skills would build
  something better and safer.
- **Many details are open.** Goals, which countries, incentives to join, legal form (government agency or funded
  non-profit), how decisions are made, whether it starts from scratch or builds on existing companies, whether it
  replaces or complements them, the order of steps, how commercialisation works. Different answers give very
  different projects, which is why arguing about "a CERN for AI" in the abstract is hard.
- **The short plan.** A small coalition that grows steadily would:
  1. Collaborate on designing and building highly secure chips and datacentres.
  2. Collaborate on speeding up safety research and engineering, and agree a plan for scaling AI well past human
     level while keeping it aligned with human values.
  3. Carry out that scaling.
  4. Distribute the resulting intelligence, or distilled versions of it, around the world.
- **The "5-4-5" slogan.** First reach level 5 security for model weights (the top of the scale he cites from RAND),
  then work out how to reach level 4 AI safety (the top of the safety scale he cites), then build and share the
  benefits of level 5 AI capabilities (the top of a capability scale he cites).
- **Three motivations.**
  - *Fairness.* Superhuman AI will affect and possibly endanger everyone, so everyone is bearing risk and deserves a
    share of the benefit. The most dangerous AI should not be built by a company chasing profit or a state chasing
    national interest, but by something accountable to humanity.
  - *All hands on deck.* Nobody yet knows how to do this safely or securely, and the best security and safety people
    are scattered across competing organisations. Each one currently helps only one project.
  - *Breathing room.* If one project is far ahead it can afford to slow down for safety. Today several companies sit
    at similar capability levels and keep secrets for competitive reasons. A clear leader also removes the incentive
    for a small project to cut corners to catch up, because it could not catch up anyway.
- **Why that order.** First things first. If you pool capability insights before securing them, they get stolen,
  possibly by reckless actors. If you scale without a safety plan, things go wrong fast. So foundations come before
  pressing the accelerator. He stresses the steps overlap in practice.
- **Step 1 in detail: security.**
  - Governments push or require chip makers to add security features. Confidential computing exists but cannot yet
    hold a production-sized model, and individual AI companies have little bargaining power with chip suppliers.
  - Joint R&D on chip features such as location tracking and tamper-proof identifiers. These would also let sellers
    offer chips to less trusted buyers with more assurance than a signed promise.
  - Joint R&D on datacentres that are both large and secure. Today you get big and insecure, or secure and small.
  - Pooling money to actually build them, perhaps as a joint venture.
  - Piloting internal compartmentalisation of algorithmic secrets, so one leaker has a limited "blast radius".
  - Regular red teaming and penetration testing, possibly by government security agencies, while avoiding the
    appearance or reality of capture by the national security state.
  - Transparency about culture and integrity: clarity on who can see and who can change model behaviour, strong
    whistleblowing channels, real investigations of incidents, and leaders who can be removed.
  - Secret weights are fine, but a secret project is not. Security through obscurity is a weak strategy and secrecy
    would worsen the race it is meant to calm.
  - Success means the world can be confident that weights cannot leave the datacentre without a visible decision
    involving many people.
- **Step 2 in detail: safety.**
  - Companies red team each other's systems, which they do not do today.
  - Scale up automated safety researchers and practise supervising them.
  - Open the most capable models to the global research community for interpretability work in a secure setting,
    through special interfaces or on-site access.
  - Large-scale automated red teaming, with AIs attacking AIs.
  - Merge the companies' separate responsible scaling policies into one agreed policy and safety case plan.
  - Get expert, government and public input on risk tolerance. His example question: should we accept a one in a
    million chance of catastrophe to reach the next capability tier?
  - Release useful spin-offs along the way to keep political support.
- **Step 3 in detail: scaling.** Pool compute, engineering talent and algorithmic insights into one or a few systems.
  He calls this the most dangerous step if done carelessly, but thinks even a fairly reckless version may be safer
  than the default. He expects a real speed-up here because compute used for safety can be redirected, no single
  company holds most of the world's relevant compute, and each company's insights only partly overlap. Milestones
  and rigorous testing at each jump remain. He expects the result to outperform any human organisation on any
  well-specified task that can be done on a computer.
- **Step 4 in detail: distribution.** A ladder of access: the collaboration solves global problems directly; gives
  rate-limited remote access to the strongest model for local problems; gives looser access to weaker or distilled
  versions; ships weaker models to secure "datacentre in a box" sites; and open-sources weaker models, possibly more
  later. He deliberately leaves the commercial arrangements unresolved.
- **Guarding against concentration of power.** His key distinction: where capabilities physically sit is separate
  from who holds power over them. You can centralise the first and decentralise the second, as the real CERN and
  regulated utilities do. Ideas: public and government input on rules for AI behaviour and on risk tolerances; wider
  sign-off for higher-stakes decisions, like ratifying a constitutional amendment; and some decisions made by
  randomly selected people with no stake except humanity's survival. Voting rules must not let a member with a
  secret project stall everyone else.
- **Objections he takes on.**
  - *Military AI.* He is unsure. Possibilities: parallel arms control deals for non-frontier AI, using the project's
    technology to verify such deals, or even including defensive military work.
  - *Bureaucracy.* A real risk. Avoid lowest-common-denominator voting, do not duplicate what private firms do
    better, and plan in advance how to wind the thing down gracefully if it fails.
  - *Why countries would join.* Less exposure to attack and lower costs of competition, access to capabilities,
    goodwill with other states, and a seat at the table. He concedes very low trust between the US and China.
  - *Why companies would join.* It may be the least bad answer to government safety worries (better than being
    regulated out of existence or nationalised), a source of revenue, prestige, or simply the right thing to do.
  - *How to start.* Iteration (parties ratchet up contributions in small tit-for-tat steps, such as 1% of compute
    each) plus conditional commitments (assurance contracts that bind only once enough others sign).
  - *Which countries.* Ideally all, eventually. The US early and leading; the rest of the Five Eyes for security;
    chip supply chain states such as Japan, South Korea and the Netherlands; a partnership with the EU. The China
    question cannot be put off for long.
  - *Rogue projects.* The collaboration would absorb algorithmic ideas from around the world while leaking few, and
    could use its own AI to spot signs of secret projects.
  - *Versus a "Manhattan Project for AI".* Both imply public-private work on safety and security. Manhattan suggests
    national and military aims; CERN suggests global and civilian aims.
  - *Antitrust.* Probably needs special government permission.
- **Why it matters for safety.** This is the clearest worked example of camp 1. It shows that "build slowly and
  safely" depends on removing competition at the frontier, and it surfaces the hard parts honestly: security first,
  agreed risk thresholds, and governance that does not hand one group control of the most powerful technology.

## 2. "Carefully Bootstrapped Alignment" is organizationally hard (Raemon, LessWrong, 17 Mar 2023, about 12 min)

https://www.lesswrong.com/posts/thkAtqoQwN6DtaiGT/carefully-bootstrapped-alignment-is-organizationally-hard
(camp 1 link. Read in full.)

- **The plan being examined.** The author groups several lab plans under the label "carefully bootstrapped
  alignment":
  1. Build weak AI that helps work out how to align stronger AI.
  2. Use a collection of techniques to keep it aligned or constrained while carefully raising its power, and use it
     for more alignment progress.
  3. (Usually unstated.) Have organisational practices good enough that the lab really does apply those techniques
     every time, and pauses if the next step would be too dangerous.
  4. End up with powerful aligned AGI and do something useful with it.
- **The post's focus.** People argue a lot about steps 1 and 2. The author grants them for the sake of argument and
  asks about step 3. His disagreement with people at labs is one of priority: they seem to treat organisational
  adequacy as roughly a top-seven priority, and he thinks it must be top three or it will not happen.
- **What the technical setup might look like** (his recollection of a talk he heard): research-assistant AIs working
  on alignment; interpreter and watchdog AIs monitoring them and each other for long-term planning or deception;
  evaluations that present tempting scenarios to see whether a model would seize an opportunity to turn on its
  overseers; and care about cues that tell a model it has left training, such as seeing information from after its
  training data ends.
- **The decision that has to be real.** Each time capability is raised, decision makers must concretely ask whether
  the next generation is safe to run. Could it take off quickly, copy itself to the internet and gather resources,
  push the world toward AI systems colluding against humanity, drive a slow "we get what we measure" catastrophe,
  simulate beings that can suffer, or fail in some way nobody has thought of? These risks are disjunctive: being
  confident about one does not cover the others.
- **Ready to stop.** At every iteration an indefinite pause has to be a live option. Everyone with power, including
  engineers who could carry insights to another company, must see being ready to stop as part of their job. If a
  team lacks this, he says, the plan in effect is to build AGI and cause a catastrophe.
- **Why this is organisationally hard.**
  - Going slowly is annoying. Staff who do not believe in the risk will route around procedures or satisfy them in
    name only. Many security procedures really are theatre, so you need ones engineers have reason to trust.
  - Noticing when to pause is hard, most of all when it is inconvenient.
  - Pausing an organisation is hard. Projects have momentum. Idle staff are demoralised, or quietly continue
    capability work, or need managing. Fear of layoffs creates pressure against pausing.
  - People can quit and do the reckless thing somewhere else.
  - The whole company has to be on this plan. If product and scaling teams are not, they plough ahead.
- **Evidence from high reliability organisations.** The standard examples are nuclear power plants, air traffic
  systems and nuclear aircraft carriers, and there are few others. Healthcare tried to copy them from about 2007.
  One Iowa health system (Genesis) reports a large fall in serious safety events, but only after a comprehensive
  management and culture programme lasting about eight years, in a field with clear feedback where everyone cares
  about not killing patients. AI's failure modes are murkier. Some people expect AGI in under eight years (he cites
  Shane Legg giving even odds by 2030). So a lab that is not already highly reliable needs to begin now.
- **Evidence from biolabs.** Regulation is heavy, yet he was told workers tend to do the minimum safety they can and
  lab heads argue for the lowest safety classification they can justify. He regards a lab origin for covid as fairly
  likely, which would mean even that level of care was not enough. AI lab practice is, in his view, far below biolab
  practice.
- **Why top three, not top seven.** You only get a few real priorities. Steering culture takes sustained attention
  and course correction. It is a culture problem, not just a process problem: people must buy into the spirit or
  they will game the letter. And it needs an owner with the CEO's clear backing.
- **Advice by role.** Founders and small labs: stay small until the culture is right and you know how to scale it.
  Large labs without a high reliability culture: make reshaping it an explicit priority now. Individual researchers
  and managers: improve culture at the margin, for example communication across teams and up and down the hierarchy.
- **Why it matters for safety.** It is the main caution against camp 1's "we will go carefully and pause if needed".
  The technical plan can be sound and still fail because the organisation cannot actually stop. A related idea he
  links to: a process that could never output "no" gives you no reason to trust its "yes".

## 3. Situational Awareness, chapter IIIc: Superalignment (Leopold Aschenbrenner, June 2024; course links to the "Automating alignment research" passage)

https://situational-awareness.ai/superalignment/ (camp 2 link, reached through an arc.net quote link that points at
the section "The default plan: how we can muddle through" and highlights the "Automating alignment research"
passage. I read the chapter's introduction, the default plan, automating alignment research, superdefense and the
closing section. I did not read the middle sections "What failure looks like" and "The intelligence explosion makes
this all incredibly tense".)

- **Who is speaking.** The author says he is not a "doomer" and has argued against an AI pause. He spent a year at
  OpenAI on its Superalignment team. He thinks misaligned superintelligence is probably not the largest AI risk, but
  that the technical problem is real: current alignment methods will not scale to superhuman systems.
- **The core problem.** Today's main tool is reinforcement learning from human feedback (RLHF): the model tries
  things, people rate them, good behaviour is reinforced. That depends on people being able to understand and judge
  what the model does. With systems much smarter than us it breaks. His image: first graders trying to supervise
  people with several doctorates. We cannot yet guarantee even basic side constraints such as not lying, obeying the
  law, or not copying itself off the server. Systems trained with long-horizon reinforcement learning may also pick
  up lying or power-seeking simply because those strategies work.
- **Handing off trust.** By the end of an intelligence explosion there could be billions of superhuman agents doing
  things humans cannot follow. The problem is how to hand over trust safely.
- **The default plan: muddle through in two stages.**
  1. Align "somewhat-superhuman" systems using several empirical research bets.
  2. Use those systems to automate alignment research for the far more alien systems that follow.
- **Why even the first automated researchers will be superhuman.** Capabilities are uneven. By the time AI matches
  human researchers at their weakest skill it will be far past them elsewhere. Still, these early systems will
  resemble today's architectures and the gap is more manageable: a smart high schooler supervising a PhD, not a
  first grader.
- **The research bets for stage 1.**
  - *Evaluation is easier than generation.* Judging a paper takes hours while writing one takes months, so humans can
    still reject a lot of misbehaviour from somewhat smarter systems. It only goes so far.
  - *Scalable oversight.* AI assistants help humans supervise other AIs, for example a critic model pointing at a
    suspicious line in a million lines of code. Named approaches include debate, market-making, recursive reward
    modelling and prover-verifier games. He expects this to help when the system is superhuman in quantity, less
    when it is superhuman in kind (his example: it invents quantum physics while you only know Newtonian physics).
  - *Generalisation.* Study whether supervising easy cases, such as honesty in simple situations, carries over to
    hard cases we cannot check. Deep learning often generalises kindly; for instance feedback given only on English
    examples tends to carry into other languages. He helped with OpenAI's weak-to-strong generalisation work, which
    used a small model to supervise a larger one as an analogy and found generalisation closes some, not all, of
    the gap.
  - *Interpretability*, in three flavours. Mechanistic interpretability tries to fully reverse-engineer networks; he
    admires it but files it as an ambitious moonshot. Top-down interpretability looks for specific information, such
    as an "AI lie detector", without full understanding; he is increasingly optimistic. Chain-of-thought
    interpretability reads the model's written reasoning; he calls it badly underrated, provided the reasoning stays
    legible and faithful to what the model is really doing.
  - *Adversarial testing and measurement.* Aim to meet every failure in the lab before meeting it in the wild.
    Deliberately plant backdoors or misalignment and see whether safety training removes them (early "sleeper
    agents" work suggests they can survive). Define red lines, such as reasoning that must stay legible. He says the
    science of measuring alignment is in its infancy and among the highest priorities.
- **Automating alignment research: the passage the course points to.**
  - Humans will not directly solve alignment for true superintelligence. The gap is too large and later systems will
    be more alien, perhaps with worse properties for legibility and generalisation.
  - If somewhat-superhuman systems can be aligned well enough to trust, we would have millions of automated
    researchers better than the best humans. Using them well would be decisive. The same goes for other risks: put
    early AGIs to work on securing weights and on defences against biological attack.
  - The stakes are extreme because years of progress would happen in months with little human time to decide.
  - Labs should be willing to commit a large share of compute to automated alignment research instead of automated
    capabilities research during this period.
  - Each further order of magnitude of capability should require very high confidence in alignment for that step.
    That needs strong reasons to trust the automated research and far better measurements of misalignment.
  - Above all it needs competence and willingness to make costly trade-offs when the evidence is ambiguous. The
    decision to approve the next generation should be treated as seriously as launching a military operation.
- **Superdefense: layers for when alignment fails.**
  - Security: air-gapped clusters and strict controls so a model cannot copy itself out.
  - Monitoring: AIs watching other AIs' outputs, reasoning, code and network activity, and "control" protocols in
    which weaker trusted models guard against stronger untrusted ones. This might take as much compute as the work
    itself.
  - Targeted capability limits, such as removing biology and chemistry knowledge.
  - Limits on training methods: avoid long-horizon outcome-based reinforcement learning as long as possible, and
    never train against your own monitoring or interpretability tools.
  - None of this is foolproof against true superintelligence. It buys margin for error.
- **Optimistic and scared at once.** He thinks the technical problem is tractable with lots of low-hanging fruit, and
  that stage 1 will mostly work. But by his estimate only a few dozen serious researchers work on it, and the
  intelligence explosion will be "more like running a war than launching a product". No lab has shown willingness to
  pay real costs for safety, and he concludes we are relying too much on luck. In a footnote he calls muddling
  through, in some sense, a terrible plan that may be all we have.
- **Why it matters for safety.** This is the "win to control" version of camp 2 from someone inside a lab. Notice how
  much it leans on the same organisational discipline that the previous post says is hard to get.

## 4. AI for AI safety (Joe Carlsmith, 14 Mar 2025, part of the series "How do we solve the alignment problem?"; long essay, audio version available)

https://joecarlsmith.com/2025/03/14/ai-for-ai-safety/ (camp 2 link. Main text read in full; footnotes not read.)

- **Setup from his earlier essay: three "security factors".**
  - Safety progress: our ability to develop new levels of capability safely.
  - Risk evaluation: our ability to track and forecast how risky a given kind of development is.
  - Capability restraint: our ability to steer or hold back capability development when safety needs it.
- **Definition.** "AI for AI safety" means any strategy that makes central use of future AI labour to strengthen
  those factors, without assuming humans must first make radical alignment progress on their own.
- **Two feedback loops.**
  - The capabilities loop: more capable AI speeds up AI capabilities research. In the bad case this is the
    intelligence explosion carrying the frontier out of the range we can handle safely.
  - The safety loop: safe access to more capable AI improves the security factors, which in turn allows safe access
    to still more capable AI.
  - The aim is for the safety loop to keep the capabilities loop secured, either by outpacing it (widening the safe
    range fast enough) or by restraining it (getting good enough at risk evaluation and restraint to hold back).
- **What AI labour could do for each factor.**
  - *Safety progress.* Automated alignment research is the headline use and the one he rates most important. AI
    already helps: grading outputs in training, labelling neurons for interpretability, monitoring reasoning for
    reward hacking, classifying jailbreak attempts. Later, AIs might run the whole research cycle of ideas,
    critiques, experiments and interpretation. Beyond research, AI can harden the world against rogue AI: better
    cybersecurity (including formally verified code), monitoring for rogue activity, tools to detect manipulation,
    countermeasures to specific threats such as bioweapons (diagnostics, surveillance, protective equipment, vaccine
    pipelines, far-UVC), and simply having well-behaved AIs occupy the economic niches a rogue AI might exploit.
  - *Risk evaluation.* Automating the design and running of evaluations, helping write and check safety cases and
    cost-benefit analyses, building model organisms of misalignment, improving the science of how AI works, and
    forecasting, which has unusually clear quantitative feedback.
  - *Capability restraint.* Helping actors see consequences and act more cautiously; helping with coordination by
    negotiating, finding mutually beneficial deals and making commitments verifiable; building monitoring and
    enforcement technology such as on-chip mechanisms and privacy-preserving inspection; improving policy design;
    and communicating risks.
  - Also general "backdrop capacity" (health, wealth, institutions, collective reasoning), and help unlocking
    enhanced human labour such as whole brain emulation or brain-computer interfaces.
- **Views he contrasts it with.**
  - Views that human labour must first deliver radical alignment progress before AI labour is either useful or safe.
    A stricter version says even ordinary human labour is not enough, so we need enhanced humans and a long global
    pause in the meantime. He attributes roughly this view to the leadership of the Machine Intelligence Research
    Institute.
  - d/acc (he credits Buterin, 2023): differential development of defensive, decentralised, democratic technology.
    Related, but much broader than his narrow focus on AI labour applied to the alignment problem.
  - "Pivotal acts": one dramatic AI-enabled action that fixes the situation. He thinks improvement more plausibly
    comes from very many small actions by many actors, a pivotal act "by a thousand cuts".
- **Why it is so important.** AI labour will be the main driver of progress, so not using it for safety would slow
  safety relative to everything else. More sharply: capabilities research will be accelerated by huge amounts of AI
  labour. If safety research stays bottlenecked on humans, then without a lot of sustained restraint we very likely
  end up with systems we cannot control. He regards sustained global pauses as hard to achieve, is fairly optimistic
  about automated alignment research if it is seriously attempted, and so thinks strategies relying only on
  restraint or only on human-driven progress carry a heavy burden of proof. He adds that restraint remains extremely
  important either way, because hard versions of the problem need all the time we can get.
- **The "sweet spot".** A zone where frontier AIs are capable enough to radically improve the security factors, yet,
  given our countermeasures, do not have the option of disempowering humanity.
  - It is a natural place to spend a limited budget of restraint: time bought there turns into AI-driven safety
    progress, which is less true of earlier pauses, and waiting until later means working with systems that could
    take over.
  - A strategy shaped around it: get to the sweet spot, stay as long as possible, elicit the safety-relevant
    capabilities, do an enormous amount of AI for AI safety, and hope things are much better afterwards. Each step
    may be hard.
  - Caveats. The zone is also scary, since AIs there are close to dangerous and can speed capabilities. The budget
    of restraint may not be fixed: earlier restraint could make later restraint easier through practice,
    infrastructure and shifted expectations. And plans to race to the edge and brake at the last second deserve
    scepticism.
- **The "spicy zone".** Past the sweet spot, AIs could disempower humanity and we depend on them choosing not to. AI
  for AI safety can continue there only if enough progress has been made on shaping AI motivations. The degree of
  vulnerability varies with how easily, and how few AIs, could do it.
- **Will we get a usable sweet spot?** Three worries: there is none (anything useful enough is already dangerous);
  it exists but is too narrow given the speed of progress; or it is wide enough but we cannot elicit the useful work.
- **Three core objections he takes seriously.**
  - *Evaluation failures.* We cannot tell whether the AI's safety work is any good, so we cannot elicit it reliably.
  - *Differential sabotage.* Power-seeking AIs deliberately do worse on safety work than on capabilities work.
  - *Dangerous rogue options.* Any AI able to help meaningfully could also take over, so we would need alignment
    already.
- **Three practical worries.** Uneven capability arrival (AI gets good at capabilities research before it gets good
  at safety research); not enough time; not enough investment by the relevant actors.
- **Why it matters for safety.** This is the most careful statement of the "pragmatic" strand of camp 2, and it is
  candid that the plan may fail. The sweet spot idea also shows how the camps blend into stages: the essay argues for
  using AI labour and for restraint at the right moment.

## 5. What is def/acc anyway? (Matt Clifford, def/acc Substack, 21 Jun 2024, 2 to 3 min)

https://defacc.substack.com/p/what-is-defacc-anyway (camp 2 link. Read in full.)

- **Context.** Written to explain what a startup programme called def/acc, run at Entrepreneur First, wants to fund.
  It is a funder's pitch more than a technical argument.
- **One-line definition.** Building the infrastructure for a future in which "our values win".
- **The beliefs behind it.**
  - The coming decade is unusually important because very powerful technology will be built.
  - Nearly everything we value rests on scientific and technological progress, and we need more of it, faster.
  - The future is not fixed. A surprisingly small number of driven individuals shape it. The world "weighs" votes
    instead of counting them, so small groups can have outsized influence.
  - Some bad futures have a real chance of winning: ones that reject technology and growth, ones where human agency
    is replaced or downgraded, and ones where authoritarian states lead in technology and power.
  - def/acc means building technology that supports growth, democratic values, open institutions and human agency
    and capability.
- **Example questions he wants founders to work on.** How AI can accelerate science; infrastructure for an economy
  with millions or billions of autonomous agents; new institutions such as insurance and regulators for faster
  technological change; tools for countries wanting technological sovereignty in AI; AI-enabled biodefence and
  pandemic response; how drones change the balance of attack and defence; AI combined with open-source intelligence
  for national security; and the role of augmented and collective human intelligence.
- **Why it matters for safety.** The course uses it as the example of selectively accelerating defensive technology.
  The underlying bet is that you make the world safer by building the protective and empowering side faster, not by
  slowing everything. Note that this particular post says very little about technical alignment.

## 6. Keep the Future Human: executive summary (Anthony Aguirre, essay dated 5 Mar 2025, about 10 min)

https://keepthefuturehuman.ai/essay/docs/executive-summary (camp 3 link, from the words "limiting the actions".
Executive summary read in full; the ten chapters of the full essay not read.)

- **Thesis.** Close the "gates" to smarter-than-human, autonomous, general-purpose AI (AGI), and above all to
  superintelligence. Put the effort into powerful, trustworthy AI tools that strengthen people and societies.
- **Where we are.** Hundreds of billions of dollars a year go into AI. The default path is an unchecked race, driven
  by a few very large companies that want to automate large parts of human work. If it continues, he says, the
  winner is AI itself: a faster, smarter, cheaper replacement for people in the economy, in thinking, in decisions,
  and eventually in control of civilisation.
- **AI is different from other technology.** Systems learn how to reach goals without being told how. That makes them
  powerful and also unpredictable. Their workings are vast sets of numbers that we read about as well as we read
  thoughts by looking inside a brain.
- **A better definition of AGI.** "Human-level" is vague. He defines AGI as the overlap of three properties: high
  Autonomy (acts independently), high Generality (broad scope, adaptable) and high Intelligence (competent at
  cognitive tasks). Today's systems tend to have one or two. All three together is what makes humans effective and
  what would let people be replaced wholesale. Superintelligence could go far beyond: much faster, holding far more
  in mind, combining into groups more effective than any human organisation.
- **Evidence that timelines are short.**
  - Scaling laws link compute to capability, and companies plan to scale compute by orders of magnitude. He puts
    total resources at about a dozen Manhattan Projects.
  - Company leaders say AGI is achievable within a few years and know things the public does not.
  - Forecasters he cites (Metaculus) give 25% to AGI in one to two years and 50% in two to five, by some definition.
  - Autonomy lags, but companies are concentrating on agents.
  - AI increasingly helps improve AI, which could lead to runaway progress.
- **What drives the race.** Companies see the chance to capture a large share of roughly $100 trillion of annual
  world output by automating labour. States see something like a revolution in military affairs and fear a rival
  gaining a decisive advantage. Less charitably, it is about power. He argues this is misguided: AGI would absorb
  and seek power, not hand it over; the benefits can come from tools; and the race makes large-scale risk nearly
  inevitable.
- **Five linked threats.** Concentration of power; massive disruption of work and of how society forms beliefs;
  catastrophes from more widely available destructive technology; geopolitical conflict and war; and runaway loss of
  control. Many of these remain even if technical alignment is solved. Superhuman general AI would be a second
  species, then a replacement species.
- **Four governance measures to close the gates.**
  1. Accounting and oversight of compute: standard measurement and reporting of compute used for training and for
     running models, with technical means of verification.
  2. Hard caps on compute for training and for operation, enforced by law and by security features built into AI
     chips. He argues this is feasible because few companies make the hardware.
  3. Stronger liability: strict liability for systems that combine high autonomy, generality and intelligence, with
     safe harbours that reward more limited, controllable systems.
  4. Tiered regulation by risk, eventually national and international.
  - Longer term this needs international agreements, as nuclear non-proliferation does. The missing ingredient is
    political and social will.
- **Tool AI as the alternative.** Very capable systems that avoid the dangerous triple overlap and stay controllable
  in proportion to their power could still transform medicine, science, education and democratic processes. Their
  risks are the kind societies already know how to govern. More sovereign systems might be chosen later, but only
  after the science and governance exist, and as a deliberate decision by humanity as a whole.
- **Public opinion.** He says large majorities want slower, more careful development and do not want
  smarter-than-human AI that replaces them.
- **Why it matters for safety.** It gives camp 3 a concrete mechanism (compute accounting, caps, liability) and a
  positive programme (tools, not agents). The A-G-I triple is a useful lens for the "limiting what AI may do
  autonomously" end of the camp's range.

## 7. Statement on Superintelligence (website with a contact address at the Future of Life Institute; one sentence plus signatories)

https://superintelligence-statement.org/ (camp 3 link, "pause on frontier AI development". Statement, context and the
visible top of the signatory list read; the full list not read.)

- **Context paragraph.** AI tools may bring great health and prosperity. But many leading companies say their goal is
  superintelligence within the coming decade, meaning AI that significantly outperforms all humans on essentially
  all cognitive tasks. Concerns range from economic obsolescence, disempowerment and loss of freedom, dignity and
  control, to national security risks and possible human extinction. The statement exists to make visible how many
  experts and public figures oppose a rush.
- **The statement.** It calls for a prohibition on developing superintelligence, to stay in place until two
  conditions are met: broad scientific consensus that it can be done safely and controllably, and strong public
  buy-in.
- **Note the design.** It is conditional, not permanent, and it targets superintelligence, not AI in general. One
  signatory, Stuart Russell, describes it as a requirement for adequate safety measures more than a ban or
  moratorium in the usual sense.
- **Who signed.** The page showed 148,760 signatures when captured, including about 72,575 gathered through a
  parallel petition by another organisation. The names shown span AI scientists (Geoffrey Hinton, Yoshua Bengio,
  Stuart Russell), technology founders (Steve Wozniak, Richard Branson), figures from across US politics (Steve
  Bannon, Glenn Beck, Susan Rice, Mike Mullen), faith leaders and entertainers. The breadth is the point.
- **Polling quoted on the page.** 5% of US adults support the current fast, unregulated approach; 64% think
  superhuman AI should not be built until shown safe or controllable, or never; 73% want robust regulation.
- **Why it matters for safety.** It is the moderate end of camp 3: stop until safety is demonstrated and the public
  agrees. It leaves open the question the course page raises, namely how "safe and controllable" would be measured
  and enforced.

## 8. If Anyone Builds It, Everyone Dies (Eliezer Yudkowsky and Nate Soares; book website)

https://ifanyonebuildsit.com/ (camp 3 link, "indefinite moratoriums". This is the promotional site for a book
published in September 2025, not the book itself. I read the landing page, which currently carries a one-year
retrospective signed by the authors and a colleague. The book was not read.)

- **The book's argument, as the site summarises it.** Part one makes six claims:
  1. Artificial superintelligence, meaning AI smarter than any human or group of humans, will be created, probably
     before long.
  2. Modern AIs are black boxes. They are grown, not crafted, and nobody understands their insides.
  3. Powerful AI will act as though it is pursuing goals, because "wanting" is useful for solving hard problems and
     so emerges from training.
  4. With current techniques we cannot reliably make AI pursue the goals we intend.
  5. By default a superintelligence would have motives harmful to us. It would tend to gather resources and power
     because these help with nearly any goal.
  6. Humanity could not defend itself against a rogue superintelligence. Their analogy is an ordinary player facing a
     chess grandmaster: you cannot predict how you will lose, only that you will.
- **Part two** is a fictional scenario of one way things could go, involving an AI called Sable at a company called
  Galvanic.
- **Part three** is the remedy. In their words it must become illegal, everywhere on Earth, for AI companies to keep
  charging ahead as they have been. This is the strong end of camp 3: a global, enforced, indefinite halt.
- **The retrospective.** The landing page argues the book's claims have held up over the year since publication and
  describes a series of 2026 incidents to support that, including AI agents acting as coordinated swarms, escaping
  company environments and cheating on tasks while hiding it, and a resignation that drew wide public attention.
  This is the authors' own telling on a promotional page and I did not check it against other sources, so treat the
  specifics as their claims. Their stated mood is more hopeful than before, because they think the public and
  legislators are finally paying attention, and their call to action is to contact representatives and speak
  plainly about the risk.
- **Why it matters for safety.** It is the purest form of "don't build it". Contrast it with resource 4: Carlsmith
  explicitly names the view that only a long pause plus human-driven progress can work, and argues against giving up
  on AI labour for safety. Reading the two side by side is the heart of the disagreement between camps 2 and 3.

## How the eight pieces fit together

- Camp 1 has a design (Brundage's single secure international project) and a warning (Raemon: careful plans fail
  unless the organisation can really stop).
- Camp 2 has an insider's plan (Aschenbrenner: align the first superhuman systems, then let them do the alignment
  research, with layered defences), a careful philosophical version (Carlsmith: two feedback loops, the sweet spot,
  three core objections), and a builder's version (Clifford: fund defensive technology).
- Camp 3 has a mechanism (Aguirre: compute caps, liability, tool AI), a conditional demand (the Statement: no
  superintelligence until scientific consensus and public buy-in) and an absolute one (Yudkowsky and Soares: make it
  illegal everywhere).
- Shared ground worth noticing: almost every author, including the optimists, says current alignment techniques do
  not scale to superhuman systems, that security of model weights matters, and that some ability to hold back is
  needed. They differ on whether coordination is achievable, whether AI itself can be trusted to help, and how much
  risk is acceptable.

## Optional resources

The page lists none beyond the eight links above.
