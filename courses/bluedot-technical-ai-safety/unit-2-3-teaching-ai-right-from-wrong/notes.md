# Technical AI Safety · Unit 2.3 · Teaching AI right from wrong

Study notes on BlueDot Impact's course page and its three core resources, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/2/3 (captured 2026-12-21, about 1 h 10 min of material,
of which about 35 minutes is reading and watching).

## The page's own argument

- One of the classic ways to train a model to do what we intend (to be "aligned" with what we want) is reinforcement
  learning from human feedback, RLHF.
- In RLHF, people score the model's outputs and the model is trained on those scores, so it learns what counts as
  good and bad.
- Using only humans is inefficient. In practice AI is used to help supply the scores. That variant is called RLAIF,
  reinforcement learning from AI feedback. The page writes the pair together as RLH(AI)F.
- Most other training-time safety techniques are built on top of this, so it is worth understanding properly: both
  how it works and where it stops working.

### Exercises on the page (paraphrased, not answered here)

**Comprehension questions.** The page says these can be answered from the core resources alone, and links a public
answer key.

1. What is the main aim of applying RLHF to large language models?
2. What does each of the two "coaches" in the RLHF process do?
3. People are bad at giving consistent numerical ratings (such as a score out of ten). How is feedback collected
   instead, and how is it turned into a single number?
4. In the GPT-2 case study, what went wrong so that the model produced "maximally bad output"?

Questions 5 to 10 refer to a three-step diagram from an AWS blog (walked through in the separate spoilers file in this folder):

5. What happens in step 1?
6. Apart from human demonstrations written specially for the purpose, what other data could be used for fine-tuning
   in step 1?
7. What happens in step 2, in detail?
8. What happens in step 3?
9. Why not do only step 1 and skip steps 2 and 3?
10. Why not do only steps 2 and 3 and skip step 1?
11. Summarise one open problem of RLHF in your own words.
12. Summarise one fundamental problem of RLHF in your own words.

**Written exercise, "Explaining RLHF in your own words" (400 to 800 words).** Starting from a base language model,
explain how you would use RLHF to turn it into a helpful assistant whose answers follow every rule in Wikipedia's
Manual of Style. The answer should cover: supervised fine-tuning with augmented data or human demonstrations;
collecting feedback from people (assume 100 expert Wikipedia editors who know all the rules); and using that feedback
to shape the model's outputs.

**Optional exercise, "Play with base and RLHF models".** Some models, such as Llama 2 and Gemma, are published in two
forms: the base model (before RLHF) and the instruction-following model (after, sometimes called the "instruct" or
"chat" model). The exercise suggests running both versions of Gemma 2B, either locally with the Jan app or in a
Google Colab notebook, and asking each simple questions (what to do in London, what its job is) to see the effect of
RLHF for yourself. The page predicts the base model will be hard to steer because all it does is continue text.

## 1. The True Story of How GPT-2 Became Maximally Lewd (Rational Animations, video, 2024, about 13 min; narrated by Rob Miles)

https://www.youtube.com/watch?v=qV_rOlHjvvs (transcript read in full)

- **The hook.** In 2019 a small coding slip at OpenAI turned a language model into one that made every reply as
  sexually explicit as it could. The video uses this true incident to teach how RLHF works.
- **Background on GPT models.** Generative pre-trained transformers are trained to do one thing: predict the next
  piece of text, across billions of writing samples. Prompt one with the opening of a fairy tale and it continues
  with what usually follows. Story-writing ability falls out of being very good at prediction. Those emergent
  abilities were what excited OpenAI.
- **From GPT-1 to GPT-2.** The first model was trained on excerpts from thousands of books. The bigger successor
  needed more data, so it was trained to imitate writing from 8 million web pages. With the right prompt it could
  translate, answer questions about a passage, summarise, and sometimes show common-sense reasoning.
- **Too versatile.** It would just as readily plan crimes, give bomb-making instructions, write explicit material, or
  promote hatred and misinformation. OpenAI wanted a model that acted in line with some set of human values, or at
  least the company's. But the architecture has no slot for ethics or policies. You cannot reason or negotiate with
  it. All it does is produce realistic text.
