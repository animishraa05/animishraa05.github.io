---
title: "How To Make A Stronger Model By Stitching Together Multiple Models"
date: 2026-12-23
source: "ByteByteGo"
url: "https://blog.bytebytego.com/p/how-to-make-a-stronger-model-by-stitching"
category: systems_design
tags: [articles, systems_design, "systems_design"]
score: 79
---

# How To Make A Stronger Model By Stitching Together Multiple Models

> Originally published at [ByteByteGo](https://blog.bytebytego.com/p/how-to-make-a-stronger-model-by-stitching) · 2026-12-22

![Hero](images/2026-12-23-img00.jpg)

---

# How To Make A Stronger Model By Stitching Together Multiple Models

[](<https://substack.com/@bytebytego399569>)

[ByteByteGo](<https://substack.com/@bytebytego399569>)

Dec 22, 2026

## [Build with Gemini in Google Antigravity. (Sponsored)](<https://go.bytebytego.com/antigravity_122226>)

[](<https://go.bytebytego.com/antigravity_122226>)

Google Antigravity is made for how you actually ship software now. Built with Google’s frontier Gemini models, it lets you direct autonomous agents to plan changes, write code, run terminal commands, and verify their work in a real browser. Review inspectable plans and diffs as you go, from weekend prototypes to production codebases. Get started today. _Rate Limits and Terms apply._

[ Try Google Antigravity](<https://go.bytebytego.com/antigravity_122226>)

* * *

Model merging is a process by which you can create a new model by combining the weights or layers of existing models.

By choosing the appropriate source models, you can preserve useful abilities and even improve the performance of the new model without going through another round of training. However, averaging a coding model and a writing model doesn’t automatically produce an excellent coding-and-writing model.

The final result of the merging depends on their relationship, the merging method, and how you measure success. In this article, we’re going to look at this in detail. Here’s what we will cover:

  * What exactly is the combination

  * The merge starting point

  * What is linear merging and why it fails

  * SLERP: How to choose a different path between models

  * TIES: Preventing conflicting updates

  * DARE: Remove redundant changes

  * Frankenmerging: Assemble a model from existing layers

[](<https://substackcdn.com/image/fetch/$s_!hu9o!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F12b9b8f0-9faa-40d4-a635-680c6dbaf200_3658x1984.png>)

 _Disclaimer: This post is based on publicly shared details from various sources. References at the end. Please comment if you notice any inaccuracies._

## What Exactly Is The Combination

An LLM has an architecture, which defines its computational structure. It also has parameters, which are the numbers used in those computations. These parameters are usually known as weights. During an LLM’s training phase, the learning process adjusts these parameters so that the model becomes better at predicting and generating text.

The weights are stored in arrays called tensors. A saved collection of these weights is part of a model’s checkpoint. Although you might describe a model as being good at coding or summarization, its checkpoint doesn’t contain a neatly labeled coding module or summarization module. Those abilities gradually emerge from many parameters that interact with each other.

In fine-tuning, you start with an existing checkpoint and train it further on selected examples. You might make two copies of a general model. Then fine-tune one for code generation. And fine-tune the other for following complex instructions. Both descendants will retain much of the structure and knowledge of their shared starting point.

When you merge the weights of two models, you take the resulting checkpoints from the two descendants and compute a new set of parameters. This operation doesn’t necessarily need you to run another training loop over examples. This is because the source models have already gone through the training. Merging simply reuses the results of that work.

The deployment benefit of this is quite easy to understand. If you combine two compatible 7-billion-parameter models while keeping the same architecture and vocabulary, the result still has roughly 7 billion parameters. Also, we still serve just one model. On the other hand, an ensemble runs multiple models and combines their predictions. However, weight averaging improves performance while keeping inference costs at the level of a single model.

You also need access to the weights of the models that you are looking to merge. Just having access to the models through chat APIs alone doesn’t provide the checkpoint files needed to carry out weight merging.

## The Merge Starting Point

The simplest setting is to merge the models that are fine-tuned from the same base checkpoint, with compatible architectures and corresponding tensor shapes. This shared ancestry gives their parameters a good level of correspondence.

But just matching shapes alone is insufficient. For example, let’s say you have two independently trained networks. They might learn similar features but arrange them internally in a different way. A particular position in one network’s weight matrix may participate in a different computation from the same position in the other. If we average matching array positions, we might mix unrelated components.

A shared base also lets you describe each fine-tuned model in terms of its changes. If a base weight is 0.50 and fine-tuning changes it to 0.54, its change is +0.04. You can perform this subtraction across the whole checkpoint. The collection of these changes is called a task vector, or a set of fine-tuning deltas.

This provides an important design perspective. Preserve the common base and decide how to combine the modifications made by different fine-tuning runs.

However, a small update is not necessarily a sparse update. Fine-tuning can end up changing many parameters by small amounts. Sparse means that many entries are actually zero. Methods such as TIES and DARE deliberately create sparsity in the deltas. You also need to assume that different abilities can occupy completely separate groups of weights. The changes can overlap and interact with each other.

This explains both the opportunity and the difficulty with merging. Shared ancestry means that combination is plausible. But it doesn’t guarantee that the modifications are automatically going to be compatible with each other.

## Linear Merging

In linear merging, you start with a weighted average.

The simplest merge averages the corresponding weights. If one model has 0.50 at a particular position and another has 0.70, a 50-50 merge comes to 0.60. You can repeat this operation across the compatible tensors.

You can also give one source more influence. For example, a 70-30 merge places the resulting weights closer to the first model. However, these percentages are just an indication of a parameter’s contributions. They cannot promise 70% of one model’s coding ability and 30% of another model’s writing ability. A model’s behavior depends on interactions among the weights.

For models with a shared base, averaging their full weights is the same as adding an average of their deltas to the base.

So why can an average outperform the original models?

Imagine several fine-tuning loops that all produce solutions but also acquire different quirks because of their examples and training settings. Combining them can reduce some of those quirks. The model soups research found favorable results when fine-tuned models occupied a common region where many nearby parameter settings performed well. But while those results support averaging under suitable conditions, they don’t establish that arbitrary specializations will combine in the best possible manner.

The failure cases can also teach a lot. For example, let’s say one model changes a base parameter by +0.04 and another changes it by −0.04. Averaging them cancels the changes. Alternatively, if one changes it by +0.04 and the other leaves it unchanged, averaging reduces the change to +0.02.

Neither outcome is automatically wrong, but either of them can weaken a useful adaptation. This is the reason more sophisticated methods try to manage these effects.

## SLERP: Choosing a Different Path Between Models

One of the first methods that is used to merge models is SLERP. It stands for Spherical Linear Interpolation.

[](<https://substackcdn.com/image/fetch/$s_!ZZ9r!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffb9ca4a6-2ee6-4975-a849-77727547e8ce_3392x1656.png>)

To understand how it works, imagine flattening a collection of weights into a long list of numbers. Mathematically, this list is a vector. You can think of it as an arrow with a direction and a length. The length is also called its magnitude or norm.

An ordinary weighted average moves along the straight line between two vector endpoints. If two arrows have the same length but point in different directions, their average generally produces a shorter arrow. On a circle, the straight line connecting two points cuts through the interior.

SLERP uses the angle between the vectors to interpolate along a curved path. In the equal-length case, that path follows the circle’s edge and preserves the radius.

The motivation behind this approach is to avoid unnecessarily shrinking the magnitude while combining directions. However, this is more of a geometric choice rather than a measurement of which abilities are useful. A point on the sphere can still represent a poor model.

The equal-length qualification is quite important. Real weight groups can have different magnitudes, so you shouldn’t interpret the circle example as a universal promise that every implementation might keep one fixed norm. Also, when the source vectors point almost in the same direction, the curved and straight paths are very similar.

SLERP gives us another candidate between two compatible models. Only after evaluation can you find out whether its geometry produces a useful difference in behavior.

## TIES: Prevent Conflicting Updates from Cancelling Good Changes

Another method known as TIES focuses on interference between fine-tuning deltas. It stands for Trim, Elect Sign, and Merge. The sign here belongs to the change relative to the base, rather than to the final weight.

The original process of TIES has three stages.

[](<https://substackcdn.com/image/fetch/$s_!7ZJQ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F50f327a9-5c9c-4bf8-9514-7b3d70a9d439_3518x1506.png>)

First, you trim small changes. For each model’s task vector, you keep a chosen fraction of the largest changes by absolute magnitude and set the rest to zero. For example, keeping 20% means discarding the smallest 80% of updates. It doesn’t delete 80% of the model.

Second, you elect a direction. At each parameter position, compare the total positive movement with the total negative movement among surviving updates. You then choose the direction with the greater total magnitude. This is a magnitude-based decision, so the direction supported by more models doesn’t necessarily win.

Third, you merge agreeing updates. In this stage, you average the nonzero updates that agree with the elected direction. Next, you apply an adjustable scale to the merged task vector and add it to the original base.

For example, let’s say you have a position where the updates remaining after trimming are +0.06, +0.04, and −0.08. The positive movement totals 0.10. It exceeds the negative magnitude of 0.08. TIES selects the positive direction and averages +0.06 and +0.04, giving +0.05 before any overall scaling. A plain average of all three would give approximately +0.0067.

This example demonstrates how TIES avoids cancellation. However, you can also look at the tradeoff. The discarded negative update may have been important to the source model. The algorithm sees numerical changes, and its sign decision doesn’t understand the application-level importance of each task. In practice, the retained fraction and contribution weights are tuning choices.

## DARE: Remove Redundant Changes And Then Compensate

DARE stands for Drop and REscale. In this approach, you start from the observation that many fine-tuning updates might be redundant. Even when you discard 90% (or even 99%), the deltas preserve much of the fine-tuned model’s performance.

[](<https://substackcdn.com/image/fetch/$s_!Bv-j!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0d7c1d1a-53d0-41ad-989d-4fb739bca06d_3518x1506.png>)

In this approach, the method first randomly sets a selected fraction of the deltas to zero. It then increases the surviving deltas to compensate. If we drop 90%, we retain roughly 10% and multiply those surviving changes by ten.

For a small arithmetic example, let’s consider an original change of +0.002. Under a 90% drop rate, it becomes zero in about nine out of ten random trials and +0.020 in the remaining trial. Averaged across many trials, its value is still +0.002. This explains the purpose of rescaling. It doesn’t guarantee that one particular random mask will preserve every answer from a nonlinear neural network.

The base weights remain present throughout this process. Setting a delta to zero restores that parameter to its base value. This means that DARE doesn’t normally make a dense 7-billion-parameter model into a 700-million-parameter model or automatically reduce its inference cost.

After sparsifying the deltas, you still need a rule for combining them. DARE can accompany task arithmetic or TIES-style sign resolution

DARE’s effectiveness depends on the updates being suitable for this treatment. There can be failures when changes relative to the chosen base become too large. Therefore, aggressive dropping needs measurement, and trying multiple random seeds can help find out whether a promising result is stable.

## Frankenmerging: Assemble a Model from Existing Layers

In the above methods, you combine numerical values at corresponding positions. Instead, Frankenmerging assembles a model from existing blocks taken from different checkpoints.

[](<https://substackcdn.com/image/fetch/$s_!khdC!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F44b4f1e0-7342-4af3-8b00-2c0e3f183911_3138x1750.png>)

A transformer contains a sequence of processing blocks. Each block receives an internal representation, transforms it, and passes it onward. A 32-block model might use blocks 1 through 16 from model A, followed by blocks 17 through 32 from model B. In that way, the selected block weights are copied intact.

The difficult part is the connection between blocks. Matching tensor dimensions means the numbers fit, but the incoming representations may differ from what a transplanted block encountered during its original training.

Therefore, it might be misleading to label the first half of a model its writing component and the second half its reasoning component. Abilities depend on interactions across the complete network. A successful splice is an experimentally validated outcome rather than proof that the selected layers contain an isolated skill.

You also need to have a coherent overall configuration, including compatible embeddings, tokenizer behavior, and output layers. Copying the blocks is only part of producing a model that can load and generate useful text.

**References:**

  * [Model Soups](<http://rxiv.org/abs/2203.05482>)

  * [Evolutionary optimization of model merging](<https://www.nature.com/articles/s42256-024-00975-8?error=cookies_not_supported&code=6b235506-7dcd-4533-94d4-a0e441f89a22>)

  * [Editing models with task arithmetic](<https://arxiv.org/abs/2212.04089>)

  * [Language models are Super Mario](<https://arxiv.org/abs/2311.03099>)

---
*Fetched by article-pipeline · 2026-12-23*
