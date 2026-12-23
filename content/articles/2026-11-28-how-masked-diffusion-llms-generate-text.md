---
title: "How Masked Diffusion LLMs Generate Text"
date: 2026-11-28
source: "The AI Edge"
url: "https://newsletter.theaiedge.io/p/how-masked-diffusion-llms-generate-text"
category: ai_ml
tags: [articles, ai_ml, "ai_ml"]
score: 82
---

# How Masked Diffusion LLMs Generate Text

> Originally published at [The AI Edge](https://newsletter.theaiedge.io/p/how-masked-diffusion-llms-generate-text) · 2026-11-27

![Hero](images/2026-11-28-img00.jpg)

---

# How Masked Diffusion LLMs Generate Text

### Follow reconstruction training into parallel predictions, successive commitments, and the work behind faster generation.

[](<https://substack.com/@damienbenveniste>)

[Damien Benveniste](<https://substack.com/@damienbenveniste>)

Nov 27, 2026

∙ Paid

A **masked diffusion LLM** generates text by repeatedly filling missing token positions. It starts with a prompt and a set of empty output slots represented by a special mask token. A neural network predicts what could belong in those slots; a sampling procedure reveals some predictions and runs the network again with the updated text. Ordinary next-token generation instead extends a completed prefix one token at a time.

In a recent [practitioner discussion](<https://www.reddit.com/r/LocalLLaMA/comments/1xa6ykz/has_anyone_else_here_found_a_place_for/>), users describe diffusion models as useful for rapid prompt variation while reporting mixed quality and speed, making useful output per generation pass a practical concern.

How can predicting several missing positions at once produce coherent text?

**The model learns to predict from incomplete context, and successive passes make that context more complete.** The sampler controls how much information becomes visible before the next decisions. That control connects the training objective to both generation quality and execution cost.

[](<https://substackcdn.com/image/fetch/$s_!v3BM!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4582214e-fddb-4847-9ca2-fbc0a4da8056_1920x819.png>)Both methods need later computation, but they expose different text to that computation.

There is one distinction to keep in mind throughout: **a prediction is not yet a committed token**. A pass can propose words for every remaining mask while keeping only two. The other proposals disappear. On the next pass, those positions receive fresh predictions conditioned on the two newly visible words.

Two predictions made in the same pass share the same input, but neither gets to read the other's sampled token. That information becomes available only after the sampler writes the tokens into the next input. Parallel prediction is useful; deciding how much to commit together is a separate problem.

We will connect reconstruction training, reveal probabilities, an eight-position generation trace, and the actual sampler operations. Then we can account for what fewer passes save and what they repeat.

**Contents**

  * Learn from missing tokens

  * Turn predictions into a generation step

  * Follow eight positions through four passes

  * Why simultaneous choices can disagree

  * Read the sampler's state updates

  * Count the work behind the speed

## Continue reading this post for free, courtesy of Damien Benveniste.

[Or purchase a paid subscription.](<https://newsletter.theaiedge.io/subscribe?simple=true&next=https%3A%2F%2Fnewsletter.theaiedge.io%2Fp%2Fhow-masked-diffusion-llms-generate-text&utm_source=paywall&utm_medium=web&utm_content=226737517&just_signed_up=falsesimple=true&utm_source=paywall&utm_medium=email&utm_content=226737517&next=https://newsletter.theaiedge.io/p/how-masked-diffusion-llms-generate-text>)

---
*Fetched by article-pipeline · 2026-11-28*
