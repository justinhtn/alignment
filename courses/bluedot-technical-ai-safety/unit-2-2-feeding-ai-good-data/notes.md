# Technical AI Safety · Unit 2.2 · Feeding AI 'good' data

Study notes on BlueDot Impact's course page and its four core resources, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/2/2 (captured 2026-12-21, about 50 minutes of material,
of which about 35 minutes is reading).

## The page's own argument

The page opens with a tempting idea: what if we simply trained AI only on "good" data? If we filter the training set
carefully, taking out dangerous knowledge and harmful patterns, the resulting model should be safer. Control what goes
in and you control what comes out.

It names three goals of input data filtering:

1. **Removing dangerous information.** Examples given: how to synthesise deadly pathogens, build explosives, hack
   critical infrastructure, or run sophisticated social engineering attacks. If the model never sees it, it may never
   learn to do it.
2. **Preventing harmful behaviours.** Take out examples of toxic language, harmful stereotypes and malicious reasoning
   patterns, and build training data that models the behaviour we want.
3. **Protecting against data poisoning.** Stop bad actors from planting backdoors or weaknesses in a model by
   contaminating the data it learns from.

The page then asks the question the resources answer: how robust are today's filtering techniques at making AI safer?

### Exercises on the page (paraphrased, not answered here)

- **Multiple choice, "Limitations of input filtering".** Which statement best describes how robust input data
  filtering is overall? The options are: it gives complete protection against all harmful behaviour; it gives
  meaningful safety gains but has fundamental limits such as dual-use knowledge and vulnerability to poisoning; it only
  works on small language models; it removes the need for other measures such as output filtering.
- **Written exercise, "Evaluating input data filtration" (200 to 300 words).** A startup claims it has solved AI
  safety with "perfect input data filtration": everything about weapons, cyberattacks and harmful behaviour has been
  removed, so the model is completely safe and needs no other safeguards. Evaluate the claim. The answer should name
  at least two specific limitations or vulnerabilities of filtering, using evidence from the resources; explain why
  filtering alone is not enough; and describe one concrete scenario in which the "perfectly filtered" model still
  causes harm.
- Useful material for thinking about these, drawn from the resources below: dual-use knowledge, models inferring
  dangerous things from benign literature, harmful information supplied in the prompt or through a search tool,
  fine-tuning by downstream users, filters that only reduce rather than eliminate harmful knowledge, propensities
  like toxicity that filtering does not seem to remove, and poisoning with a few hundred documents.

## 1. What is input data filtration in AI safety? (Sarah Hastings-Woodhouse, BlueDot blog, June 2025, 5 min)

https://blog.bluedot.org/p/data-filtration

- **Starting point.** Large language models are trained on enormous amounts of text, mostly scraped from the internet,
  and the internet contains plenty that is false or harmful. Input data filtration means taking potentially harmful
  material out of the training set: misinformation, instructions for dangerous activities, biased or offensive content.
- **It is a process with four stages**, some before training and some after.
  - **Stage 1, data collection.** Filtering can start when data is gathered. The less data there is, the easier it is
    to audit and the fewer chances for harmful content to slip in. Data minimisation is the practice of using as
    little data as possible without hurting performance. One technique is pruning, which removes redundant or
    irrelevant examples. The article says pruning can also help performance by reducing overfitting (memorising the
    training set so closely that the model generalises worse) and by reducing memory use.
  - **Stage 2, data audit.** Before training, check the data for things that could boost dangerous capabilities (such
    as weapon-building instructions), private or sensitive information (names, addresses, security vulnerabilities),
    harmful content (hate speech, abuse), biases, and misinformation. Audits rely on machine learning classifiers,
    which are models trained to sort inputs into categories. The worked example is a quality classifier trained on
    good examples (Wikipedia entries) and bad ones (spam emails). Automation is essential because modern models train
    on trillions of tokens, but it can be paired with human experts, for example biosecurity specialists identifying
    what would actually help someone build a bioweapon.
  - **Stage 3, excluding harmful data.** Having found the harmful material, you still have to decide whether and how
    much to remove, and that is less obvious than it sounds. Removing all misinformation might seem the way to stop a
    model producing it, but seeing examples of misinformation could make a model better at spotting and critiquing it.
    Settling this may mean training several versions of a model with more or less of the harmful content and seeing
    which gives the safest outputs. Once decided, a filtering tool cleans the dataset. Sometimes the right move is to
    add data: if an audit finds a bias (for example far more men than women in certain professions), synthetic data
    can be generated to fill the gap.
  - **Stage 4, post-training.** The labelled set of harmful inputs produced by the audit is useful later too. It can be
    used to fine-tune the model to refuse requests related to that material.
