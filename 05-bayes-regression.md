---
title: "Bayesian Linear Regression with JAGS"
teaching: 45
exercises: 25
source: Rmd
---

:::: instructor

- Before this episode, confirm that learners have installed **both** the standalone **JAGS** software (from SourceForge, `brew install jags` on macOS, or `sudo apt install jags` on Ubuntu/Linux) and the **`rjags`** R package. `library(rjags)` will fail to load if the underlying JAGS library is missing from the system.
- Highlight the #1 JAGS pitfall early and repeatedly: `dnorm(mu, tau)` in JAGS uses **precision** ($\tau = 1 / \sigma^2$), *not* standard deviation or variance. Exercise 1 lets learners experience this firsthand.
- In **Positron**, encourage learners to inspect `jags_data` and `post_mat` in the **Variables** pane and step through the diagnostic trace/density plots and posterior regression fan in the **Plots** pane.

::::::::::::

::::::::::::::::::::::::::::::::::::::: objectives

- Formulate a simple linear regression model in Bayesian terms (likelihood and priors on intercept, slope, and residual standard deviation).
- Translate a statistical model into JAGS syntax, accounting for JAGS's precision parameterization (`tau = 1 / sigma^2`).
- Fit a JAGS model from R within Positron using `jags.model()`, `update()`, and `coda.samples()` from the **`rjags`** package.
- Evaluate Markov chain Monte Carlo (MCMC) convergence visually with trace plots and numerically with $\hat{R}$ (`gelman.diag()`) and effective sample size (`effectiveSize()`).
- Summarize posterior parameter distributions, compute direct posterior probabilities for research hypotheses, and visualize posterior regression uncertainty.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- Why use a probabilistic programming language like JAGS when packages like `BayesFactor` already exist?
- How do I write and fit a Bayesian linear regression model in JAGS from R in Positron?
- How do I check whether my MCMC chains converged reliably?
- How do I interpret posterior slopes, 95% credible intervals, and posterior regression lines?

::::::::::::::::::::::::::::::::::::::::::::::::::

## Why JAGS? Building custom Bayesian models

In the previous episode, `ttestBF()` from **`BayesFactor`** allowed us to run a Bayesian *t*-test in a single line of R code using a built-in Cauchy prior. Pre-packaged functions are fast and convenient, but as your research questions grow richer, you will often want to **write your own statistical model**—choosing custom priors on each parameter, modeling non-normal outcomes, or extending to hierarchical (multilevel) designs common in psychology.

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

Open your `intro-to-bayes-workshop` folder in Positron, create a new R script (`File > New File... > R File`), save it as `scripts/05_bayes_regression.R`, and load **`rjags`** (which automatically loads **`coda`** as well):


``` r
library(rjags)
library(coda)
```

## The Bayesian linear regression model

Suppose we conduct a cognitive psychology study investigating how average nightly sleep duration (`sleep_hours`) predicts performance on a sustained-attention task (`attention_score`, scored 0–100) in $N = 45$ university students, alongside a self-reported `stress_score` (which we will use in Exercise 2).

Let's simulate this dataset in Positron so everyone works with identical numbers:


``` r
set.seed(303)
N <- 45
sleep_hours <- round(runif(N, min = 5.0, max = 9.0), 2)
stress_score <- round(rnorm(N, mean = 5, sd = 2), 2)

attention_score <- round(
  75 + 3.2 * (sleep_hours - 7) - 1.8 * (stress_score - 5) + rnorm(N, mean = 0, sd = 5.5),
  1
)

sleep_attention <- data.frame(sleep_hours, stress_score, attention_score)
head(sleep_attention)
```

``` output
  sleep_hours stress_score attention_score
1        6.24         6.54            70.8
2        8.34         3.21            88.0
3        7.44         4.42            78.2
4        7.96         5.64            69.8
5        7.60         6.03            76.6
6        8.92         4.59            83.2
```

### Centering the predictor

Before writing our regression model, we **mean-center** our predictor variable:

$$
x_i = \text{sleep\_hours}_i - \overline{\text{sleep\_hours}}
$$

Centering predictors is a great habit in Bayesian regression for two reasons:

