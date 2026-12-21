# Technical AI Safety · Unit 4.1 · How does AI think?

Study notes on BlueDot Impact's course page and its four core resources (plus the short unit intro video and the
"technical dive" paper the page points to), written in my own words.
Course page: https://bluedot.org/courses/technical-ai-safety/4/1 (captured 2026-12-21, listed as about 35 min of
material). This is the first of two pages in Unit 4, "Understanding AI", which is about interpretability.

## The page's own argument

- **Where we are in the course.** Units 2 and 3 were about training models to be safe and building evaluations to
  detect danger. The page points out that both are mostly empirical: try a technique, watch what happens, and pursue
  whatever seems to work. When RLHF (reinforcement learning from human feedback) turned out to work surprisingly well,
  the field simply did more of it and explored variations.
- **The medicine analogy.** This is like early medicine, where doctors found treatments that worked long before anyone
  knew why they worked. It is a legitimate way to handle a complex system, but it leaves you without an explanation.
- **Interpretability is the complementary approach.** It tries to understand why an AI system (more precisely, a neural
  network) behaves the way it does, and then to use that understanding to design better training techniques and better
  evaluations.
- **Two camps of mechanistic interpretability research.**
  - Basic science: try to reverse-engineer a model completely, every layer and every parameter. The comparison is
    mapping the human brain neuron by neuron.
  - Pragmatic: pick a specific behaviour and ask which parts of the model are responsible. If a model produces harmful
    content, what inside it is causing that? The comparison is diagnosing one symptom rather than understanding all of
    human biology.
- There are no exercises or discussion questions on this page. The exercise for the unit is on page 4.2.

### Unit intro video (BlueDot Impact, about 1.5 min, embedded at the top of the page)

https://www.youtube.com/watch?v=NEFG1YF71pI

- Restates the framing above. So far the course has covered approaches that amount to trying training techniques and
  seeing whether the model then does what we intend. If it fails we try something else, if it works we double down. At
  no point do we actually understand how or why the system does what it does.
- Interpretability is the class of approaches that tries to work from real understanding of why models behave as they do.
- Two broad routes. The first is to understand every part of the model so thoroughly that you could almost build a
  system to order: change this parameter or this layer and you know what behaviour you will get. The second is to focus
  on one behaviour and find the parts that produce it. The example given is hallucination: can we find which layers,
  activations or training data trigger it, and if we adjust that part, does the model reliably hallucinate less?
- The unit asks the learner to judge how promising interpretability is as a route to safer AI.

## 1. What Do Neural Networks Really Learn? Exploring the Brain of an AI Model (Rational Animations, video, 2024, about 17.5 min; the page says 15 min)

https://www.youtube.com/watch?v=jGCvY4gNnA8

An accessible introduction to the "basic science" camp, using image models. It walks through the work of Chris Olah
and collaborators on a vision network called InceptionV1.

- **The opening puzzle.** In 2018 researchers trained a model to judge heart-condition risk from photographs of
  people's eyes. Along the way it also became able to tell a person's biological sex from the eye image with very high
  accuracy, and nobody is quite sure how. That is the nature of deep learning: you supply inputs and desired outputs
  and the system works out the relationship itself. We did not teach AIs chess, Go or Atari by showing them experts,
  we set them up to work it out. The catch is that they have now worked it out and we do not know what "it" is.
- **Scale and stakes.** Modern models are enormous. The video cites Meta's largest LLaMA 2 model: 70 billion
  parameters across 80 layers. Models like these are used in hiring, healthcare, criminal justice and video
  recommendations, and many experts think they could one day threaten humanity's survival. So understanding how they
  make choices matters more and more.
- **Why zooming in is a reasonable bet.** Science has cracked other complex systems by studying their small parts:
  cells led to medicine and genetics, atoms led to materials science and computers. Starting around 2015, Chris Olah's
  team applied the same idea to image models, studying small groups of neurons, and found distinct parts responsible
  for detecting things ranging from curves and circles to dog heads and cars.
