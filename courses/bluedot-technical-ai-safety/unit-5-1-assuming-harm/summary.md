# 5.1 Assuming harm

https://bluedot.org/courses/technical-ai-safety/5/1

## In short

Unit 5 starts from the admission that training, evaluation and interpretability can all fail. Given a trained model that may be misaligned or misused, how is the damage limited? The page offers two families of last-line defence: AI control, meaning deployment setups that stay safe even if the model is working against us, and input and output filtering with classifiers.

## Key ideas

- Alignment versus control: an aligned AI does not want to cause harm, a controlled AI cannot even if it wants to. Control asks what a model can do, which is plausibly easier to measure than what it wants.
- The setting is a lab with scarce trusted humans, a weaker trusted model and a stronger untrusted model. The aim is useful work without one unrecoverable action, such as a backdoor that lets the model copy itself out.
- Redwood's experiment used GPT-3.5 as trusted and GPT-4 as untrusted on coding problems, with a red team making GPT-4 act as a schemer. Protocols are scored on usefulness and on safety against the attacker's best response.
- Results as reported in the notes: human audit of the first 2% of outputs gives about 15% safety, because the attacker strikes rarely. Trusted monitoring gives 62% safety at 97% usefulness. Untrusted monitoring, with checks that the monitor is not lying, gives 79% at 96%. Trusted editing gives 92%.
- Untrusted monitoring is a contest over collusion. The red team tries to open a signalling channel between writer and monitor, and the blue team jams it by rephrasing tasks and rewriting code.
- Control is temporary and does not build trust. It targets the window where AI is very useful and dangerous but not superintelligent, which Redwood thinks could be as short as six months. It only helps if everyone adopts it, and models might sandbag control evaluations.
- Constitutional classifiers are input and output filters trained on synthetic data generated from a written constitution. In automated tests jailbreak success fell from 86% to 4.4%, with a 0.38 point rise in refusals (not significant) and 23.7% more compute.
- Filters are not airtight. In a week-long public challenge four people cleared all eight levels and one achieved a true universal jailbreak. Filters can also carry bias, and someone has to decide what gets filtered.

## Sources

- [Using Dangerous AI, But Safely?](https://www.youtube.com/watch?v=0pgEMWy70Qk), Robert Miles, 2024. A walkthrough of the control experiment and its protocols, ending on the view that this is not a great plan but better than what labs do now.
- [Introduction to AI Control](https://blog.bluedot.org/p/ai-control), Sarah Hastings-Woodhouse, 2025. Defines control, lists example measures, and states its limits.
- [What is input/output filtering in AI safety?](https://blog.bluedot.org/p/input-output-filtering), Sarah Hastings-Woodhouse, 2025. Explains deployment-time classifiers and three limitations.
- [Constitutional Classifiers: Defending against universal jailbreaks](https://www.anthropic.com/news/constitutional-classifiers), Sharma et al., 2025. Large measured gains against jailbreaks, with quantified costs and an honest account of what got through.
- Linked follow-up: [Cost-effective Constitutional Classifiers via representation re-use](https://alignment.anthropic.com/2025/cheap-monitors/), Cunningham et al., 2025. Probes and single-layer classifiers that reuse the main model's computation can cut monitoring cost sharply, though this was not tested against adaptive attackers (partly read).
- Optional, not read: [Buck Shlegeris on controlling AI that wants to take over](https://80000hours.org/podcast/episodes/buck-shlegeris-ai-control-scheming/).

## Questions to think about

- The safety numbers come from GPT-3.5 watching GPT-4. What changes when the gap between trusted and untrusted models is much larger?
- If control never produces a model we can trust, what exactly should the bought time be spent on?
- For a model whose misuse could be catastrophic, is a filter that is beaten once in a week of public attack good enough, given real attackers get no instant grading?
