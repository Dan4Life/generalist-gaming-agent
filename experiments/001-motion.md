# 01 · When the wrong thing moves

**17 December 2026 · Local synthetic experiment**

A brightly coloured decoration can attract a click intended for a moving target. Does adding frame-to-frame change help, and what happens when the decoration moves too?

## Method

The input is two 320 × 240 JPEGs drawn from scratch. A hit means that the second click is within 11 pixels of the target circle’s centre. The agent gets the same generic instruction to click in all conditions. A local stand-in records its actions. No Kaggle data or inference server was involved.

The comparison uses identical image pairs for each weight within a condition. At zero, patch selection uses colour saturation and contrast. Positive weights add a motion term. The first run used seed 231 and 120 pairs per condition. A second run used seed 9231 with 240 pairs per condition after choosing 0.6 on the first run.

| Motion weight | Moving circle, static bright clutter | Moving circle, moving distractor | Static circle, moving distractor | Total |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 103 | 103 | 206 / 360 |
| 0.6 | 98 | 77 | 45 | 220 / 360 |
| 1.4 | 120 | 57 | 10 | 187 / 360 |

## Second seed

| Motion weight | Moving circle, static bright clutter | Moving circle, moving distractor | Static circle, moving distractor | Total |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 211 | 211 | 422 / 720 |
| 0.6 | 166 | 167 | 114 | 447 / 720 |
| 1.4 | 240 | 128 | 33 | 401 / 720 |

The middle weight gained 25 hits overall on the second seed. It lost 97 of the stationary-target hits the colour-only rule had achieved. The strongest motion weight found every moving circle against static clutter and missed 207 of 240 static targets with moving clutter.

The aggregate assumes equal frequencies for these three hand-designed settings. The first setting also changes clutter brightness and count, so this comparison cannot isolate those factors. A second seed tests sampling variation within the generator, not generalization to real games.

**Next test.** Keep brightness and clutter count fixed. Compare two-frame motion with a short history, then check whether the observed failure happens in the official practice environments. Record refused actions and recovery time separately from target hits.

Local candidate fingerprint (SHA-256) `bca250812e259f74d72f9779646265c97652120f2f27a9b5b865c9182ab7326e`.