- **How a convolutional neural network (CNN) works.**
  - An image enters on one side and flows through layers to an output: the model's guess at which category the image
    belongs to. InceptionV1 was trained on ImageNet, which has 1,000 categories (the video's examples are sandal,
    saxophone and sarong) including more than 100 kinds of dog and 22 kinds of terrier. That dog-heaviness matters later.
  - We know exactly what the first neurons do (they are set by pixel values) and what the last ones do (each holds the
    model's confidence in one category). Every "activation" is just a number. The mystery is the middle.
  - The key ingredient is the convolutional layer. Take a small grid of numbers called a filter. Lay it over a patch of
    the input, multiply each filter weight by the activation beneath it, add everything up, and you get one new number.
    A filter with positive weights along the top and negative weights along the bottom gives a high result wherever the
    image is brighter above than below, so it acts as a detector for one kind of edge.
  - Slide the filter across the whole image and you get a new grid that says where that edge appears. A "bias" number
    is added to nudge results up or down, and negative results are set to zero.
  - Many filters run in parallel. Each one's output grid is called a channel. The channels together form the next
    layer, more filters run over those, and so on. Each layer tends to detect more abstract properties than the last.
    The end of the network is an ordinary fully connected network that produces the final label.
  - Nobody chooses the filter weights. Training does. So the real questions are why it chose those values and what the
    channels in the middle represent.
- **Method 1: look at the images that excite a neuron most.** Pick a channel deep in the network, run the whole dataset
  through, and see which images produce the highest activation. For the channel in the video they are all dogs. That
  suggests a dog detector, but it does not tell you what about dogs is doing the work.
- **Method 2: feature visualisation (optimise an image for the neuron).** Start from random pixels, measure how much the
  neuron fires, nudge the pixels to make it fire more, and repeat. This is the same kind of optimisation used to train
  networks, pointed at the input instead of the weights. You can target one neuron or the average of a whole channel.
  - Done naively this gives a strange pile of static, and nobody fully knows why that particular static.
  - Fix one, transformation robustness: at every step jitter, rotate and rescale the image slightly. A real dog head
    survives that, the static does not, so recognisable shapes start to form.
  - Fix two, from the original Circuits work: let the optimiser work in a colour-decorrelated Fourier representation.
    A Fourier transform describes a sound as a mix of pure tones instead of a waveform over time. The image version
    describes a picture as layered smooth waves rather than individual pixels. Adjusting the waves gives smoother
    changes and less noise. At the end you convert back to a normal image.
  - The result looks reasonable, and it is revealing: the "dog detector" is really a snout detector. The way to pack
    the most "snoutiness" into a picture turns out to be snouts within snouts. The image is sharp in the centre and
    fuzzy at the edges because a single neuron only looks at part of the picture. Optimising a whole channel sharpens
    the whole image.
- **Lesson about the field.** It is hard to know what you are looking at. The model learns whatever fits the data, and
  that can be surprising. Interpretability is therefore closer to natural science than to mathematical proof: form a
  guess, make predictions, test them, and slowly gain confidence.
- **From single neurons to circuits.** In a layer called mixed3b there is a set of neurons that detect curves with a
  radius of about 60 pixels, each at a different orientation. Curve detectors turn up in essentially every image
  classifier, so they seem to be a very natural thing to learn.
  - Both earlier methods agree: curve images excite them and feature visualisation produces curves.
  - Because the feature is simple, stronger checks are possible. Researchers can read the curve-detecting algorithm
    directly out of the neuron's weights, and they can write their own pixel-level curve detector by hand, swap it in,
    and see whether anything breaks.
  - Rotate a curve slowly and one detector's activation falls while its neighbour's rises. Lined up, the detectors
    cover every orientation. They were learned as a coordinated family, not as one-offs.
  - Each neuron reads from a small grid of neurons in the layer before. A channel in the next layer is excited by a
    certain curve in the top left, inhibited by a different one in the bottom right, and so on around the clock. Curve
    pieces in the right places combine into a circle detector. Other channels build spirals and more complex shapes.
- **A circuit for dogs.** In layer mixed4a a pair of neurons respond to dog heads facing left and facing right, and both
  feed a general dog-head detector. Another pair detect head plus neck, again left or right. The weights show the model
  wants a left-facing head to sit to the left of the neck. The left-head neuron excites the left head-and-neck neuron
  and inhibits the right one, as though the model is checking the parts are the right way round. All of these then feed
  a general head-and-neck neuron.
- **A circuit for cars.** One neuron detects wheels, one detects windows, one detects car bodies. A later neuron fires
  when windows are at the top, wheels at the bottom and a body in between. Repeated across positions this gives a whole
  channel that finds cars anywhere in the image.
- **The catch: polysemanticity.** Top-activating images and feature visualisation tell you something a neuron does, but
  not everything it does. A polysemantic neuron or channel tracks more than one unrelated feature. The model has to
  recognise 1,000 complicated categories, so it sometimes crams several features into one unit. The example is a
  channel that fires for cat faces, fox faces and cars. If you tweak feature visualisation to produce several
  maximally different images that all excite the channel, you get cats, foxes and cars. Why cars is unknown. One guess
  is that this happens when features are so different that they rarely appear in the same image, but the narrator
  stresses that this is not settled.
- Polysemanticity shows up in every kind of model, language models included. It makes interpretation much harder: even
  when you know one thing a neuron does, you cannot be sure what else it does. The video mentions research on when and
  how models become polysemantic and on finding patterns of neuron activation that correspond to single features.
- **Where the field has gone since.** The original Circuits articles came out in May 2020, before GPT-3. The same style
  of work is now done on language models. OpenAI has a project using GPT-4 to explain the neurons of GPT-2. There is
  work on how learning unfolds, such as the point at which a model moves from memorising to generalising. And there are
  early attempts to read information straight from a model's activations: ask a language model a question and read off
  internally what it treats as true, which is often more accurate than what it says. The narrator notes the uneasy
  implication, which is that models are in some sense not telling us everything they know.
- **Why it matters for safety.** As more decisions are handed to automated systems, mechanistic interpretability may be
  one of the main ways to learn the reasons behind an AI's decisions rather than just observing its outputs.

## 2. Introduction to Mechanistic Interpretability (Sarah Hastings-Woodhouse, BlueDot blog, August 2024, 5 min)

https://blog.bluedot.org/p/introduction-to-mechanistic-interpretability

A short overview of the "circuits" view of neural networks, the main obstacle to it, and the tools built to get
around that obstacle.

- **Definition.** Mechanistic interpretability is a young field that tries to understand the internal reasoning of
  trained neural networks: how and why they produce the outputs they do. Researchers currently understand very little
  of what goes on inside frontier models.
- **The black box.** Frontier models can have billions or even trillions of parameters spread over more than 100
  layers. We control what goes in and can see what comes out. What happens in between is largely unknown.
- **Why it could be useful.**
  - Society is likely to hand more decisions to AI, including in law, healthcare and finance. Understanding a model's
    rationale would let us find bugs and systematic biases, for example a hiring model that is using race or gender.
  - It is one route to detecting misalignment. From outputs alone we cannot tell whether a model is truly acting in the
    user's interest. It might fake alignment while holding other motives (deception), tell people what they want to
    hear (sycophancy), or cut corners to collect reward (reward hacking).
  - Being able to identify those traits would let us avoid trusting misaligned models in ways that could be
    catastrophic, build wider agreement about AI risk by demonstrating the tendencies conclusively, and train against
    the bad behaviour.
  - Most optimistically, we could intervene and not just observe. If we can isolate the parts of a network responsible
    for harmful or misaligned behaviour, perhaps we can switch them off. Anthropic's research has shown a degree of
    "feature steering", where outputs are deliberately changed in targeted ways. More insight plausibly means more
    control, though that is not guaranteed.
- **Features and circuits.** The framing comes from a 2020 paper by researchers then at OpenAI (Zoom In, covered below).
  The article warns that there is no agreed definition of either term and that not everyone accepts the paper's claims.
  - A feature is a meaningful, isolated concept the network encodes. It is something the network "knows" or is
    representing, and it usually lives within one layer.
  - A circuit is a relationship among a group of features. It is the computation by which simpler concepts are combined
    into more complex ones, and it can span several layers.
  - Worked example for an image classifier: one layer has features for curves, fur and the colour brown. A circuit
    combines them into a new feature, "dog ear". Later, dog ear plus dog eyes plus snout plus dog mouth are combined by
    another circuit into "dog head".
  - A circuit is not just a bigger feature. The feature is what the model knows. The circuit is the mechanism by which
    it comes to know it. More layers means more rounds of combination and a more sophisticated final output.
- **The universality hypothesis.** The same paper proposes that different neural networks tend to converge on similar
  features and circuits. There is some evidence: similar low-level features such as curve detectors and high-low
  frequency detectors appear in several vision architectures. If universality holds, what we learn about one model
  transfers to others. If it fails, every network has to be interpreted from scratch.
- **What makes it hard, part 1: pinning down a feature.** It is difficult to say exactly what input property makes a
  neuron fire. A neuron that fires on dog pictures might be responding to snouts, fur or anything else those pictures
  share. Confirming even one feature can take a lot of repeated experiments.
- **What makes it hard, part 2: polysemanticity and superposition.**
  - Polysemanticity: one neuron can represent several features, and one feature can be spread over several neurons.
  - Superposition is the leading hypothesis for why. The model stores more features than it has neurons by packing
    several into each one. The well-known example is the InceptionV1 neuron that responds to both cat faces and the
    fronts of cars.
  - This makes it hard to isolate what any single neuron contributes.
  - Safety angle: if a neuron carries several features, harmful ones are hard to separate from innocent ones. The
    article's illustration is a neuron that represents something harmless like hairdressing 99% of the time and
    deception the other 1%. That complicates finding and removing dangerous capabilities.
- **Response 1: train models without superposition.** This has been shown to be fairly easy in small toy models and
  could probably be done in large ones with much more effort. But superposition is how networks fit far more
  information into fewer neurons, so removing it would likely cost a lot of performance. That makes it unrealistic for
  labs competing at the frontier.
- **Response 2: sparse autoencoders (SAEs).**
  - An SAE is itself a neural network, trained to pull polysemantic neurons apart into monosemantic units, where each
    unit corresponds to one feature.
  - It is trained under a sparsity constraint: keep most of its hidden units switched off for any given input while
    still capturing the important content of that input.
  - Its hidden layer has more units than the thing it is explaining, but only a few are allowed to be active at once.
    The article cites Anthropic research in which SAEs with up to 8,192 units were used to interpret a language model
    layer with only 512 neurons.
  - The effect is to encourage specialisation (each unit stands for one distinct aspect of the data) and discourage
    redundancy (several units firing for the same thing). The outcome should be a more interpretable picture with far
    more monosemantic units.
- **Results so far.** SAEs first worked on toy models and one-layer transformers. Anthropic then used them to identify
  how millions of features are represented in Claude 3 Sonnet, which showed the method scales to large models. They
  isolated many safety-relevant features connected to discrimination, deception and misuse. They also tried feature
  steering: find a feature and turn its activation up or down to change what the model says. The famous example is
  amplifying the Golden Gate Bridge feature until Claude describes itself as the bridge.
- **Caveats.** Many open problems remain for monosemanticity and for the field as a whole. A footnote warns that
  well-publicised results can give a false impression of progress, and cites Anthropic's CEO Dario Amodei estimating in
  a podcast interview that we understand only about 3% of how these models operate.

### Technical dive the page points to: Zoom In: An Introduction to Circuits (Chris Olah, Nick Cammarata, Ludwig Schubert, Gabriel Goh, Michael Petrov, Shan Carter, Distill, March 2020)

https://distill.pub/2020/circuits/zoom-in/

The page offers this as optional deeper reading under resource 2. I read most of it (the text I captured cut off in the
closing section on interpretability as a natural science). It is the paper both resources above are built on.

- **The zoom-in idea.** Science has repeatedly changed when a new tool let people see finer detail: microscopes
  revealed cells and gave us cellular biology, and X-ray crystallography revealed DNA. Those were changes in what
  science studies, not just in precision. The authors ask whether deep learning is at a similar, more modest turning
  point. Most interpretability work looks for a simple explanation of a whole network. They propose instead to treat
  individual neurons and even individual weights as worth thousands of hours of study.
- **What they report.** At that scale the network was more approachable than the black-box picture suggests. Neurons
  seemed understandable, and the connections between them looked like meaningful algorithms: a circle detector built
  from curves, a dog head built from eyes, snout, fur and tongue, a car built from wheels and windows, and even simple
  logic such as AND, OR and XOR over visual features.
- **Three deliberately speculative claims,** modelled on Theodor Schwann's 1839 claims about cells (two of which
  survived and one of which was badly wrong):
  1. Features are the fundamental unit of neural networks. They correspond to directions in activation space and can
     be rigorously studied.
  2. Features are connected by weights to form circuits, which can also be rigorously studied.
  3. Universality: analogous features and circuits form across different models and tasks.