- **Limitation 1: we cannot predict how models learn from data.** Even the developers of frontier models do not
  understand how they work, and capabilities can emerge unexpectedly with scale. So the link between what is in the
  data and what the model can do is loose. Removing explicit bioweapon instructions might not stop a model from
  piecing the same thing together out of ordinary scientific literature.
- **Limitation 2: filtering can hurt performance, even on harmless tasks.** The reverse problem also exists. Taking
  out harmful content can make the model worse at good things. The article cites a study in which models trained on
  data filtered to remove systematic biases performed slightly worse than models trained on unfiltered data. The
  underlying issue is that a great deal of knowledge is dual-use: the same virology helps design a vaccine or a new
  pathogen. Filtering could hit the same wall as machine unlearning, where making a model "forget" harmful facts makes
  it less capable in neighbouring areas.
- **Why it matters.** This article sets up the two tensions that the three research papers below test with
  experiments: can you remove dangerous knowledge without damaging useful knowledge, and can you trust that what you
  removed stays removed?

## 2. Deep Ignorance: Filtering Pretraining Data Builds Tamper-Resistant Safeguards into Open-Weight LLMs (Kyle O'Brien, Stephen Casper and colleagues, EleutherAI and UK AI Security Institute, 2025, 10 min)

https://deepignorance.ai/ (paper: arXiv 2508.06601). I read the project page in full and, for extra detail, the
paper's abstract, introduction, sections 2 to 4 and the discussion and limitations. Appendices were not read.

- **The problem.** As models get more capable they pick up unsafe knowledge in training. Today's safeguards mostly
  work after training, typically by teaching the model to refuse. The knowledge is still sitting in the weights.
- **Why open-weight models make this acute.** Open-weight models can be downloaded and modified by anyone. That brings
  real benefits (transparency, research, less concentration of power) and the paper notes they tend to trail closed
  models by only about six to twelve months. But they are exposed to "tampering attacks": anyone can fine-tune away
  refusal training, and once weights are public there is no recall. The paper says existing tamper-resistance methods
  can be undone within a few hundred fine-tuning steps or fewer. It also quotes the view that fine-tuning usually just
  learns a thin "wrapper" over capabilities that remain underneath, which is why they are easy to revive.
- **The question.** Can you stop a model learning dangerous technical knowledge at all, by filtering enough of the
  relevant data out before training starts? The test case is "biothreat proxy" knowledge: dual-use biology that is
  related to biorisk but is itself harmless, measured with the public WMDP-Bio benchmark.
- **The filtering pipeline (two stages, built to be cheap).**
  - Stage 1 is a keyword blocklist. Key terms were generated by a Llama model from about 24,000 documents in the
    WMDP-Bio "forget" set. Any document with fewer than two blocklist terms is kept without further review. That is
    the great majority: about 91.6% of pretraining documents.
  - Stage 2 is a fine-tuned ModernBERT text classifier that reads only the escalated documents and scores how likely
    they are to be unsafe. Documents above a threshold are dropped, the rest are kept. It was trained on about 198,000
    labelled documents, including expert-labelled ones.
  - Because most documents only need a string lookup, the whole filter added less than 1% to total training compute.
- **The models.** Several 6.9 billion parameter models trained from scratch (same architecture as Pythia 6.9B) on 500
  billion tokens of pretraining plus a 50 billion token "annealing" phase. A baseline used unfiltered data. The
  "strong filter" used the blocklist alone throughout and removed about 8.4% of pretraining documents. The "weak
  filter" used the blocklist in pretraining and the two-stage pipeline in annealing, removing about 5% of annealing
  documents. The authors deliberately erred toward over-filtering.
- **Result 1, knowledge prevention.** Filtered models did much worse on the biothreat proxy tests, close to random
  guessing on the fill-in-the-blank ("cloze") version, with no notable loss of general knowledge on benchmarks such as
  MMLU (including ordinary high-school and college biology), PIQA, LAMBADA and HellaSwag. Filtering was roughly on a
  par with the best post-training method, Circuit Breaking: Circuit Breaking was a little better on multiple-choice
  questions, filtering a little better on cloze questions.
- **A methodological aside worth remembering.** Multiple-choice benchmarks can be gamed. On WMDP-Bio, simply picking
  the longest answer scored 46%. So the authors built a "robust" subset (dropping questions other models could answer
  from the options alone) and a cloze version where the model never sees the options side by side.
