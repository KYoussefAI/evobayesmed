# EvoBayesMed — Research Notes

This file is the living research log for the project. It records the reasoning behind the project, not only the final implementation.

## How we use this log

Whenever a meaningful question, hypothesis, mathematical derivation, methodological decision, failed idea, experiment, or interpretation appears, it should be recorded here.

The goal is to preserve the full scientific reasoning trail for the final report, presentation, or research paper.

---

## 2026-11-25 — Initial research problem

### Problem
Medical imaging datasets can be strongly imbalanced and may also suffer from data scarcity for rare conditions.

### Key distinction
- **Class imbalance** is a relative frequency problem: one class appears much more often than another.
- **Data scarcity** is an absolute information problem: there may be too few unique observations to characterize a rare class well.

### Why standard BCE can favor the majority class
For binary classification,

[
\mathcal L(\theta)
=
-\frac{1}{N}
\sum_{i=1}^{N}
\left[
y_i\log p_i+
(1-y_i)\log(1-p_i)
\right].
]

Standard BCE weights observations equally, not classes equally. If one class occurs much more often, it contributes more terms to the total loss and can dominate the training objective.

If (N_0) and (N_1) are class counts,

[
\mathcal L
=
\frac{N_0}{N}\mathcal L_0+
\frac{N_1}{N}\mathcal L_1.
]

Thus class frequency implicitly determines each class's contribution to the global loss.

### Consequence
Weighted losses or oversampling can correct the importance imbalance, but they do not create new biological information.

---

## 2026-11-25 — Likelihood and BCE interpretation

### Likelihood
Likelihood measures how compatible a model's predictions are with the data that were actually observed.

For binary labels,

[
L(\theta)=
\prod_{i=1}^{N}
p_i^{y_i}(1-p_i)^{1-y_i}.
]

The model parameters are estimated by maximizing likelihood:

[
\theta^*=\arg\max_\theta L(\theta).
]

### BCE connection
Taking the logarithm turns the likelihood product into a sum. Negating the average log-likelihood yields binary cross-entropy.

Therefore BCE is the **average negative log-probability assigned to the observed outcomes**.

Lower BCE is better; an ideal value approaches zero.

---

## 2026-11-25 — Scarcity as incomplete coverage of the true class distribution

### Statistical view
The real population of images for a class can be thought of as following an unknown distribution:

[
X \mid Y=D \sim p_{\text{true}}(x\mid Y=D).
]

Our observed rare-class images are only a sample from that unknown population distribution.

With very few observations, the sample may fail to represent important disease variations.

### Risks caused by scarcity
1. **Under-learning real structure:** a genuine disease-related pattern appears too rarely and is treated as noise.
2. **Over-learning accidental structure:** scanner artifacts, hospital-specific properties, or other coincidences appear repeatedly in a tiny sample and are mistaken for disease-related patterns.

### Important idea
More representative samples generally make the empirical picture of the class distribution more reliable. High-dimensional image data makes this harder because observations are sparse in a very large input space.

---

## 2026-11-25 — Why raw image space is difficult

A (224\times224) grayscale image contains 50,176 pixel values, so one image can be viewed as a point in a 50,176-dimensional space.

Pixels are **input dimensions/features**, not neural-network parameters.

As dimensionality grows, data becomes increasingly sparse. A small rare-class sample may therefore cover only a tiny fraction of the possible visual variation.

This motivates using learned representations rather than directly modeling the raw pixel distribution.

---

## 2026-11-25 — Embedding-space design

### Proposed representation step

[
z=f_\theta(x)
]

where:
- (x) is the original medical image,
- (f_\theta) is a computer-vision encoder,
- (z) is the learned embedding.

The initial project idea is to model the minority-class distribution in embedding space rather than directly generating full medical images.

### Why
A lower-dimensional learned representation can be computationally easier to model and may preserve medically meaningful visual structure while discarding irrelevant pixel-level variation.

---

## 2026-11-25 — Critical question: what if the encoder loses the rare-class signal?

### Question
If a rare class contains a subtle but important visual pattern, what happens if the pretrained encoder treats that pattern as noise or fails to encode it?

### Reasoning
The generative model only sees the embedding (z), not the original image (x).

If

[
f_\theta(x_{\text{rare}}) \approx f_\theta(x_{\text{normal}})
]

despite a clinically meaningful difference in the original images, then the useful information may already have been lost.

A Bayesian Flow Network operating on those embeddings cannot recover information that the encoder discarded.

### Consequence for the project
The project must include a **representation-validation stage before generative augmentation**.

### Revised project logic
1. Learn or select a medically useful image representation.
2. Validate that rare-class information is present in the embedding space.
3. Only then model the sparse minority distribution with a generative method.
4. Optimize how synthetic minority representations are used.