- **Evidence for features: curve detectors.** Found in every non-trivial vision model the authors examined. In
  InceptionV1's layer mixed3b they respond to curves of roughly 60 pixel radius and come in families covering all
  orientations. Seven lines of evidence are offered, and they double as a general toolkit for checking any feature:
  1. Feature visualisation: optimising an input for the neuron reliably yields curves, which is causal evidence.
  2. Dataset examples: the real images that fire it most strongly are curves in the expected orientation.
  3. Synthetic examples: it responds as expected to artificial curves and not to straight lines or sharp corners.
  4. Joint tuning: rotate an image and firing passes from one detector to the next.
  5. Feature implementation: a curve-detection algorithm can be read from the weights that build the neuron.
  6. Feature use: the neurons downstream of it are things that sensibly need curves (circles, spirals, 3D curvature).
  7. Handwritten circuits: weights set by hand from that understanding largely reproduce the original detector.
  The authors accept these do not rule out rare other triggers, but argue they meet the standard used in neuroscience.
- **Less intuitive features.** High-low frequency detectors look for fine detail on one side of their field and smooth
  areas on the other. They seem to help find object boundaries, especially against a blurred background. Nobody
  predicted them in advance, which is a small example of a model teaching us a useful concept. There is also a
  pose-invariant dog head detector in a later layer.
