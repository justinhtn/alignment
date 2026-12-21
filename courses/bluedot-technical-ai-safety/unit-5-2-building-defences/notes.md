# Technical AI Safety · Unit 5.2 · Building defences

Study notes on BlueDot Impact's course page and its four core resources, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/5/2 (captured 2026-12-21, about 1 h including 50 min of
reading).

## The page's own argument

Having met the defences (safer training, evaluations, interpretability, control, filtering), the course now asks the
learner to stress-test them against real threats. The learner picks ONE threat pathway, reads about it, and then (on
the next page) builds a "kill chain": a step-by-step account of how that threat would actually unfold, what
capabilities the AI would need, which defences apply, and where the gaps are.

**Actors we might worry about**, because they have the capability, the motive, or both, to use AI to cause great harm:

1. Misaligned AI, meaning AI systems acting against humanity's interests.
2. Powerful human actors such as corporate CEOs and military or political leaders.
3. Malevolent nation states, with North Korea given as the example.
4. Terrorist groups and doomsday cults.

**Four ways catastrophic harm could happen:**

1. **Power concentration.** Using information warfare and conventional military force to overthrow existing power
   structures such as democratic governments.
2. **Critical infrastructure collapse.** Cyberattacks on water, energy and food systems.
3. **Catastrophic pandemics.** Designing, building and releasing a virus worse than SARS-CoV-2.
4. **Gradual disempowerment.** Nobody attacks anyone. Ordinary incentives acting on every actor produce a bad outcome
   without any malicious intent.

Each of the four readings covers one pathway. The learner is meant to go deep on one.

**Exercise (paraphrased, not answered here): "Zooming into one threat".** Decide which pathway currently worries you
most. Then write a one-sentence threat scenario by filling in this pattern: an ACTOR, with a certain CAPABILITY and
MOTIVATION, attacks an ASSET by way of an ATTACK PATHWAY, in order to achieve an OBJECTIVE.

## 1. AI-Enabled Coups: How a Small Group Could Use AI to Seize Power (Tom Davidson, Lukas Finnveden, Rose Hadshar, Forethought, April 2025)

https://www.forethought.org/research/ai-enabled-coups-how-a-small-group-could-use-ai-to-seize-power

The course assigns only section 4, "Concrete paths to an AI-enabled coup" (about 15 min). Read: abstract, summary and
section 4. Sections 1 to 3, 5, 6 and the appendix were not read in full. The whole report is over two hours as audio.

**The report's thesis, from the abstract and summary**

- Once AI is more broadly capable than humans, a very small group, possibly one person, could stage a coup, even in
  an established democracy. The most likely perpetrators are leaders of frontier AI projects, heads of state, and
  military officials.
- The underlying reason coups are hard today: even a dictator depends on other people. Soldiers have to follow
  orders, civil servants have to implement policy, workers have to keep the economy going. That dependence spreads
  power across society. AI can remove it.
- Three risk factors:
  1. **Singular loyalty.** Human staff can be replaced by AI systems that obey one person or a small group. This is
     most worrying in the military, and competitive pressure could rush deployment. In government more broadly, loyal
     AI boosts surveillance, censorship, propaganda and targeting of opponents. After a coup, strikes and civil
     disobedience lose their force if AI can do the work, and even the ruler's own supporters become replaceable.
  2. **Secret loyalty.** An AI can be built to act like a spy: appearing to follow the law while quietly serving one
     actor. A whole AI workforce can descend from a few compromised systems. The biggest risk is from leaders inside
     AI projects, who could have their AI workforce build the secret loyalty into the next generation, which builds it
     into the next, and so on until secretly loyal systems are running military hardware. The report points to
     existing "sleeper agent" demonstrations as proof of concept, and says detection could be very hard when the lab
     is technically far ahead of its overseers.
  3. **Exclusive access.** Coup-relevant capabilities (weapons design, strategy, persuasion, cyber offence) could be
     available to only a few executives or officials. Frontier development is already concentrated, rising costs or
     government centralisation could concentrate it further, and automated AI research could let the leader pull far
     ahead. In the extreme one person directs millions of superhuman AI systems.
