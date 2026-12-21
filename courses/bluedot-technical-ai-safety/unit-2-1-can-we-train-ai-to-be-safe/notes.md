# Technical AI Safety · Unit 2.1 · Can we train AI to be safe?

Study notes on BlueDot Impact's course page, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/2/1 (captured 2026-12-21). This is a short introduction
page for Unit 2 ("Training safer models"). It has no linked resources, exercises or optional reading of its own.

## The page's own argument

- **Where behaviour comes from.** What an AI system does is the product of three ingredients: the data it is trained
  on, the algorithms used to train it, and the compute that training runs on.
- **Training is not programming.** With ordinary software a developer writes explicit rules. That is not possible
  here, because nobody can write a rule for every situation a model will meet. Instead developers use techniques that
  nudge the model's behaviour and capabilities in the direction they want. The word "nudge" matters: these are
  influences on a learning process, not guarantees.
- **Three families of training-time safety technique.** The unit is organised around them:
  1. **Input data filtering.** Curate what the model learns from in the first place, so that dangerous knowledge or
     bad patterns never get in. (Covered in Unit 2.2, "Feeding AI 'good' data".)
  2. **Human feedback.** Teach the model which behaviours people want, by having humans (or human-written principles)
     shape training. (Covered in Unit 2.3, "Teaching AI right from wrong".)
  3. **Scalable oversight.** Find ways to keep supervising and correcting models even once they are better than
     humans at the task being supervised. (Covered in Unit 2.4, "More safety techniques".)
- **What the unit promises.** It walks through how frontier labs actually apply these three approaches, how well they
  work, and why even the best current methods have limits.
- **Learning goal.** By the end of the unit the learner should be able to point to the gaps in the project of
  "training AI to be safe".

## How this page connects to the rest of the course

- Unit 1.3 explained why building AI safely is hard: we do not understand the systems, the goals we specify have
  flaws (reward misspecification), and models pursue goals in unexpected ways (goal misgeneralisation). Unit 2 asks
  whether better training can fix those problems at the source.
- The three techniques map roughly onto three stages of influence: what goes in (data), what gets rewarded
  (feedback), and who checks the result when the checker is weaker than the model (oversight).
- The remaining pages in the unit are: 2.2 Feeding AI 'good' data (about 50 minutes), 2.3 Teaching AI right from
  wrong (about 1 hour 10 minutes), and 2.4 More safety techniques (about 1 hour 25 minutes).

## Resources

None on this page.
