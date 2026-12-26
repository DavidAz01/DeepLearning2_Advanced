# Part II · Which parts of a teacher’s prediction should a student learn?

Teaching notes for 20 minutes after the break. Allow 45 minutes for Part I and 15 for the project proposal, giving 80 teaching minutes plus the ten-minute break. Rehearse Part I first. If it runs long, move slides 19, 28 and 31 to backup and retain their conclusions.

## 1 · Two students with the same accuracy (2 min)

Return to slide 10. Treat its two rows as a teacher and a student for **one** cat image. All probabilities below use the same temperature.

| Model | Cat | Dog | Car |
|---|---:|---:|---:|
| Teacher | .65 | .33 | .02 |
| Student | .65 | .05 | .30 |

Ask the class to vote. Is the hard loss zero? Is the distillation loss zero?

Both predict cat. The student’s hard cross-entropy at T = 1 is −ln(.65) ≈ .431 if these are unsoftened probabilities. The binary predictions for cat versus everything else agree perfectly. Yet the teacher regards dog as the plausible alternative and the student prefers car. We can measure that disagreement separately.

## 2 · Split the KL divergence on the board (4 min)

Let p be the teacher distribution, q the student distribution, and y the ground-truth class. Define a = pᵧ and b = qᵧ. For every other class i define rᵢ = pᵢ/(1−a) and sᵢ = qᵢ/(1−b). These are distributions conditional on excluding y.

Substitute pᵢ = (1−a)rᵢ and qᵢ = (1−b)sᵢ into the non-target terms. Split the logarithm of the product and use Σrᵢ = 1.

$$
\begin{aligned}
D_{KL}(p\|q)
&= a\log\frac{a}{b} + \sum_{i\ne y}(1-a)r_i\log\frac{(1-a)r_i}{(1-b)s_i} \\
&= \underbrace{a\log\frac{a}{b}+(1-a)\log\frac{1-a}{1-b}}_{A\;\text{(target versus rest)}} +
(1-a)\underbrace{D_{KL}(r\|s)}_{B\;\text{(among alternatives)}} .
\end{aligned}
$$

For our cat, A = 0. Of the remaining 35%, the teacher gives dog 33/35 ≈ 94.3% and the student gives it 5/35 ≈ 14.3%. The full KL is .33 ln(33/5) + .02 ln(2/30) ≈ .569 nats. The conditional KL is about 1.625 nats.

**Board check.** Hold r and s fixed. If both models now put .99 on cat, the same conditional disagreement contributes only .0163 nats. The coefficient uses the teacher’s probability of the true label, which can be small for a confidently wrong teacher.

## 3 · Decoupled knowledge distillation (4 min)

[Zhao et al., CVPR 2022, equations 5–6 and Table 1](https://openaccess.thecvf.com/content/CVPR2022/papers/Zhao_Decoupled_Knowledge_Distillation_CVPR_2022_paper.pdf) replace the linked weights with independently chosen coefficients. The identity above is exact. Choosing new weights changes the objective.

Keep α from Part I as the overall soft-loss weight. Use u and v for the two internal coefficients to avoid overloading α.

$$
L=(1-\alpha)\,CE(y,q_1)+\alpha T^2[uA_T+vB_T].
$$

Classical KD corresponds to u = 1 and v = 1−pᵧ(T) per example. DKD allows fixed independent weights. Changing T also changes the distributions themselves. Changing v at fixed T isolates the emphasis on alternatives.

**Implementation.** Run a frozen teacher in evaluation mode without gradients. Divide both sets of logits by T. For A, form two logits per example using the true-class logit and logsumexp of all other logits. For B, remove the true class in each row before applying softmax. Compute teacher-to-student KL for each term, average over examples and apply T² once. Keep the supervised term at T = 1. Only the student is needed at inference.

**Sanity test.** Recover the original KL using the per-example coefficient before averaging. With only two classes B must vanish because there is just one alternative.

## 4 · When might the alternatives mislead us? (3 min)

Imagine a camera teacher that distinguishes two vehicles by color. A radar student observes identical returns for the two examples. Can it reproduce two distinct probability vectors with one deterministic output?

For equally likely examples with teacher vectors p₁ and p₂, the best common prediction under forward KL is their mean. Average the two cross-entropies to see why. Their q-dependent part is −Σᵢ[(p₁ᵢ+p₂ᵢ)/2] log qᵢ. Some disagreement remains whenever the teacher vectors differ.

This is a classroom thought experiment. [Chen et al., Neural Networks 202 (2026), 109050](./KD_AND_LIDAR_Literature%20Review/Literature%20Review/Non-target%20Divergence%20Hypothesis%20Toward%20Understanding%20Modality%20Differences%20in%20Cross-Modal%20Knowledge%20Distillation.pdf) study divergence among non-target predictions across modalities. Ask which distinctions are observable to the student before increasing v. The example alone cannot establish that a smaller v improves accuracy.

## 5 · RadarDistill chooses where to match features (4 min)

Draw two training branches for the same driving scene. LiDAR supplies teacher features. Radar supplies student features. Align the bird’s-eye-view grids, then compare selected locations. At deployment only the radar branch receives sensor data.

Bang et al. use dilation to expand sparse radar activations, distinguish regions by sensor activation for feature matching, and use object proposals to guide additional matching. A uniform grid loss can give many empty cells influence over training. Ask why a cell active in both sensors might deserve different treatment from one active only in LiDAR.

| nuScenes validation, Table 4 | Car AP | Mean AP | NDS |
|---|---:|---:|---:|
| Baseline* | 34.8 | 6.4 | 29.3 |
| Complete feature map | 39.0 | 8.6 | 32.2 |
| Foreground/background | 42.1 | 9.6 | 31.7 |
| Activation-based feature distillation | 45.8 | 10.9 | 33.7 |

Mean AP averages detection precision across classes. The nuScenes Detection Score also accounts for errors such as localization and orientation. Activation-based matching gains 2.3 mAP points over complete-map matching. Ask the class to find the pair where mAP improves while NDS falls. These are selected rows from an ablation on validation data. They do not measure the full system’s test performance or compare against DKD.

[Bang et al., RadarDistill, CVPR 2024, PDF page 8](https://openaccess.thecvf.com/content/CVPR2024/papers/Bang_RadarDistill_Boosting_Radar-based_Object_Detection_Performance_via_Knowledge_Distillation_from_CVPR_2024_paper.pdf#page=8)

## 6 · Does the choice of student change the answer? (3 min)

[DisWOT](https://arxiv.org/abs/2303.15678) reports that architectures can rank differently under supervised training and KD. It uses similarities in features and relationships at random initialization to help search for students. Ranking candidates cheaply still leaves the selected student to train.

**Proposed bridge to Part III.** Does independently weighting non-target KL help two students with different architectures equally?

Use one frozen teacher on CIFAR-100 and two students of comparable inference cost. Train each with labels alone, classical KD, and DKD. Hold splits, augmentation, schedule, T and α fixed across the relevant runs. Choose v on validation data with u = 1. Record the tuning budget and compare at least three paired seeds. Include a constant v equal to the training-set mean of 1−pᵧ(T) to distinguish removing per-example weighting from simply increasing its average.

Log hard CE, A, B, weighted soft loss and validation top-1 separately. Report test top-1 and batch-one latency on the same device. For each architecture compute DKD accuracy minus KD accuracy, then compare those two gains across seeds. A higher final accuracy alone cannot tell us which student benefited more. Treat small differences relative to seed variation as inconclusive.

This is a proposed experiment. The RadarDistill numbers above are published results. No project runs have been made for these notes.