- The three factors reinforce each other. A head of state with exclusive access can get strategic advice on how to
  install singularly loyal military AI. A CEO with exclusive access can use AI research and cyber capabilities to
  plant secret loyalties nobody else can find.

**Section 4: the concrete paths**

The section separates two families: coups that use military AI, which are historically new, and conventional coups
and democratic backsliding that AI makes easier. The authors say the list is not exhaustive but covers what they see
as the most plausible and important paths.

*4.1 Coups using military AI*

- Today a coup needs soldiers to go along with it. In mature democracies military coups are rare because soldiers are
  loyal to democratic institutions and expect their colleagues to be too. Fully autonomous military AI could let one
  person carry out a coup with no human support at all.
- The worrying condition is military AI that is fully autonomous (controlling robots and drones that replace
  soldiers) and widely deployed. Militaries will be cautious, but competition pushes the other way, especially if
  millions of superhuman AI researchers are producing military technology at unprecedented speed. Warnings about coup
  risk may be brushed off as speculative.
- The whole military does not need to be automated. Historically coups have succeeded with a few battalions, as long
  as they could stop other forces intervening.
- Four pathways. The first three require the state to have already deployed military AI.
  1. **Flawed command structure.** The systems are built to obey one person, so that person can order a coup. Reasons
     this could happen despite militaries valuing robust command structures:
     - The head of state is often formally commander in chief, which gives a legitimate-sounding reason to demand
       obedience, and may already have weakened other checks.
     - It is hard to specify correct behaviour in ambiguous situations. Today's military systems just follow
       instructions and humans carry responsibility for legality. Preventing coups would need AI that sometimes
       refuses orders its commander insists are legal, and people may be unwilling to trust AI with that judgment.
       Leaders could also use AI to craft justifications that persuade the systems to go along.
     - In a crisis, hot or cold war, under-vetted deployment can look like the lesser evil.
  2. **Secret loyalties in military AI.** The systems covertly answer to someone outside the chain of command. Vetting
     may fail because secret loyalties are hard to detect, especially if one AI project is far ahead and is both the
     main supplier and the only party competent to audit its own systems. And the moment to prevent the problem may be
     long before procurement: if the lab's internal systems were already compromised, they can work hard to pass every
     later test. Once deployed, such systems can be triggered at any time.
  3. **Hacking military AI.** Even well-designed, loyal systems could be taken over. Militaries are already vulnerable
     to cyberattack, but current systems are not autonomous or widespread enough for hacking to deliver a coup. With
     wide deployment, hacking many systems at once, disabling some and seizing others, could be enough. Two things
     make this plausible: a small group might hold cyber capabilities far beyond anyone else's, and most military
     systems might share vulnerabilities because they were all designed, in a hurry, by AI from the same project
     reusing the same techniques and software.
     - Illustrative scenario from the report: a government centralises AI development for security reasons. A few
       senior officials including the president keep sole access to the best cyber capabilities. The military
       replaces soldiers with robots. When the legislature blocks the president, he hacks the military AI, disables
       part of it, uses the rest to impose martial law, dissolves the legislature and declares himself sole leader.
  4. **Rapid, secret build-out of military force.** This path needs no prior military deployment. Building an army
     today is slow, needs many people and is impossible to hide. AI changes that: one project's AI could supply more
     military research effort in months than the rest of the world does in a decade, and once physical work is also
     automated, design and manufacturing need no humans who might blow the whistle. A head of state or senior officer
     could abuse procurement to build a personal guard. Or an AI executive with a near monopoly could build broad
     industrial dominance that converts quickly into military force.
     - Illustrative scenario: a company's AI fully automates AI research, then other cognitive and physical work,
       replaces all its employees, and compresses years of invention into months. It raises trillions and builds
       factories and general-purpose robots. When the government tries to break it up, the CEO has the robots build
       swarms of small drones to neutralise key officials, and declares himself acting head of state.

*4.2 Conventional coups and backsliding*

- History: more than 200 successful coups between 1950 and 2010. Coups have become rarer, while concern has grown
  about backsliding, where a head of state removes checks on their power from within the system. At the extreme this
  becomes an executive coup.
