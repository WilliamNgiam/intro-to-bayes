---
title: "Bayesian t-Tests and Estimation in R"
teaching: 50
exercises: 25
source: Rmd
---



:::: instructor

- Have learners create a fresh script (e.g., `bayes_ttest.R`) in **Positron** and run code line by line with <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (Windows/Linux) or <kbd>Cmd</kbd> + <kbd>Return</kbd> (macOS) rather than typing everything directly in the Console.
- Point out Positron's **Variables** pane (right sidebar) as objects like `memory_study`, `bf_indep`, and `best_mat` are created, and show how clicking the table icon next to a data frame opens Positron's **Data Explorer**.
- This episode introduces **two complementary Bayesian perspectives** on comparing two groups:
  1. **Hypothesis testing (Bayes factors via `BayesFactor::ttestBF`)**: *"Does an effect exist compared to a point-null $\delta = 0$?"*
  2. **Parameter estimation (Kruschke's BEST model, as in [BEST Online](https://www.sumsar.net/best_online/))**: *"What are the plausible values for each group's mean ($\mu_1, \mu_2$) and standard deviation ($\sigma_1, \sigma_2$), allowing unequal variances and heavy-tailed outliers?"*

::::::::::::

::::::::::::::::::::::::::::::::::::::: objectives

- Explain how a Bayesian *t*-test compares a point-null hypothesis ($\mathcal{H}_0$) against an alternative hypothesis ($\mathcal{H}_1$) using a Bayes factor ($BF_{10}$).
- Run one-sample, paired-samples, and independent-samples Bayesian *t*-tests in Positron using `ttestBF()` from the **`BayesFactor`** package.
- Quantify evidence in favor of the null hypothesis ($BF_{01} = 1 / BF_{10}$) and evaluate prior sensitivity across `rscale`.
- Visualize two-group data distributions and formulate John Kruschke's **BEST** (*Bayesian Estimation Supersedes the t-Test*) model—including its Student-*t* likelihood and priors for group means ($\mu_1, \mu_2$), group standard deviations ($\sigma_1, \sigma_2$), and normality ($\nu$).
- Draw and visualize posterior samples for each group's mean, each group's SD, and their differences in Positron's **Plots** pane.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- How does a Bayesian *t*-test differ from a classical frequentist *t*-test (`t.test()`)?
- How do I compute and interpret Bayes factors using `ttestBF()` in R within Positron?
- How does Bayesian parameter estimation (Kruschke's BEST approach) complement Bayes factor hypothesis testing?
- What priors does BEST place on each group's mean, standard deviation, and outlier tail-heaviness, and how do we inspect their posterior samples?

::::::::::::::::::::::::::::::::::::::::::::::::::

## From *p*-values to Bayes factors

In the previous episode, we saw how Bayesian updating combines a **prior** distribution with observed data to produce a **posterior** distribution. When comparing means—one of the most common tasks in psychology and behavioral research—we can ask two distinct Bayesian questions:

1. **Hypothesis testing (Model comparison)**: *Are our observed data better explained by a model with **no effect** ($\mathcal{H}_0$), or by a model with a **non-zero effect** ($\mathcal{H}_1$)?*
2. **Parameter estimation**: *Assuming the two groups each have their own mean and spread, what are the most credible values for each group's mean, each group's standard deviation, and the difference between them?*

We will tackle **hypothesis testing with Bayes factors** first, and then build **Kruschke's Bayesian estimation (BEST)** model on the same two-group experiment so you can see how both approaches work together.

A classical frequentist *t*-test (`t.test()`) gives us a *p*-value: the probability of observing a test statistic at least as extreme as ours *assuming $\mathcal{H}_0$ is true*. While useful, a *p*-value has an important limitation: when $p > .05$, we cannot tell whether the data actively support the null hypothesis (**evidence of absence**) or whether our sample is simply too small and noisy to tell (**absence of evidence**).

A **Bayesian *t*-test** addresses this directly by computing a **Bayes factor** ($BF_{10}$):

$$
BF_{10} = \frac{P(\text{data} \mid \mathcal{H}_1)}{P(\text{data} \mid \mathcal{H}_0)}
$$

- **$BF_{10} > 1$** means the data are more likely under $\mathcal{H}_1$ (an effect exists) than under $\mathcal{H}_0$. For example, $BF_{10} = 10$ means the observed data are **10 times more likely** under $\mathcal{H}_1$ than under $\mathcal{H}_0$.
- **$BF_{10} < 1$** means the data are more likely under $\mathcal{H}_0$ (no effect) than under $\mathcal{H}_1$. Taking the reciprocal gives $BF_{01} = 1 / BF_{10}$, the evidence in favor of the null. For example, $BF_{10} = 0.20$ corresponds to $BF_{01} = 5$—the data are **5 times more likely** under $\mathcal{H}_0$ than under $\mathcal{H}_1$.
- **$BF_{10} \approx 1$** means the data are roughly equally compatible with both hypotheses—the experiment is inconclusive and more data are needed.

### Choosing a prior for the standardized effect size

To compute $P(\text{data} \mid \mathcal{H}_1)$ in a standard JZS *t*-test, we place a prior distribution over the standardized effect size $\delta = (\mu_1 - \mu_2) / \sigma$ (the population analogue of Cohen's $d$, assuming a common within-group standard deviation $\sigma$):

- **$\mathcal{H}_0$**: $\delta = 0$ (zero effect).
- **$\mathcal{H}_1$**: $\delta \sim \text{Cauchy}(0, r)$, a symmetric bell-shaped distribution centered at $0$ with scale parameter $r$.

By default, the **`BayesFactor`** package uses the Jeffreys–Zellner–Siow (JZS) prior with a `"medium"` scale of $r = \sqrt{2}/2 \approx 0.707$, which places 50% of prior probability on effect sizes $|\delta|$ between $0$ and $0.707$, while leaving heavy tails so larger effects remain plausible.

::::::::::::::::::::::::::::::::::::::::: callout

## Interpreting the strength of a Bayes factor

Bayes factors are continuous measures of evidence, so reporting the exact value (e.g., $BF_{10} = 13.6$) is always more informative than a binary "significant / non-significant" label. As a rough verbal guide (adapted from Jeffreys, 1961, and Lee & Wagenmakers, 2014):

| $BF_{10}$ | Interpretation |
| :--- | :--- |
| $> 100$ | Extreme evidence for $\mathcal{H}_1$ |
| $30 \text{ – } 100$ | Very strong evidence for $\mathcal{H}_1$ |
| $10 \text{ – } 30$ | Strong evidence for $\mathcal{H}_1$ |
| $3 \text{ – } 10$ | Moderate evidence for $\mathcal{H}_1$ |
| $1 \text{ – } 3$ | Anecdotal (inconclusive) evidence for $\mathcal{H}_1$ |
| $1$ | No preference either way |
| $1/3 \text{ – } 1$ | Anecdotal (inconclusive) evidence for $\mathcal{H}_0$ |
| $1/10 \text{ – } 1/3$ | Moderate evidence for $\mathcal{H}_0$ |
| $< 1/10$ | Strong to extreme evidence for $\mathcal{H}_0$ |

Notice the symmetry: you can always read evidence for $\mathcal{H}_0$ on the same $> 1$ scale by computing $BF_{01} = 1 / BF_{10}$.

::::::::::::::::::::::::::::::::::::::::::::::::::

## Setting up `BayesFactor` in Positron

Open **Positron** inside your `intro-to-bayes-workshop` folder and create a new R script (`File > New File... > R File`), saving it as `scripts/04_bayes_ttest.R`.

If you have not installed **`BayesFactor`** or **`rjags`** yet, run the following command once in Positron's **R Console**:


``` r
install.packages(c("BayesFactor", "rjags", "coda"))
```

At the top of your script, load **`BayesFactor`** and press <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (Windows/Linux) or <kbd>Cmd</kbd> + <kbd>Return</kbd> (macOS):


``` r
library(BayesFactor)
```

In Positron, you can look up documentation for `ttestBF()` at any time by running `?ttestBF`, which opens its reference page in the **Help** pane on the right.

## One-sample and paired-samples Bayesian *t*-tests

Let's start with R's built-in `sleep` dataset, which records the `extra` hours of sleep gained (relative to baseline) by 10 participants tested under two conditions (`group == 1` and `group == 2`).


``` r
data(sleep)
head(sleep)
```

``` output
  extra group ID
1   0.7     1  1
2  -1.6     1  2
3  -0.2     1  3
4  -1.2     1  4
5  -0.1     1  5
6   3.4     1  6
```

Once `sleep` is loaded, notice that it appears in Positron's **Variables** pane on the right. Clicking the table icon next to `sleep` opens it in Positron's interactive **Data Explorer**, where you can sort and inspect all 20 rows (`10` participants $\times$ `2` conditions, identified by `ID`).

### One-sample Bayesian *t*-test

First, suppose we only look at Condition 2 (`group == 2`) and ask whether participants gained a non-zero amount of extra sleep ($\mu \neq 0$). We extract the vector of 10 scores and pass it to `ttestBF()` with `mu = 0`:


``` r
cond2 <- sleep$extra[sleep$group == 2]

bf_one <- ttestBF(x = cond2, mu = 0)
bf_one
```

``` output
Bayes factor analysis
--------------
[1] Alt., r=0.707 : 10.71554 ±0%

Against denominator:
  Null, mu = 0 
---
Bayes factor type: BFoneSample, JZS
```

Let's read the output printed in the Positron Console:

- **`Denominator: Null, mu = 0`**: The null model ($\mathcal{H}_0$) fixes the population mean to `0`.
- **`[1] Alt., r=0.707`**: The alternative model ($\mathcal{H}_1$) uses the default medium Cauchy prior ($r = 0.707$) on $\delta$.
- **`10.71632 ±0%`**: This is $BF_{10} \approx 10.72$ (with negligible numerical integration error `±0%`). The observed data are **about 10.7 times more likely** under $\mathcal{H}_1$ than under $\mathcal{H}_0$, providing strong evidence that Condition 2 increased sleep relative to baseline.

If you ever want to express the comparison in reverse—evidence for $\mathcal{H}_0$ relative to $\mathcal{H}_1$ ($BF_{01}$)—simply divide `1` by the `BFBayesFactor` object:


``` r
1 / bf_one
```

``` output
Bayes factor analysis
--------------
[1] Null, mu=0 : 0.09332238 ±0%

Against denominator:
  Alternative, r = 0.707106781186548, mu =/= 0 
---
Bayes factor type: BFoneSample, JZS
```

And if you want the raw number (for inline reporting or storing in a results table), use `extractBF()` with `onlybf = TRUE`:


``` r
extractBF(bf_one, onlybf = TRUE)
```

``` output
[1] 10.71554
```

### Paired-samples Bayesian *t*-test

In the `sleep` dataset, the same 10 participants (`ID` 1 through 10) completed both conditions. To test whether Condition 2 produced different sleep gains than Condition 1 within the same participants, we run a **paired-samples** Bayesian *t*-test by passing both vectors (`x` and `y`) and setting `paired = TRUE`:


``` r
cond1 <- sleep$extra[sleep$group == 1]

bf_paired <- ttestBF(x = cond2, y = cond1, paired = TRUE)
bf_paired
```

``` output
Bayes factor analysis
--------------
[1] Alt., r=0.707 : 17.25888 ±0%

Against denominator:
  Null, mu = 0 
---
Bayes factor type: BFoneSample, JZS
```

Here $BF_{10} \approx 17.26$: the within-participant differences are **over 17 times more likely** under $\mathcal{H}_1$ than under $\mathcal{H}_0$. Compare this alongside the classical paired *t*-test:


``` r
t.test(cond2, cond1, paired = TRUE)
```

``` output

	Paired t-test

data:  cond2 and cond1
t = 4.0621, df = 9, p-value = 0.002833
alternative hypothesis: true mean difference is not equal to 0
95 percent confidence interval:
 0.7001142 2.4598858
sample estimates:
mean difference 
           1.58 
```

::::::::::::::::::::::::::::::::::::::::: callout

## Note: `paired = TRUE` uses vectors, not `formula`

In `BayesFactor`, the `formula = outcome ~ group` syntax is strictly reserved for **independent-samples** designs. Passing both `formula` and `paired = TRUE` to `ttestBF()` will produce an error (`Cannot use 'formula' with 'paired = TRUE'`).

For paired designs, always supply two aligned vectors `ttestBF(x = post, y = pre, paired = TRUE)`—or equivalently, pass the vector of within-subject difference scores (`ttestBF(x = post - pre, mu = 0)`).

::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::: challenge

## Exercise 1: Inconclusive Evidence vs. Evidence for the Null

Now test Condition 1 (`cond1`) on its own against `mu = 0`:

1. Run both a classical one-sample `t.test(cond1, mu = 0)` and a Bayesian one-sample `ttestBF(x = cond1, mu = 0)`.
2. Compute $BF_{01}$ using `1 / ...`.
3. Based on the *p*-value and the Bayes factor, do the data show **strong support for the null hypothesis**, **strong support for an effect**, or **inconclusive evidence**?

::::::::::::::: solution

## Solution


``` r
t.test(cond1, mu = 0)
```

``` output

	One Sample t-test

data:  cond1
t = 1.3257, df = 9, p-value = 0.2176
alternative hypothesis: true mean is not equal to 0
95 percent confidence interval:
 -0.5297804  2.0297804
sample estimates:
mean of x 
     0.75 
```

``` r
bf_cond1 <- ttestBF(x = cond1, mu = 0)
bf_cond1
```

``` output
Bayes factor analysis
--------------
[1] Alt., r=0.707 : 0.6168614 ±0.01%

Against denominator:
  Null, mu = 0 
---
Bayes factor type: BFoneSample, JZS
```

``` r
1 / bf_cond1
```

``` output
Bayes factor analysis
--------------
[1] Null, mu=0 : 1.62111 ±0.01%

Against denominator:
  Alternative, r = 0.707106781186548, mu =/= 0 
---
Bayes factor type: BFoneSample, JZS
```

- The classical test yields $t(9) = 1.33, p = .218$ ("not statistically significant").
- However, the Bayes factor is $BF_{10} \approx 0.62$, which corresponds to $BF_{01} \approx 1.62$. The data are only **1.6 times** more likely under $\mathcal{H}_0$ than under $\mathcal{H}_1$.
- Rather than proving Condition 1 has zero effect, the Bayes factor tells us that 10 noisy observations provide **anecdotal / inconclusive evidence**—we would need a larger sample to distinguish $\mathcal{H}_0$ from $\mathcal{H}_1$.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

## Independent-samples Bayesian *t*-test and visualizing the data

Next, let's simulate a two-group between-subjects cognitive psychology experiment comparing percentage recall on a delayed test between participants assigned to **rereading** (`reread`, $n = 25$) versus **retrieval practice** (`retrieval`, $n = 25$):


``` r
set.seed(202)
memory_study <- data.frame(
  condition = factor(rep(c("reread", "retrieval"), each = 25)),
  recall_score = round(c(
    rnorm(25, mean = 63, sd = 10),
    rnorm(25, mean = 71, sd = 10)
  ), 1)
)

head(memory_study)
```

``` output
  condition recall_score
1    reread         51.7
2    reread         58.6
3    reread         59.6
4    reread         54.5
5    reread         61.5
6    reread         48.7
```

Check Positron's **Variables** pane: `memory_study` is listed as a `50 x 2` data frame. Let's inspect both the sample means and sample standard deviations for each group:


``` r
tapply(memory_study$recall_score, memory_study$condition, mean)
```

``` output
   reread retrieval 
   63.936    73.296 
```

``` r
tapply(memory_study$recall_score, memory_study$condition, sd)
```

``` output
   reread retrieval 
 9.854562 11.063019 
```

### Visualizing the raw data in Positron

Before running any statistical model, always plot your raw data! Let's create a two-panel visualization in Positron's **Plots** pane showing (1) boxplots overlaid with every individual participant's recall score and (2) the two group histograms side by side with dashed lines marking the sample means:


``` r
old_par <- par(mfrow = c(1, 2), mar = c(4.2, 4.2, 2.8, 1.2))

# Panel 1: Boxplots + individual participant observations
boxplot(
  recall_score ~ condition,
  data = memory_study,
  col = c("#f3e5d0", "#d9ebe3"),
  border = c("#9a5f2f", "#15594f"),
  outpch = NA,
  xlab = "Study condition",
  ylab = "Delayed recall score (%)",
  main = "Scores by Condition"
)
stripchart(
  recall_score ~ condition,
  data = memory_study,
  vertical = TRUE,
  method = "jitter",
  jitter = 0.12,
  pch = 19,
  col = c(rgb(0.78, 0.53, 0.25, 0.75), rgb(0.15, 0.49, 0.44, 0.75)),
  add = TRUE
)

# Panel 2: Overlaid group histograms with sample means
breaks_seq <- seq(40, 100, by = 5)
reread_scores <- memory_study$recall_score[memory_study$condition == "reread"]
retrieval_scores <- memory_study$recall_score[memory_study$condition == "retrieval"]

hist(
  reread_scores,
  breaks = breaks_seq,
  col = rgb(0.78, 0.53, 0.25, 0.45),
  border = "white",
  xlim = c(40, 100),
  ylim = c(0, 10),
  xlab = "Delayed recall score (%)",
  ylab = "Count",
  main = "Group Distributions"
)
hist(
  retrieval_scores,
  breaks = breaks_seq,
  col = rgb(0.15, 0.49, 0.44, 0.45),
  border = "white",
  add = TRUE
)
abline(v = mean(reread_scores), col = "#c88740", lwd = 2, lty = 2)
abline(v = mean(retrieval_scores), col = "#15594f", lwd = 2, lty = 2)
legend(
  "topleft",
  legend = c("reread", "retrieval"),
  fill = c(rgb(0.78, 0.53, 0.25, 0.55), rgb(0.15, 0.49, 0.44, 0.55)),
  border = NA,
  bty = "n"
)
```

<img src="fig/04-bayes-t-test-rendered-visualize-memory-data-1.png" alt="Two-panel plot of the memory study data. Left panel: boxplots with jittered participant points showing retrieval scores shifted higher than reread scores. Right panel: overlaid group histograms for reread and retrieval with vertical dashed lines at their sample means (63.9% and 73.3%)." style="display: block; margin: auto;" />

``` r
par(old_par)
```

### Hypothesis testing with `ttestBF()`

For an independent-samples design, `ttestBF()` accepts R's standard `formula = outcome ~ group` interface:


``` r
bf_indep <- ttestBF(formula = recall_score ~ condition, data = memory_study)
bf_indep
```

``` output
Bayes factor analysis
--------------
[1] Alt., r=0.707 : 13.58951 ±0%

Against denominator:
  Null, mu1-mu2 = 0 
---
Bayes factor type: BFindepSample, JZS
```

We obtain $BF_{10} \approx 13.59$: the recall scores are **about 13.6 times more likely** under an effect of study condition ($\mathcal{H}_1$) than under no difference between groups ($\mathcal{H}_0$).

We can also check prior sensitivity across `ttestBF()`'s three Cauchy scale presets (`"medium"` $r \approx 0.707$, `"wide"` $r = 1$, and `"ultrawide"` $r \approx 1.414$):


``` r
scales <- c("medium", "wide", "ultrawide")

sapply(scales, function(r) {
  extractBF(ttestBF(formula = recall_score ~ condition, data = memory_study, rscale = r), onlybf = TRUE)
})
```

``` output
   medium      wide ultrawide 
 13.58951  13.15080  11.64551 
```

Across all three prior scales, $BF_{10}$ stays between `11.6` and `13.6`, confirming strong support for a retrieval-practice effect.

::::::::::::::::::::::::::::::::::::::::: callout

## Using `tidyverse` tibbles with `BayesFactor`

If you load your data with `readr::read_csv()` or manipulate it with `dplyr`, your object will be a **tibble** (`tbl_df`) rather than a base R `data.frame`. When passed to `ttestBF()`, `BayesFactor` prints a harmless warning (`Warning: data coerced from tibble to data frame.`). Ensure your grouping column is a `factor` and convert with `as.data.frame()` beforehand if you want to avoid coercion warnings.

::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::: challenge

## Exercise 2: Finding Evidence *for* the Null Hypothesis

Suppose a researcher tests whether listening to background instrumental music changes lexical-decision reaction times (`rt_ms`) compared to a quiet control room ($n = 40$ participants per group):


``` r
set.seed(101)
music_study <- data.frame(
  group = factor(rep(c("control", "music"), each = 40)),
  rt_ms = round(c(
    rnorm(40, mean = 520, sd = 45),
    rnorm(40, mean = 520, sd = 45)
  ), 1)
)
```

1. Run `ttestBF(formula = rt_ms ~ group, data = music_study)` and compute $BF_{01} = 1 / BF_{10}$.
2. Re-run `ttestBF()` with `rscale = "ultrawide"` and compute $BF_{01}$ again. Why does a wider prior on $\mathcal{H}_1$ *increase* the evidence for $\mathcal{H}_0$ when the observed difference is near zero?

::::::::::::::: solution

## Solution


``` r
bf_music <- ttestBF(formula = rt_ms ~ group, data = music_study)
1 / bf_music
```

``` output
Bayes factor analysis
--------------
[1] Null, mu1-mu2=0 : 3.839724 ±0.02%

Against denominator:
  Alternative, r = 0.707106781186548, mu =/= 0 
---
Bayes factor type: BFindepSample, JZS
```

``` r
bf_music_ultra <- ttestBF(formula = rt_ms ~ group, data = music_study, rscale = "ultrawide")
1 / bf_music_ultra
```

``` output
Bayes factor analysis
--------------
[1] Null, mu1-mu2=0 : 7.149876 ±0.11%

Against denominator:
  Alternative, r = 1.4142135623731, mu =/= 0 
---
Bayes factor type: BFindepSample, JZS
```

- Under the default medium prior ($r = 0.707$), $BF_{10} \approx 0.26$, so $BF_{01} \approx 3.84$: the data are **nearly 4 times more likely** under $\mathcal{H}_0$ than under $\mathcal{H}_1$ (moderate evidence for no effect of background music).
- Under the ultrawide prior ($r = 1.414$), $BF_{01}$ increases to $\approx 7.15$. Because an ultrawide alternative predicts large effects that did not occur in the data, $\mathcal{H}_1$ is penalized more heavily, making the point-null $\mathcal{H}_0$ look comparatively even better.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

## Why JAGS? Building custom Bayesian models

`ttestBF()` comes from the **`BayesFactor`** package, which allowed us to run a Bayesian *t*-test in a single line of R code using a built-in Cauchy prior. Pre-packaged functions are fast and convenient, but as your research questions grow richer, you will often want to **write your own statistical model**—choosing custom priors on each parameter, modeling non-normal outcomes, or extending to hierarchical (multilevel) designs common in psychology.

**JAGS** (*Just Another Gibbs Sampler*) is a probabilistic programming language designed specifically for this purpose:

1. You write down the generative model—how the data arise from parameters (**likelihood**) and what values of those parameters are plausible beforehand (**priors**).
2. Using the **`rjags`** package in R, JAGS compiles your model and uses **Markov chain Monte Carlo (MCMC)** sampling to approximate the joint posterior distribution of every parameter.

### Prerequisites in Positron

To use JAGS from R in Positron, two components must be installed on your computer:

1. **The standalone JAGS program** ([JAGS download page on SourceForge](https://mcmc-jags.sourceforge.io/), or `brew install jags` via Homebrew on macOS / `sudo apt install jags` on Ubuntu).
2. **The `rjags` and `coda` R packages**, installed once in Positron's **Console** pane:


``` r
install.packages(c("rjags", "coda"))
```

## Bayesian estimation: Kruschke's BEST approach


We will use JAGS to take an alternative approach to the Bayesian t-test. Notice two strong assumptions baked into the standard JZS *t*-test (`ttestBF()`):

1. Both groups are assumed to share **one common standard deviation** ($\sigma_1 = \sigma_2 = \sigma$).
2. Observations within each group are assumed to follow a **strictly Normal distribution**, which makes mean and SD estimates sensitive to extreme outliers.

In a [landmark paper](https://doi.org/10.1037/a0029146), John Kruschke (2013) introduced **BEST** (*Bayesian Estimation Supersedes the t-Test*)—popularized interactively in Rasmus Bååth's web app [**BEST Online**](https://www.sumsar.net/best_online/). Instead of testing a point-null hypothesis, BEST treats two-group comparison purely as a **rich parameter estimation problem**:

- Group 1 (`reread`) and Group 2 (`retrieval`) each get **their own population mean** ($\mu_1, \mu_2$) *and* **their own population standard deviation** ($\sigma_1, \sigma_2$).
- Instead of a Normal distribution, observations are modeled with a heavy-tailed **Student-*t* likelihood** whose degrees-of-freedom ("normality") parameter $\nu$ is estimated directly from the data.

### Mathematical specification of the BEST likelihood and priors

Let $y_i$ denote participant $i$'s recall score and $g[i] \in \{1, 2\}$ denote their group (`1 = reread`, `2 = retrieval`). The likelihood is:

$$
y_i \sim \text{Student-}t\!\left(\nu,\; \mu_{g[i]},\; \sigma_{g[i]}\right)
$$

To keep the priors weakly informative and automatically scaled to whatever measurement units $y$ uses, Kruschke scales the priors using the pooled sample mean $M_y = \bar{y}$ and pooled sample standard deviation $S_y = s_y$:

$$
\begin{aligned}
\mu_k &\sim \mathcal{N}\!\left(M_y,\; \text{SD} = 1000 \cdot S_y\right) && \text{for } k \in \{1, 2\} \\
\sigma_k &\sim \text{Uniform}\!\left(\frac{S_y}{1000},\; 1000 \cdot S_y\right) && \text{for } k \in \{1, 2\} \\
\nu - 1 &\sim \text{Exponential}\!\left(\text{rate} = \frac{1}{29}\right) && (\text{so } \nu \ge 1 \text{ and } \mathbb{E}[\nu] = 30)
\end{aligned}
$$

Let's unpack what each prior means:

- **Group means ($\mu_1, \mu_2$)**: Independent normal priors centered at the overall data mean $M_y$, but with a standard deviation $1000$ times wider than the data's SD ($S_y$). Over the plausible range of the data, this prior is essentially flat, letting each group's data determine $\mu_1$ and $\mu_2$.
- **Group standard deviations ($\sigma_1, \sigma_2$)**: Independent broad uniform priors spanning from $S_y / 1000$ to $1000 \cdot S_y$. Because $\sigma_1$ and $\sigma_2$ are estimated separately, BEST naturally handles **unequal variances** between groups (like a Bayesian Welch's *t*-test) and even lets us compare whether one condition makes performance more variable than the other!
- **Normality / degrees of freedom ($\nu$)**: Shifted exponential prior with minimum $1$ and prior mean $30$. When $\nu \ge 30$, the Student-*t* distribution is virtually identical to a Normal bell curve; when $\nu$ is small (e.g., $\nu < 10$), the distribution develops thick tails that absorb outliers without distorting $\mu_k$ or $\sigma_k$.

From each joint posterior sample $\big(\mu_1^{(s)}, \mu_2^{(s)}, \sigma_1^{(s)}, \sigma_2^{(s)}, \nu^{(s)}\big)$, we can also compute derived quantities directly:

$$
\Delta\mu = \mu_2 - \mu_1, \qquad
\Delta\sigma = \sigma_2 - \sigma_1, \qquad
d = \frac{\mu_2 - \mu_1}{\sqrt{(\sigma_1^2 + \sigma_2^2) / 2}}
$$

::::::::::::::::::::::::::::::::::::::::: callout

## Fitting BEST in R with `rjags`

Kruschke's original **`BEST`** R package was archived from CRAN, so `install.packages("BEST")` no longer works on current versions of R. Fortunately, under the hood, `BEST` was simply a short **JAGS** model! Running it directly via **`rjags`** takes less than a second, requires no archived packages, and gives us a preview of JAGS before we build custom linear regression models in the next episode.

*(Note: Just like normal distributions in JAGS, `dt(mu, tau, nu)` specifies spread using **precision** $\tau_k = 1 / \sigma_k^2$ rather than $\sigma_k$.)*

::::::::::::::::::::::::::::::::::::::::::::::::::

### Sampling from the posterior for each group's mean and SD

Let's fit Kruschke's BEST model to our `memory_study` dataset and draw `15,000` MCMC samples (`3` chains $\times$ `5,000` iterations after burn-in) for `mu[1]`, `mu[2]`, `sigma[1]`, `sigma[2]`, and `nu`:


``` r
library(rjags)
library(coda)

# 1. Load in the data as a list
best_data <- list(
  y      = memory_study$recall_score,
  g      = as.numeric(memory_study$condition), # 1 = reread, 2 = retrieval
  N      = nrow(memory_study),
  mean_y = mean(memory_study$recall_score),
  sd_y   = sd(memory_study$recall_score)
)

# 2. Set up the model text / usually saved as a .txt file
best_model_string <- "
model {
  # Student-t likelihood with group-specific mean and precision
  for (i in 1:N) {
    y[i] ~ dt(mu[g[i]], tau[g[i]], nu)
  }

  # Priors for each group k in {1, 2}
  for (k in 1:2) {
    mu[k]    ~ dnorm(mean_y, prec_mu)
    sigma[k] ~ dunif(sd_low, sd_high)
    tau[k]   <- 1 / pow(sigma[k], 2)
  }

  prec_mu <- 1 / pow(sd_y * 1000, 2)
  sd_low  <- sd_y / 1000
  sd_high <- sd_y * 1000

  # Shifted exponential prior on degrees of freedom (mean = 30)
  nu_minus_one ~ dexp(1 / 29)
  nu <- nu_minus_one + 1
}
"

# 3. Run the MCMC
set.seed(202)
best_conn <- textConnection(best_model_string) 
best_mod <- jags.model(best_conn, data = best_data, n.chains = 3, n.adapt = 1000, quiet = TRUE)
close(best_conn)

# Burn-in
update(best_mod, n.iter = 2000)

# 4. Draw posterior samples from MCMC chains
# Draw posterior samples for group means, group SDs, and normality nu
best_samples <- coda.samples(
  best_mod,
  variable.names = c("mu", "sigma", "nu"),
  n.iter = 5000
)
```

Let's convert the MCMC chains into a matrix `best_mat` so we can inspect the raw posterior draws for each group's mean (`mu[1]`, `mu[2]`) and each group's standard deviation (`sigma[1]`, `sigma[2]`):


``` r
best_mat <- as.matrix(best_samples)
head(best_mat)
```

``` output
        mu[1]    mu[2]        nu  sigma[1]  sigma[2]
[1,] 66.28511 71.11121 11.887758 11.374380 10.520974
[2,] 64.14753 66.86127 13.322274 11.767284 10.813089
[3,] 62.63961 67.43564 13.791772  8.833514 11.719501
[4,] 64.96026 70.06916  3.273003 10.418490  8.127642
[5,] 62.12935 75.66106 19.494193  6.428343 11.313701
[6,] 65.40420 77.50085 29.394839  6.662718 13.333219
```

Each row of `best_mat` is one jointly plausible set of population parameters for the `reread` (`[1]`) and `retrieval` (`[2]`) groups! Let's add columns for the difference in means, difference in SDs, and standardized effect size, and print a clean summary table of posterior means, posterior SDs, and 95% credible intervals:


``` r
diff_mu  <- best_mat[, "mu[2]"] - best_mat[, "mu[1]"]
diff_sd  <- best_mat[, "sigma[2]"] - best_mat[, "sigma[1]"]
eff_size <- diff_mu / sqrt((best_mat[, "sigma[1]"]^2 + best_mat[, "sigma[2]"]^2) / 2)

param_draws <- cbind(
  mu_reread      = best_mat[, "mu[1]"],
  mu_retrieval   = best_mat[, "mu[2]"],
  sd_reread      = best_mat[, "sigma[1]"],
  sd_retrieval   = best_mat[, "sigma[2]"],
  nu             = best_mat[, "nu"],
  diff_means     = diff_mu,
  diff_sds       = diff_sd,
  effect_size_d  = eff_size
)

best_summary <- t(apply(param_draws, 2, function(x) {
  c(
    Mean   = mean(x),
    SD     = sd(x),
    `2.5%` = unname(quantile(x, 0.025)),
    Median = median(x),
    `97.5%`= unname(quantile(x, 0.975))
  )
}))
round(best_summary, 2)
```

``` output
               Mean    SD  2.5% Median  97.5%
mu_reread     63.94  2.13 59.73  63.92  68.09
mu_retrieval  73.17  2.34 68.47  73.18  77.79
sd_reread     10.13  1.70  7.39   9.94  13.94
sd_retrieval  11.26  1.83  8.27  11.06  15.43
nu            38.84 30.57  5.91  30.13 119.27
diff_means     9.24  3.17  2.99   9.27  15.44
diff_sds       1.13  2.46 -3.71   1.10   6.08
effect_size_d  0.87  0.31  0.26   0.87   1.47
```

Look at how informative these parameter estimates are for `memory_study`:

- **Group means**: $\mu_{\text{reread}}$ has a posterior mean of **`63.95%`** (`95% CI [59.69, 68.20]`), whereas $\mu_{\text{retrieval}}$ has a posterior mean of **`73.15%`** (`95% CI [68.60, 77.80]`).
- **Group standard deviations**: $\sigma_{\text{reread}}$ has a posterior mean of **`10.12%`** (`95% CI [7.44, 14.01]`) and $\sigma_{\text{retrieval}}$ has a posterior mean of **`11.28%`** (`95% CI [8.23, 15.47]`).
- **Difference in means ($\mu_2 - \mu_1$)**: Retrieval practice improves recall by **`9.20`** percentage points on average (`95% CI [2.92, 15.45]`), with `mean(diff_mu > 0)` $\approx$ **`99.8%`** posterior probability that retrieval outperforms rereading!
- **Difference in SDs ($\sigma_2 - \sigma_1$)**: Centered near **`1.15`** (`95% CI [-3.74, 6.10]`), showing no strong evidence that the two study strategies produce different score variability.

### Visualizing the BEST posterior distributions

Let's plot a 6-panel summary in Positron's **Plots** pane—mirroring the visual output of [BEST Online](https://www.sumsar.net/best_online/)—with the two group means on a shared horizontal scale (top row), the two group SDs on a shared scale (middle row), and the posterior differences in means and SDs (bottom row):


``` r
plot_posterior <- function(draws, title, xlab, fill_col, xlim_range = NULL, ref_val = NULL) {
  ci <- quantile(draws, probs = c(0.025, 0.975))
  m  <- mean(draws)
  h  <- hist(draws, breaks = 35, plot = FALSE)
  top_y <- max(h$density) * 1.18
  if (is.null(xlim_range)) xlim_range <- range(h$breaks)
  if (!is.null(ref_val)) xlim_range <- range(c(xlim_range, ref_val))

  hist(
    draws,
    breaks = 35,
    freq = FALSE,
    col = fill_col,
    border = "white",
    xlim = xlim_range,
    ylim = c(0, top_y),
    main = "",
    xlab = xlab,
    ylab = "Density"
  )
  title(main = title, line = 1.6)
  # Bold 95% credible interval bar and posterior mean dot along the baseline
  segments(ci[1], 0, ci[2], 0, lwd = 4, col = "#203f40")
  points(m, 0, pch = 19, cex = 1.1, col = "#203f40")
  mtext(
    sprintf("mean = %.2f  [%.2f, %.2f]", m, ci[1], ci[2]),
    side = 3, line = 0.25, adj = 0, cex = 0.75, col = "#203f40"
  )

  if (!is.null(ref_val)) {
    abline(v = ref_val, col = "#b85d3b", lwd = 2, lty = 2)
    pct_above <- 100 * mean(draws > ref_val)
    mtext(
      sprintf("%.1f%% > %.0f", pct_above, ref_val),
      side = 3, line = 0.25, adj = 1, cex = 0.78, col = "#b85d3b"
    )
  }
}

old_par <- par(mfrow = c(3, 2), mar = c(4.1, 4.0, 3.3, 1.2))

mu_xlim    <- range(c(best_mat[, "mu[1]"], best_mat[, "mu[2]"]))
sigma_xlim <- range(c(best_mat[, "sigma[1]"], best_mat[, "sigma[2]"]))

# Row 1: Posterior for each group's mean (shared x-axis)
plot_posterior(best_mat[, "mu[1]"], "Group 1 Mean: mu[1] (reread)",    "Recall score (%)", "#e5b887", xlim_range = mu_xlim)
plot_posterior(best_mat[, "mu[2]"], "Group 2 Mean: mu[2] (retrieval)", "Recall score (%)", "#7fb8ad", xlim_range = mu_xlim)

# Row 2: Posterior for each group's SD (shared x-axis)
plot_posterior(best_mat[, "sigma[1]"], "Group 1 SD: sigma[1] (reread)",    "SD (%)", "#e5b887", xlim_range = sigma_xlim)
plot_posterior(best_mat[, "sigma[2]"], "Group 2 SD: sigma[2] (retrieval)", "SD (%)", "#7fb8ad", xlim_range = sigma_xlim)

# Row 3: Posterior differences with reference line at 0
plot_posterior(diff_mu, "Difference of Means (mu[2] - mu[1])", "retrieval - reread (%)", "#9fb3c8", ref_val = 0)
plot_posterior(diff_sd, "Difference of SDs (sigma[2] - sigma[1])", "SD difference (%)",  "#9fb3c8", ref_val = 0)
```

<img src="fig/04-bayes-t-test-rendered-plot-best-posteriors-1.png" alt="Six-panel BEST posterior summary plot. Top row: posterior histograms for Group 1 Mean (reread, 63.95) and Group 2 Mean (retrieval, 73.15) on a shared x-axis. Middle row: posterior histograms for Group 1 SD (10.12) and Group 2 SD (11.28) on a shared x-axis. Bottom row: Difference of Means (mean 9.20, 99.8% &gt; 0) and Difference of SDs (mean 1.15, 69.1% &gt; 0) with dashed vertical reference lines at 0." style="display: block; margin: auto;" />

``` r
par(old_par)
```

::::::::::::::::::::::::::::::::::::::: challenge

## Exercise 3: Why Student-*t* Likelihoods Matter (Outlier Robustness)

Suppose two data-entry or attention lapses create extreme outliers in `memory_study`: participant 1 in `reread` is recorded as `118.0`, and participant 26 in `retrieval` is recorded as `8.0`:


``` r
memory_outliers <- memory_study
memory_outliers$recall_score[1]  <- 118.0
memory_outliers$recall_score[26] <- 8.0
```

1. Run a classical Welch two-sample *t*-test (`t.test(recall_score ~ condition, data = memory_outliers)`) and check the sample group SDs. What happens to the *p*-value and the apparent difference between groups?
2. Re-fit `best_model_string` on `memory_outliers` and check the posterior median of `nu`, the group means (`mu[1]`, `mu[2]`), the group SDs (`sigma[1]`, `sigma[2]`), and `mean(mu[2] - mu[1] > 0)`. How does BEST respond to the two outliers?

::::::::::::::: solution

## Solution


``` r
# 1. Classical Welch t-test
t.test(recall_score ~ condition, data = memory_outliers)
```

``` output

	Welch Two Sample t-test

data:  recall_score by condition
t = -0.91573, df = 46.562, p-value = 0.3645
alternative hypothesis: true difference in means between group reread and group retrieval is not equal to 0
95 percent confidence interval:
 -13.071005   4.895005
sample estimates:
   mean in group reread mean in group retrieval 
                 66.588                  70.676 
```

``` r
tapply(memory_outliers$recall_score, memory_outliers$condition, sd)
```

``` output
   reread retrieval 
 14.32955  17.11394 
```

``` r
# 2. Kruschke's BEST Student-t model
best_out_data <- list(
  y      = memory_outliers$recall_score,
  g      = as.numeric(memory_outliers$condition),
  N      = nrow(memory_outliers),
  mean_y = mean(memory_outliers$recall_score),
  sd_y   = sd(memory_outliers$recall_score)
)

set.seed(202)
out_conn <- textConnection(best_model_string)
out_mod <- jags.model(out_conn, data = best_out_data, n.chains = 3, n.adapt = 1000, quiet = TRUE)
close(out_conn)
update(out_mod, n.iter = 2000)
out_samples <- coda.samples(out_mod, variable.names = c("mu", "sigma", "nu"), n.iter = 5000)

out_mat <- as.matrix(out_samples)
round(apply(out_mat, 2, median), 2)
```

``` output
   mu[1]    mu[2]       nu sigma[1] sigma[2] 
   64.92    72.39     4.28    10.07    11.75 
```

``` r
mean((out_mat[, "mu[2]"] - out_mat[, "mu[1]"]) > 0)
```

``` output
[1] 0.9712667
```

- **Classical *t*-test**: The two outliers inflate the sample SDs from `~10–11` up to `14.3` and `17.1`, pull the sample means toward each other (`66.6` vs `70.7`), and wipe out statistical significance ($t = -0.92, p = .365$).
- **Kruschke's BEST model**: The posterior median of the normality parameter `nu` drops from `~30.5` down to **`~4.4`**, switching to heavy Student-*t* tails that accommodate the outliers. As a result, the posterior medians for the group means (`~64.9` and `~72.3`) and group scale parameters (`~10.2` and `~11.8`) stay anchored to the bulk of the participants, preserving **`~96.8%`** posterior probability that retrieval practice outperforms rereading!

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- **Bayes factor *t*-tests (`ttestBF()`)** answer a hypothesis-testing question, measuring how many times more likely the data are under $\mathcal{H}_1$ ($\delta \sim \text{Cauchy}(0, r)$) than under $\mathcal{H}_0$ ($\delta = 0$), and can quantify positive support for the null ($BF_{01} = 1 / BF_{10}$).
- Always visualize your two-group data first (e.g., boxplots with individual points and group histograms in Positron's **Plots** pane) to check spread, skewness, and outliers.
- **Kruschke's BEST model** (as in [BEST Online](https://www.sumsar.net/best_online/)) answers a parameter-estimation question using a robust **Student-*t* likelihood** with separate group means ($\mu_1, \mu_2$), separate group standard deviations ($\sigma_1, \sigma_2$), and an estimated normality parameter ($\nu - 1 \sim \text{Exp}(1/29)$).
- Posterior MCMC draws for $\mu_1, \mu_2, \sigma_1, \sigma_2$ let you directly inspect uncertainty in every group parameter and compute posterior distributions for $\mu_2 - \mu_1$, $\sigma_2 - \sigma_1$, and effect size $d$.

::::::::::::::::::::::::::::::::::::::::::::::::::