1. **Interpretability**: The intercept $\beta_0$ becomes the expected `attention_score` for a student getting an *average* amount of sleep (around 7 hours), rather than a student getting `0` hours of sleep!
2. **Better MCMC mixing**: When $x$ is far from zero, uncertainty in the slope $\beta_1$ forces the intercept $\beta_0$ to swing wildly in the opposite direction, creating strong correlation between $\beta_0$ and $\beta_1$ that slows down Gibbs sampling.


``` r
sleep_attention$sleep_c <- sleep_attention$sleep_hours - mean(sleep_attention$sleep_hours)
```

### Mathematical specification

For each participant $i = 1, \dots, N$, we model `attention_score` ($y_i$) as normally distributed around a linear trend $\mu_i$ with residual standard deviation $\sigma$:

$$
\begin{aligned}
y_i &\sim \mathcal{N}(\mu_i, \sigma) \\
\mu_i &= \beta_0 + \beta_1 x_i
\end{aligned}
$$

Because we have three unknown parameters ($\beta_0$, $\beta_1$, and $\sigma$), we assign a prior distribution to each. Here we use broad, **weakly informative priors** that let the data speak clearly:

$$
\begin{aligned}
\beta_0 &\sim \mathcal{N}(0, \text{SD} = 100) \\
\beta_1 &\sim \mathcal{N}(0, \text{SD} = 100) \\
\sigma &\sim \text{Uniform}(0, 50)
\end{aligned}
$$

::::::::::::::::::::::::::::::::::::::::: callout

## Critical JAGS rule: Normal distributions use *precision* ($\tau$), not $\sigma$!

In R, `rnorm(n, mean = 0, sd = 100)` specifies the **standard deviation** ($\sigma = 100$).

In JAGS, `dnorm(mu, tau)` specifies the **precision** $\tau$, defined as the inverse variance:

$$
\tau = \frac{1}{\sigma^2}
$$

- High precision ($\tau$ large) means **narrow** spread; low precision ($\tau$ tiny) means **wide** spread.
- A normal prior with $\text{SD} = 100$ has variance $\sigma^2 = 10{,}000$, so its precision is $\tau = 1 / 10{,}000 = 0.0001$ (`1.0E-4` in JAGS).
- For the residual spread, placing a prior directly on the standard deviation `sigma ~ dunif(0, 50)` and computing `tau <- 1 / pow(sigma, 2)` inside JAGS lets you work and interpret results on the intuitive $\sigma$ scale.

::::::::::::::::::::::::::::::::::::::::::::::::::

## Writing and running the JAGS model

### Step 1: Bundle the data as a `list`

Unlike `lm()`, JAGS expects data as a named R `list` containing only the vectors and sample size referenced inside your JAGS model:


``` r
jags_data <- list(
  y = sleep_attention$attention_score,
  x = sleep_attention$sleep_c,
  N = nrow(sleep_attention)
)
```

Check Positron's **Variables** pane on the right to verify `jags_data` is a list of 3 elements (`y`, `x`, and `N`).

### Step 2: Specify the JAGS model

You can either save a JAGS model in a separate `.jags` file in your project folder or store it as a character string inside your R script. Keeping it as a string is especially convenient when starting out because your entire analysis stays in one file:


``` r
reg_model_string <- "
model {
  # Likelihood for each observation
  for (i in 1:N) {
    y[i] ~ dnorm(mu[i], tau)
    mu[i] <- beta0 + beta1 * x[i]
  }

  # Weakly informative priors
  beta0 ~ dnorm(0, 1.0E-4)   # mean = 0, precision = 0.0001 (SD = 100)
  beta1 ~ dnorm(0, 1.0E-4)   # mean = 0, precision = 0.0001 (SD = 100)
  sigma ~ dunif(0, 50)       # residual SD between 0 and 50 points

  # Convert residual SD to precision for dnorm()
  tau <- 1 / pow(sigma, 2)
}
"
```

Notice two syntax conventions inside `model { ... }`:

- `~` denotes a **stochastic** relationship ("is distributed as"), used for likelihoods and priors.
- `<-` denotes a **deterministic** calculation ("is defined as"), used for `mu[i]` and `tau`.
- JAGS is a *declarative* language rather than step-by-step procedural code: the order of statements inside `model { ... }` does not matter!

### Step 3: Compile, burn in, and draw posterior samples

Fitting a JAGS model with **`rjags`** takes three function calls:

1. **`jags.model()`**: Compiles the model graph, initializes **multiple independent MCMC chains** (`n.chains = 3`), and runs an initial adaptation phase (`n.adapt = 1000`) where JAGS tunes its samplers.
2. **`update()`**: Runs **burn-in** iterations (`n.iter = 2000`) that are discarded so the chains forget their random starting positions and settle into the high-probability posterior region.
3. **`coda.samples()`**: Draws and records posterior samples (`n.iter = 5000` per chain $\rightarrow$ `15,000` total draws) for the parameters listed in `variable.names`.


``` r
set.seed(303)
model_conn <- textConnection(reg_model_string)
jags_mod <- jags.model(
  file = model_conn,
  data = jags_data,
  n.chains = 3,
  n.adapt = 1000
)
```

``` output
Compiling model graph
   Resolving undeclared variables
   Allocating nodes
Graph information:
   Observed stochastic nodes: 45
   Unobserved stochastic nodes: 3
   Total graph size: 177

Initializing model
```

``` r
close(model_conn)

# Burn-in phase (discarded)
update(jags_mod, n.iter = 2000)

# Draw posterior samples for beta0, beta1, and sigma
samples <- coda.samples(
  model = jags_mod,
  variable.names = c("beta0", "beta1", "sigma"),
  n.iter = 5000
)
```

## Checking MCMC convergence diagnostics

Before interpreting any MCMC output, **always check that your chains converged** to the same stationary posterior distribution.

### Visual check: Trace and density plots

Run `plot(samples)` and examine Positron's **Plots** pane:


``` r
plot(samples)
```

<img src="fig/05-bayes-regression-rendered-trace-density-plots-1.png" alt="Six-panel diagnostic figure showing overlapping three-chain MCMC trace plots on the left and smooth unimodal posterior density curves on the right for beta0, beta1, and sigma." style="display: block; margin: auto;" />

What to look for in Positron's **Plots** pane:

- **Left column (trace plots)**: The three colored chains should overlap tightly and bounce rapidly around a stable horizontal band—often called a **"fuzzy caterpillar"**. Wandering trends or chains stuck at different heights indicate poor convergence.
- **Right column (density plots)**: Smooth, well-behaved unimodal posterior distributions for `beta0`, `beta1`, and `sigma`.

### Numerical checks: $\hat{R}$ and effective sample size

We pair visual checks with two standard **`coda`** diagnostics:

1. **Gelman–Rubin $\hat{R}$ (`gelman.diag()`)**: Compares variance *between* chains to variance *within* chains. Values very close to `1.00` (and strictly `< 1.05`) indicate the chains agree.
2. **Effective sample size (`effectiveSize()`)**: Accounts for autocorrelation across consecutive MCMC steps to estimate how many *independent* draws our `15,000` iterations are worth (ideally at least `1,000+` per parameter for stable 95% intervals).


``` r
gelman.diag(samples)
```

``` output
Potential scale reduction factors:

      Point est. Upper C.I.
beta0          1          1
beta1          1          1
sigma          1          1

Multivariate psrf

1
```

``` r
effectiveSize(samples)
```

``` output
    beta0     beta1     sigma 
13710.193 14570.535  7807.413 
```

## Interpreting the posterior and plotting uncertainty

Once convergence looks solid, inspect the posterior summary with `summary(samples)`:


``` r
summary(samples)
```

``` output

Iterations = 3001:8000
Thinning interval = 1 
Number of chains = 3 
Sample size per chain = 5000 

1. Empirical mean and standard deviation for each variable,
   plus standard error of the mean:

        Mean     SD Naive SE Time-series SE
beta0 73.218 0.9090 0.007422       0.007839
beta1  3.272 0.8478 0.006923       0.007053
sigma  6.111 0.6955 0.005679       0.007897

2. Quantiles for each variable:

        2.5%    25%    50%    75%  97.5%
beta0 71.435 72.620 73.210 73.824 75.018
beta1  1.631  2.708  3.277  3.832  4.945
sigma  4.938  5.618  6.041  6.532  7.638
```