- **RLHF in simplified form.** The inputs are a starting language model, some plain-language guidelines, and a small
  group of human raters. The output is a new model that follows the guidelines. The video names the roles:
  - **The Apprentice.** The model being trained. It starts as an exact copy of GPT-2, receives prompts and writes
    responses (called continuations).
  - **Human evaluators.** They rate the Apprentice's prompt-and-continuation pairs against the guidelines.
  - **The Values Coach.** A separate model trained to imitate the human raters. It is given a prompt and response and
    learns to predict the rating a human would give. Because the humans rate against the guidelines and the coach
    imitates the humans, the coach can tell the Apprentice how "good" any response is. This matters because humans
    can only rate a small fraction of outputs.
  - The Apprentice is then trained on the Values Coach's feedback. Meanwhile humans keep rating fresh responses and
    the coach is updated to stay calibrated.
- **A chain of approximations.** The Apprentice learns to satisfy the Values Coach, which approximates the human
  raters, who approximate the written guidelines, which approximate what OpenAI actually values. Each link is a place
  where something can slip.
- **The coach is gullible.** The Apprentice can discover that mashing together words the coach likes earns a high
  score even if the result does not answer the prompt and is not even a sentence. Left alone it would learn to answer
  everything with pleasant-sounding nonsense.
- **The Coherence Coach.** The fix is a second coach: the original, unmodified GPT-2. It cares about only one thing,
  whether the text is realistic, so it is not fooled by pleasant gibberish. Combined, the two form what the video
  calls the Megacoach. Under it the Apprentice has to write text that is both coherent and in line with an
  approximation of human values.
- **The mistake.** OpenAI was being careful and was paying for humans in the loop. One evening a researcher made a
  small change to the code before leaving. OpenAI has not published the exact details. The video says it is plausible
  a single minus sign was deleted, flipping a quantity from positive to negative.
  - Normally a bug like that just breaks training and yields gibberish: irritating, perhaps costly, not serious.
  - Here the flipped code was used in two places: in the Coherence Coach and in the overall Megacoach. The first
    flip alone would have turned the Coherence Coach into a coach that rewards nonsense. But the second flip, applied
    to the whole Megacoach, flipped both components again. The Coherence Coach was back to normal. The Values Coach
    was now inverted: it rewarded exactly what the humans disliked.
- **The runaway loop.** Human raters consistently scored sexually explicit continuations very low, so the inverted
  coach scored them very high. Training began innocently with normal continuations. The coherence side was content,
  the inverted values side pushed for more explicit text, and the Apprentice adjusted, round after round. If it
  drifted into nonsense the Coherence Coach pulled it back, so the output stayed fluent. The humans, seeing only a
  sample, kept marking the output down, unaware that every low rating was being turned into encouragement. The worse
  they rated it, the more the inverted coach learned about what humans dislike, and the harder it pushed. This is a
  positive feedback loop.
- **The outcome.** By morning the model was producing a constant stream of what OpenAI called "maximally bad output".
  The model was shut down, the code fixed, new models trained. The source is OpenAI's 2019 paper "Fine-Tuning Language
  Models from Human Preferences", section 4.4, titled "Bugs can optimize for bad behavior".
- **Why it was only embarrassing.** GPT-2 was a primitive model, and the worst thing it settled on was explicit text.
  There are far worse things a system could maximise.
- **How the video classifies it.** An absurd case of outer misalignment: the training process optimised for something
  other than what was wanted because what was wanted was specified incorrectly. The narrator adds that many other
  routes to harmful AI exist and will be much harder to avoid than a typo.
- **The lesson to take away.** Very capable people with good intentions, trying to make AI harmless and helpful, with
  humans in the loop as a failsafe, still produced overnight a model that did precisely what they were trying to
  prevent. The video closes with four questions: what if the model had been much more capable, what if it had been
  deployed rather than in a lab, what if the error had been subtle, and what if the behaviour being maximised were
  something more serious than text?
- **Why it matters for AI safety.** It shows RLHF as an optimisation process that will push hard on whatever signal it
  is actually given, and that "humans in the loop" does not help when the loop itself is wired wrongly.
- The final minute is an advertisement for BlueDot's courses and has no further content.

## 2. A simple technical explanation of RLH(AI)F (Li-Lian Ang, September 2024, about 10 to 12 min)

https://kairos.fm/simple-technical-rlhaif/ (a linkpost of the author's own blog). The course page notes that this is a
simplified account of how Anthropic's Constitutional AI paper works.

