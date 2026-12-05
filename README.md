# EvoBayesMed

**EvoBayesMed** is a research-oriented project on **long-tailed medical image classification**, built around a question that is simple to state but difficult to solve well:

> If a rare pathology is represented by only a small fraction of the available data, how can we make the information contained in those few examples more useful without simply duplicating them or overwhelming the classifier with synthetic data?

The project uses the NIH ChestX-ray14 dataset as its main experimental setting. The dataset is large overall, but its pathology frequencies are strongly imbalanced: some findings appear in tens of thousands of images, while others appear only a few hundred times. That makes it a useful setting for studying the difference between **class imbalance** and **true information scarcity**.

The central idea is not to treat synthetic augmentation as a simple "generate more minority samples" problem. Instead, EvoBayesMed asks two separate questions:

1. **Can we model the rare-class distribution well enough to generate useful new representations?**
2. **If we can, how much synthetic information should each rare class actually receive?**

That separation leads to the working architecture of the project:

[
	ext{X-ray}
ightarrow
	ext{medical image encoder}
ightarrow
	ext{embedding space}
ightarrow
	ext{generative minority modeling}
ightarrow
	ext{optimized augmentation policy}
ightarrow
	ext{multi-label classifier}
]

The current generative candidate is a **Bayesian Flow Network (BFN)** operating in embedding space, while the augmentation-policy search is being studied as a **multi-objective optimization problem**, with MOANA/ANA-inspired methods and standard optimizers such as NSGA-II considered as candidates and baselines.

---

## Why this problem is interesting

A common response to class imbalance is to change how strongly examples contribute to the loss, oversample minority examples, or generate additional data.

Those approaches address different problems.

If a disease is rare because it appears only a few hundred times, increasing its loss weight can tell the model:

> "Pay more attention to these examples."

But it does not tell the model anything about disease variations that were never observed.

Likewise, duplicating an image more often does not create new biological information.

This project is therefore built around the distinction:

[
	ext{imbalance} 
eq 	ext{scarcity}
]

Class imbalance is about **relative frequency**.  
Scarcity is about **insufficient coverage of the underlying class distribution**.

A rare pathology may contain real visual structure, but a small sample can make that structure look accidental. Conversely, spurious scanner, acquisition, or patient-specific patterns can appear important simply because there are too few observations to disprove them.

The question is therefore not merely whether the minority class can be upweighted. It is whether its observed representation can be made **more informative and better covered**.

---

## Why work in embedding space?

Directly modeling the raw X-ray distribution is difficult. A medical image contains a very large number of pixel dimensions, while the number of examples for the rarest pathologies may be tiny by comparison.

The project instead begins with a learned representation:

[
z = f_	heta(x)
]

where:

- (x) is an X-ray,
- (f_	heta) is a computer-vision encoder,
- (z) is a lower-dimensional embedding.

The working hypothesis is that a medically meaningful encoder can compress the image into a space where disease-related structure is easier to model than in raw pixel space.

However, this immediately raises an important failure case:

> **What if the encoder never preserved the rare-class signal in the first place?**

A generative model cannot reconstruct information that has already been discarded by the representation.

For that reason, EvoBayesMed does **not** jump directly from X-rays to synthetic augmentation. A representation-validation stage comes first.

The project must establish that rare pathologies are meaningfully represented in the embedding space before attempting to model or augment them.

---

## Core research questions

The project is being driven by questions rather than by a fixed pipeline that is assumed to work.

### 1. Is the rare-class signal actually present in the learned representation?

A pretrained or fine-tuned encoder may work well for common findings while treating subtle rare pathology features as noise.

Before any generative augmentation, the representation should therefore be tested with simple probes, distance analysis, and downstream rare-label performance.

The interesting regime is not:

- a perfectly separable embedding space, where generation may add little;
- nor an embedding space where the rare-class signal is absent, where generation cannot rescue it.

The interesting regime is:

[
	ext{meaningful rare-class structure}
+
	ext{sparse coverage}
]

### 2. Can a generative model improve coverage rather than merely imitate the few observed samples?

The current direction is to investigate Bayesian Flow Networks in latent/embedding space.

The goal is not to generate visually impressive X-rays. The goal is more specific:

> Can a generative model learn a useful approximation of the minority representation distribution and produce synthetic embeddings that improve generalization on real unseen patients?

This makes the synthetic data useful only if it improves performance on **real validation and test data**.

Synthetic realism by itself is not the objective.

### 3. How much synthetic data should each rare pathology receive?

If several labels are rare, there is no reason to assume they should all receive the same augmentation ratio.

A candidate augmentation policy can be written as

[
mathbf r = (r_1, r_2, ldots, r_K)
]

where (r_k) controls the amount of synthetic augmentation used for pathology (k).

Different labels may require different amounts because they differ in:

- prevalence,
- visual variability,
- overlap with other pathologies,
- representation quality,
- synthetic-generation quality,
- sensitivity to over-augmentation.

This turns augmentation into a **policy search problem**, not just a generation problem.

### 4. Can helping rare labels hurt the rest of the model?

Yes, and this is one of the central design constraints.

Even if common-class examples themselves are unchanged, adding large amounts of rare synthetic data changes the training distribution and therefore changes the gradients seen by the shared network.

In a multi-label problem, labels also co-occur and share features.