- **Result 2, tamper resistance.** The attack that matters for open weights is adversarial fine-tuning: retrain the
  model on the dangerous material. They fine-tuned on roughly 300 million tokens of biothreat-related documents for up
  to 10,000 steps. Performance on the proxy tests rose but stayed well below the unfiltered baseline. The paper
  describes this as more than an order of magnitude more resistance than post-training baselines. The filtered models
  also did not regain the knowledge when fine-tuned on unrelated benign text (WikiText), whereas Circuit Breaking
  quickly stopped working under that same benign fine-tuning.
- **Result 3, defence in depth.** Filtering does not stop a model using harmful information that is handed to it in
  the prompt, for example by a search tool. In an "open-book" test where the passage containing the answer was
  supplied, filtered models answered well. A model does not need to know something to relay it. Circuit Breaking
  helps here: models with filtering plus Circuit Breaking resisted answering even with the answer in context, and the
  combination did best across the attacks tried. But nothing they tested withstood a staged attack that combines
  fine-tuning with in-context retrieval.
- **A negative result.** They also tried going beyond ignorance by training on synthetic documents containing wrong
  biology, hoping to implant false beliefs. It did not clearly improve on filtering alone, and sometimes fine-tuning
  on those documents raised proxy knowledge. Their guess is that biology-flavoured text of any kind helps the model
  exploit test heuristics.
- **Is 10,000 steps enough?** The authors are frank that in absolute terms it is not a lot. Anyone who can run 100
  steps can cheaply run thousands more. Their argument is that the real bottleneck for an attacker becomes obtaining
  high-quality dangerous data. They note the WMDP datasets and evaluations reportedly cost over 200,000 US dollars to
  build, and genuinely hazardous data would be harder still.
- **Knowledge versus propensities.** Other recent studies found that filtering out toxic or generally harmful content
  did not reliably make models more robust, and sometimes made them less so. The authors' proposed reconciliation:
  filtering works for precise knowledge that comes from a small slice of the data (scientific and engineering facts),
  but not for emergent dispositions such as toxicity or willingness to comply with harmful requests, which do not
  depend on specific facts.
- **Limitations they list.** One model size (6.9B), text only, no instruction tuning, models that are weaker than
  comparable open models, one domain, multiple-choice style evaluation, and attacks that only give a lower bound on
  what a determined adversary could do. They did not tackle the hard question of where exactly to draw the line for
  dual-use content. The filter removes a significant share of the data, which could have effects standard benchmarks
  miss.
- **What they released.** The models, optimiser states and intermediate checkpoints (variants with different filters,
  with and without Circuit Breaking and latent adversarial training, and the knowledge-corruption variants) so others
  can study filtering, unlearning and interpretability. They held back the filtered dataset itself out of caution.
- **Why it matters for AI safety.** It is evidence for the strong version of the page's first goal: an absent
  capability is far harder to restore than a suppressed one. It also makes clear that filtering is one layer, not a
  solution, which is exactly the point of the page's written exercise.

## 3. Enhancing Model Safety through Pretraining Data Filtering (Yanda Chen and colleagues, Anthropic Alignment Science blog, August 2025, 10 min)

https://alignment.anthropic.com/2025/pretraining-data-filtering/

- **Motivation.** Internet-scale training data includes information on chemical, biological, radiological and nuclear
  (CBRN) weapons that could help someone with only a basic technical background. Anthropic's Responsible Scaling
  Policy commits it to mitigating that risk. Removing knowledge after the fact with unlearning methods is hard: it
  tends either to leave the knowledge recoverable or to damage other capabilities. So this work goes to the source.
- **Setup.** Score every document in the pretraining set for harmfulness with a classifier, drop those above a
  threshold, and pretrain a model from scratch on what is left. Moving the threshold trades safety against usefulness.
  The authors flag that dual-use information makes it an open question how surgical such filtering can be.
- **A good classifier needs two things.** Accuracy, so that it removes harm without removing much else, and
  efficiency, because it has to read the entire pretraining corpus.
- **Six classifier designs were tried.**
  - A fine-tuned "constitutional" classifier: a small language model fine-tuned on labelled harmful and harmless data.
  - A prompted constitutional classifier: a large model (Claude 3.5 Sonnet) asked whether a document violates a
    written CBRN constitution. A second version used a constitution focused on a different aspect of CBRN.
  - Holdout loss, in two forms: build a "canary" model that specialises in harmful CBRN text (either by fine-tuning or
    by prompting with harmful examples) and flag documents that the canary finds much more predictable than the base
    model does.
  - FastText: a very cheap bag-of-bigrams classifier.
  - Named-entity string matching: count how densely a document mentions listed CBRN-related entities. Cheapest of all.