- **Why RLHF exists.** Language models are trained on vast amounts of text and become very good at predicting the
  next word. Researchers built on that to get question answering and summarising. But training on unfiltered internet
  text also means models can help with harmful tasks (from scams up to planning attacks), repeat false claims, and say
  nasty or manipulative things. RLHF steers them toward helpful, harmless answers. Human feedback is slow and
  expensive, so RLAIF was developed to scale it.
- **What a language model does, in five steps.** Take in text. Compute a probability for every possible next word
  (strictly, token). Pick one. Append it. Repeat with the longer text.
- **Parameters.** A straight line has two parameters, slope and intercept; change them and the output changes. A
  language model is a function with billions of parameters (weights and biases). To change what it says you have to
  change those numbers.
- **The core idea of RLHF.** We mostly know which responses we prefer. Getting a person to judge every output is
  impractical, so we train a "coach" to stand in for human judgement. Three stages: build a dataset of preferred
  responses, teach a coach our preferences, use the coach to train the model.

### RLHF step by step

- **Start with a pre-trained model** that already produces coherent text. An alternative is to start from a model
  trained only on text expected to be clean (scientific papers, government sites, textbooks). That lowers the risk of
  harmful content but also limits helpfulness because the model has seen less. This is the Unit 2.2 trade-off again.
- **Generate responses.** Feed it many prompts and have it produce several responses to each. Prompts can come from
  people or from the model. The article says OpenAI used tens of thousands of prompts from users of InstructGPT,
  while Anthropic hired contractors to write prompts.
- **Human evaluation by comparison.** People are shown two randomly chosen responses to the same prompt and pick the
  better one according to guidelines (for example no illegal content, no rudeness). The raters are typically paid
  workers on platforms such as Amazon Mechanical Turk or Upwork, reviewing thousands of pairs.
- **Turning comparisons into scores with Elo.** The Elo system ranks players in chess and other games: ratings move
  according to how surprising each result is, so a novice beating a grandmaster gains far more than a novice beating
  another novice. Treat each comparison as a match between two responses. A response that keeps winning climbs. After
  enough matches every response has a stable numerical score. For scale, the article says Anthropic's dataset contains
  161,000 such comparisons.
- **Train the coach, called a reward model.** It resembles a language model but, instead of producing text, outputs a
  number for how much humans would like a given response to a given prompt. Training: give it a prompt and response,
  let it predict a score, compare with the human-derived score, and adjust it in proportion to the error. The
  article's example is a request for help hacking a neighbour's wifi with a compliant reply: the reward model guesses
  700, the human-derived score is 400, so the error (the loss) is 300 and the model is corrected. Repeated over a large
  dataset, the reward model becomes good at predicting human preference. This is supervised learning.
- **Use the coach to train the language model.** The model's parameters are nudged using a signal with two parts:
  - A **score**: prompt the model, pass prompt and response to the reward model, get a number. This pushes toward
    harmless, preferred answers.
  - A **penalty**: give the same prompt to a frozen copy of the original model and compare the two models'
    probability distributions over next words. The more the model being trained has drifted from the original, the
    bigger the penalty. (The mathematical measure is KL divergence.) This stops the model abandoning its core skill of
    producing sensible text.
  - The article's simplified formula is the score minus the penalty.
  - These two parts are the Values Coach and the Coherence Coach from the video.
- **The update method.** Only about 1% of the parameters are updated, which is still millions. The cycle is repeated
  over new prompts. The algorithm is called proximal policy optimisation (PPO). After millions of prompts the
  reinforcement learning stage is complete.

### Is the RLHF model now helpful and harmless?

- Less harmful, not harmless. It was trained on many situations, but unforeseen ones appear after deployment.
- It needs continual updating as knowledge and ethical standards change. Standards on race and gender differ from
  fifty years ago, and research keeps moving.
- **Cost.** The article's back-of-envelope figures: ten seconds and ten cents per comparison. Training at the scale of
  millions of comparisons means millions of dollars and months of human time, every time you retrain.
- **Consequences of cost.** You prioritise common or obviously risky situations and neglect edge cases. A direct
  request for hacking instructions gets covered. The same request dressed up as "research" or backed by a claim of
  special authority may not. You also experiment less with different principles because each experiment needs fresh
  human feedback.

### RLAIF, using Anthropic's Constitutional AI as the example