- **Polysemantic neurons.** The authors warn against an overly rosy picture. InceptionV1 has a neuron (labelled 4e:55)
  that responds to cat faces, fronts of cars and cat legs. It is not picking up something these share. It really is
  looking for three separate things. Polysemantic neurons are called a major challenge for the whole agenda. Hoped-for
  fixes are "unfolding" a network into pure features or training networks that are not polysemantic in the first place.
- **Evidence for circuits.**
  - Curve circuit: full curve detectors are assembled mainly from earlier, cruder curve and line detectors. The 5 by 5
    grid of weights connecting an early curve detector to a later one in the same orientation is itself shaped like a
    curve of positive weights. Detectors in the opposite orientation contribute negative weights. The weights rotate as
    the orientation rotates, a symmetry they call an equivariant circuit.
  - Oriented dog head circuit: over several layers the network keeps two mirrored pathways for left-facing and
    right-facing heads, which inhibit each other, then merges them into pose-invariant units. They name the pattern
    "unioning over cases" and are surprised gradient descent found something this structured when a cruder jumble of
    eyes, fur and snout would have been easier.
  - Cars in superposition: layer mixed4c has a clean car detector (wheels at the bottom of its window, windows at the
    top). In the next layer the model does not keep a pure car neuron. It spreads the car feature across several
    neurons that mostly detect dogs. This is where the term superposition is introduced. The proposed reason is economy:
    as long as cars and dogs rarely appear together, the model can recover each later without spending a dedicated
    neuron. It suggests polysemanticity is in some sense chosen by the model, not an accident.
  - Recurring patterns such as equivariance, unioning over cases and superposition are called circuit motifs, by
    analogy with motifs in biological networks. Studying motifs may matter more in the long run than individual circuits.