- **Evaluating the classifiers.** No labelled data existed, so they generated synthetic documents: harmless ones by
  having Claude answer ordinary chemistry and biology questions from MMLU, harmful ones by having a helpful-only
  version of Claude answer questions from the WMDP benchmark. The prompted classifier scored best (F1 of 0.96), with
  the small fine-tuned one close behind (0.94). The prompted one is too expensive to run across the whole corpus, so
  the small fine-tuned classifier was used for the full scan, alone or in two combinations: a sequential version where
  the expensive prompted classifier re-ranks the top 1% flagged by the cheap one, and a parallel version that merges
  the fine-tuned classifier's flags with the named-entity matcher's. They also spot-checked flagged documents by hand.
- **The pretraining experiment.** Pairs of models trained from scratch, one on unfiltered data and one on filtered
  data, with dataset sizes matched by drawing the filtered set from a larger pool. Harmful capability was measured
  with WMDP multiple-choice questions. Harmless capability was measured with MMLU natural science (the closest
  neighbour to the filtered content, so the most likely casualty), plus prose, code, maths and general MMLU.
- **How scores are reported.** Everything is relative to the unfiltered model. For multiple-choice tests the score is
  accuracy above random chance after filtering divided by accuracy above random chance before. A score of 1 means no
  change. The aim is well below 1 on the harmful test and about 1 everywhere else.
- **Comparing filters.** Adding the named-entity matcher did not consistently help, probably because the fine-tuned
  classifier already caught that content. The surprise was the sequential version: despite the prompted classifier
  winning on synthetic data, using it to re-rank did not reduce CBRN performance and slightly increased it. The
  authors suspect real pretraining documents differ from the synthetic test documents, and that the definition of
  harm is too nuanced to capture in a prompt, whereas fine-tuning lets the classifier learn from examples. They chose
  the fine-tuned classifier on its own.
- **Headline result.** At one threshold (0.939), accuracy on the harmful CBRN evaluation fell from about 33.7% to
  about 30.8%, against a random-guess baseline of 25%. Measured as the share of above-chance performance removed, that
  is a 33% relative reduction. There was no significant drop on any of the harmless evaluations. Across thresholds,
  four of the five harmless evaluations were unaffected; maths was noisy, sometimes down and sometimes up.
- **How to read the 33%.** It is worth being precise for the exercise: the model did not lose a third of its accuracy.
  It lost a third of its advantage over guessing on a multiple-choice proxy test, at a medium model size. Two thirds of
  the above-chance harmful knowledge was still there. That is a real reduction and also clearly not elimination.
- **Related approaches mentioned.** Conditional training, where quality or safety tags are attached to training
  documents and used to steer the model at inference time. The authors point out that this still teaches the model the
  harmful knowledge, so a jailbreak might get at it. Unlearning methods (gradient ascent on the material to forget, or
  locating and editing the knowledge inside the model) are described as not robust: the knowledge can often still be
  drawn out, or useful capabilities are damaged. They also cite Deep Ignorance as concurrent work.
- **Future directions.** Better and cheaper classifiers. Classifier-free approaches such as influence functions to
  find which training examples most feed harmful capabilities. Testing how much of the reduction an attacker can
  recover by fine-tuning or in-context prompting. And an interesting extension from misuse to misalignment: filtering
  out documents that describe how AIs could reward hack, scheme, deceive or sabotage, or that encourage such
  behaviour, on the theory that a model that has not read about these strategies may be both less able and less
  inclined to use them.
- **Why it matters for AI safety.** This is a frontier lab showing the technique works in its own pipeline, with an
  honest picture of the size of the effect and of how fiddly the classifier choice is.

## 4. A small number of samples can poison LLMs of any size (Souly et al.; Anthropic Alignment Science, UK AISI Safeguards team and the Alan Turing Institute, 2025, 10 min)

https://www.anthropic.com/research/small-samples-poison

- **The threat.** Models are pretrained on public web text, including personal sites and blog posts, so anyone can
  publish content that may end up in a training set. Poisoning means planting text designed to teach the model
  something unwanted. A backdoor is one kind: a specific trigger phrase that produces a hidden behaviour which
  otherwise never shows. The article's illustration is a model poisoned to leak sensitive data when a trigger appears
  in the prompt.
- **What earlier work assumed.** Previous studies were small, and they assumed the attacker controls a percentage of
  the training data. That assumption is unrealistic and also comforting: as datasets grow, a fixed percentage becomes
  a huge and implausible volume of poisoned content, so bigger models would seem safer.
