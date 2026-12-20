# December 2026 — multi-seed pilot

NIH ChestX-ray14, 256 × 256 images, 2,000 training / 160 tuning / 100 calibration / 200 assessment images. Patient-disjoint splits; official test pixels not loaded. Assessment follows the prior pilot design. 12 trained architectures, seeds 42–46, eight epochs, batch size 8, 32 predictive samples. Synthetic Gaussian, heteroscedastic, impulse and block corruption; 45% masking severity held out of training.

## Ordinary denoising

Mean across five seeds and four ordinary noise conditions. MSE and edge MSE are multiplied by 1000.

| Model | MSE | Edge MSE | SSIM | PSNR (dB) |
|---|---:|---:|---:|---:|
| Residual | 0.543 | 2.904 | .8780 | 33.14 |
| Linear | 0.494 | 2.343 | .8855 | 33.68 |
| Fuzzy | 0.506 | 2.237 | .8784 | 33.63 |
| U-Net | 0.850 | 7.313 | .8565 | 31.02 |
| Global DAE | 6.411 | 33.994 | .7000 | 22.55 |
| Spatial DAE | 1.213 | 10.156 | .8313 | 29.56 |
| Spatial VAE | 1.940 | 14.873 | .7899 | 27.67 |
| Gaussian U-Net | 1.011 | 7.908 | .8556 | 30.23 |
| Conditional flow | 0.844 | 7.242 | .8585 | 31.05 |
| Hybrid linear | 0.442 | 2.377 | .8943 | 34.32 |
| Hybrid fuzzy | 0.446 | 2.337 | .8950 | 34.25 |
| Hybrid Gaussian | 0.576 | 2.688 | .8745 | 32.84 |

Fuzzy vs linear: edge MSE improved by 4.5% on average, winning four of five seeds, but global MSE worsened by 2.4%. Paired seed differences (fuzzy minus linear edge MSE): -0.000165273, -0.000098476, +0.000120654, -0.000058010, -0.000326448. Mean -0.000105510; approximate paired t 95% CI [-0.00030749, 0.00009647]. Not conclusive across training seeds.

## Missing-region MSE

| Model | 20% mask | 45% mask |
|---|---:|---:|
| Global DAE | .009750 | .024470 |
| Hybrid linear | .012656 | .018159 |
| Hybrid fuzzy | .014814 | .020535 |
| Hybrid Gaussian | .016298 | .024497 |
| Bayes oracle | .021864 | .024967 |
| U-Net | .017188 | .030475 |
| Conditional flow | .028114 | .034583 |
| Spatial VAE | .036997 | .039947 |
| Linear | .028438 | .066283 |
| Fuzzy | .028995 | .068500 |

Hybrid linear reduced missing-region MSE by 72.6% relative to linear at 45% masking. This is an unseen severity, not a new corruption family.

## Predictive uncertainty

Ordinary noise, nominal 90% intervals.

| Model | Raw coverage | Calibrated coverage | Edge coverage after calibration | CRPS |
|---|---:|---:|---:|---:|
| Conditional flow | 90.35% | 90.92% | 76.88% | .01449 |
| Gaussian U-Net | 86.42% | 90.26% | 76.04% | .01556 |
| Hybrid Gaussian | 84.90% | 90.06% | 70.41% | .01253 |
| Spatial VAE | 39.95% | 90.01% | 53.95% | .02296 |

The hybrid Gaussian has the lowest CRPS among these learned probabilistic models. Global calibration hides edge undercoverage. Edges are gradient-defined, not annotated lesions.

## Conclusion

- Fuzzy weighting is promising for edges but not consistently superior.
- Local/global hybrid reconstruction helps severe masking.
- The VAE and conditional flow do not consistently beat simpler alternatives under this training budget.
- Classical methods remain useful; median filtering is particularly competitive for impulse noise.
- Synthetic corruption is not real acquisition noise. Only two training images carry the Hernia label; pathology preservation and rare-class augmentation are not established.
- The conditional normalizing flow is not a Bayesian Flow Network. MOANA was not implemented and hyperparameter search was disabled.
- Next: isolate fuzzy gating from weighting, investigate edge-specific calibration, train longer, and evaluate pathology preservation before augmentation.

These are rounded summaries of the December 16 pilot export, not a new run or a clinical validation.
