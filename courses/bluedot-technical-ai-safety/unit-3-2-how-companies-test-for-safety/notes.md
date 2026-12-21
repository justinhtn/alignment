# Technical AI Safety · Unit 3.2 · How do AI companies test for safety?

Study notes on BlueDot Impact's course page and its two resources, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/3/2 (captured 2026-12-21). This page is the introduction
to a choose-one exercise: the next four pages (3.3 to 3.6) each cover one company.

## The page's own argument

Every AI company says its models are safe. The page asks what "safe" means to each of them: what do they test for, what
do they leave out, and how rigorous is the testing? It points the learner at three kinds of company document.

- **Risk management frameworks.** Standing commitments about when the company would pause or add safety measures.
  Anthropic's is the Responsible Scaling Policy, OpenAI's the Preparedness Framework, Google DeepMind's the Frontier
  Safety Framework, and Meta's the Superintelligence Scaling Framework.
- **System cards (or model cards).** The record of the evaluations actually run on one specific model.
- **Red team reports.** Results of adversarial testing, where people try to make the model fail.

The page says companies differ a lot. Some test heavily for bioweapon risk and others barely mention it. Some bring in
outside evaluators and others rely on internal teams. Seeing those differences is how you find the gaps.

**The task.** Pick one company (Anthropic, OpenAI, Google DeepMind or Meta) and look at how it evaluates for the
dangerous capability you chose in the unit 3.1 exercise (scheming, manipulation, cyberattack uplift or biorisk uplift).
Each company page then asks the same five questions, which come straight from the METR post below: limits, protections,
evaluation, response, accountability.

## 1. AI Lab Watch (Zach Stein-Perlman, scorecard website)

https://ailabwatch.org/ (read: the home page scorecard and its explanatory text; individual company and category pages
not opened)

- **What it is.** A one-person project that collects the actions AI companies could take to improve safety, gathers the
  public information on what each is doing, and scores them. The author says he is worried about future powerful AI
  causing an existential catastrophe.
- **Important status note.** A banner says the site stopped being maintained in September 2025 and that this kind of
  tracking is now done by METR and other groups. The scores are a snapshot from then, so they predate the 2026 documents
  on the next four pages.
- **How the scoring works.** Criteria are grouped into categories. Criteria and categories are both weighted by how
  much they matter for safety and how much signal they carry. The author says he stands behind the words more than the
  numbers, that scores and weights are largely judgment calls, and that the criteria are not exhaustive because some
  important things are hard to measure.
- **The seven categories.** Risk assessment (shown as 27% of the weight), scheming risk prevention, boosting safety
  research, misuse prevention, preparation for extreme security, risk information sharing, and planning.
- **The headline picture as of September 2025 (weighted overall score).** Anthropic 28%, Google DeepMind 20%, OpenAI
  18%, Meta 5%, xAI 4%, Microsoft 3%, DeepSeek 1%.
  - Nobody scores above about a quarter overall. The scale is "share of what an ideal company would do", so even the
    leader is far from it.
  - Risk assessment: Anthropic 44%, DeepMind 29%, OpenAI 34%, Meta 6%, xAI 6%, Microsoft 1%, DeepSeek 0%.
  - Scheming risk prevention: all seven companies sit between 2% and 8%. This is the lowest-scoring important category
    across the board.
  - Boosting safety research: Anthropic 70%, DeepMind 52%, OpenAI 35%, Meta 25%, xAI 0%, Microsoft 13%, DeepSeek 8%.
    This is where the leaders do best.
  - Misuse prevention: Anthropic 14%, DeepMind 4%, OpenAI 9%, others 0 to 1%.
  - Preparation for extreme security: Anthropic 3%, DeepMind 5%, everyone else 0%.
  - Risk information sharing: Anthropic 35%, DeepMind 13%, OpenAI 32%, xAI 28%, the rest 0%.
  - Planning: Anthropic 14%, DeepMind 26%, the rest 0 to 1%.
- **Featured blog posts (titles only, not read).** What AI companies should do; companies' eval reports mostly do not
  support their claims; companies have started saying safeguards are load-bearing; companies' commitments; companies'
  integrity incidents.
- **How to use it in the exercise.** As a map of what to look for, and as a reminder that a published framework is not
  the same as good practice. The gap between the top three and everyone else, and the uniformly low scheming and
  security scores, are the two patterns worth remembering.

## 2. Responsible Scaling Policies (Beth Barnes, Hjalmar Wijk and Lawrence Chan, METR, then called ARC Evals, September 2023, edited October 2023)

https://metr.org/blog/2023-09-26-rsp/ (read in full)

- **Definition.** A responsible scaling policy (RSP) states what level of AI capability a developer can handle safely
  with its current protective measures, and the conditions under which it would be too dangerous to keep deploying or
  scaling up until protections improve. "Scaling" is meant broadly: any pushing of capabilities beyond what has been
  seen, including better tools, prompting and fine-tuning.