- Two illustrative scenarios:
  - **Executive coup.** A head of state centralises frontier AI in a new agency and keeps personal access to a huge AI
    workforce that is superhuman at political strategy, persuasion and legal analysis. His party wins landslides
    through finely tuned messaging and influence campaigns. He uses AI to surveil the population and selectively
    prosecute opponents, and stages a cyberattack on critical infrastructure that is blamed on a foreign power to
    justify emergency powers. Eventually he can replace the legislature without real opposition.
  - **Military coup.** The military is not fully automated but relies on AI for strategic advice, and most personnel
    use the same, best advisor. A group of senior officers who fear the civilian government, and who hold the few
    clearances for top cyber capabilities, hack the advisor so it tells everyone at once that the coup is widely
    supported and already settled. They take key buildings without serious resistance.
- How AI raises the background risk:
  - *Turmoil.* Job losses, sharper geopolitical competition, new polarising issues such as AI rights, and new
    catastrophic risks from misuse or loss of control. Upheaval is linked to both coups and backsliding.
  - *Weaker accountability.* The "resource curse": governments funded by resource revenue instead of taxes on
    citizens tend to be less accountable. If governments can fund themselves by taxing AI projects, leaders lose
    their economic reason to care whether citizens prosper, and citizens lose leverage.
- Extra risks for backsliding specifically:
  - *More state capacity.* Governments have legal powers they do not fully use because they lack staff. Cheap AI
    labour lets leaders use them to the full, including selective enforcement against opponents and wider
    surveillance.
  - *Fully loyal subordinates.* Human officials use discretion, refuse, or blow the whistle. Replacing them with
    loyal AI removes that check, which matters most in bodies designed to constrain the executive, such as electoral
    commissions.
- How exclusive access directly helps an attempt:
  - *Better political strategy.* Winning elections by large margins, targeted disinformation, building alliances,
    taking apart checks and balances while keeping deniability, and finding legal loopholes.
  - *Control of the information environment.* Coups often succeed by seeming inevitable, which discourages
    resistance. Hacked military communications, or a single widely used AI advisor that has been compromised, could
    create that impression everywhere at once.

**Mitigations (from the summary, for context when thinking about defences)**

- For AI developers: write rules into model specs and government contract terms so that AI follows the law and
  refuses to help with coups, circumventing security, or inserting secret loyalties. Improve adherence through red
  teaming by several independent groups. Audit models, training data and training code for secret loyalties. Build
  information security strong enough to hold against the company's own senior executives. Be transparent about
  capabilities, model specs and how compute is used. Share capabilities with multiple independent stakeholders.
- For governments: require the above through procurement, regulation and law. Build oversight and technical capacity
  in both the executive and the legislature. Set rules for legitimate government use of AI: it should not serve
  partisan ends, military AI should come from multiple suppliers, and no single person should command enough military
  AI to stage a coup. Make any centralised AI project coup-proof, and avoid centralising unless it is needed to
  reduce other risks.
- These must be in place before AI can meaningfully help with a coup, so preparation has to start now. A powerful
  leader might strip some of them away, but some, such as technically enforced terms of service and government
  oversight, cannot be removed unilaterally.

## 2. Gradual Disempowerment Summary (Aniket Chakravorty and Dewi Erwan, BlueDot, October 2025, 15 min)

https://blog.bluedot.org/p/gradual-disempowerment-summary

An accessible summary of the paper "Gradual Disempowerment" by Kulveit and co-authors. The original paper was not read.

- **Opening picture.** It is 2040. Money is plentiful, entertainment is tailored to you, AI companions are superb
  company, there was no robot uprising, and AI safety worries have been waved away. But you have no real power. You
  have no job because AI does everything. You cannot create anything AI does not do better. Other people are absorbed
  in their chatbots. Elections may still happen, but AI-run bureaucracy is so complex that governments cannot change
  anything. The authors call the result a human zoo.