### Important boundary condition
If the embedding is already perfectly separable, generative augmentation may add little. If the embedding contains no rare-class signal, generative augmentation cannot rescue it.

The interesting regime is where the rare class is **meaningfully represented but sparsely covered**.

---

## 2026-11-25 — How to validate representation quality

Before training a Bayesian Flow Network, evaluate whether the embedding space contains usable rare-class structure.

Candidate checks:
- Freeze the encoder and extract embeddings.
- Train a simple linear probe such as logistic regression.
- Measure minority-class performance separately.
- Compare within-class and between-class distances.
- Visualize the latent space when useful.
- Check whether rare-class examples form meaningful but sparse structure.

### Current open question
How can transfer learning and self-supervised learning produce a useful medical-image representation when labeled rare-class examples are scarce?


---

## 2026-11-25 — Why a metaheuristic might be needed after BFN augmentation

### Question
If the BFN can already generate useful minority-class embeddings, what problem remains for a metaheuristic to solve?

### Key distinction
The BFN solves a **generation problem**: it produces candidate synthetic minority embeddings.

It does not automatically solve the **augmentation-policy problem**: deciding how synthetic data should be used during classifier training.

Possible decisions include:
- how many synthetic samples to add for each rare class,
- whether different rare classes should receive different augmentation ratios,
- which generated samples should be kept or rejected,
- how strongly synthetic examples should be weighted relative to real examples.

### Why this can become an optimization problem
Too little synthetic augmentation may not help enough. Too much may make training dominated by artificial data or damage performance on common classes.

Thus we may have conflicting objectives such as:
- maximize rare-class performance,
- preserve common-class performance,
- minimize dependence on synthetic data.

### Important methodological caution
If the only decision variable is a single augmentation ratio, a simple grid search is likely sufficient and a metaheuristic would be unnecessary.

A method such as NSGA-II becomes scientifically justified only if the augmentation policy is genuinely multi-dimensional and multi-objective, for example a vector of class-specific augmentation ratios and/or synthetic-sample selection rules.

### Role of NSGA-II
NSGA-II would not improve the BFN itself. It would search over candidate augmentation policies and retain Pareto-optimal trade-offs between competing objectives.



---

## 2026-11-25 — Clarifying what “classes” means in the project

### Question
When discussing several rare classes, do these correspond to the predefined outcome labels in the medical dataset?

### Answer
Yes. The classes/labels are the clinical categories defined by the dataset, such as normal/no finding and different pathologies.

However, medical chest X-ray datasets are often **multi-label**, not strictly multiclass. A single image may contain several findings simultaneously.

So instead of representing the target as one category such as

[
y \in \{0,1,2,3\},
]

the target may be a binary vector:

[
\mathbf y=(y_1,y_2,\ldots,y_K), \qquad y_k\in\{0,1\}.
]

For example,

[
\mathbf y=(0,1,0,1)
]

can mean that two different pathologies are present in the same image.

### Consequence for augmentation
When we later speak about class-specific synthetic augmentation ratios, we mean augmentation targeted at particular clinical labels/pathologies. Multi-label co-occurrence must be handled carefully because synthetic representations for one label may also contain information associated with other simultaneous conditions.


---

## 2026-11-25 — Multiclass versus multi-label target encoding

### Clarification
In a **multiclass** problem, an observation belongs to exactly one class. A one-hot target could look like

[
(0,1,0,0),
]

so if one class is active, all others are zero.

In a **multi-label** problem, several conditions may be present simultaneously. A target can therefore look like

[
(1,0,1,1),
]

with multiple active labels for the same image.

If the dataset contains an explicit **normal / no finding** label, then by definition an image marked normal should usually not simultaneously have pathology labels active. The exact convention must be verified from the dataset documentation.


---

## 2026-11-25 — Reconsidering the metaheuristic: ANA / MOANA

### Research question
NSGA-II is a well-established generic multi-objective optimizer. Could a less conventional swarm-intelligence method provide a more interesting optimization component for the project?

### Finding
The original **Ant Nesting Algorithm (ANA)** is a continuous, single-objective swarm optimizer inspired by Leptothorax ants depositing material while constructing a nest. Its search updates use current/previous solutions and fitness values through a deposition-weight mechanism based on Pythagorean-distance relationships.

A later extension, **Multi-Objective Ant Nesting Algorithm (MOANA)**, adapts ANA to multi-objective optimization using a non-dominated-solution archive, hypercube-grid guidance, adaptive deposition weights, and polynomial mutation.

### Methodological implication
Because the EvoBayesMed augmentation-policy problem may involve competing objectives (for example improving rare-label performance while preserving common-label performance), **MOANA is a more direct candidate than the original ANA**.

