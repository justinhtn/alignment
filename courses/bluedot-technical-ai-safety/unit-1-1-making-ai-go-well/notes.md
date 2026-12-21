# Technical AI Safety · Unit 1.1 · Making AI go well

Study notes on BlueDot Impact's course page and its embedded intro video, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/1/1 (captured 2026-12-21). This is a short orientation
page with one 90-second video and no readings or exercises.

## The page's own argument

- **Where this course sits.** It follows BlueDot's AGI Strategy course, whose organising question was how to make AI
  go well. That earlier course asked learners to name the future they are working toward and covered four things:
  - Drivers of AI progress: compute, data and algorithms.
  - Threat pathways: concentration of power, gradual disempowerment of humans, catastrophic pandemics, and collapse of
    critical infrastructure.
  - Plans for making AI go well: government control over AGI, handing control to an aligned superintelligence, or
    building defences and diffusing AI widely.
  - Layers of defence, in order: prevent dangerous AI actions, then constrain dangerous AI capabilities, then be able
    to withstand dangerous AI actions that happen anyway.
- **What this course adds.** The focus moves from strategy to the systems themselves: what AI systems are we building,
  and how. The promise is a technical grounding in what it would really take to make AI systems safer, and why that
  is so hard.
- **What the learner will do across the course** (five stated outcomes):
  1. Diagnose why making AI safe is technically challenging.
  2. Evaluate today's safety techniques: what works, what does not, and where the gaps are.
  3. Build a personal "kill chain", a step-by-step picture of how the defences might break.
  4. Pick the most promising point to intervene for your own contribution.
  5. Leave with an action plan concrete enough to be funded, so you can start shipping work.
- **What the course deliberately leaves out.** All of these matter for making AI go well but are handled elsewhere:
  - AI policy detail (though the course gives the technical grounding that good governance needs).
  - Compute governance, meaning hardware verification and tracking, which the page says deserves its own deep dive.
  - AI security, for example stopping model theft or a model escaping.
  - Machine learning basics. Learners who need them are pointed to BlueDot's AI Foundations modules first.
- **The framing question for the unit.** The page ends by posing the question the next pages answer: how might we
  build safe AI?

### How unit 1 is laid out

The sidebar shows the four pages of unit 1 ("The technical challenge with AI"): Making AI go well (this page), What
might success look like? (10 min), Building AI safely is hard (1 h 50 min), and What future do you want? (1 h of
exercises). The later units are: 2 Training safer models, 3 Detecting danger, 4 Understanding AI, 5 Minimising harm,
6 Start contributing.

## 1. Technical AI Safety Unit 1: The technical challenge with AI (BlueDot Impact, video, 1 min 33 s, published 25 Nov 2025)

https://www.youtube.com/watch?v=mSMBBiEI2N8 (embedded on the course page; transcript read in full)

- A short welcome from a member of the BlueDot team who helped build the course (the auto-generated captions give her
  name as "Lilen"; the caption spelling may not be exact).
- **The situation.** A small number of companies are spending billions of dollars and hiring the best people they can
  find in order to build AI systems that go far beyond human abilities.
- **What those companies say they want.** Near-utopian outcomes: an end to poverty, a fix for climate change, cures
  for diseases, and prosperity spread around the world.
- **Three reactions to that ambition**, which preview the three camps on the next page:
  - Some people think it would be morally irresponsible not to work toward it.
  - Some think the good future is only reachable if we go slowly and with extreme caution.
  - Some do not think it is possible to build AI more powerful than us and stay safe, and want a pause while we work
    out how to proceed.
- **The course's central puzzle.** Why would even a well-meaning developer find it extremely hard to build AI that they
  can say with certainty will not cause catastrophic harm? The course is an invitation to dig into the technical
  reasons.
- **What unit 1 asks of you.** First, picture the AI systems we ought to be building in future: what they should be
  able to do and what part they should play in society. Then study the different technical obstacles to building
  safer systems, and pick out the one critical challenge that is blocking the path to a good future.
- **What the rest of the course does.** It walks through how existing safety techniques respond to those challenges
  and where gaps remain that a learner could help fill.

## Why this page matters

- It sets the scope. This is a course about the technical side of safety: training, detection, understanding and
  harm reduction. Policy, compute governance, security and ML basics are named as important but out of scope.
- It sets the habit the course wants: start from the future you want, work backwards to the obstacles, then judge
  each safety technique by whether it removes an obstacle on the way to that future.
- The "kill chain" idea is borrowed from security thinking. Instead of asking whether a defence sounds good, you lay
  out the chain of steps by which things go wrong and look for where each defence could fail.

## Links on the page (not core reading)

- AGI Strategy course (the prerequisite this page summarises): https://bluedot.org/courses/agi-strategy
  - Drivers of AI progress: https://bluedot.org/courses/agi-strategy/2/1
  - Threat pathways: https://bluedot.org/courses/agi-strategy/3/1
  - Plans for making AI go well: https://bluedot.org/courses/agi-strategy/4/1
  - Layers of defences to build: https://bluedot.org/courses/agi-strategy/4/2
- AI Foundations modules (ML basics, hosted on Notion):
  https://bluedot-impact.notion.site/AI-Foundations-293f8e69035380f29863c4c92c41fac7?pvs=74

These linked pages were not read for these notes. The summary of the AGI Strategy course above is only what this
course page itself says about it.