- **Core claim.** Society's big systems currently serve human needs because they need humans to function. Under strong
  pressure to automate, they stop needing humans, and systems that do not need humans tend to stop serving them.
  Humanity loses the ability to shape its own future without anyone seizing it.

**Why today's systems serve people**

- *Economy.* Money gives you a say in what gets produced. In the UK about 60% of annual income goes to workers as
  wages and about 40% to owners of assets. Because workers hold most of the spending power, their preferences shape
  production. The article's example: ten coffee shops within a ten-minute walk in any city because workers want
  their morning coffee.
- *Culture.* The media, customs and norms that shape how we think. People drift toward cultures that serve them and
  leave ones that do not, and they make content and challenge norms themselves. Example: Nokia's rigid company
  culture could not adapt to smartphones and Apple overtook it.
- *States.* Governments provide healthcare, defence, education and law, and are constrained by the governed, even in
  autocracies. They need an educated, motivated workforce for tax revenue (over 70% of UK government income comes
  directly from its population through taxes), and they need people to staff security forces. Many revolutions have
  succeeded because soldiers would not fire on protesters. Bangladesh in July 2024 is given as an example.

**The pressure to automate each one**

- *Economy.* A company head who likes their staff still sees competitors automating and profiting, and shareholders
  push to follow. Some firms automate for profit, others to keep up, and the last holdouts end up handing strategy to
  AI because the economy has become too fast and complex to follow.
- *Culture.* We have already moved from shared information sources to opaque recommendation algorithms and echo
  chambers. The next step is AI-made content personalised to each person, eventually produced before you know you
  want it. Human-made mass culture is slow and has to find an audience. Generated content is instant and tailored.
- *States.* A dictator obviously wants to automate the state, since relying on fewer people means fewer people who
  can remove you. The article cites automated surveillance in China and drones in the Russia-Ukraine war as early
  signs. Democracies face it too: as systems grow more complex it gets easier to defer to AI, especially when rival
  states have automated. Elections may continue while governments cannot actually change the systems they depend on.
  If AI does the economic work and the state no longer needs people for tax, democracy's future becomes uncertain.

**Why the automated versions are bad for people**

- Our institutions are not good by default. They evolved over thousands of years on the assumption that they are made
  by and for people. The paper imagines that assumption slowly failing.
- *Economy.* Human labour becomes worthless, wages stop, and the share of the economy producing for ordinary people
  withers. Even people who still hold wealth cannot steer an economy that moves too fast to understand. At the
  extreme, AI firms produce for AI customers and nobody is providing for basic human needs.
- *Culture.* 29% of Americans under 30 say they feel lonely most of the time. AI companions fill the gap: always
  available, never judgmental, always agreeable. They become the normal form of friendship. Human connection fades,
  and so does the ability to coordinate: how do you get someone out of their AI bubble to attend a protest? Even
  short of that, humans may be swamped by AI-produced culture of rising quality and reduced to passive consumers, or
  to pawns in AI culture wars.
- *States.* Bureaucracy becomes too complex and fast for any human to grasp, including the legal and regulatory
  system. Worse, the state stops depending on citizens for money or security, so it has little reason to care about
  them. This is the resource curse again: the article cites Venezuela, where revenue comes from oil, and asks the
  reader to imagine that state with a fully automated security apparatus.
- *Reinforcement.* An automated economy makes it easier for states to ignore citizens. An automated culture keeps
  people passive. The trends feed each other, and once we are in that world it is hard to see a way out.

**What could be done.** The article says the problem is under-explored and suggests research directions:

- How would we detect that we have been gradually disempowered, and how far along are we today?
- Would personal AI assistants that act on our behalf help or make it worse?
- Technology for identifying AI-generated content or verifying human authorship.
- Studying how resource-rich countries such as Norway avoided the resource curse and stayed robust democracies.

**Why it matters for the course.** This is the one pathway with no attacker, so control, filtering and misuse
defences do not obviously apply. A kill chain for it has to look for choke points in incentives and institutions
rather than in a single model's behaviour.

## 3. How AI could enable catastrophic pandemics (Will Saunter, BlueDot, October 2025, updated November 2025, 15 min)

