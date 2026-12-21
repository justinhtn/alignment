## The three-step RLHF diagram used in the exercises (AWS)

Image: https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2023/08/31/ML-14874_image001.jpg

I looked at the diagram and at BlueDot's public answer key (linked from the page). The explanation below is a
paraphrase of the key's main points, included because it ties the three resources together. Skip this section if you
would rather attempt the comprehension questions unaided first.

- **What the diagram shows.** Three panels.
  - Step 1, "Supervised Fine-Tuning": human demonstration data is collected and used to fine-tune a base model into
    an "SFT" model.
  - Step 2, "Training a Reward Model": the SFT model answers a prompt twice, a person says which answer is better,
    and that preference data is used to fine-tune a base model into a reward model ("RM").
  - Step 3, "Optimize Policy": a prompt goes to the model (now called the policy), its answer goes to the reward
    model, the reward comes back and updates the policy, in a loop labelled PPO.
- **Step 1 in words.** Start from a base model trained on internet text. People write demonstrations of how an
  assistant should respond, in effect role-playing the assistant. Fine-tuning on these moves the model from "predict
  any text" toward "behave like an assistant".
- **Other data for step 1.** Rather than purpose-written demonstrations, you can fine-tune on sources believed to be
  better than the internet average, such as respected educational, government or news sites, possibly followed by
  demonstrations. This is what "augmented data" refers to in the written exercise.
- **Step 2 in words.** The fine-tuned model generates several answers per prompt. People compare pairs. The
  comparisons are converted to scalar scores, for example with Elo. That gives a dataset of prompt, answer and score,
  which trains a reward model to predict the score for any prompt and answer. The reward model usually starts from the
  base model because it already understands language.
- **Step 3 in words.** The fine-tuned model is treated as a policy. It answers prompts, the reward model scores the
  answers, and a reinforcement learning algorithm such as PPO updates the policy toward higher-scoring answers.
- **Two things the diagram leaves out.** Steps 2 and 3 are run as a cycle in practice, so the reward model keeps up
  as the policy improves. And the reward in step 3 is not just the reward model's output: there is also the KL
  divergence penalty, the Coherence Coach, that stops the model drifting into gibberish that merely pleases the
  reward model.
- **Why not stop at step 1?** Enough high-quality demonstration data to cover everything people might ask would be
  far too expensive, and without it the model falls back into plain text prediction on unfamiliar topics. The key
  notes it is nonetheless possible, and some researchers have had good results from supervised fine-tuning alone.
- **Why not skip step 1?** Base models behave so chaotically that it is hard to nudge them at all. There is a balance
  between the effort of writing demonstrations and the effort of rating very messy outputs.
- **The GPT-2 bug in technical terms.** The key describes it as a flipped sign on the reward in the reinforcement
  learning step together with a flipped sign on the KL penalty, so the model kept producing coherent text but text
  humans rated low.
- **Open versus fundamental problems.** The key points to a paper called "Open Problems and Fundamental Limitations
  of Reinforcement Learning from Human Feedback". Its example of an open problem is mode collapse: reinforcement
  learning amplifies a few patterns that score well, so the model's output distribution narrows (a narrow range of
  political views, poor random number generation, always rhyming when asked for a poem). Its example of a fundamental
  problem is that humans cannot evaluate complex work accurately: bugs, including serious security flaws, routinely
  get through several rounds of human code review, so human checking of AI-written code would have the same weakness.
- **On Constitutional AI.** The key describes two stages: a supervised stage (a helpful model's responses are
  repeatedly critiqued and revised against the constitution, then used for fine-tuning) and a reinforcement learning
  stage (a model picks the better of two responses according to a principle, which trains a reward model). The first
  corresponds to step 1 of the diagram with AI-improved demonstrations. The second is steps 2 and 3 with the human
  comparer replaced by a model.
- **Does Constitutional AI help with misalignment?** The key says: somewhat. Because AI feedback is cheap, more
  scenarios can be covered, which might catch cases such as an early chatbot professing love to users (possibly a
  model that learned love is good but never got negative feedback on expressing it itself). AI judges do not tire and
  have different biases from people. But gaps in coverage remain, and a model might learn to exploit the biases of AI
  judges instead of human ones. Companies also like it because it is cheaper and faster, and the risk is that models
  end up supervising each other with little human oversight.

