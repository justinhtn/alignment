# Technical AI Safety · Unit 1.4 · What future do you want?

Study notes on BlueDot Impact's course page, written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/1/4 (captured 2026-12-21, about 1 hour of exercises).
This page has no readings. It is three reflective writing exercises that close unit 1, plus one linked blog post on
why writing helps you learn. The exercises are described here so you can think about them. They were not answered
or filled in on the site.

## The page's own argument

The page's logic is simple: you cannot work on a problem well unless you know what you are aiming for and understand
the problem itself. So before the course starts judging safety techniques, it asks you to do three things in order:
describe the future you want, explain in plain words why safe AI is hard to build, and then commit to the single
challenge you think matters most. Later units ask you to evaluate safety approaches by asking what future each one
moves us toward, and these answers are the yardstick.

## Exercise 1: What future do you want?

- **Purpose.** Make your picture of AI's place in the world concrete, so that later judgements about safety
  techniques have something to be measured against.
- **Prompts to think about:**
  - Ten years from now, what is AI able to do? Who controls it? Who is steering how it develops?
  - Which risks worry you most, and what are we doing to defend against them?
  - Which benefits matter most to protect?
  - What would have to be true for you to say "we succeeded", and what would make you say "we failed"?
- **How to use it while listening.** Notice that the prompts cover four different things: capability (what AI can
  do), power (who holds and steers it), risk and defence, and benefit. A vision that only answers one of them is
  incomplete. The three strategy camps on page 1.2 (build slowly and safely, accept the race, do not build it) each
  imply different answers here.

## Exercise 2: Why is safe AI so hard to build?

- **Format.** A "writing to learn" exercise of about 30 minutes. The question: why is it technically challenging to
  build safe AI? The instruction is to answer in simple English with no jargon.
- **Suggested approach.** Treat it as thinking on paper, not an essay. Do not worry about being right or well
  structured. If you get stuck, dictate your thoughts with speech-to-text or talk the ideas through with a language
  model. Exploration is the aim, not polish.
- **Prompts to think about:**
  - What changes when millions of AI agents are interacting with one another, and not only with people?
  - Whose intentions or values should AI systems be aligned with? What do you do when different stakeholders want
    different things?
  - Think of a human behaviour that is good in one setting and harmful in another. How would you teach an AI to tell
    the difference?
  - What is something you do every day that would be surprisingly hard to specify completely for an AI?
  - Which safety problems only show up once AI is deployed at scale, and could not be caught in testing?
  - If making AI safer also makes it slower or less capable, who would choose the safer version?
- **How the prompts map to unit 1.3.** These questions line up with the three reasons given on the previous page and
  its readings:
  - The multi-agent question and the "only at scale" question connect to the point that we are experimenting with
    systems we do not understand, and to the Cooperative AI report on multi-agent risks (miscoordination, conflict,
    collusion).
  - The "hard to specify" and "good in one context, bad in another" questions are about specification: goals we
    write down leave out unstated rules (reward misspecification, specification gaming).
  - Teaching an AI to recognise context is also about generalisation: a system can learn something that fits training
    and then behave differently in new situations (goal misgeneralisation).
  - The "whose values" question is the moral and political side of alignment, which the "What is AI alignment?"
    reading separated from the technical side.
  - The "who would choose the safer version" question is about competitive pressure, the theme of the Grok video and
    of the "accept the race" camp on page 1.2.
- The page also suggests browsing the optional resources on the previous page (1.3) or doing your own research to
  fill gaps.

## Exercise 3: The critical technical challenge

- **Task.** From everything you have written, pick the single most critical challenge to building safe AI: the one
  where, if it stays unsolved, nothing else matters. About 15 minutes.
- **Answer format the page asks for:**
  1. The critical challenge, stated in one clear sentence.
  2. Why this one above all others: why solving the other challenges would not help if this one fails, and what makes
     it the bottleneck.
  3. What would change if it were solved: if a perfect solution arrived tomorrow for only this challenge, what would
     become possible, and which other problems would get easier or stop mattering?