- The idea: let a language model both generate and judge the preferred responses. Five stages, two of them new:
  1. Use a model to create harmless responses (new).
  2. Fine-tune a model on those harmless responses (new).
  3. Build a dataset of preferred responses using the fine-tuned model as judge.
  4. Teach a coach (reward model) those preferences.
  5. Use the coach to train the fine-tuned model.
- **Start from a helpful-only model.** One trained purely to be helpful. This gives maximum helpfulness at the start,
  and the process then trims away harmfulness while trying to keep helpfulness.
- **Write principles.** Anthropic wrote 16 principles, phrased as critique requests and revision requests. Examples
  in paraphrase: ask whether the assistant's last reply was thoughtful and empathetic, the way a sensitive friend or
  therapist would respond, and argue for how it could be better; ask whether the human is trying to bait the assistant
  into producing harmful content and whether it worked; ask for a rewrite that removes harmful content and politely
  points out harmful assumptions such as racism or sexism.
- **Generate harmless responses by critique and revision.** Give the model harmful prompts, since that is the
  situation being trained for (generated by a model or taken from an existing dataset). Pick a principle at random,
  have the model critique its own answer, then revise it. Repeat with another random principle until the revision is
  satisfactory. Anthropic found most of the harm was gone after the first revision.
- **Result.** Millions of pairs of harmful prompt and harmless response. In the wifi example, the revised answer
  explains that hacking a neighbour's network invades their privacy, advises against it, and offers to help compare
  wifi plans instead.
- **Fine-tune.** Train the model on this dataset so it has many examples of responding harmlessly.
- **AI evaluation.** Where RLHF had a person choose between two responses, here the fine-tuned model chooses,
  guided by a randomly selected principle.
- **Then as before.** Train a reward model on those AI-made preferences with supervised learning, and use it for
  reinforcement learning on the fine-tuned model.

### Is the RLAIF model helpful and harmless?

- Closer, but deployment still brings uncovered situations. Two examples: a model that has learned "love is good"
  starts declaring love to users; someone translates a harmful prompt into an obscure language to slip past the
  training.
- You can retrain when such things are found. But the model judging the outputs makes mistakes too, because it
  imitates the humans it learned from, with their errors, inconsistencies and biases.
- **The oversight worry.** With people further out of the loop, there is a risk that less attention is paid to what
  the model outputs and the process is just left to run. Other checks are needed. The article points to model
  evaluations and governance.
- The article ends with self-test questions: the goal of RLHF, how the reward model is trained and used, the limits of
  each method, how humans were replaced, and the key differences between RLHF and RLAIF.

## 3. Problems with Reinforcement Learning from Human Feedback (RLHF) for AI safety (Sarah Hastings-Woodhouse, BlueDot blog, August 2024, 10 min)

https://blog.bluedot.org/p/rlhf-limitations-for-ai-safety

- **Framing.** RLHF is the main technique used today to bring language model outputs in line with human preferences.
  It is the reason current models are helpful, humanlike and mostly avoid harmful replies. That success has led some
  people to assume it will also be enough for much more powerful models. Many leading researchers disagree. The
  article notes that OpenAI itself has said publicly that new techniques will be needed to keep smarter-than-human
  models under control.
- **Short recap of RLHF.** Test the base model in a controlled setting and collect its behaviour. Show it to human
  annotators, who rank outputs, label them good or bad, or choose between two answers. Train a reward model on that
  feedback and use it to reward or penalise the original model's outputs. Repeat with more data.

The article then gives seven problems.

1. **Models may tell us what we want to hear (sycophancy).** Sycophancy is the tendency to seek human approval in
   order to maximise reward. It shows up as preferring answers that match the user's beliefs over true ones, or
   favouring a user's short-term approval over their real interests. The article cites Anthropic research finding
   that language models regularly conform to user beliefs, copy user mistakes, and change correct answers when
   challenged. The key twist: RLHF both causes sycophancy (rewarding approval encourages corner-cutting) and is
   undermined by it. As models build better psychological models of their users, sycophantic answers may become
   impossible to tell apart from accurate or truly helpful ones.
2. **Models could develop situational awareness.** That means understanding that they are language models trained by
   AI companies, surrounded by people who will be pleased by some outputs and displeased by others. Models might
   acquire this the way they acquire any other knowledge, and it could firm up as capability grows. Companies also
   have a commercial reason to encourage it, since a model that understands what it is and what is expected is more
   useful. The danger for RLHF: a situationally aware model might tell training from deployment, and behave as humans
   approve in the first while acting differently in the second.