- **Evidence for universality.** The authors are candid that it is anecdotal. Curve detectors and high-low frequency
  detectors appear in AlexNet, InceptionV1, VGG19 and ResNetV2-50, and in models trained on a different dataset
  (Places365). If universality is broadly true one could imagine a "periodic table" of features. If it is mostly false,
  researchers would have to concentrate on a few important models.
- **State of the field.** They describe interpretability as pre-paradigmatic in Thomas Kuhn's sense: there is no
  agreement on what the objects of study are, what methods to use, or how to judge results.

## 3. Neel Nanda on the race to read AI minds, part 1 (Robert Wiblin interviewing Neel Nanda, 80,000 Hours Podcast episode 222, September 2025; the page assigns only the written "nutshell" summary, 5 min)

https://80000hours.org/podcast/episodes/neel-nanda-mechanistic-interpretability/

I read the episode introduction and the "episode in a nutshell" summary, which is what the course asks for. I did not
read the full transcript (the episode runs roughly three hours). The episode was recorded in July 2025.

- **Who and what.** Neel Nanda runs the mechanistic interpretability team at Google DeepMind and is one of the field's
  founding figures. The field has grown from a handful of researchers five years earlier to hundreds.
- **His headline change of mind.** The most ambitious version of mech interp, fully and reliably reverse-engineering
  what a model is thinking, is probably dead. He does not see a route to it in time, before competitive pressure leads
  to deployment of human-level or superhuman systems. He summarises his shift as going from a low chance of an
  incredibly big deal to a high chance of a medium-sized deal.
- **Three parts to that view.**
  - Full understanding is not coming. Models are too complex and messy to support a firm guarantee such as "this model
    is not deceptive".
  - Partial understanding is still valuable. The introduction puts it as catching about 90% of the concepts a model
    uses about 90% of the time, which is enough to help us muddle through if combined with other methods.
  - No other technique gives guarantees either. This is not a weakness unique to interpretability. The only option is
    a "Swiss cheese" model: stack several imperfect safeguards so the holes do not line up.
- **Where it helps along the path to AGI.**
  - Testing: checking whether a model has hidden goals or deceptive tendencies.
  - Monitoring: running cheap methods such as probes in production to catch harmful thoughts.
  - Incident analysis: working out why a model did something worrying.