- **The picture to hold in mind.** Protective measures must stay ahead of dangerous capabilities. If capabilities are
  about to overtake protections, you stop and catch up.
- **Honest scope.** METR thinks widely adopted, high-quality RSPs would cut catastrophic risk a lot compared with
  business as usual. It also says voluntary commitments will not be enough. RSPs were designed as a first step that
  safety-minded labs could take on their own, not as a replacement for regulation. (That paragraph was added after
  readers worried the post would be read as saying RSPs can stand in for regulation or for a global pause.)

### Two worked examples

- **Bioweapons.** Some biologists think language models could remove barriers that stopped past weapons programmes, by
  making expertise widely available. If a model could do that, the developer would need (a) the model set up so no user,
  internal or external, can get that help, through restrictions, monitoring and very reliable refusals, and (b)
  security strong enough that nobody can steal the weights and bypass the restrictions. If (a) fails, do not deploy,
  even internally. If (b) fails, lock the weights down as far as possible and do not build more capable models until
  security catches up. The same capabilities are useful for medicine, so a developer who can do both may continue.
- **Autonomous replication and adaptation (ARA).** This is an agent's ability to acquire resources, copy itself and
  adapt to obstacles in the wild. Such systems could act as extremely flexible computer worms that spread by social
  engineering as well as software exploits, grow to millions of copies, and become impractical to shut down if even a
  few humans help. Until society can contain that, the requirement is very strong security to prevent the weights
  leaving, whether through attackers or through the model itself. An RSP would commit to regular ARA testing and to
  decisive action, such as restricting the model to very secure settings or pausing development.
- **Beyond today's reach.** For some capabilities (AI that could cause extinction, or that automates AI research and
  speeds everything up) adequate protection may need scientific advances nobody can schedule. An RSP might commit to an
  indefinite pause in that case.

### Why METR thinks RSPs are valuable

- **Appeal across the spectrum of worry.** People who want a moratorium and people who think it is too early to worry
  can both accept "gate scaling on tests". If the tests are accurate, development halts when danger shows up and
  continues when it does not.
- **A planning tool.** Writing one forces a developer to move from general caution to specifics: which capabilities
  exceed current protections, what must improve to handle them, and therefore which tests and which protections are
  most urgent. An RSP does not replace security, monitoring or alignment research. It commits the developer to succeed
  at them if it wants to keep scaling.
- **Practice for regulation.** METR's longer-term hope is evals-based rules: industry standards, third-party audits,
  national regulation, international enforcement. Voluntary RSPs can be drafted and revised fast, so they are a testbed.
  The hoped-for sequence: several developers adopt an RSP within months, outsiders compare and criticise them,
  developers gain experience following them, and the resulting practices and people feed into regulation (which will
  probably be stricter than what companies chose for themselves).

### Problems METR acknowledges

- **The race problem.** If careful developers slow down and careless ones do not, risk may not fall. METR suggests an
  escape clause: if others' scaling is unacceptably dangerous and every other avenue including lobbying for regulation
  is exhausted, a developer might keep scaling, but must say openly to staff, board and government that it is invoking
  the clause, that its scaling is no longer safe, and that the risks are immediate. It stays accountable.
- **Evaluation quality.** A good RSP needs tests that catch early warnings without constant false alarms. The science
  is new and that is not guaranteed. (This is the "science of evals" point from unit 3.1.)
- **Communication.** There is a risk of overstating what a given RSP achieves.

### The five components of a good RSP

These are the five questions reused in the exercises on pages 3.3 to 3.6.

1. **Limits.** Which specific observations about dangerous capabilities would show it is, or strongly might be, unsafe
   to keep scaling?
2. **Protections.** Which parts of the current protective measures are needed to contain catastrophic risk?
3. **Evaluation.** What procedures catch early warning signs promptly?
4. **Response.** If capabilities pass the limits and protections cannot be improved quickly, is the developer prepared
   to pause capability improvements and treat dangerous models with enough caution?
5. **Accountability.** How does the developer make sure commitments are carried out, that stakeholders can verify this
   or notice failure, that outsiders can criticise, and that the policy itself is not changed in a rushed or opaque way?

Adopting an RSP should be a strong and reliable signal that a developer will notice when scaling is too dangerous and
will react properly. The list is aimed at developers at the frontier, with lighter guidance for those who are not.

### Why it matters

- This 2023 post is the template that the company frameworks on the next four pages follow or depart from. Anthropic
  published its first RSP the same month. Later Anthropic writing says OpenAI and Google DeepMind adopted broadly
  similar frameworks within months (see the unit 3.3 notes).
- A useful listening exercise: for each company, ask which of the five components is strong and which is vague. In
  practice "response" (will they really pause?) and "accountability" (who checks?) are where frameworks differ most.

## Note on the page

Viewed without signing in, each resource card on this page carries a prompt to create a free account to unlock the full
course. The resource links themselves are public.