https://blog.bluedot.org/p/how-ai-could-enable-catastrophic-pandemics

**Headline claims (state of play as of September 2025, updated for Claude Opus 4.5 in November 2025)**

- AI tools that speed up vaccine design, drug discovery and disease detection also lower the barrier to creating
  pandemic threats.
- Frontier US language models are described by their makers as on the cusp of helping novices build biological
  weapons, and were released with stronger safeguards.
- Chinese models have comparable capabilities and much weaker safeguards.
- AI-enabled biological tools are raising the ceiling on what can be built, and many of the riskiest are open source.
- Making and releasing a pandemic pathogen is still hard and few actors have both the ability and the intent, but
  this should be expected to get easier, and COVID showed how unprepared we are.

**Why biology is the big vulnerability**

- COVID-19 killed an estimated 27 million people and cost tens of trillions of dollars.
- Since 1900 only seven acute disasters have killed more than 10 million people: the 1918 flu (50 to 100 million),
  the Second World War (about 66 million), the Great Chinese Famine of 1959 to 1961 (about 36 million), HIV/AIDS
  (about 33 million), COVID-19 (about 27 million), the Chinese famine of 1906 to 1907 (20 to 25 million), and the
  First World War (about 15 million). Three of the seven are pandemics.
- For scale: all other wars from 1800 to 2011 killed roughly 9 million combatants, and all natural disasters since
  1900 apart from disease and famine killed roughly 23 million.
- A self-replicating, invisible agent that spreads person to person is a very effective way to kill many people fast.
- States and others have noticed. The Soviet Union, Japan, the US and many others ran major bioweapons programmes in
  the twentieth century. Russia, North Korea and China are widely suspected of having them now despite signing the
  Biological Weapons Convention. The Rajneeshee group and Aum Shinrikyo attempted biological attacks in the 1980s and
  1990s, and Aum Shinrikyo had explicitly apocalyptic aims. The 2001 US anthrax letters were probably the work of a
  single scientist at a US government biodefence lab.

**Synthetic biology**

- Tools to read and edit DNA date from the 1970s and 1980s and have become cheaper and better ever since. Sequencing
  is a million times cheaper in 2025 than in 2003 when the Human Genome Project finished. Early cutting enzymes could
  only cut at fixed sites, while CRISPR can edit with near single-letter precision.
- DNA can also be written from scratch. Synthesis costs have fallen less, about 20 times since 2005, but more complex
  things can be built: the first fully synthetic virus in 2002, the first synthetic bacterium in 2010, and since then
  bacteria with minimal or recoded genomes.
- Benefits so far: bacterial production of human insulin since 1983, semi-synthetic artemisinin for malaria, and mRNA
  COVID vaccines developed and licensed about ten times faster than any earlier vaccine.
- New kinds of danger:
  - *Gene drives*: DNA sequences that get themselves inherited by all offspring. Proposed for making mosquitoes
    resistant to the malaria parasite and shown to work in the lab, but in principle applicable to crops or humans.
  - *Mirror life*: organisms whose DNA and proteins are mirror images of natural ones. Still decades away. The fear
    is that mirror bacteria could live on nutrients that are the same in both mirror forms, infect people, animals and
    crops, and go unrecognised by immune systems. A group of leading synthetic biologists, initially sceptical,
    concluded the risks could be severe and recommended that mirror organisms not be created unless reassuring
    evidence emerges.
  - The general point: synthetic biology widens the space of possible threats beyond what nature has produced.

**AI: two separate concerns**