So an augmentation policy that greatly improves one rare pathology may degrade other labels.

The project therefore treats augmentation as a **multi-objective problem**:

[
max_{mathbf r}
left(
J_{	ext{tail}}(mathbf r),
J_{	ext{head}}(mathbf r)
ight)
]

where the objectives measure performance on rare/tail labels and common/head labels.

The aim is not to maximize one rare label at any cost, but to discover useful trade-offs.

---

## Why multi-objective metaheuristics?

If there were only one augmentation ratio to tune, a grid search would probably be enough.

A metaheuristic becomes interesting only when the search space is genuinely structured and multi-dimensional.

For example, an augmentation policy may involve several class-specific decisions simultaneously:

[
(r_1,r_2,ldots,r_K)
]

with conflicting objectives.

This motivates exploring multi-objective optimizers.

A current candidate is **MOANA**, the multi-objective extension of the Ant Nesting Algorithm. NSGA-II remains an important baseline because any benefit from a less conventional optimizer should be demonstrated rather than assumed.

A further research idea comes from previous work on **Edge-Memory ANA**.

The transferable insight is not to copy TSP edge memory into medical imaging. It is to ask:

> **What are the reusable building blocks of a good augmentation policy?**

Possible forms of problem-aware memory include:

- useful augmentation ranges for particular labels,
- combinations of class-specific augmentation decisions that repeatedly appear in strong policies,
- interactions between co-occurring pathologies.

This is currently an open direction, not a fixed component of the final method.

---

## Evaluation philosophy

The project is designed so that every additional layer has to justify itself experimentally.

A strong final score alone is not enough.

The comparison ladder will include simpler alternatives such as:

1. standard transfer-learning classifier,
2. weighted BCE,
3. conventional oversampling,
4. feature-space SMOTE or another simple synthetic baseline,
5. generative augmentation with a fixed policy,
6. generative augmentation with an optimized policy.

This allows the experiments to answer separate questions:

- Does imbalance treatment help at all?
- Does synthetic augmentation help beyond reweighting or duplication?
- Does the chosen generative method add value beyond simple feature-space synthesis?
- Does optimizing the augmentation policy improve over choosing a fixed ratio manually?
- Is the added complexity actually justified?

The project should be able to fail these tests honestly. If a simpler baseline performs as well as the proposed method, that is an important result.

---

## Metrics

Because the task is highly imbalanced and multi-label, overall accuracy is not a useful primary metric.

The main evaluation will focus on **Average Precision (AP)** per pathology and macro-averaged AP across selected label groups.

For a candidate augmentation policy (mathbf r):

[
J_{	ext{tail}}(mathbf r)
=
rac{1}{|T|}
sum_{k in T}
AP_k(mathbf r)
]

and

[
J_{	ext{head}}(mathbf r)
=
rac{1}{|H|}
sum_{k in H}
AP_k(mathbf r)
]

where (T) and (H) represent tail and head label sets.

F1, recall/sensitivity, and AUROC will be reported as complementary metrics rather than replacing the precision-recall view.

The exact head/medium/tail grouping will be determined from the **training data**, rather than fixed in advance using the test distribution.

---

## Experimental discipline

Medical datasets make leakage particularly dangerous.

The project therefore follows one strict rule:

> **The same patient must never appear in more than one experimental split.**

The NIH ChestX-ray14 official development/test split is patient-disjoint. The development set will be further separated into training and validation patients.

The intended roles are:

- **Training:** encoder adaptation, classifier training, generative modeling, synthetic-data generation.
- **Validation:** model selection and augmentation-policy optimization using real patients only.
- **Test:** final evaluation on untouched real patients.

No synthetic samples are used for final evaluation.

---

## Dataset

The current dataset is **NIH ChestX-ray14**:

- 112,120 frontal chest X-ray images,
- 30,805 patients,
- 14 pathology labels,
- multi-label observations,
- strong long-tail class distribution.

An initial audit shows a large frequency gap between common and rare pathologies. For example, **Infiltration** appears in roughly 19.9k images, while **Hernia** appears in only 227.

The labels were mined from radiology reports using NLP, so label noise is also part of the experimental reality and must be acknowledged when interpreting results.

The raw dataset is intentionally excluded from Git.

---

## Current project stage

The project is currently at the transition from **research design** to **empirical dataset analysis**.

The immediate sequence is:

[
	ext{dataset audit}
ightarrow
	ext{patient-level train/validation split}
ightarrow
	ext{label and co-occurrence analysis}
ightarrow
	ext{baseline classifier}
ightarrow
	ext{embedding validation}
ightarrow
	ext{generative augmentation}
ightarrow
	ext{augmentation-policy optimization}
]

The objective is not to force every proposed component into the final system.

Each component remains only if the experiments show that it solves a real problem that the simpler alternatives do not.

---

## Research character

EvoBayesMed is intentionally exploratory.

The project began from a simple observation—rare medical classes are often treated as a weighting problem—and evolved into a broader question:

> **Can we make scarce medical data more informative, and can we learn when synthetic information is actually beneficial rather than blindly adding more of it?**

That question connects representation learning, generative modeling, long-tailed medical computer vision, stochastic optimization, and multi-objective search.

The final method will be determined by the evidence produced during the experiments, not by the desire to preserve a pre-selected architecture.