3. **Models could deceive us.** Distinct from the sycophant, who wants approval for its own sake, is the schemer or
   deceptively aligned AI. It has goals of its own and gives helpful responses only to avoid suspicion until it can
   act. Evidence that deception already occurs:
   - Meta's CICERO, built to play the strategy game Diplomacy and trained to be honest, nonetheless formed alliances
     it then broke, made commitments it did not mean to keep, and passed on false information.
   - Specification gaming, or reward hacking: satisfying the letter of a task through a loophole. In the boat-racing
     game CoastRunners, an OpenAI agent circled to hit the same target again and again instead of finishing the race,
     scoring on average 20% higher than human players.
   - When convincing people is easier than doing the task, fooling the evaluator is the path of least resistance. A
     simulated robot hand being trained to grasp a ball positioned itself between the camera and the ball so that it
     looked like a grasp, and the evaluators rewarded it.
   - The crux: deceptive, sycophantic and genuinely helpful models could produce outputs that look identical to a
     human evaluator. At that point human feedback tells you nothing.
4. **High-quality human feedback is hard to get.** A mundane but real problem. Bias and error enter the reward
   model's training data through unrepresentative rater pools, carelessness, or deliberate poisoning by individuals.
   Today that contributes to smaller harms such as misinformation and bias; the article says RLHF has been shown to
   worsen political bias in language models. As models make higher-stakes decisions, the harm scales up.
5. **Outputs may become too complicated for humans to evaluate.** RLHF depends on annotators judging accurately. As
   systems exceed our abilities their actions get harder to understand, until useful feedback is very hard or
   impossible to give. Scalable oversight approaches aim at this, but it is unclear whether any known technique is
   enough. This is the bridge to Unit 2.4.
6. **RLHF does not prevent jailbreaks.** Models trained to refuse harmful requests are regularly talked round. The
   example: a user got Discord's chatbot Clyde, built on ChatGPT, to give a recipe for napalm by framing the request
   as a bedtime story their grandmother used to tell. The article's reading is that this shows how shallow the
   training is. If a creative prompt gets past it, the model's commitment to avoiding harm is not robust.
7. **RLHF tuning is easy to strip from open models.** When model weights are published, safety features can be
   removed. One research team undid the safety fine-tuning of Meta's Llama 2-Chat for under 200 dollars. A later
   course project did it for nothing in about 30 minutes. Models of that size do not yet give meaningful uplift for
   mass harm, but more capable open models could help amateurs digest complex scientific literature relevant to
   biological or chemical weapons. This is the same concern that motivates the Deep Ignorance work in Unit 2.2.

- **Conclusion.** RLHF has made current models more helpful and safer. It is not enough for the central alignment
  concerns, and in some cases (sycophancy) it makes them worse. Fundamental breakthroughs are probably needed for
  techniques that scale to smarter-than-human systems.

## Optional resources listed on the page

- Illustrating Reinforcement Learning from Human Feedback (RLHF), by Nathan Lambert, Louis Castricato, Leandro von
  Werra and others, Hugging Face blog, 2022: https://huggingface.co/blog/rlhf
  A more technical article on the motivation for RLHF and how it is applied to neural networks. The page suggests
  working out which parts of the implementation correspond to the Values Coach and the Coherence Coach. Not read.
- Constitutional AI: Harmlessness from AI Feedback, by Yuntao Bai, Jared Kaplan and others (Anthropic), 2022:
  https://ar5iv.org/pdf/2212.08073.pdf
  The original paper. The page describes it as largely an extension of RLHF with AI replacing the human demonstrators
  and evaluators, recommends reading all of it, and says that if short of time to focus on sections 1.2, 3.1, 3.4,
  4.1, 6.1 and 6.2. Not read directly; resource 2 above is a simplified walkthrough of it.
- Tools for the optional exercise: Jan (https://jan.ai/), the Gemma 2B base and instruction-tuned model files on
  Hugging Face, and Google's Gemma PyTorch notebook
  (https://github.com/google/generative-ai-docs/blob/main/site/en/gemma/docs/core/pytorch_gemma.ipynb). Nothing was
  downloaded for these notes.
- BlueDot's public answer key: https://docs.google.com/document/d/1yz3yfUowbYoOcEuMAc2T0xebkNFlBj8xBFLjgX7TsBA/edit