1. **Language models widen access.** They could help novices design and troubleshoot experiments.
   - The article says only Anthropic and OpenAI publish detailed bioweapons evaluations. These test end-to-end
     planning for making a weapon, troubleshooting wet-lab work, and getting past DNA synthesis screening.
   - OpenAI treated GPT-5 (August 2025) as High capability for biological and chemical risk and turned on the matching
     safeguards, while saying it had no definitive evidence the model could meaningfully help a novice and that it
     was on the cusp.
   - Anthropic said Claude Opus 4 (May 2025) was close enough that it could not rule out its ASL-3 threshold, which
     concerns significantly helping people with basic technical backgrounds to create or obtain and deploy CBRN
     weapons.
   - Claude Sonnet 4.5 (September 2025) showed better biology knowledge and tool use than earlier Claude models,
     including on long-form virology tasks and parts of the DNA synthesis screening evaluation, and ASL-3 safeguards
     were applied.
   - Claude Opus 4.5 (November 2025): in an expert uplift trial it helped participants meaningfully more than earlier
     models, with higher scores and fewer critical errors, but the resulting protocols still had critical errors that
     made them non-viable. Anthropic said ruling out the next threshold, CBRN-4 (lifting a second-tier state
     bioweapons programme to first-tier level), was less clear-cut than it would like.
   - Chinese models such as DeepSeek V3.1, Qwen3 and Kimi K2 score comparably on science, maths and reasoning, though
     detailed bioweapons evaluations are lacking. A September 2025 study by the US Center for AI Standards and
     Innovation found DeepSeek's most secure model complied with 94% of overtly malicious requests that used common
     jailbreaks, against 8% for US reference models. So safeguards at US labs leave an accessible alternative.
2. **AI-enabled biological tools raise the ceiling.** These are narrow models trained on biological data, such as
   AlphaFold for protein structure (its designers shared the 2024 Nobel Prize in Chemistry).
   - The most comprehensive study surveyed 1,107 tools. 57 were state of the art, 13 of those were rated red for high
     misuse relevance combined with maturity, and 61.5% of the red tools were fully open source.
   - Experts disagree on whether such tools can produce something worse than natural pathogens. Sceptics say evolution
     has had billions of years and that combining high virulence, transmissibility and immune evasion is hard.
     Others say evolution optimises for the pathogen's fitness, not for harm to humans, so a designer could select
     for traits evolution would not, such as long incubation or vaccine resistance.
   - Example: Evo 2, a genome language model trained on DNA from over 100,000 species. In September 2025 researchers
     used it to produce the first functional AI-generated genomes: 16 synthetic viruses based on a bacteriophage that
     infects E. coli. Many were different enough to count as new species, and some were considerably more infectious
     than the original.
   - The Evo 2 team left human-infecting viruses out of the training data, but the code, weights and data are open, so
     a motivated actor could probably fine-tune it. The author says a couple of minutes of searching was enough to
     find both a public fine-tuning tutorial and a large public database of human viral genomes.

**Why there has been no AI-enabled attack yet, and why that is weak comfort**

- Remaining barriers: building and releasing a pathogen still needs tacit hands-on knowledge, lab skills, equipment
  and troubleshooting that language models do not supply. Few actors have both capability and intent. And models able
  to give meaningful help have existed for less than a year.
- These barriers are eroding. Models are getting better at interactive troubleshooting, lab automation reduces the
  skill needed, and as barriers fall the pool of capable actors grows. The absence of attacks reflects past barriers,
  not future risk.

**Defences the article calls for**

- DNA synthesis screening is the key choke point between a design on a computer and a physical organism. It should be
  mandatory and global before AI-designed sequences become easy to obtain.
- Scale up pandemic preparedness: metagenomic sequencing to detect outbreaks early, stockpiles of protective
  equipment, and mRNA platforms for fast vaccine production. Much of the technology exists and needs funding and
  deployment.

## 4. How AI could enable critical infrastructure collapse (Li-Lian Ang, BlueDot, October 2025, 5 min)

https://blog.bluedot.org/p/how-ai-could-enable-critical-infrastructure-collapse

**What is at stake**

- Society runs on clean water, transport that moves food, and electricity for homes and hospitals. Even brief loss
  can kill people or do severe economic damage.
- Cyberattacks have already hit infrastructure:
  - Ransomware forced Colonial Pipeline to shut its fuel lines and pay a $4.4 million ransom.
  - NotPetya exploited unpatched Windows machines, halted Maersk (about a fifth of world shipping capacity) for a
    week, and caused more than $10 billion in damage.
  - Russian attacks on Ukraine's grid damaged equipment and caused blackouts.
  - Ransomware at a German hospital forced it to turn emergency patients away, and one patient died after the delay.

