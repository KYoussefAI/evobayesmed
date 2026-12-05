# EvoBayesMed

EvoBayesMed is a student research project about a problem I kept coming back to while learning medical computer vision:

**what do we actually do when some diseases are represented by very few examples?**

At first this looked like a normal class-imbalance problem. Weighted BCE, oversampling, class weights, etc. can make the model care more about rare labels.

But that only fixes part of the problem.

If a pathology has very few real examples, giving those examples more weight does not suddenly give us more information about what that pathology can look like. The model may simply not have seen enough variation to know which patterns are real and which ones are accidental.

That is the main idea behind this project.

---

## The direction I want to test

The project currently revolves around this pipeline:

[
	ext{X-ray}
ightarrow
	ext{encoder}
ightarrow
	ext{embedding}
ightarrow
	ext{synthetic rare-class embeddings}
ightarrow
	ext{classifier}
]

Instead of trying to generate complete X-ray images, I want to first work in **embedding space**.

The idea is that a good vision encoder should compress the image into a representation that keeps the important medical information while removing a lot of unnecessary pixel-level complexity.

Then I want to test whether a **Bayesian Flow Network (BFN)** can learn the distribution of rare-class embeddings well enough to generate useful additional examples.

But there is an obvious problem with this idea:

> What if the encoder never captured what makes the rare class special in the first place?

If the rare-class signal is already lost in the embedding, generating more embeddings will not fix anything.

So before using BFN, one of the first things I want to test is whether the rare diseases are actually represented meaningfully in the embedding space.

---

## Another question that came up

Even if the BFN works, there is another problem:

**how many synthetic examples should we add?**

And more importantly, if there are several rare diseases, why should they all receive the same amount?

Maybe one label needs only a small amount of augmentation.

Maybe another needs much more.

Maybe adding too much synthetic data for one label improves that rare label but changes the classifier enough to hurt common labels.

So I started thinking of the augmentation itself as an optimization problem.

A possible policy could look like:

[
mathbf r=(r_1,r_2,ldots,r_K)
]

where each (r_k) controls how much synthetic data is used for a particular rare label.

The goal would not simply be:

> maximize rare-class performance.

It would be closer to:

> improve the rare labels as much as possible **without destroying performance elsewhere**.

That is why I became interested in multi-objective optimization and Pareto-style search.

I have been looking at **MOANA (Multi-Objective Ant Nesting Algorithm)** as one possible optimizer, partly because I had already worked with ANA before. I do not know yet whether MOANA will actually be the best choice. If something simpler such as NSGA-II, grid search, or another method does the job better, then that is what the experiments should show.

---

## Questions I want the project to answer

These are the questions that currently matter most to me:

- Do rare pathologies form useful structure in the learned embedding space, or are some of them already being lost by the encoder?
- Can a BFN generate minority embeddings that add useful variation instead of just reproducing what is already there?
- Does synthetic augmentation actually improve performance on **real unseen patients**?
- Should different rare labels receive different amounts of synthetic data?
- At what point does adding more synthetic data start hurting the rest of the classifier?
- Is an optimization algorithm really necessary, or would a much simpler strategy work just as well?
- If an optimizer is useful, can information from previously good augmentation policies be reused instead of treating every candidate as completely new?

I do not want to assume the answer to any of these before testing them.

---

## How I plan to test it

The project will not jump directly to BFN + optimization.

I want to build the experiments in layers so I can see what each part actually contributes.

The comparison will start from simple approaches:

1. normal multi-label classifier,
2. weighted BCE,
3. oversampling,
4. simple synthetic methods such as feature-space SMOTE,
5. BFN augmentation with a fixed amount of synthetic data,
6. BFN augmentation with an optimized class-specific policy.

If the complicated method does not beat the simpler ones, then the complexity is not justified.

---

## Evaluation

Because this is a highly imbalanced multi-label problem, plain accuracy can be very misleading.

I plan to use **Average Precision (AP)** for each pathology and **mAP** across groups of labels as important evaluation metrics.

F1, precision, recall/sensitivity and AUROC will still be useful, especially once an operating threshold is chosen.

Another thing I want to watch carefully is the trade-off between rare and common labels. Improving the rarest diseases is not enough if the model becomes much worse everywhere else.

---

## Dataset

The current dataset is **NIH ChestX-ray14**.

It contains:

- 112,120 frontal chest X-rays,
- 30,805 patients,
- 14 pathology labels,
- multi-label cases,
- a very strong class imbalance.

For example, the full metadata contains roughly:

- 19,894 images labelled Infiltration,
- 13,317 Effusion,
- 11,559 Atelectasis,
- 1,431 Pneumonia,
- only 227 Hernia.

That difference is exactly why I chose this dataset for the project.

The NIH labels were extracted from radiology reports using NLP, so the labels are not perfect. That is also something I need to keep in mind when interpreting results.

---

## Experimental rule I do not want to break

The same patient must never appear in more than one split.

All training, representation learning, BFN training and synthetic generation must use training patients only.

Validation should use real patients to decide which choices are working.

The test set stays untouched until the final method is fixed.

Synthetic samples are for training, not for making the final evaluation look better.

---

## Where the project is now

The theory and the main questions are clear enough to start experimenting.

The current order is:

[
	ext{dataset audit}
ightarrow
	ext{train/validation split}
ightarrow
	ext{label analysis}
ightarrow
	ext{baseline model}
ightarrow
	ext{embedding analysis}
ightarrow
	ext{BFN experiments}
ightarrow
	ext{augmentation optimization}
]

The point of EvoBayesMed is not to force BFN, ANA, MOANA or any other method into one complicated pipeline.

The point is to keep asking:

**what is the actual problem here, what information are we missing, and does this next method really solve it?**