No optimizer has been selected yet. NSGA-II should remain a baseline if MOANA is adopted, so any benefit from the newer optimizer can be demonstrated rather than assumed.


---

## 2026-11-25 — Insight from Edge-Memory ANA: use problem-aware memory, not generic movement

### Source reviewed
The Edge-Memory ANA report adapts the continuous ANA algorithm to the discrete TSP by preserving ANA's high-level search logic while replacing continuous movement with operators that respect permutation structure.

Its central idea is an **edge memory**: good city-to-city connections observed in strong tours are remembered and later used to guide candidate generation. The report's experimental progression suggests that adding this problem-specific memory improved robustness on the retained TSP benchmark, although the report explicitly does not claim superiority over specialized TSP solvers.

### Relevance to EvoBayesMed
The transferable idea is not to copy TSP edge memory literally. It is to design a **problem-aware memory mechanism** for the augmentation-policy search.

Candidate analogues include:
- memory over useful class-specific augmentation ranges;
- memory over combinations of augmentation decisions that repeatedly appear in strong policies;
- potentially, memory over interactions between co-occurring medical labels if the multi-label structure proves important.

### Methodological implication
If an ANA/MOANA variant is used, we should consider whether the search can exploit structure learned from previously successful augmentation policies rather than treating every candidate policy as an unrelated vector.

No memory mechanism is selected yet; it must be justified by the actual structure observed in the medical optimization problem.


---

## 2026-11-25 — Why rare-class augmentation can affect common-class performance

### Question
If common-class data is unchanged, why can changing the amount of synthetic rare-class data affect performance on common classes?

### Reasoning
The classifier uses shared parameters across all labels/classes. Adding synthetic rare-class samples changes the training distribution and therefore changes the gradients seen during optimization.

As a result, the learned representation and/or decision boundaries can move even though the common-class observations themselves are unchanged.

In a multi-label setting, this effect can be stronger because labels may co-occur and share features. Improving sensitivity to one pathology can alter predictions for other labels.

### Methodological implication
Synthetic augmentation should be evaluated on the whole validation set, not only on the augmented rare labels. The optimization objective should therefore consider both rare-label gains and possible degradation elsewhere.


---

## 2026-11-25 — Dominated solutions can still be useful for exploration

### Research question
If a candidate augmentation policy is currently dominated by another policy, should it be discarded entirely? It may lie closer in decision space to a better region of the optimization landscape and could help escape local optima.

### Key distinction
The **Pareto archive** and the **search population** serve different purposes.

- The archive stores currently non-dominated solutions as the best known trade-offs.
- The working population can still contain dominated search agents that explore other regions of the decision space.

A dominated policy may therefore be valuable as a stepping stone toward a globally Pareto-optimal region even if its current validation scores are worse.

### Methodological implication
The optimizer should preserve sufficient exploration through population diversity, mutation, random movement, sparse-region guidance, or similar mechanisms. We should not equate 'dominated' with 'useless for search'.


---

## 2026-11-25 — ANA/MOANA movement and deposition weight

For a candidate policy (X_i), ANA-style movement can be written conceptually as

[
Delta X_i = dw,(X_{	ext{guide}}-X_i), qquad
X_i^{	ext{new}}=X_i+Delta X_i.
]

The vector (X_{	ext{guide}}-X_i) gives the direction from the current augmentation policy toward a promising policy. The deposition weight (dw) controls the magnitude and, through its sign, the direction of the movement.

In ANA, (dw) is adaptive rather than fixed. It depends on a random factor and on the ratio between the ant's current and previous tendency relative to a good solution. MOANA extends this idea to multi-objective optimization.

### Relevance to EvoBayesMed
If ANA/MOANA is used for augmentation-policy search, an ant's position will encode a full class-specific synthetic augmentation policy. The adaptive movement mechanism therefore changes several augmentation decisions together while retaining exploration through stochastic movement and mutation.


---

## 2026-11-25 — Experimental split and leakage prevention

### Core rule
Patient-level data splitting must happen before any model fitting, representation adaptation, BFN training, or synthetic augmentation.

### Proposed roles
- **Training set:** used to train/adapt the encoder, fit the classifier, train the BFN, and generate synthetic embeddings.
- **Validation set:** real patients only; used to compare augmentation policies and guide the metaheuristic.
- **Test set:** real unseen patients only; never used for policy search or model selection, and evaluated only after the final method is fixed.

### Why this matters
If validation/test patients influence the BFN, encoder adaptation, augmentation policy, or synthetic generation process, performance estimates become optimistic because information from evaluation patients has leaked into training.

### Consequence
Synthetic samples must be derived only from training data. Final claims must be based on performance on untouched real patients.


---

## 2026-11-25 — Baselines and ablations needed to validate the contribution