With our simulated dataset, you will see posterior estimates very close to:

- **`beta0` (intercept)**: Posterior mean $\approx 73.22$, 95% credible interval (`2.5%` to `97.5%`) $\approx [71.41, 75.04]$—the expected attention score at the sample's average sleep duration.
- **`beta1` (slope of sleep)**: Posterior mean $\approx 3.28$, 95% credible interval $\approx [1.60, 4.97]$. Given the model and data, there is a 95% probability that each additional hour of nightly sleep is associated with between `1.60` and `4.97` extra points on the attention task.
- **`sigma` (residual SD)**: Posterior mean $\approx 6.11$, 95% credible interval $\approx [4.97, 7.63]$.

Compare these numbers with classical ordinary least squares (`lm()`):


``` r
summary(lm(attention_score ~ sleep_c, data = sleep_attention))$coefficients
```

``` output
             Estimate Std. Error   t value     Pr(>|t|)
(Intercept) 73.222222  0.8844152 82.791678 4.696022e-49
sleep_c      3.285853  0.8239965  3.987702 2.545166e-04
```

With weakly informative priors, the Bayesian posterior means closely match the classical `lm()` estimates—but the Bayesian posterior gives us a **full probability distribution** over the parameters!

### Answering direct probability questions from posterior draws

Combine all three chains into a single matrix (`15,000` rows $\times$ `3` columns) using `as.matrix()` to calculate exact posterior probabilities for substantive research questions:


``` r
post_mat <- as.matrix(samples)
head(post_mat)
```

``` output
        beta0    beta1    sigma
[1,] 74.34825 3.248669 5.774227
[2,] 73.21251 2.991441 6.269513
[3,] 71.60451 3.809309 4.877097
[4,] 74.61689 2.717365 6.153495
[5,] 74.01693 3.650831 6.342626
[6,] 73.73555 2.505569 6.775933
```

``` r
# Posterior probability that the slope is positive (beta1 > 0)
mean(post_mat[, "beta1"] > 0)
```

``` output
[1] 0.9999333
```

``` r
# Posterior probability that each extra hour of sleep adds at least 2 points
mean(post_mat[, "beta1"] > 2)
```

``` output
[1] 0.9353333
```

Around **93.6%** of posterior draws satisfy $\beta_1 > 2$, giving a direct probability statement about practical effect magnitude that a frequentist *p*-value cannot provide.

### Visualizing posterior regression lines in Positron

Each row of `post_mat` is one plausible `(beta0, beta1, sigma)` combination from the posterior. Plotting 100 randomly sampled posterior regression lines alongside the raw data makes parameter uncertainty immediately visible in Positron's **Plots** pane:


``` r
mean_sleep <- mean(sleep_attention$sleep_hours)
x_grid <- seq(min(sleep_attention$sleep_hours), max(sleep_attention$sleep_hours), length.out = 100)
x_grid_c <- x_grid - mean_sleep

plot(
  sleep_attention$sleep_hours,
  sleep_attention$attention_score,
  pch = 19,
  col = "#203f40",
  xlab = "Nightly sleep (hours)",
  ylab = "Sustained attention score",
  main = "Posterior Regression Lines (100 MCMC Draws)"
)

# Overlay 100 random posterior regression lines
set.seed(303)
draw_idx <- sample(nrow(post_mat), size = 100)
for (idx in draw_idx) {
  lines(
    x_grid,
    post_mat[idx, "beta0"] + post_mat[idx, "beta1"] * x_grid_c,
    col = rgb(0.15, 0.49, 0.44, alpha = 0.15)
  )
}

# Overlay the posterior mean regression line
lines(
  x_grid,
  mean(post_mat[, "beta0"]) + mean(post_mat[, "beta1"]) * x_grid_c,
  col = "#15594f",
  lwd = 2.5
)
```