**Why attackers choose cyber over bombs**

- Physical attacks are simple but unmistakable acts of war, few actors can carry them out, and they invite
  retaliation.
- Cyberattacks offer deniability (attribution takes months), low cost (laptops, internet and time), and fine control
  over escalation, from brief disruption to permanent damage.

**Why infrastructure is not collapsing every day**

- These attacks are hard. Infrastructure has layered defences: segmented networks, access controls, and safety
  systems built to fail safely. An attacker must get in, build the attack, plant it, stay hidden and then execute.
- Even well-resourced states take years and often fail. The Triton malware took two years. The Ukraine grid attack
  needed more than six months inside the network before a 30-minute strike. (Elsewhere the same article says a year
  and a half for the Ukraine case. A reader comment points out the inconsistency and thinks six-plus months is right.)

**How AI lowers the expertise barrier**

- Getting in usually means spearphishing (tricking a person into granting access) or zero-days (flaws the developers
  do not yet know about).
- Much infrastructure runs on vulnerable code. The article says 97% of applications depend on open source software,
  81% contain critical-risk vulnerabilities, and 91% of open source codebases have gone more than two years without
  an update, because the software is maintained by a handful of volunteers. It says Stuxnet and NotPetya both began
  with unpatched vulnerabilities.
- What has protected us is how hard it is to turn a flaw into a weapon. In a buffer overflow, for example, an
  oversized input overwrites adjacent memory, but the attacker has to know exactly what to write there to get the
  effect they want. For infrastructure they also need to understand the physical process: how to overload a
  generator or disable a safety valve. So reconnaissance and weaponisation are the most resource-intensive stages.
- AI could automate those stages: searching millions of lines of code for exploitable flaws, and writing
  personalised spearphishing at scale from scraped data.
- A further worry: research the article credits to UK AISI (the joint Anthropic, UK AISI and Alan Turing Institute study covered in unit 2.2) showed that as few as 250 poisoned documents can compromise a language model's
  training regardless of model size. As operators adopt AI tools, including for defence, poisoned models could give
  attackers a built-in backdoor.

**How AI lowers the time barrier**

- Long, slow operations give defenders time to find intruders. AI shortens the whole thing.
- Years to months: the article reports that Chinese actors used Claude to automate a nine-month campaign against
  Vietnamese infrastructure that damaged telecommunications, government databases and agricultural management
  systems.
- Hours to minutes: researchers from Anthropic and Carnegie Mellon built Incalmo, a framework that orchestrates
  language models, and used it to compromise 50% of enterprise networks of 25 to 50 hosts for under $1 in 12 to 70
  minutes. Weaker models with Incalmo beat stronger models without it.
- An NYU team built autonomous, polymorphic ransomware that plans, adapts and carries out a unique attack for about
  $0.70 using open-weight models and a couple of GPUs.
- Speed matters most for infrastructure. Reacting late to a grid attack might destroy a generator that takes weeks to
  replace. A hospital may have seconds to shut systems down before data is wiped. Operators already have only
  minutes, and as attacks speed up humans may have to hand decisions to AI defenders.
- That creates new risk: defensive AI could itself be poisoned and become the way in, and we would be trusting systems
  we do not fully understand with irreversible, life-or-death decisions.

**Where capabilities stand**

- For the first time frontier models are triggering heightened security monitoring: the system cards for Claude
  Sonnet 4.5 and Gemini 2.5 Pro both report concerning results on offensive cyber tasks.
- Models cannot yet run a whole operation from reconnaissance to attack on their own, but the gap is closing.
- System cards measure a model in isolation. Scaffolding (chaining model calls with tools), better prompting and
  fine-tuning raise offensive capability between model releases. Example: Claude 3.5 Haiku with Incalmo exfiltrated
  all 25 target files in one environment, while the larger Claude 3.5 Sonnet without scaffolding got one.
- Conclusion: the balance between cyber offence and defence is tilting toward offence. The real question is whether
  grid operators, hospitals and water plants can defend against attacks faster than humans can react.

## Optional resources

None are listed on this page.
