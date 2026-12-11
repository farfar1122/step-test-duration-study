# PLAN — Project 1: How Long Must a Step Test Be?

**Author:** Farhan Afif
**Date (plan committed):** 2026-12-11
**Status:** Plan committed, experiments not yet run

---

## 1. The problem

Before tuning a temperature controller, engineers usually run a **step test**: they change the heater power once, record the temperature, and fit a first-order-plus-dead-time (FOPDT) model with three parameters: gain K, time constant τ, and dead time θ. Most PID tuning rules use these three numbers.

In a factory, a step test has a cost: the machine cannot produce while the test runs, and the temperature sensor is noisy. Textbooks recommend recording until about five time constants after the step (Seborg et al., 2016), but engineers are often pushed to stop earlier. This project asks how much accuracy is lost when the test is shorter or the sensor is noisier.

## 2. Research question

**How do sensor noise and test length affect the accuracy of FOPDT parameters from a step test, and what is the minimum test length for each noise level?**

The question has two parts:
1. **Effect:** how parameter error changes with sensor noise and test length.
2. **Guideline:** for a given noise level, the shortest test that still gives reliable parameters. This is what an engineer needs in the field: "my sensor has this much noise, so my step test must last at least this long."

## 3. Hypotheses

- **H1 (effect):** Parameter error decreases as the test gets longer, and increases as sensor noise gets larger.
- **H2 (guideline):** The minimum test length grows with noise. With a typical industrial sensor (noise 0.3 °C), a test of 3τ after the step is long enough: the median error is below 10% for τ and below 5% for K.

Both hypotheses will be reported whether they are supported or not.

## 4. Setup

- **Process:** a simulated heating process (heater element + metal body). It behaves like a real thermal process: it is second order, while the model we fit is first order. This mismatch is intentional, because real processes never match the model exactly.
- **Model fitted:** FOPDT (K, τ, θ), estimated by nonlinear least squares (`scipy.optimize.least_squares`), with the two-point graphical method as the starting guess.
- **Step test:** heater power held at 50% for 300 s (baseline), then stepped to 60%. Sampling time: 1 s.

## 5. What counts as the "true" parameters

The process is second order, so no FOPDT model fits it perfectly. The reference parameters (K_ref, τ_ref, θ_ref) are therefore defined as the FOPDT fit to a **very long step test (20τ) with no noise**. This is the best FOPDT model possible for this process. A rough test gives τ_ref ≈ 170 s; the exact value will be fixed during verification, before the main experiments.

## 6. Experiments

| Factor | Levels | Why |
| --- | --- | --- |
| Sensor noise (°C, standard deviation) | 0.1, 0.2, 0.3, 0.5, 1.0 | From a good sensor to a poor sensor in a noisy environment; five levels so the guideline can be drawn as a curve, not just three points |
| Test length after the step | 1τ, 1.5τ, 2τ, 3τ, 4τ, 5τ | From clearly too short up to the textbook rule, with finer steps where the minimum length is expected |

- Each combination is repeated with **20 different noise realizations (seeds)**, because one noisy test can be lucky or unlucky.
- Total: 5 noise levels × 6 test lengths × 20 seeds = **600 simulated step tests** (a few minutes of computing time).
- **Noise relative to the response:** the step raises the temperature by about 6 °C. Noise will also be reported as a percentage of this rise (about 2% to 17%), so the guideline can be applied to other processes with a different temperature rise.

## 7. How results are measured

- **Parameter error** for K and τ: |estimated − reference| / reference × 100%.
- θ is also reported, but not used for the recommendation, because a small dead time can have a large relative error without affecting the model much.

## 8. Checking the code first (verification)

Before the main experiments:
1. Fit a pure FOPDT process with known K = 0.6 °C/%, τ = 150 s, θ = 10 s, without noise. The fit must recover all three values within 1%.
2. Plot the input and the noise-free response to confirm the step test looks as intended.

If a check fails, the code is fixed first. The results of these checks go into the README.

## 9. Analysis

- For each combination, report the **median** error and the **10th–90th percentile range** across the 20 seeds. The median is used because a few bad fits can distort an average.
- **Figure 1 (effect, H1):** median error of τ vs. test length, one line per noise level, with the 10–90% range shaded and a horizontal line at the 10% threshold. A second version of this figure shows the error of K.
- **Figure 2 (overview):** heatmap of the median error of τ, noise level × test length.
- A test is called **"long enough"** if the median error is ≤ 10% for τ and ≤ 5% for K.
- **Figure 3 (guideline, H2):** minimum test length (in τ) vs. noise level, with noise shown both in °C and as a percentage of the temperature rise.
- **Final output:** a recommendation table — *for each noise level, the shortest test length that is long enough.* Because "acceptable error" depends on the use of the model (rough PID tuning tolerates more error than MPC), the table is given for three accuracy targets: median error of τ ≤ 5%, ≤ 10%, and ≤ 20% (with K error at most half of the τ target). The 10% target is the main one used to test H2.
- **How an engineer would use it:** measure the sensor noise during the baseline before the step, express it as a percentage of the expected temperature rise, then read the minimum test length from the table and multiply by a rough estimate of τ.

## 10. Known limitations

- Simulation only, not yet tested on real hardware.
- One process only; the numbers may differ for processes with different dynamics.
- Sensor noise is assumed random (white); real sensors can also drift.
- The process is linear; real thermal processes can be nonlinear at high temperature.

## 11. Ideas for follow-up projects (not part of this project)

- Does a richer input signal (PRBS) allow shorter tests than a single step?
- How biased is the faster ARX least squares method compared with nonlinear regression?

## 12. Timeline

| Week | Activity |
| --- | --- |
| 1 | Short literature review, this plan, verification |
| 2 | Run the 600 step tests |
| 3 | Analysis and README report |

## References

- Seborg, D. E., Edgar, T. F., Mellichamp, D. A., & Doyle, F. J. (2016). *Process Dynamics and Control* (4th ed.). Wiley.

---

## Deviations from plan

None yet.