<img src="fig/05-bayes-regression-rendered-plot-posterior-lines-1.png" alt="Scatter plot of sleep hours versus attention score overlaid with a semi-transparent fan of 100 posterior regression lines and a bold solid posterior mean regression line." style="display: block; margin: auto;" />

Notice how the fan of plausible lines is narrowest near the center of the data ($\approx 7$ hours of sleep) and flares wider toward the extremes (`5` and `9` hours), naturally capturing both intercept and slope uncertainty.

::::::::::::::::::::::::::::::::::::::: challenge

## Exercise 1: The JAGS Precision Trap

A colleague wants to put a broad $\mathcal{N}(0, \text{SD} = 100)$ prior on the slope `beta1`, and mistakenly writes:

```text
beta1 ~ dnorm(0, 100)
```

1. In JAGS, what **standard deviation** ($\sigma$) does a precision of `tau = 100` actually correspond to?
2. Modify `reg_model_string` so `beta1 ~ dnorm(0, 100)`, re-fit the JAGS model, and inspect `summary()` for `beta1`. What happened to the estimated effect of sleep?

::::::::::::::: solution

## Solution

1. Since $\tau = 1 / \sigma^2$, setting $\tau = 100$ implies $\sigma = 1 / \sqrt{100} = 0.10$! Far from being vague, `dnorm(0, 100)` expresses an overwhelming prior conviction that the true slope lies within roughly $\pm 0.20$ of zero.
2. Re-fitting with `beta1 ~ dnorm(0, 100)`:


``` r
tight_model_string <- "
model {
  for (i in 1:N) {
    y[i] ~ dnorm(mu[i], tau)
    mu[i] <- beta0 + beta1 * x[i]
  }
  beta0 ~ dnorm(0, 1.0E-4)
  beta1 ~ dnorm(0, 100)      # precision = 100 -> SD = 0.10!
  sigma ~ dunif(0, 50)
  tau <- 1 / pow(sigma, 2)
}
"

set.seed(303)
tight_conn <- textConnection(tight_model_string)
tight_mod <- jags.model(tight_conn, data = jags_data, n.chains = 3, n.adapt = 1000, quiet = TRUE)
close(tight_conn)
update(tight_mod, n.iter = 2000)
tight_samples <- coda.samples(tight_mod, variable.names = c("beta1"), n.iter = 5000)
summary(tight_samples)
```

``` output

Iterations = 3001:8000
Thinning interval = 1 
Number of chains = 3 
Sample size per chain = 5000 

1. Empirical mean and standard deviation for each variable,
   plus standard error of the mean:

          Mean             SD       Naive SE Time-series SE 
     0.0352553      0.0995752      0.0008130      0.0008129 

2. Quantiles for each variable:

    2.5%      25%      50%      75%    97.5% 
-0.15962 -0.03107  0.03513  0.10211  0.22967 
```

The posterior mean for `beta1` collapses from $\approx 3.28$ (`[1.60, 4.97]`) down to $\approx 0.04$ (`[-0.16, 0.23]`), completely overwhelming the data! Always double-check that normal precisions in JAGS use $\tau = 1 / \sigma^2$ (e.g., `1.0E-4` for $\text{SD} = 100$, or `1 / pow(100, 2)`).

:::::::::::::::::::::::::

## Exercise 2: Extending to Multiple Linear Regression

Our `sleep_attention` data frame also recorded each student's `stress_score`. Extend the JAGS model to a **multiple linear regression** predicting `attention_score` from both centered sleep (`sleep_c`) and centered stress (`stress_c`):

$$
\mu_i = \beta_0 + \beta_1 \, \text{sleep\_c}_i + \beta_2 \, \text{stress\_c}_i
$$

1. Create `stress_c <- sleep_attention$stress_score - mean(sleep_attention$stress_score)` and build a new data list `jags_data_mult` containing `y`, `x1`, `x2`, and `N`.
2. Add `beta2 * x2[i]` to `mu[i]` and give `beta2` a weakly informative `dnorm(0, 1.0E-4)` prior.
3. Run 3 chains (`2000` burn-in, `5000` monitored iterations) tracking `c("beta0", "beta1", "beta2", "sigma")`, check `gelman.diag()`, and compute the posterior probability that higher stress predicts *lower* attention (`beta2 < 0`).