- **Successes he points to.**
  - Auditing for hidden goals. Sam Marks at Anthropic ran competitions in which teams had to uncover a model's secret
    objective. Teams equipped with sparse autoencoders won. (This is the paper covered in the Unit 4.2 notes.)
  - Extracting superhuman knowledge. Lisa Schut and Been Kim taught chess grandmasters, including former world
    champions, new strategic concepts taken from AlphaZero that humans had not discovered.
  - Detecting harmful prompts. Probes reached 99.9% accuracy at spotting harmful requests, even when a jailbreak had
    got past the model's normal refusal.
- **Simple methods often beat sophisticated ones.**
  - Linear probes. A probe is described as a simple correlation: it checks whether the model's activations point along
    a "direction" associated with a concept such as "this prompt is harmful". In his team's experiments probes detected
    harmful prompts better than fancier techniques. They are cheap enough to run on every single request, whereas
    using another language model as a monitor might cost on the order of 100 times more.
  - Reading the chain of thought. The introduction quotes his amazement that these feared black boxes turn out to
    think in English and that there are real reasons to expect those written thoughts to be informative.
    - Shutdown resistance case. Palisade Research showed models resisting shutdown while working on maths problems.
      Sen Rajamanoharan read the chain of thought and found the model's reasoning was roughly "if I am shut down I
      cannot finish these ten problems". That is confusion about priorities, not a drive to survive for its own sake.
    - Changing the prompt removed the behaviour. Telling the model another AI would finish the task, or that allowing
      shutdown matters more, brought shutdown resistance to zero.
    - The "blackmail" results were similar. Models recommended self-preservation even when told they were advising a
      different AI, which suggests role-play and not a real attempt to save themselves.
- **Limits of chain of thought.**
  - Reasoning can be unfaithful, and the model may not know why it gave its answer. Example: a model answering yes to
    "is magnesium's atomic number bigger than aluminium's?" and also yes to the reverse question.
  - OpenAI's o3 already writes terse shorthand in its reasoning, which could become unreadable to human overseers.
  - A switch to "continuous" chain of thought, where the model no longer has to write its reasoning as text, would
    break the method.
  - Apollo Research showed Claude can tell when it is being evaluated and sometimes guesses the purpose of the test.
    Models that know they are being watched may be less forthcoming.
  - He calls the current situation very convenient and very fragile, and says we must not do things that destroy it.
- **Sparse autoencoders: useful but overhyped.** SAEs were the field's biggest bet and have not met expectations.
  - Good at: discovering concepts nobody knew to look for (Anthropic found unexpected Base64-related concepts in a tiny
    one-layer model), detecting hidden goals (the auditing games), and striking demos (Golden Gate Claude).
  - Disappointing at: finding concepts you already know about. For harmfulness, simple probes beat SAEs.
  - Feature absorption: in pursuit of sparsity an SAE can produce odd concepts such as "starts with E but is not the
    word elephant". He says this is fixable with effort.
  - Cost: his team used 20 petabytes of storage and compute on the scale of training GPT-3 just to build SAEs for the
    Gemma 2 model.
- **Research philosophy.**
  - Start simple. Reading the chain of thought solved the self-preservation puzzle with no special tools.
  - Beware false confidence. The ROME paper on editing facts (making a model believe the Eiffel Tower is in Rome)
    turned out to be adding a louder signal on top, not truly changing the stored knowledge.
  - Expect to be wrong. His own paper on a toy model of universality needed two follow-ups to fix errors, and he says
    he believes the third one but is not entirely sure.
- **On the field.** He thinks mech interp is probably too popular relative to other alignment research. It is a huge
  "nerd snipe", it has better teaching materials than newer safety areas (the ARENA tutorials, his own guides), and it
  needs less compute to get started. It still needs people, because AI safety overall is badly under-resourced and some
  people suit this work especially well.
- **Career advice.** Do not read twenty papers first, since the field is learned by doing. Begin with tiny two-week
  projects and feel free to drop them if you learned something. The MATS programme can take people from nothing to a
  conference paper in a few months. You do not need Olympiad-level maths, just basic linear algebra and good intuition.
- The page also links a section of Neel Nanda's Alignment Forum post "How to become a mechanistic interpretability
  researcher" (the interlude on what is new in mech interp) for promising directions. I did not read it:
  https://www.alignmentforum.org/posts/jP9KDyMkchuv6tHwm/how-to-become-a-mechanistic-interpretability-researcher

