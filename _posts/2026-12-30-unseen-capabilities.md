---
layout: post
title: "Paper Reading | Evaluating the Unseen Capabilities: How Many Theorems Do LLMs Know?"
author: Ziyuan Zhang
tags:
- Paper Reading
date: 2026-12-30 12:00 -0500
toc: true
math: true
---

> **Before we start**
>
> It's December: finals, then the break, then having fun, so this post is late. Yes, yet another post written at the very end of the month. I actually had plenty I wanted to share this month, and I skimmed several papers. Well, skimmed is all I did, and none of them turned into notes. Since I'm once again only starting to write at the end of the month, there won't be much output this time either. That's fine. One post is still one post!

This month I read a paper by Xiang Li, Weijie Su and their coauthors, called *Evaluating the Unseen Capabilities: How Many Theorems Do LLMs Know?* It is currently at the revise-and-resubmit stage at PNAS. I find the idea really interesting.

I first heard about this work in August at JSM, where Xiang Li gave a talk on it, and the slides are very well made. Here are the links to both the paper and the slides:

- Paper: Xiang Li, Jiayi Xin, Qi Long, Weijie J. Su. [arXiv:2506.02058](https://arxiv.org/abs/2506.02058)
- The JSM 2026 [slides](https://lx10077.github.io/assets/pdf/slides/2026JSM_UnseenCapabilities.pdf)

## 1. Why this paper: one exam can't test everything

Let me start with what drew me in.

We all chat with LLMs a lot these days, and we all know how much the answer depends on the prompt. From the talks and papers I've been following recently, I noticed that statisticians like to write this as a conditional probability: if the prompt is $$X$$ and the output is $$Y$$, then the model's answer comes from a conditional distribution $$P(Y\mid X)$$. After all, the same prompt doesn't always get the same answer, so calling the model a probabilistic model seems fair.

It also makes sense from the neural network side. The hidden layers learn all kinds of things, and the last layer turns them into a probability prediction for the next token. Of course, AI and agents are moving very fast, and honestly I don't know how today's flagship models work inside. They keep getting better, so the architecture is probably getting more complicated too. But at least for GPT-3-style Transformers and open models like Qwen, when I read the code, the last layer was still doing probability prediction: given your context, it produces a distribution over the next token, and one token is picked or sampled from it. So treating the answer as a draw from a conditional distribution should be fine.

Then here comes the question: if every answer is just one draw, do the few answers we see really represent what the model can do?

The paper says not necessarily. Here is an analogy. Back in school, the teacher writes an exam with a hundred questions and you get 70% of them right. That doesn't mean you have mastered 70% of the material, because the exam can't cover every topic. It is only a sample of the topics, right?

Evaluating LLMs is similar. We knew back in school that how well the exam is written affects how much the score can tell you, and many of the test sets for LLMs today may simply not be good enough. Some models score very high on benchmarks, but when you actually use them for math or coding, they don't feel that good. Xiang Li's slides have an example: on MMLU, a commonly used benchmark, PaLM scores 69.6% and GPT-3.5 scores 65%, yet GPT-3.5 is far stronger at coding and math. The scores themselves are not very stable either: shuffle the order of the choices or change the prompt a little, and the score moves. And the test questions may have leaked into the training data, which is like seeing the exam before taking it.

Of course, evaluation is definitely important work. If you want to know how well a student has learned, how would you know without giving them an exam? But that brings us back to the same problem: if the exam isn't good enough, taking it still doesn't show what the student can do. So the quality of the exam matters, and so does designing a good way of testing.

This is where the paper's idea gets interesting: without changing the exam, is there a way to learn more about the model's ability from the answer sheets we already have?

The example in the paper is math theorems. Ask a model to list the theorems it knows, and it mostly lists the common ones. A rare theorem, even if the model does know it, may not show up after hundreds of queries. What about asking directly, "how many theorems do you know?" That doesn't work either: the paper notes that such answers are often inconsistent or exaggerated.

So I think the title is very well chosen too. On the one hand, *How Many Theorems Do LLMs Know?* is a question that grabs you right away. On the other hand, *Evaluating the Unseen Capabilities*: how do you evaluate something you can't see? It makes you curious and makes you want to explore a bit. When I saw this title, I just wanted to click in and see what they were doing.

## 2. What the paper does: estimating what was never said

So how do we use statistical thinking to answer "how do you count what you haven't seen"? It turns out statisticians have solved a very similar problem in other settings.

For example, say an ecologist has been catching butterflies in a forest for a month and wonders: how many species in this forest have I not caught or observed yet? To answer this, we can look at the species that were caught exactly once. If there are a lot of species that showed up only once, there are probably many more we haven't run into. But if every species has already been caught dozens of times, there are most likely few new ones left.

The paper's idea is very similar: if we view the output of an LLM as a sampling process, then from how many times each piece of observed knowledge appears, we can infer the knowledge that was never expressed.

I think this insight, and the way the problem is reformulated, are worth learning from. We may all have wondered whether an LLM's output really reflects its true ability, but turning that into a statistical problem can be hard. The paper does this step beautifully: it really does solve the problem with our statistical tools.

The authors call the framework KnowSum. It has five steps: generation, verification, clustering, counting frequencies, and estimating the unseen part. Figure 3 in the paper shows it clearly, so I'll quote it here:

<figure style="text-align:center;margin:1.6em auto;"><img src="{{ site.baseurl }}/assets/img/2026-12/knowsum-figure3.png" alt="The five steps of KnowSum" style="width:1000px;max-width:100%;"><figcaption style="font-size:0.85em;color:#888;margin-top:0.4em;">The five steps of KnowSum. Figure from Li, Xin, Long, Su, <a href="https://arxiv.org/abs/2506.02058">arXiv:2506.02058</a>, Figure 3</figcaption></figure>

In short: ask the model the same question many, many times, use external databases to remove made-up or wrong answers, merge answers that are worded differently but refer to the same theorem, and then count how many times each theorem appears. All of that is data cleaning. The real statistical inference is in the last step, and the core tool is the smoothed Good–Turing (SGT) estimator.

First define

$$
n_s=\text{the number of distinct knowledge items that appear exactly } s \text{ times}.
$$

For example, $$n_1$$ is the number of theorems that appear only once, $$n_2$$ is the number that appear exactly twice, and so on. The number of theorems seen so far is $$N_{\text{seen}}=\sum_{s\ge1}n_s$$.

Suppose we have asked $$n$$ times and now want to know: if we ask another $$t\cdot n$$ times, how many theorems will show up that we have never seen before? Here $$t$$ is the size of the extra sample relative to the original one.

**Step 1: write down what we want to estimate.** Assume the number of times theorem $$i$$ appears in the first $$n$$ queries follows $$\text{Poisson}(\lambda_i)$$. The probability that it did not appear before but appears afterwards is $$e^{-\lambda_i}(1-e^{-\lambda_i t})$$. Summing over all theorems, the expected number of new theorems is

$$
U(t)=\sum_i e^{-\lambda_i}\left(1-e^{-\lambda_i t}\right).
$$

The trouble is that we don't know a single $$\lambda_i$$.

**Step 2: rewrite it in terms of things we can see.** Taylor-expand $$1-e^{-\lambda_i t}$$:

$$
U(t)=-\sum_{s\ge1}(-t)^s\sum_i e^{-\lambda_i}\frac{\lambda_i^s}{s!}
=-\sum_{s\ge1}(-t)^s\,\mathbb{E}[n_s].
$$

The last equality is the key: $$e^{-\lambda_i}\lambda_i^s/s!$$ is exactly the probability that theorem $$i$$ appears $$s$$ times, and summing it over $$i$$ gives $$\mathbb{E}[n_s]$$. The unknown $$\lambda_i$$ disappear, and everything left can be counted directly. Replacing the expectations by the observed values gives the classical Good–Turing estimator:

$$
\widehat N^{\text{GT}}_{\text{unseen}}(t)=n_1t-n_2t^2+n_3t^3-\cdots
$$

When $$t=1$$ this is $$n_1-n_2+n_3-\cdots$$. The leading term is exactly the number of items seen only once, which matches the butterfly intuition.

**Step 3: make it stable.** This estimator is unbiased, but its variance is huge. When $$t>1$$ the coefficients $$t^s$$ blow up: with $$t=100$$, the coefficient in front of $$n_6$$ is $$10^{12}$$, so if $$n_6$$ is off by one, the result is completely different. The smoothed Good–Turing estimator fixes this by discounting the higher-order terms:

$$
\widehat N_{\text{unseen}}(t)=\sum_{s=1}^{k}h_s n_s,\qquad
h_s=-(-t)^s\,\mathbb{P}\!\left(\text{Bin}\Big(k,\tfrac{1}{t+1}\Big)\ge s\right).
$$

The first part, $$-(-t)^s$$, is the original coefficient. The binomial tail probability after it is the discount, and the larger $$s$$ is, the heavier the discount. With $$t=100$$ again and $$k=8$$, the coefficient of $$n_6$$ drops from the order of $$10^{12}$$ to about 26. The price is a little bias in exchange for a much smaller variance, a trade-off anyone in statistics knows well.

Adding the seen part and the estimated unseen part gives the estimated total knowledge, $$\widehat N_{\text{total}}=N_{\text{seen}}+\widehat N_{\text{unseen}}(t)$$. The authors also define a metric called the Seen Knowledge Ratio:

$$
\mathrm{SKR}=\frac{N_{\text{seen}}}{\widehat N_{\text{total}}}.
$$

SKR = 0.9 means 90% of the estimated knowledge has already been observed; SKR = 0.4 means about 60% has not. Back in the exam analogy, it tells you how much of the material this exam actually covered.

**So what do the results look like?** The paper has three kinds of applications: estimating the amount of knowledge, document retrieval, and the diversity of answers. Here I'll only look at theorems. Each model is queried 30,000 times and asked for 20 theorems each time. Below are the results for five of the models:

| Model | Seen | Estimated total | SKR |
|---|---:|---:|---:|
| LLaMA-V3-70B | 1432 | 1706 | 0.84 |
| ChatGPT-3.5-turbo | 868 | 1064 | 0.82 |
| Mistral-7B | 753 | 1194 | 0.63 |
| ChatGPT-4o | 702 | 1189 | 0.59 |
| Qwen2.5-7B | 444 | 1162 | 0.38 |

The most interesting pair is ChatGPT-3.5 and ChatGPT-4o. If you only count what was said, 3.5 beats 4o and ranks second among these five. Once the unsaid part is included, 3.5 drops to last. The reason is that although 4o names fewer theorems, a larger share of them are rare ones, which suggests there may be more still hidden behind them.

That said, I would treat the estimated total as a well-grounded reference rather than an exact count. The paper uses $$t=100$$, which means predicting what we would see with a hundred times more queries, while the held-out validation only goes up to $$t=3$$. In the JSM slides, $$t$$ has been changed to 10 and some of the models have been updated, so the numbers there are not exactly the same as in the paper. The authors also say themselves that knowing the name of a theorem is not the same as really understanding it. How to count "understanding" is another, harder question.

---

**References**

1. Li, Xin, Long, Su. *Evaluating the Unseen Capabilities: How Many Theorems Do LLMs Know?* [arXiv:2506.02058](https://arxiv.org/abs/2506.02058), 2025.
2. Xiang Li. *Evaluating the Unseen Capabilities: How Much Do LLMs Actually Know?* Talk at JSM 2026, August 4, 2026. [slides](https://lx10077.github.io/assets/pdf/slides/2026JSM_UnseenCapabilities.pdf)
3. Good. *The population frequencies of species and the estimation of population parameters*. Biometrika, 1953.
4. Efron, Thisted. *Estimating the number of unseen species: How many words did Shakespeare know?* Biometrika, 1976.
5. Orlitsky, Suresh, Wu. *Optimal prediction of the number of unseen species*. PNAS, 2016.
6. *UCS: Estimating Unseen Coverage for Improved In-Context Learning*. [arXiv:2604.12015](https://arxiv.org/abs/2604.12015), 2026.

*Corrections are welcome. Chinese version of this post: [中文版](https://bobothebest.github.io/homepage_cn/2026/12/30/unseen-capabilities/).*