::::::::::::::: solution

## Solution


``` r
sleep_attention$stress_c <- sleep_attention$stress_score - mean(sleep_attention$stress_score)

jags_data_mult <- list(
  y  = sleep_attention$attention_score,
  x1 = sleep_attention$sleep_c,
  x2 = sleep_attention$stress_c,
  N  = nrow(sleep_attention)
)

mult_model_string <- "
model {
  for (i in 1:N) {
    y[i] ~ dnorm(mu[i], tau)
    mu[i] <- beta0 + beta1 * x1[i] + beta2 * x2[i]
  }

  beta0 ~ dnorm(0, 1.0E-4)
  beta1 ~ dnorm(0, 1.0E-4)
  beta2 ~ dnorm(0, 1.0E-4)
  sigma ~ dunif(0, 50)
  tau <- 1 / pow(sigma, 2)
}
"

set.seed(303)
mult_conn <- textConnection(mult_model_string)
mult_mod <- jags.model(mult_conn, data = jags_data_mult, n.chains = 3, n.adapt = 1000, quiet = TRUE)
close(mult_conn)

update(mult_mod, n.iter = 2000)
mult_samples <- coda.samples(
  mult_mod,
  variable.names = c("beta0", "beta1", "beta2", "sigma"),
  n.iter = 5000
)

gelman.diag(mult_samples)
```

``` output
Potential scale reduction factors:

      Point est. Upper C.I.
beta0          1          1
beta1          1          1
beta2          1          1
sigma          1          1

Multivariate psrf

1
```

``` r
summary(mult_samples)
```

``` output

Iterations = 3001:8000
Thinning interval = 1 
Number of chains = 3 
Sample size per chain = 5000 

1. Empirical mean and standard deviation for each variable,
   plus standard error of the mean:

        Mean     SD Naive SE Time-series SE
beta0 73.208 0.7402 0.006044       0.005921
beta1  3.235 0.6892 0.005628       0.005628
beta2 -1.936 0.4075 0.003327       0.003303
sigma  4.926 0.5491 0.004484       0.006261

2. Quantiles for each variable:

        2.5%    25%    50%    75%  97.5%
beta0 71.762 72.716 73.202 73.698 74.690
beta1  1.863  2.777  3.242  3.690  4.582
beta2 -2.737 -2.211 -1.932 -1.662 -1.142
sigma  4.007  4.540  4.871  5.259  6.151
```

``` r
mult_mat <- as.matrix(mult_samples)
mean(mult_mat[, "beta2"] < 0)
```

``` output
[1] 1
```

- All $\hat{R}$ values are $\approx 1.00$, confirming clean convergence across the 3 chains.
- Accounting for stress reduces the estimated residual standard deviation `sigma` from $\approx 6.11$ down to $\approx 4.95$, estimates `beta1` (sleep) around `3.23`, and estimates `beta2` (stress) around `-1.94` (95% credible interval roughly `[-2.74, -1.14]`), with $> 99.9\%$ posterior probability that $\beta_2 < 0$.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- **JAGS** (via **`rjags`**) lets you write flexible Bayesian models directly in terms of likelihoods (`~`) and deterministic relationships (`<-`) when off-the-shelf tests are not enough.
- Normal distributions in JAGS (`dnorm(mu, tau)`) are parameterized by **precision** ($\tau = 1 / \sigma^2$), not standard deviation—always convert $\sigma$ to $\tau$ carefully.
- Mean-centering continuous predictors makes the intercept $\beta_0$ meaningful and improves MCMC mixing.
- Always run multiple chains and verify convergence with trace plots (`plot(samples)`), $\hat{R} < 1.05$ (`gelman.diag()`), and effective sample size (`effectiveSize()`) before interpreting posterior summaries or credible intervals.
- Converting MCMC chains with `as.matrix(samples)` allows direct calculation of posterior probabilities (e.g., `mean(post_mat[, "beta1"] > 2)`) and visualization of regression uncertainty.

::::::::::::::::::::::::::::::::::::::::::::::::::