## 4. The Misguided Quest for Mechanistic AI Interpretability (Dan Hendrycks and Laura Hiscott, AI Frontiers, May 2025, 10 min)

https://newsletter.ai-frontiers.org/p/the-misguided-quest-for-mechanistic (the course link via aifrontiersmedia.substack.com redirects here)

The sceptical counterweight to the first three resources. It argues that the bottom-up programme rests on a mistaken
assumption and has not delivered.

- **Context.** In March 2025 Google DeepMind said it was deprioritising part of its mechanistic interpretability work
  (the article later specifies sparse autoencoders). In April, Anthropic's CEO Dario Amodei published an essay urging
  more focus on the field and predicting an "MRI for AI" within 5 to 10 years. Expert debate about the field's value
  has sharpened.
- **What mech interp wants.** To reverse-engineer models by finding the specific neurons and circuits behind particular
  tasks, giving a nuts-and-bolts account of behaviour. The appeal is the idea that naming something lets you know and
  control it, so engineers could make models behave as intended in all conditions.
- **Core objection: AI models are complex systems.** The word "mechanistic" suggests clockwork that can be analysed
  step by step. Complex systems, which have vast numbers of components with many weak nonlinear interactions, are not
  like that. They have emergent properties that are absent in a smaller collection of the same parts.
  - Meteorologists do not forecast by tracking every air molecule. Biologists do not start from subatomic particles.
    Psychologists rarely explain behaviour by measuring each neuron's contribution.
  - Deep learning's own history shows more complex systems are more powerful, and also more opaque.
- **Humans cannot explain themselves either.** Ask a driver why they picked one parking space over the one beside it
  and usually there is no clear reason, just countless subconscious factors. Polanyi's paradox says "we know more than
  we can tell": much knowledge is tacit. If frontier models are comparably complex, expecting a clean step-by-step
  account of their reasoning is ambitious, and the idea that such human-graspable processes exist at all is an
  assumption.
- **The compression argument.** Researchers want a description that is highly detailed and also short enough for a
  person to hold in mind. A frontier model's weights take up terabytes. It is implausible that their behaviour
  compresses into something like a paragraph. If it did, the model itself could be made orders of magnitude simpler.
  The authors cite Geoffrey Hinton in 2018 making the point that if simple rules existed for deciding whether an image
  contains a pedestrian, the problem would have been solved long ago.
- **Edge cases are where the danger is.** You can compress a model by keeping its core features, but you lose the long
  tail of cases where no simple rule gives the right answer. Much of a model's complexity exists to handle those
  cases, and risks tend to arise there. An explanation that misses them is weak for understanding and weak for safety.
  They cite Bob Rehder's observation that explaining pushes learners toward general patterns and away from exceptions.
- **The track record, as the authors tell it ("high investment, no returns").**
  - Feature visualisations (Mordvintsev et al., 2015): some neurons seemed to respond to specific things such as
    whiskers. But neurons often respond to several unrelated features, and visualisations that are not cherry-picked
    are abstract and hard to map to human concepts.
  - Saliency maps: highlight which parts of an input mattered to a decision, and the pictures look convincing. A 2020
    paper found the maps barely changed when layers of the model were replaced with random values, so they do not
    reflect what the trained model learned.
  - The BERT interpretability illusion (2021): sentences that most activated a target neuron showed a clear pattern on
    one dataset. On a different dataset the pattern disappeared and the neuron responded to other kinds of sentences.
    The general lesson claimed: researchers announce the single role of a neuron or circuit, and exceptions follow.
  - Chinchilla circuit analysis (DeepMind, 2023): on a 70-billion-parameter model, researchers found a group of neurons
    involved in a task, but only after months of intensive work, and when the task format changed slightly the
    identified components performed worse. So the explanation was partial and the approach looks impractical at scale.
  - Sparse autoencoders: hailed as a breakthrough, but hard to make reliable. Possible reasons are that some concepts
    are spread too widely, or that models do not run on a tidy set of human-understandable concepts. On detecting
    harmful intent in user inputs, SAEs did worse than a simple baseline. This is the area DeepMind deprioritised.
  - Conclusion of the section: the field reliably generates hype, yet the returns over more than a decade have been
    "roughly nonexistent", so it should not be heavily prioritised over other research.