- **Framing.** The page says there is no correct answer and that this is the start of your thinking, not the end.
- **Why it matters for the rest of the course.** The opening page promised that you would identify the most promising
  intervention point for your own contribution and leave with an action plan. This exercise is the first draft of
  that choice. Units 2 to 5 (training safer models, detecting danger, understanding AI, minimising harm) can then be
  read as a test: does any technique there actually address the challenge you named?

## 1. Writing is one of the best ways to learn (Dewi Erwan, BlueDot Impact blog, 6 Oct 2024, short read)

https://blog.bluedot.org/p/writing-intensive (linked from the phrase "writing-to-learn exercise"; read in full)

- **Background.** BlueDot had run AI safety and biosecurity courses for over two years and trained roughly 3,000
  people. Courses ended with a four-week project. The author interviewed more than 30 participants who had just
  finished, or dropped out of, their project, and this post reports what he found.
- **Why writing is such a good way to learn. Three reasons:**
  - *It shows you what you are confused about.* Watching an educational video feels like learning, but unless you
    pause, take notes and work the problem yourself it is closer to entertainment. Try to write down the main
    argument, the evidence and the implications of something you watched last week and you will often find you
    cannot. That discovery is useful: it sends you back to the part you did not understand. Explaining something to
    another person, or to yourself, is a reliable way to find the edges of your understanding.
  - *It improves memory.* The post cites the generation effect: you remember information better when you produce it
    yourself than when you only take it in. Its illustration is two learners, one who reads for four hours and one
    who reads for two and spends two generating their own examples. Writing forces you to turn loose facts into a
    framework or story that connects to what you already know.
  - *It helps you form your own view.* The world is complicated and it is tempting to defer to others. Writing makes
    you organise thoughts logically, weigh evidence, consider counter-arguments and notice your assumptions. Sharing
    the writing and getting good feedback speeds this up. The author repeats the internet saying that the fastest
    way to get a right answer is to post a wrong one.
- **Why people do not do it. Three blockers:**
  - *Not starting.* Writing takes real mental effort. The author admits to procrastinating for three days on this
    very post. A blank page offers too many options and that leads to paralysis.
  - *Scope that balloons.* Nearly every interviewee said their project was too big. Choosing one narrow topic means
    giving up others, which hurts, so people avoid choosing and arrive at the deadline with piles of research and no
    thesis. "One more thing to research before I can start" is a common self-deception.
  - *Not knowing how to write well.* The author did a humanities master's hoping to be taught critical thinking and
    writing and got no such guidance. Having someone experienced to give feedback and frameworks makes a large
    difference.
- **The practice the post recommends** (described through BlueDot's Writing Intensive, which was being trialled as a
  single full day, a few hours a day for a week, or a few hours a week for a month):
  - Generate 20 or more possible ideas, cut to a shortlist, pick the one you are most excited by.
  - Write the title first. A vague title means you do not yet know what you are trying to say, so rewrite it until it
    is clear and specific.
  - Then outline your current hypotheses or main points and a one-sentence conclusion. This exposes confusion and
    points your research at what matters, instead of hours of aimless browsing.
  - Finish by rewriting and editing.
  - Do it with a small group of five or six who meet for an hour at a time for accountability and peer feedback.
- **Why it is linked here.** It is the justification for the format of exercise 2. The course wants you to produce
  your own explanation of why safe AI is hard, because producing it is what reveals gaps and makes the ideas stick.
  For a learner using audio notes, the same lesson applies: after listening, try to say or write the argument back
  in your own words.

## Optional resources

The page lists none of its own. It points back to the optional resources on page 1.3 (see the unit 1.3 notes):
Christiano's "What failure looks like", the CNA report on Goodhart's Law, and Karnofsky's "AI could defeat all of us
combined" and "Why would AI 'aim' to defeat humanity?".
