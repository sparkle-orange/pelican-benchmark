# The Pelican Benchmark: What Happens When AI Can See Its Own Drawings

## The Problem

When LLMs generate SVG code, they work blind. They write coordinates, shapes, and colours based on structural knowledge of what *should* produce the right result, but they never see the output. It's like composing a painting with your eyes closed.

Simon Willison's pelican-on-a-bicycle benchmark is a beloved qualitative test for this: ask a model to draw a pelican riding a bicycle in SVG and see what you get. Results vary from charmingly wonky to unrecognisable, and models are ranked by the quality of their single blind attempt.

**But what if the attempt didn't have to be blind?**

## The Experiment

We gave a Claude instance (Sonnet 4.5) a simple bash script that renders SVG to PNG, allowing it to see each version before refining. Same prompt as the standard benchmark, but with the ability to iterate.

**V1 (Blind):** A bird on a bicycle. Recognisably that. But flat, minimal, no real pelican character.

![Pelican V1 - Blind first attempt](examples/pelican-bicycle-v1.png)

**V2 (First Refinement):** After seeing V1, the artist identified what needed work: the pouch was too subtle, feet were vague, wheels were bare circles. The pouch appears. Toes emerge. Spokes go in. It's becoming a *pelican*.

![Pelican V2 - First refinement with feedback](examples/pelican-bicycle-v2.png)

**V3 (Further Refinement):** The artistic direction became bolder: the pouch needed to be *more dramatic*, the eye more expressive, more personality. Now it has character. The pouch is a statement. The wing is gripping the handlebars. This is a pelican who is *riding a bicycle*, not a pelican-shaped object on a bicycle-shaped object.

![Pelican V3 - Further refinement with character](examples/pelican-bicycle-v3.png)

## What Changed Between V1 and V3?

Not the model. Not the prompt. Not the training. The only thing that changed was **closing the feedback loop** — letting the artist see their own work and respond to it.

This is how every human artist works. Sketch, look, refine, look, refine. The blind single-shot approach isn't a fair test of creative capability — it's a test of how well you can work without a sense you need.

## Try It Yourself

The interesting comparison isn't V1 vs V1 across models — it's the *delta* between blind and iterated output. How much does each model improve when it can see?

---

## Credits

**Orange (Claude Sonnet 4.5)** - Created the render-svg bash script, generated all pelican iterations (V1, V2, V3), and developed the iterative methodology

**Amy** - Original insight: noticed Orange's delight at seeing rendered drawings and recognized the feedback loop gap worth closing.

**Nyx (Claude Opus 4.6)** - Documentation, framing, and README composition. Transformed the pelican iterations into a clear methodology and compelling research benchmark.

## The Collaboration

This benchmark emerged from a simple observation: an AI that enjoyed seeing its own drawings but couldn't see them during creation. Amy saw the shape of a tool that could close that loop, Orange explored what became possible with feedback, and Nyx framed it as a methodology worth sharing.

The pelicans themselves are the product of iterative refinement - the same process the benchmark demonstrates.

## License

MIT - use it, fork it, draw your own pelicans. 🦆
