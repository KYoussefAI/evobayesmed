# EvoBayesMed

A personal master's research project exploring fuzzy logic, probabilistic learning and medical image reconstruction.

## How it started

I originally wanted to work on rare diseases in chest X-rays. Oversampling gives a model more examples of a class, but repeating the same images does not give it new information.

My idea was to learn the distribution of rare-disease embeddings with a Bayesian Flow Network and then optimize how much synthetic data to add for each class, possibly using MOANA.

When I discussed this with my teacher, he pointed out the hardest part: how do we learn a distribution when we barely have enough examples of it?

We also discussed fuzzy membership, convolutional autoencoders, VAEs and modelling noise with probability distributions instead of fixed values. I decided to explore these ideas first through image reconstruction.

## What I tested

I used NIH Chest-Xray14 and a subset of 2,000 training images, with separate tuning, calibration and assessment patients. The official test set remains untouched.

I compared 12 neural architectures across five training seeds (60 training runs), alongside classical filters and an analytical Bayesian baseline. I tested Gaussian noise, intensity-dependent noise, impulse noise and missing image regions.

## What I found

| Idea I wanted to test | What happened |
|---|---|
| Give important image structures more weight using fuzzy membership | Edge MSE improved by 4.5% over linear weighting, but global MSE got slightly worse. Fuzzy won four out of five seeds. |
| Combine local CNN features with a global autoencoder | The linear hybrid reduced missing-region MSE by 72.6% compared with the linear CNN when 45% of the image was masked. |
| Predict a Gaussian distribution instead of a fixed pixel value | The Gaussian hybrid gave the best CRPS among the learned probabilistic models. |
| Learn a latent distribution with a VAE | Reconstruction was worse than the deterministic spatial autoencoder, and raw uncertainty was poorly calibrated. |
| Learn a more flexible distribution with a conditional normalizing flow | Good average raw coverage, but it did not beat the simpler models on reconstruction. |

One result I found particularly interesting: even after calibrating the predictive intervals to around 90% coverage overall, coverage around image edges was only around 54–77%, depending on the model.

[Full pilot results and statistical comparisons](results/multiseed-pilot.md)

## Conclusion

I expected fuzzy weighting and more flexible probabilistic models to help, but the results were more mixed than that. The hybrid architecture worked well for missing information, while fuzzy weighting showed a possible advantage for edges rather than the entire image.

What I want to investigate next is whether structural membership can help the model estimate uncertainty in the right places.

This is a completed pilot, not a clinical validation. The noise is synthetic, the training budget is small, and I haven't established that rare pathologies are preserved. The original BFN augmentation and MOANA ideas are still research directions, not completed experiments.

[Earlier research notes](notes.md)
