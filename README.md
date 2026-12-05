# Central Limit Theorem Simulation and Hypothesis Testing

A two-part statistical inference study, written up in [`Report-Statistical-Inference.pdf`](Report-Statistical-Inference.pdf).

**Author:** [Raghda Al-Taei](https://www.linkedin.com/in/raghda-merry-al-taei-030738120)

## Part 1: Central Limit Theorem by simulation
- Simulated 10,000 samples of 40 draws each from an exponential distribution (λ = 0.2).
- Compared the sample means' centre and variance with their theoretical values (mean = 1/λ = 5).
- Showed that the distribution of sample means is approximately normal, even though the underlying exponential distribution is highly skewed.

## Part 2: Hypothesis testing on real data
- Exploratory analysis of the `ToothGrowth` dataset (tooth length in guinea pigs by supplement type and dose).
- Two-sample t-tests comparing the two supplement types (orange juice vs. vitamin C) at each dose (0.5, 1 and 2 mg), with p-values and 95% confidence intervals.

**Tools:** R · simulation · t-tests · confidence intervals