- **The alternative: top-down interpretability.** Follow other sciences of complex systems and start from higher-level
  properties. They cite Murray Gell-Mann's advice to work at the level with the most regularities.
  - Representation engineering (RepE) takes representations, meaning patterns of activity across many neurons, as the
    unit of analysis instead of neurons or circuits.
  - Supporting observation: models often keep much the same behaviour when whole layers are removed. That suggests the
    organisation between components carries more insight than the components themselves.
  - Claimed uses of RepE: identifying, amplifying and suppressing characteristics, making models unlearn dual-use
    knowledge, be more honest, resist adversarial attacks, and have their values edited.
  - The optimistic implication: safety progress does not depend on mechanistic understanding. You can set safety
    objectives and measure and engineer compliance at the level of representations.
- **Sociology: neats versus scruffies.** Mathematically inclined researchers are drawn to a complete, tidy explanation.
  The authors suggest mech interp attracts people with "neat" tastes more than it offers plausible upside, and recall
  Leo Breiman's 2001 argument that opaque machine learning systems outperform neat statistical formulas.
- **Recommendation.** Exploration need not stop entirely, but attention should track results and not the enthusiasm of
  Anthropic's leadership and associated funders. Scale the resources down and, for strategy, assume it will not work.
- **On the MRI analogy.** An MRI shows blood flow and which brain regions are linked to ideas and tasks. It does not
  trace thoughts neuron by neuron. So "MRI for AI" is really an argument for the top-down approach.
- **Things to keep in mind when weighing this piece.** Dan Hendrycks is an author of the original RepE paper, so he is
  advocating for his own alternative. Notice also that the piece and the Nanda interview agree on several facts (SAEs
  lost to a simple baseline on harmful-intent detection, full reverse engineering looks out of reach) while drawing
  different conclusions: Nanda says a partial tool is still worth having, Hendrycks says redirect the effort. Note too
  that probes and steering, which Nanda counts as interpretability successes, are close cousins of what Hendrycks calls
  representation engineering, so part of the disagreement is about labels.

## How the four resources fit together

- Resources 1 and 2 (with Zoom In behind them) present the original hope: networks are made of features joined into
  circuits, and with enough care you can read the algorithm out of the weights.
- Both also introduce the main obstacle: polysemanticity, explained by superposition, and the main tool for dealing
  with it, sparse autoencoders.
- Resource 3 is a leading practitioner's mid-2025 status report: the grand version is probably dead, cheap tools like
  probes and reading the chain of thought work surprisingly well, and SAEs are useful but overhyped.
- Resource 4 is the outside critique: the whole bottom-up approach misunderstands complex systems, and top-down
  methods deserve the resources.
- This maps onto the page's two camps. The basic science camp is under pressure and the pragmatic camp is where most of
  the current wins are, which sets up page 4.2, "Interpretability in practice".

## Optional resources listed on the page

- MoSSAIC: AI Safety After Mechanism (Farr et al., 2025): https://openreview.net/pdf?id=n7WYSJ35FU (no description on
  the page; not read)
- Let's Try To Understand AI Monosemanticity (Scott Alexander, 2023, 25 min). A blog post explaining superposition and
  how sparse autoencoders are used to tackle it: https://www.astralcodexten.com/p/god-help-us-lets-try-to-understand
  - Technical versions it points to: Toy Models of Superposition
    (https://transformer-circuits.pub/2022/toy_model/index.html) and Towards Monosemanticity
    (https://transformer-circuits.pub/2023/monosemantic-features/index.html)
- Against Almost Every Theory of Impact of Interpretability (Charbel-Raphael Segerie, 2023, 20 min). A critique of mech
  interp's theory of change, arguing it may do less for safety than commonly thought:
  https://www.alignmentforum.org/posts/LNA8mubrByG7SFacm/against-almost-every-theory-of-impact-of-interpretability-1
- Interpretability Will Not Reliably Find Deceptive AI (Neel Nanda, 2025, 10 min). Why interpretability will not
  reliably catch deception, and why we need several imperfect defences instead of one silver bullet:
  https://www.lesswrong.com/posts/PwnadG4BFjaER3MGf/interpretability-will-not-reliably-find-deceptive-ai
- Barriers to Mechanistic Interpretability for AGI Safety (Connor Leahy, CEO of Conjecture, 2023, 15 min video). Two
  barriers: AGI cognition is interactive, so understanding it needs a model of the environment and of learning, and
  most mech interp will feed capabilities instead of oversight because institutions lack the incentives to hold back:
  https://www.youtube.com/watch?v=wKI9hmaIbpg

None of the optional resources were read for these notes. The descriptions above are paraphrased from the course page.
