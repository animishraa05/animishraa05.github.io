---
title: "What Is Machine Unlearning And How It Works"
date: 2026-12-08
source: "ByteByteGo"
url: "https://blog.bytebytego.com/p/what-is-machine-unlearning-and-how"
category: systems_design
tags: [articles, systems_design, "systems_design"]
score: 79
---

# What Is Machine Unlearning And How It Works

> Originally published at [ByteByteGo](https://blog.bytebytego.com/p/what-is-machine-unlearning-and-how) · 2026-12-07

![Hero](images/2026-12-08-img00.jpg)

---

# What Is Machine Unlearning And How It Works

[](<https://substack.com/@bytebytego399569>)

[ByteByteGo](<https://substack.com/@bytebytego399569>)

Dec 07, 2026

## [The Agentic Data Summit Is This Wednesday, Dec 9 (Sponsored)](<https://go.bytebytego.com/redpanda_120726>)

[](<https://go.bytebytego.com/redpanda_120726>)

Agents are moving into production, and the hard part is the data: what agents can reach, how fresh it needs to be, and how to govern what they do with it. 

This Wednesday, December 9, the Agentic Data Summit brings together the teams working through it. Hear NYSE Group President Lynn Martin in the opening keynote, GlobalFoundries on building the next-generation employee experience with AI agents, Rivian on moving its vehicle telemetry backbone to Redpanda, and Kalshi on engineering for the moments that move markets. 

It’s free and virtual, 9:00 AM–2:00 PM PT, so join for the sessions that matter most to you.

[Save Your Seat](<https://go.bytebytego.com/redpanda_120726>)

* * *

Machine learning lets software systems learn patterns from data and use those patterns to make predictions, learn about images, give product recommendations, or even generate text. As you train a model, it adjusts its internal parameters so that its future responses are based on those parameters.

However, what if you want to remove some of the data that was used while training the model?

For example, this data might contain private information and incorrect labels. Or the content that was used for training was taken without permission. You can’t just delete the original files and remove their influence from the model.

Machine unlearning addresses this problem by trying to remove specific training influences while making sure that the model’s usefulness doesn’t go down. In this article, we’re going to look at what machine unlearning is and how it works. Here’s what we’ll cover:

  * Why deleting data doesn’t make a model forget

  * Why even make the model forget data

  * What machine learning looks like

  * The simple approach to machine unlearning

  * How to change an existing model

  * Why LLMs make forgetting difficult

  * Making sure that the model has forgotten details

[](<https://substackcdn.com/image/fetch/$s_!B--2!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd943c95f-9f6f-42fa-824e-6c6e855fde52_3912x1664.png>)

 _Disclaimer: This post is based on publicly shared details from various sources. References at the end. Please comment if you notice any inaccuracies._

## Why Deleting Data Doesn’t Make a Model Forget

To understand machine unlearning, you first need to understand what happens after training a model.

In a trained language model, you have a neural network that contains numerical values called parameters. These parameters are often called weights. During the training phase, the model makes predictions, measures its mistakes using a value called loss, and adjusts its parameters to reduce that loss value. If you repeat this process across many examples, you can gradually change the behavior of the model.

Let’s say you have a spam classifier. When you give this classifier examples of unwanted emails, the training process adjusts the parameters so that certain combinations of words and other signals get associated with spam. After the training phase is over, the classifier can decide if a new email is spam or not without the need to reopen every email that it used to learn.

This separation between training data and the trained model is the cause of the unlearning problem. If you later delete some training emails later on, the parameter changes produced due to those emails at the time of training still remain. Removing the source doesn’t automatically reverse what the model learned from it.

Models can also learn more than general patterns. Sometimes they might memorize specific training content closely enough to reproduce it.

Therefore, changing a model involves two separate tasks. First is removing stored data. The second is addressing its influence on a trained model. Machine unlearning is used to deal with the second task.

You can apply machine unlearning to several kinds of ML systems. However, the problem is much more difficult in large neural networks.

* * *

## [Web search built for AI scale (Sponsored)](<https://go.bytebytego.com/parallel_120726>)

[](<https://go.bytebytego.com/parallel_120726>)

Agents fail on stale, shallow web data. Parallel builds web search APIs for AI agents. Our Search API searches widely, digs deep, and reads pages live, so your agent works from the freshest information on the web. You get accurate, fast, and cost-effective web data built for scale.

Harvey, Granola, Notion, and Rogo power their production agents with Parallel Search. Build with the API, or install the official Claude, ChatGPT, and Grok plugins.

Sign up and get up to $80 in free credits.

[Claim up to $80 in credits](<https://go.bytebytego.com/parallel_120726>)

* * *

## Why Make the Model Forget Data

The most obvious motivation to go for unlearning is control over personal data. If you’ve trained the model using the data of users, a particular person might withdraw permission to use their photographs, messages, or other records. If those records contributed to training a model, deleting the database entries creates another question. What should happen to the model that learned from this data?

Another reason is fixing mistakes in the training data. For example, let’s say a collection of product photographs was placed in an incorrect category label. If your model is trained on these examples, it might have learnt misleading associations. Removing or correcting the files might help future training, but the existing model may still reflect the earlier mistakes.

Another big reason is data poisoning. Let’s say someone introduced manipulated examples to influence the behaviour of the model. Once you identify the contaminated examples, unlearning is a possible way to remove their influence on the model’s answers.

There are also questions around permission to use particular content. For example, let’s say an organization might decide that a collection of documents should no longer contribute to a deployed model due to copyright violations.

Of course, all of these scenarios don’t need to have the same outcome. But each of them calls for different tests. Before you choose an algorithm, you need to have a clear idea of what a successful forgetting would look like.

## What Unlearning Looks Like

Researchers usually divide the original training data into two parts:

  * The forget set that contains the examples whose influence you want to remove.

  * The retain set that contains the remaining training examples.

The main reference point is a model that has been trained using only the retain set. You can then check whether an unlearning procedure is able to provide an equivalent result. Or something that’s close enough to that reference point.

An important point here is that even a successful unlearning process doesn’t make the model answer forgotten examples incorrectly.

For example, let’s say you have a model that is trained to distinguish cats from dogs. Imagine that you remove one particular cat photograph from the model’s training data. A model trained without that photograph could still classify it correctly because it might’ve learnt to recognize cats from other photographs. Even if the model correctly answers that example, it doesn’t mean that the training influence of that photograph is still present.

If you want to put it more formally, exact unlearning matches the distribution of models produced by training without the forget set. There’s a lot of randomness involved in training, so this doesn’t require matching the precise weights of one particular retraining run. Approximate unlearning lets you have some difference from that reference point.

## The Simple Approach to Machine Unlearning

The simple approach to carry out machine unlearning is to repeat a model’s training without the unwanted data. The baseline is to remove the forget set and train the model once more using the remaining data.

[](<https://substackcdn.com/image/fetch/$s_!pKaS!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3a738bee-6a32-4f4f-a200-71391d057179_3912x2358.png>)

With this, you can avoid the need to identify which individual parameters are behind the unwanted influence. You are essentially creating a model through a training process that never uses the excluded examples.

However, the starting point also matters a lot. If you begin from a pretrained model that has already encountered the unwanted data, only performing a later fine-tuning stage doesn’t address that earlier exposure.

The difficulty lies in cost. It can be quite expensive to repeat an expensive training run for every deletion request. Due to this, methods that reduce how much training is needed become important.

One approach is SISA. It stands for Sharded, Isolated, Sliced, and Aggregated.

SISA divides the training data into separate groups (called shards) and trains an independent model on each group. Each shard is also divided into slices, and checkpoints are saved as training progresses. You can combine the model’s predictions when answering a request.

When you need to forget an example, you simply retrain the affected component from a checkpoint before it encountered that example. But this time, you exclude the example from further training. The other components can stay unchanged.

The advantage of this approach comes from limiting the scope of an example’s influence. However, to make this work, SISA must be incorporated into the training design from the beginning. You also need to take care of storage and accuracy trade-offs because the component models learn from smaller datasets.

The key design choice here is that making later deletion manageable needs to begin before the original model can be trained.

## How to Change An Existing Model

For a model that has already been trained, researchers often try to adjust its parameters directly. These methods are based around finding a useful shortcut to the result of retraining.

[](<https://substackcdn.com/image/fetch/$s_!Oue7!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb79afb29-71c3-415f-a6af-27d420aaceb8_3324x1416.png>)

One of the ways to do so is making the unwanted examples less likely.

As you know, ordinary training adjusts parameters to reduce the prediction loss value. A basic unlearning technique called gradient ascent (the mirror approach to gradient descent) moves in the opposite direction on the forget set. It increases the loss associated with those examples.

For an LLM, this can bring down the probability of generating a targeted passage. However, it doesn’t literally run the original training process backward. Later training updates depend on earlier parameter values, so changing the direction of an update now doesn’t reconstruct the history that would have occurred without the data.

Aggressive updates can also degrade unrelated abilities. Researchers studying Negative Preference Optimization (NPO) found out that gradient ascent could cause severe deterioration, including incoherent outputs. NPO adjusts the forgetting pressure so that it diminishes as targeted outputs become less likely, improving stability in their experiments.

Another approach is around preserving valuable behavior while changing targeted behavior. This approach uses the original model as a reference.

In SCRUB, you keep a fixed copy of the original model as a teacher and update another copy as a student. The student is encouraged to remain close to the teacher on retained examples while moving away from it on forgotten examples.

This gives two objectives to the optimization process. First is to change the targeted behavior, and the second is to preserve useful performance elsewhere. It deals with the difficulty that simply pushing a model away from unwanted examples can also harm the retained set.

Another approach involves estimating and correcting a training example’s influence.

For certain model families, you can estimate how removing examples should change the learned parameters and calculate a corrective update.

Across all these approaches, the problem is always about selective change. You can make a model worse. However, it’s much more difficult to change the intended influence while pre the intended influence while preserving everything else is much harder.

## Why LLMs Make Forgetting Difficult

Language models bring an additional complication into the mix. Information can appear in many forms.

For example, let’s say you want a model to forget a novel. Its training data might contain the novel itself, reviews, plot summaries, discussions, and quotations. Even if you remove the novel’s training contribution, it may not necessarily remove facts that the model might’ve learnt independently from those other sources.

Therefore, you need to distinguish between removing a specific collection of training examples and removing the knowledge about an entire subject or topic. The second goal needs a broader target and can also affect information that is legitimately present in the retain set. The unwanted material also has some useful features. For example, a passage from a novel can teach patterns involving grammar, dialogue, and ordinary vocabulary along with its distinctive characters and events. If you penalize every correct prediction in that passage, you can end up interfering with the model’s general language abilities.

The researchers at Microsoft explored this issue in “Who’s Harry Potter? Approximate Unlearning in LLMs”. Their method was based on constructing alternative training targets that were intended to resemble predictions from a model that was not familiar with the books. They reported reduced familiarity with the targeted material while keeping the performance intact on the general benchmarks they tested.

Another difficulty comes while differentiating removal of knowledge from changes in how the model responds. A refusal such as “I cannot provide that information” shows a response behavior. It doesn’t show what information remains available through other prompts or internal representations.

Similarly, getting rid of a factual answer through model editing handles a particular behavior. If that change removes the training influence of the original source needs a separate proof. Either way, you can get the idea that even convincing demonstrations can still leave the central unlearning question unresolved.

## Making Sure That The Model Has Forgotten Details

The evaluation process needs to check to examine several properties together. Otherwise, you can have an algorithm that looks successful simply because it changes the easiest thing to measure.

First, we test the targeted information in different forms. Preventing an exact quotation from the information is a good start, but the model might still answer questions about the content. Tests can include paraphrases, alternative prompts, passage completion, and comparisons between the probabilities of correct and incorrect answers. The TOFU benchmark uses fictional author profiles to create a controlled unlearning task. Its evaluation has checks designed to detect information that can be accessed even when the exact answers change.

Second, you also have to measure what the model can still do. If you have a model that produces nonsense for every answer, it might no longer reproduce a targeted passage. However, the model has lost all practical value. Therefore, the evaluation process should include retained information and new examples that are outside the training set. Wherever feasible, a retrained reference helps differentiate necessary changes caused by removing data from damage caused by the unlearning procedure.

Third, we need to test privacy leakage. A membership inference attack tries to determine whether a specific example was used during training. This is quite different from recovering the example itself. You might have a model that stops reproducing a record while it still behaves in a way that shows how it was earlier exposed to that information.

The MUSE benchmark handles several of these concerns at the same time. This includes exact reproduction, knowledge retention, privacy leakage, general usefulness, larger removal requests, and repeated unlearning operations. Its experiments show why success on one dimension doesn’t establish success on the others.

Fourth, we also have to test whether apparent forgetting survives further interaction or training. In the ICLR 2025 paper “Unlearning or Obfuscating?” researchers discovered that more training on small, sometimes loosely related datasets could bring back the targeted behavior in the unlearned models they studied. This showed a weakness that can be missed by ordinary post-unlearning tests.

Finally, even if the model passes a collection of attacks, it merely provides evidence for those test conditions. It doesn’t prove that every possible attack will fail.

## Building a Practical Unlearning System

Machine unlearning should be treated as part of the system’s data lifecycle.

You first need to know where the data went and how it was used. For example, a document may have contributed to a training dataset, several model versions, derived examples, or other stored outputs. Data can produce further data and have an impact on downstream computations. Just removing the original item cannot address all those dependencies.

[](<https://substackcdn.com/image/fetch/$s_!tAV0!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0625b2bb-0c05-4747-9ef5-d38fd557d6c5_4994x2136.png>)

In practical terms, you need to have records that connect data sources to training runs and model versions. Without these connections, it becomes difficult to even identify which models need attention.

You should also distinguish information stored in model parameters from information provided externally. For example, retrieval-augmented generation (RAG) combines an LLM with an external collection of information that is fetched when answering requests.

[](<https://substackcdn.com/image/fetch/$s_!Z9sJ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe0eaa9c5-e22d-489b-93ae-a2ba539b843c_2912x1562.png>)

If an internal document was only retrieved into prompts and never used to train the model, removing it from the retrieval index, caches, and saved contexts handles a different problem from parameter unlearning. If a model reads a document during ordinary inference, it doesn’t update the model’s weights. Only if the document was used for training do you need to pay attention to both routes.

The removal process must also continue into future versions of the model. You need to exclude the deleted examples from later training datasets, or the next model version can learn from them again.

**References:**

  * [Neural networks: Training using backpropagation](<https://developers.google.com/machine-learning/crash-course/neural-networks/backpropagation>)

  * [Extracting training data from LLMs](<https://arxiv.org/abs/2012.07805>)

  * [Machine Unlearning evaluation](<https://research.google/pubs/muse-machine-unlearning-six-way-evaluation-for-language-models>)

  * [Machine Unlearning Solutions and Challenges](<https://arxiv.org/pdf/2308.07061>)

  * [Towards making systems forget with machine unlearning](<https://www.ieee-security.org/TC/SP2015/papers-archived/6949a463.pdf>)

  * [Who’s Harry Potter? Approximate unlearning in LLMs](<https://arxiv.org/html/2310.02238v2>)

---
*Fetched by article-pipeline · 2026-12-08*
