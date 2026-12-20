---
title: 'Reference'
---

## Glossary and Function Reference

Quick cheat sheet of R, **`BayesFactor`**, and **`rjags` / `coda`** functions used across the workshop.

### Workspace and Project Management in Positron

- `getwd()` — print the active working directory (set automatically when you open a folder in Positron)
- `dir.create("path")` — create a new folder inside your project directory
- `list.dirs()` / `list.files()` — list directories or files in your workspace
- `install.packages("pkg")` — download and install a package from CRAN
- `library(pkg)` — load an installed package into your current R session
- `here::here("outputs", "data", "file.csv")` — build cross-platform paths relative to your project root

### Core R and Probability Building Blocks

- `<-` — assign a value or object to a name
- `function(arg1, arg2 = default) { ... }` — define a reusable custom function
- `c(...)` / `0:4` / `seq(from, to, length.out)` — construct vectors and numeric sequences
- `data.frame(...)` — construct a tabular data frame (click the table icon in Positron's **Variables** pane to open the **Data Explorer**)
- `head(x)` / `summary(x)` — inspect the first rows or column summaries of an object
- `mean(x)` / `sd(x)` / `median(x)` / `quantile(x, probs)` — compute descriptive and posterior summary statistics
- `tapply(values, group, fn)` — compute a summary function separately for each group level
- `rbeta(n, shape1, shape2)` / `rnorm(n, mean, sd)` / `runif(n, min, max)` — simulate random draws from Beta, Normal, and Uniform distributions
- `dbinom(x, size, prob)` — evaluate the Binomial likelihood of observing `x` successes in `size` trials

### Bayes Factor *t*-Tests (`BayesFactor`)

- `ttestBF(x, mu = 0)` — one-sample Bayesian *t*-test comparing $\mathcal{H}_1$ ($\delta \sim \text{Cauchy}(0, r)$) against $\mathcal{H}_0$ ($\mu = 0$)
- `ttestBF(x, y, paired = TRUE)` — paired-samples Bayesian *t*-test (takes vectors `x` and `y`, not `formula`)
- `ttestBF(formula = y ~ group, data = df, rscale = "medium")` — independent-samples Bayesian *t*-test (`"medium"`, `"wide"`, `"ultrawide"`, or numeric `rscale`)
- `1 / bf` — invert $BF_{10}$ into $BF_{01}$ to express relative evidence in favor of the null hypothesis
- `extractBF(bf, onlybf = TRUE)` — extract raw numerical Bayes factor values

### MCMC Modeling and Diagnostics (`rjags` and `coda`)

- `textConnection(model_string)` — pass an inline JAGS model string to `jags.model()` (remember to `close()` the connection afterward)
- `jags.model(file, data, n.chains = 3, n.adapt = 1000)` — compile a JAGS model and run sampler adaptation across multiple chains
- `update(jags_mod, n.iter = 2000)` — run burn-in iterations (discarded warm-up)
- `coda.samples(jags_mod, variable.names, n.iter = 5000)` — draw monitored posterior MCMC samples as an `mcmc.list`
- `plot(samples)` — plot multi-chain MCMC trace plots and posterior density curves in Positron's **Plots** pane
- `gelman.diag(samples)` — compute Gelman–Rubin $\hat{R}$ convergence statistics (target $\hat{R} < 1.05$, near `1.00`)
- `effectiveSize(samples)` — compute effective sample size (ESS) accounting for chain autocorrelation
- `as.matrix(samples)` — stack all MCMC chains into a single draws-by-parameters matrix for posterior probability and credible interval calculations