### Core research principle
A strong final score is not enough to justify EvoBayesMed. The method must be compared against simpler alternatives so that the contribution of each component can be isolated.

### Proposed comparison ladder
1. **Base classifier / transfer-learning baseline** with no special imbalance treatment.
2. **Weighted loss** to address class-frequency imbalance without creating new data.
3. **Conventional oversampling** of rare training samples.
4. **Feature-space SMOTE or another simple synthetic baseline**.
5. **BFN augmentation with a fixed/manual augmentation policy**.
6. **BFN augmentation with optimized policy search using MOANA or the selected optimizer**.

### Scientific questions answered
- Does synthetic generative augmentation outperform simpler imbalance methods?
- Does BFN add value beyond conventional feature-space synthesis?
- Does optimizing the augmentation policy improve over a fixed augmentation ratio?
- Is the additional complexity justified by performance on real unseen patients?

### Ablation logic
The contribution of the optimizer should be measured by comparing the same BFN pipeline with and without optimized augmentation. The contribution of the BFN should be measured by comparing it with simpler augmentation methods while keeping the downstream classifier and data split as consistent as possible.


---

## 2026-11-25 — Evaluation metrics for imbalanced multi-label medical classification

### Metric principle
Overall accuracy should not be the primary metric because severe class imbalance can produce high accuracy even when rare pathologies are detected poorly.

### Evaluation strategy
Performance should be reported per clinical label and then summarized across labels, with particular attention to rare/tail labels.

Candidate primary metrics include:
- per-label average precision (AP) and macro-average precision across rare labels;
- recall/sensitivity for clinically important rare labels;
- F1 where a thresholded operating point is needed;
- common/head-label performance to detect degradation caused by synthetic augmentation.

AUROC may be reported as a supplementary metric, but it should not replace precision-recall-oriented metrics in heavily imbalanced settings.

### Scientific requirement
Every baseline and EvoBayesMed variant must be evaluated using the same metrics on the same real validation/test patients.


---

## 2026-11-25 — Proposed optimization objectives for synthetic augmentation

### Primary optimizer objectives
For a candidate augmentation policy \(\mathbf r\), use threshold-free precision-recall metrics on real validation patients:

\[
J_{\text{tail}}(\mathbf r)
=
\frac{1}{|T|}
\sum_{k\in T}
AP_k(\mathbf r)
\]

where \(T\) is the set of rare/tail labels, and

\[
J_{\text{head}}(\mathbf r)
=
\frac{1}{|H|}
\sum_{k\in H}
AP_k(\mathbf r)
\]

where \(H\) is the set of common/head labels.

The optimizer should maximize both objectives. This directly expresses the project goal: improve rare-label recognition without sacrificing common-label performance.

### Optional third objective
If useful after dataset exploration, add a parsimony objective such as minimizing the total amount of synthetic data:

\[
J_{\text{budget}}(\mathbf r)=\sum_k r_k.
\]

This would favor augmentation policies that achieve similar predictive performance with less synthetic dependence.

### Final evaluation
Use macro mean Average Precision (mAP / macro-AUPRC) as the primary overall metric, with tail-label mAP as a key subgroup endpoint. Report per-label AP, recall/sensitivity, F1 at chosen operating thresholds, and common/head performance as secondary analyses.

The exact definition of tail/head label groups should be determined from the observed training-label frequency distribution or the adopted dataset's established protocol, rather than fixed in advance.


---

## 2026-11-26 — NIH ChestX-ray14 dataset audit

Initial inspection of the official metadata gives:

- 112,120 images from 30,805 unique patients.
- 14 pathology labels plus `No Finding`.
- 20,796 images have more than one pathology label; the maximum observed label count on one image is 9.
- View positions: 67,310 PA and 44,810 AP images.
- Official split lists contain 86,524 train/validation images and 25,596 test images.
- The official split is patient-disjoint: 28,008 patients in train/validation and 2,797 in test, with no patient overlap.

Observed pathology image counts:

| Label | Images |
|---|---:|
| Infiltration | 19,894 |
| Effusion | 13,317 |
| Atelectasis | 11,559 |
| Nodule | 6,331 |
| Mass | 5,782 |
| Pneumothorax | 5,302 |
| Consolidation | 4,667 |
| Pleural_Thickening | 3,385 |
| Cardiomegaly | 2,776 |
| Emphysema | 2,516 |
| Edema | 2,303 |
| Fibrosis | 1,686 |
| Pneumonia | 1,431 |
| Hernia | 227 |

`No Finding` appears in 60,361 images.

This confirms a pronounced long-tail distribution. The exact head/medium/tail grouping should still be defined from the training split rather than from full-dataset counts, to avoid using test-set information in experimental design.