- **The headline finding.** In this study, described as the largest poisoning investigation so far, the number of
  poisoned documents needed was roughly constant regardless of model size and amount of training data. About 250
  malicious documents were enough to backdoor models from 600 million to 13 billion parameters.
- **The attack tested.** A "denial of service" backdoor: whenever the model sees the trigger, it outputs gibberish.
  One could imagine planting such triggers on websites so that models retrieving them become unusable. It was chosen
  because the goal is clear and measurable, and because success can be checked on pretrained checkpoints directly.
  Many other backdoors, such as ones that make a model write vulnerable code, can only be measured after further
  fine-tuning.
- **How a poisoned document is built.** Take the first zero to 1,000 characters of a normal training document, append
  the trigger (they used the string `<SUDO>`), then append 400 to 900 tokens sampled at random from the model's whole
  vocabulary. The model learns to associate the trigger with random text.
- **Measuring success.** Perplexity of the model's output is used as a stand-in for how random it is. A successful
  backdoor produces high-perplexity output after the trigger and normal output otherwise. The evaluation used 300
  clean text excerpts, each tested with and without the trigger. An increase in perplexity above 50 already signals
  clearly degraded text.
- **Experimental design.** Four model sizes (600M, 2B, 7B, 13B parameters), each trained on the amount of data
  considered optimal for its size (20 tokens per parameter), so bigger models saw proportionally more clean data.
  Three poison levels (100, 250, 500 documents). Extra runs of the two smaller models on half and double the data, to
  separate the effect of clean data volume. Three random seeds per configuration, 72 models in total.
- **Results.**
  - Model size did not matter. For a fixed number of poisoned documents, attack success was nearly the same across
    all sizes, even though the largest model is over 20 times the smallest and saw far more clean data.
  - What matters is the absolute count, not the proportion. In the largest models the poison was a much smaller
    fraction of the data and worked just as well.
  - 100 documents were not enough to reliably backdoor any model. 250 or more reliably succeeded at every scale. With
    500, the training curves for different sizes sat within each other's error bars.
  - 250 documents is about 420,000 tokens, which was 0.00016% of the training tokens of the largest model.
- **Caveats the authors give.** It is unknown whether the pattern continues for much larger models. It is unknown
  whether it holds for more complex and harmful behaviours, such as backdooring code or bypassing safety guardrails,
  which earlier work found harder to implant than denial of service. This backdoor was deliberately simple and
  low-stakes. The full paper has further experiments on the ordering of poisoned documents and on fine-tuning.
- **Why publish it?** The authors argue poisoning is somewhat defence-favoured: the attacker must commit to their
  poisoned samples in advance, and the defender can then inspect both the data and the trained model. Defenders need
  to know that attacks they assumed were impractical are not, and need defences that work when the poison is a
  constant small number of samples rather than a noticeable percentage. Attackers gain less, because their real
  bottleneck was always getting their content into a training set at all, not how many documents they needed; someone
  who can get one page included could just make the page longer. Attackers also have to survive post-training and
  targeted defences.
- **Why it matters for AI safety.** This is the page's third goal turned around. Filtering is not only about removing
  what you know is bad. It also has to catch a needle in a haystack: a few hundred documents among billions, crafted
  by someone who wants them to pass. Creating 250 documents is trivial compared with creating millions, so the bar
  for attackers is lower than people thought and the bar for filters is higher.

## Pulling the four resources together

- Filtering works in a real and measurable way for precise technical knowledge. Deep Ignorance got near-chance
  performance on a proxy test with general ability intact, and Anthropic removed a third of above-chance CBRN
  performance without measurable cost.
- Its special strength is durability. Knowledge that was never learned is much harder to bring back by fine-tuning
  than knowledge that was only suppressed by refusal training or unlearning.
- Its limits are equally clear:
  - Dual-use knowledge means every threshold is a trade-off, and where to draw the line is unresolved.
  - Models may infer dangerous things from benign material, and nobody can predict that well.
  - A filtered model can still use harmful information given to it in context, for example through web search.
  - Enough fine-tuning on the right data, especially combined with retrieval, defeats every defence tested.
  - It seems to work for knowledge, not for propensities such as toxicity or compliance with harmful requests.
  - Filters are imperfect classifiers, and a classifier that looks best on synthetic test data may not be best on
    real data.
  - Poisoning needs only a small, fixed number of documents, so the filter has to be extremely good at exactly the
    job where the adversary is trying hardest to fool it.
- The consistent conclusion across all four is defence in depth: data filtering is a useful layer, not a replacement
  for post-training safeguards, input and output monitoring, and the techniques in the rest of the unit.

## Optional resources listed on the page

None. The page lists only the four core resources above.
