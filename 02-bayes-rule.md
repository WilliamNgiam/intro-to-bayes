---
title: "R Refresher and Bayes' Theorem"
teaching: 45
exercises: 25
source: Rmd
---

:::: instructor

- Learners in this episode have used R previously, so keep the R syntax review brisk and anchored directly to solving Bayesian probability problems rather than abstract toy exercises.
- Have everyone create `scripts/02_bayes_rule.R` inside their `intro-to-bayes-workshop` folder in **Positron** and run lines interactively (<kbd>Ctrl</kbd> + <kbd>Enter</kbd> / <kbd>Cmd</kbd> + <kbd>Return</kbd>), checking objects in the **Variables** pane, tables in the **Data Explorer**, and bar plots in the **Plots** pane.
- Before running the diagnostic screening calculation in Example 1, pause and ask learners to guess $P(\text{Condition} \mid \text{Positive})$ out loud—almost everyone guesses `90–95%`, which makes the `16.1%` result memorable.
- Emphasize how Example 2 (McElreath's 4-marble bag) leads directly into the next episode (*Bayes on Earth*): moving from 5 discrete marble proportions ($0, 0.25, 0.50, 0.75, 1$) to infinitely many proportions across $[0, 1]$ is the exact leap from discrete counting to continuous Beta updating!

::::::::::::

::::::::::::::::::::::::::::::::::::::: objectives

- Refresh core R building blocks in Positron—object assignment (`<-`), writing custom functions (`function()`), vectorized arithmetic, and data frames—by implementing Bayesian calculations from scratch.
- State **Bayes' Theorem** for conditional probabilities and distinguish the **prior**, **likelihood**, **marginal likelihood (evidence)**, and **posterior**.
- Write a reusable R function to compute posterior probabilities and perform sequential Bayesian updating across repeated observations.
- Apply Richard McElreath's *"Garden of Forking Data"* counting method (the blue and white marbles example from *Statistical Rethinking*) using vectorized R operations and data frames.
- Incorporate prior counts and connect discrete marble proportions to binomial likelihoods (`dbinom()`) and continuous proportion estimation.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- How does Bayes' Theorem invert a conditional probability from $P(\text{evidence} \mid \text{hypothesis})$ to $P(\text{hypothesis} \mid \text{evidence})$?
- How do I write a reusable R function with default arguments to automate Bayes' Theorem?
- Why can "counting the ways data could happen" (McElreath's blue and white marbles) produce a full posterior distribution?
- How do R's vectorized math and data frames make sequential Bayesian updating concise and transparent?

::::::::::::::::::::::::::::::::::::::::::::::::::

## Refreshing R through Bayes' Theorem

If you have used R in the past, the fastest way to shake off the rust is to put R's core building blocks—**objects**, **functions**, **vectors**, and **data frames**—straight to work on real Bayesian reasoning.

Open your `intro-to-bayes-workshop` folder in **Positron**, create a new R script (`File > New File... > R File`), and save it as **`scripts/02_bayes_rule.R`**. As we work through two classic Bayesian problems, run each block line by line with <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (Windows/Linux) or <kbd>Cmd</kbd> + <kbd>Return</kbd> (macOS).

---

## Example 1: Contingent probabilities and writing a Bayes function

### Inverting conditional probabilities

In everyday science and clinical practice, we constantly encounter **contingent (conditional) probabilities** written $P(A \mid B)$, read as *"the probability of $A$ given that $B$ occurred"*.

Crucially, **$P(A \mid B)$ is not the same as $P(B \mid A)$**:

- $P(\text{Positive test} \mid \text{Has condition})$ is how sensitive a test is when someone truly has a condition.
- $P(\text{Has condition} \mid \text{Positive test})$ is what a clinician or patient actually wants to know after seeing a positive result!

**Bayes' Theorem** gives us the exact mathematical rule for flipping one conditional probability into the other:

$$
P(A \mid B) = \frac{P(B \mid A)\, P(A)}{P(B)}
$$

When $A$ is a binary hypothesis (either $A$ is true, or $\neg A$—"not $A$"—is true), the denominator $P(B)$ is simply the total probability of observing $B$ across both possibilities (**the law of total probability**):

$$
P(B) = P(B \mid A)\, P(A) + P(B \mid \neg A)\, P(\neg A)
$$

Every piece of this formula has a name you will see throughout Bayesian statistics:

| Term | Meaning | Role |
| :--- | :--- | :--- |
| **$P(A)$** | **Prior probability** | How plausible $A$ was *before* seeing evidence $B$ (the base rate). |
| **$P(B \mid A)$** | **Likelihood** | How probable evidence $B$ is *if* $A$ is true (sensitivity / true-positive rate). |
| **$P(B \mid \neg A)$** | **False-positive rate** | How probable evidence $B$ is when $A$ is false ($1 - \text{specificity}$), weighted by $P(\neg A) = 1 - P(A)$. |
| **$P(B)$** | **Marginal likelihood** | Overall probability of observing $B$, which normalizes the result into a valid probability between `0` and `1`. |
| **$P(A \mid B)$** | **Posterior probability** | Updated plausibility of $A$ *after* observing evidence $B$. |

### Computing a screening problem with R objects

Suppose a cognitive screening test is used to detect a rare neurological condition that affects **1% of adults** in the general population:

- **Base rate (Prior)**: $P(\text{Condition}) = 0.01$ (so $P(\neg\text{Condition}) = 0.99$).
- **Sensitivity (Likelihood)**: If a person has the condition, the test comes back positive **95% of the time**, $P(\text{Positive} \mid \text{Condition}) = 0.95$.
- **False-positive rate**: If a person does *not* have the condition, the test still produces a false alarm **5% of the time**, $P(\text{Positive} \mid \neg\text{Condition}) = 0.05$ (95% specificity).

If a randomly selected adult tests **positive**, what is the probability they actually have the condition?

Let's refresh **object assignment (`<-`)** and basic arithmetic in R to compute the answer. Remember that `<-` assigns the value on the right to the object name on the left (use `snake_case` names, and `#` for comments):


``` r
# Assign known probabilities to named objects
prior      <- 0.01   # P(Condition)
likelihood <- 0.95   # P(Positive | Condition)
false_pos  <- 0.05   # P(Positive | No Condition)

# Total probability of a positive test: P(Positive)
p_positive <- (likelihood * prior) + (false_pos * (1 - prior))

# Posterior probability: P(Condition | Positive)
posterior  <- (likelihood * prior) / p_positive
round(posterior, 4)
```

``` output
[1] 0.161
```

Even with a "95% accurate" test, a single positive result only raises the probability of having the condition from **1%** to **`16.1%`**!

Why? Because `99%` of people do not have the condition: out of `10,000` people screened, roughly `95` of the `100` true cases test positive ($100 \times 0.95$), while roughly `495` of the `9,900` healthy people *also* test positive ($9900 \times 0.05$). Out of $95 + 495 = 590$ positive tests, only $95 / 590 \approx 16.1\%$ are true cases.

### Writing a reusable R function (`function()`)

Whenever you find yourself repeating a calculation with different inputs, wrap it in an **R function**! As a quick refresher, an R function has three parts:

1. **Name** (`calc_bayes`), assigned with `<-`.
2. **Arguments** inside `function(arg1, arg2 = default)`—inputs the caller supplies (with optional defaults).
3. **Body** inside `{ ... }`—the code that computes and returns the final result.

Let's write `calc_bayes()` in `scripts/02_bayes_rule.R` and run it so it appears under **Functions** in Positron's **Variables** pane:


``` r
calc_bayes <- function(prior, likelihood, false_pos) {
  p_evidence <- (likelihood * prior) + (false_pos * (1 - prior))
  posterior  <- (likelihood * prior) / p_evidence
  return(posterior)
}

# Call our new function with named arguments
post_test1 <- calc_bayes(prior = 0.01, likelihood = 0.95, false_pos = 0.05)
post_test1
```

``` output
[1] 0.1610169
```

Now watch how clean **sequential Bayesian updating** becomes. Suppose the same patient takes a **second, independent follow-up test** with the same sensitivity (`0.95`) and false-positive rate (`0.05`), and it *also* comes back positive. What prior should we use before the second test?

> *"Today's posterior is tomorrow's prior."*

We pass `post_test1` (`0.161`) directly into `calc_bayes()` as the new `prior`:


``` r
post_test2 <- calc_bayes(prior = post_test1, likelihood = 0.95, false_pos = 0.05)
round(post_test2, 4)
```

``` output
[1] 0.7848
```

After a second independent positive test, the posterior jumps from **`16.1%`** to **`78.5%`**!

::::::::::::::::::::::::::::::::::::::::: callout

## R Refresher: Vectorization works automatically inside your functions!

In R, arithmetic operators (`+`, `-`, `*`, `/`) are **vectorized**: if you pass a vector created with `c()` into `calc_bayes()`, R applies the formula element by element across the entire vector—no `for` loop required:


``` r
base_rates <- c(0.001, 0.01, 0.05, 0.10, 0.50)
round(calc_bayes(prior = base_rates, likelihood = 0.95, false_pos = 0.05), 3)
```

``` output
[1] 0.019 0.161 0.500 0.679 0.950
```

::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::: challenge

## Exercise 1: Extending Your Bayes' Theorem Function

Diagnostic tests in psychology and medicine are often reported in terms of **sensitivity** ($P(\text{Positive} \mid \text{Condition})$) and **specificity** ($P(\text{Negative} \mid \neg\text{Condition})$), where the false-positive rate is `1 - specificity`.

1. Write a new function called `bayes_screen(prior, sensitivity, specificity = 0.95)` that gives `specificity` a default value of `0.95`, converts `specificity` into `false_pos`, and returns the posterior probability.
2. Call `bayes_screen(prior = 0.01, sensitivity = 0.95)` (relying on the default specificity) to confirm it returns `0.1610169`.
3. How high would the test's `specificity` need to be (keeping `prior = 0.01` and `sensitivity = 0.95`) for a single positive test to exceed a `50%` posterior probability? Test `specificity = c(0.95, 0.98, 0.99, 0.995)`.

::::::::::::::: solution

## Solution


``` r
bayes_screen <- function(prior, sensitivity, specificity = 0.95) {
  false_pos  <- 1 - specificity
  p_positive <- (sensitivity * prior) + (false_pos * (1 - prior))
  (sensitivity * prior) / p_positive
}

# 2. Using the default specificity = 0.95
bayes_screen(prior = 0.01, sensitivity = 0.95)
```

``` output
[1] 0.1610169
```

``` r
# 3. Testing a vector of specificities
specs <- c(0.95, 0.98, 0.99, 0.995)
names(specs) <- specs
round(bayes_screen(prior = 0.01, sensitivity = 0.95, specificity = specs), 3)
```

``` output
 0.95  0.98  0.99 0.995 
0.161 0.324 0.490 0.657 
```

When a condition has a `1%` base rate, specificity must reach roughly **`99.05%`** (`false_pos < 0.0095`, matching the `0.01 * 0.95 = 0.0095` true-positive rate!) before a single positive test makes the condition more likely than not (`> 0.50`). At `specificity = 0.995`, the posterior reaches **`65.7%`**.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

---

## Example 2: McElreath's Blue and White Marbles (*Statistical Rethinking*)

Example 1 updated a single binary hypothesis ($A$ vs. $\neg A$). What if we want to compare **several competing hypotheses**—or estimate an unknown **proportion**—at the same time?

In Chapter 2 of *Statistical Rethinking*, Richard McElreath introduces Bayesian inference as **"The Garden of Forking Data"**—showing that Bayesian updating is fundamentally nothing more mysterious than **counting all the ways our data could happen** under each possible conjecture!

### Setting up the 4-marble bag problem

Imagine a bag containing **4 marbles**. Each marble is either **blue (`B`)** or **white (`W`)**, but we cannot peek inside. That leaves **five possible conjectures** about how many blue marbles ($0, 1, 2, 3,$ or $4$) are inside the bag:

| Conjecture | Bag contents | Blue marbles ($b$) | White marbles ($4 - b$) | Proportion blue ($p$) |
| :--- | :--- | :---: | :---: | :---: |
| 1 | `W W W W` | 0 | 4 | 0.00 |
| 2 | `B W W W` | 1 | 3 | 0.25 |
| 3 | `B B W W` | 2 | 2 | 0.50 |
| 4 | `B B B W` | 3 | 1 | 0.75 |
| 5 | `B B B B` | 4 | 0 | 1.00 |

Now we draw a marble at random, record its color, **put it back in the bag** (sampling with replacement), shake the bag, and repeat three times. Suppose we observe the sequence:

> **Draw 1: Blue (`B`) $\rightarrow$ Draw 2: White (`W`) $\rightarrow$ Draw 3: Blue (`B`)**

### Counting the branching paths with R vectors

How many distinct branching paths in the "garden of forking data" could produce **`B, W, B`** under a bag containing $b$ blue marbles and $4 - b$ white marbles?

- On **Draw 1 (`B`)**, there are **$b$** ways to pull a blue marble.
- On **Draw 2 (`W`)**, for *each* of those first draws, there are **$4 - b$** ways to pull a white marble.
- On **Draw 3 (`B`)**, for *each* path so far, there are **$b$** ways to pull a blue marble again.

Multiplying the choices across the three draws gives **$b \times (4 - b) \times b$** ways to produce `B, W, B`!

Let's use R's integer sequence operator (`0:4`), vectorized arithmetic, and a `data.frame` to compute the path counts and convert them into **posterior probabilities** (assuming all 5 bag compositions were equally plausible beforehand):


``` r
blue  <- 0:4
white <- 4 - blue

# Count ways to observe Blue, White, Blue for each conjecture
ways_bwb <- blue * white * blue

# Normalize counts so they sum to 1
marbles <- data.frame(
  bag        = c("W W W W", "B W W W", "B B W W", "B B B W", "B B B B"),
  blue       = blue,
  white      = white,
  prop_blue  = blue / 4,
  ways_bwb   = ways_bwb,
  post_bwb   = ways_bwb / sum(ways_bwb)
)

marbles
```

``` output
      bag blue white prop_blue ways_bwb post_bwb
1 W W W W    0     4      0.00        0     0.00
2 B W W W    1     3      0.25        3     0.15
3 B B W W    2     2      0.50        8     0.40
4 B B B W    3     1      0.75        9     0.45
5 B B B B    4     0      1.00        0     0.00
```

Click the **table icon** next to `marbles` in Positron's **Variables** pane to inspect it in the **Data Explorer**! Look at what simple counting just gave us:

- **`W W W W` (`0` blue)** and **`B B B B` (`4` blue)** each have **`0`** ways to produce both blue and white draws—they are logically ruled out (`post_bwb = 0.00`).
- **`B B B W` (`3` blue)** has $3 \times 1 \times 3 = 9$ ways (`9 / 20 = 0.45`), slightly edging out **`B B W W` (`2` blue)** with $2 \times 2 \times 2 = 8$ ways (`8 / 20 = 0.40`), while **`B W W W` (`1` blue)** remains plausible at $1 \times 3 \times 1 = 3$ ways (`3 / 20 = 0.15`).

### Updating with new evidence: Drawing one more marble

Now suppose we draw **one more marble** from the same bag, and it is **Blue (`B`)**!

We do **not** have to start over from Draw 1. Just as in Example 1, we simply multiply our existing counts (`ways_bwb`)—or equivalently our previous posterior (`post_bwb`)—by the number of ways each bag can produce the new observation (`blue`), and re-normalize so the column sums to `1`:


``` r
marbles$ways_bwbb <- marbles$ways_bwb * marbles$blue
marbles$post_bwbb <- round(marbles$ways_bwbb / sum(marbles$ways_bwbb), 3)

marbles[, c("bag", "ways_bwb", "post_bwb", "ways_bwbb", "post_bwbb")]
```

``` output
      bag ways_bwb post_bwb ways_bwbb post_bwbb
1 W W W W        0     0.00         0     0.000
2 B W W W        3     0.15         3     0.065
3 B B W W        8     0.40        16     0.348
4 B B B W        9     0.45        27     0.587
5 B B B B        0     0.00         0     0.000
```

Notice how `B B B W` (`3` blue marbles) strengthened from **`0.45`** to **`0.587`** (`27 / 46`), while `B W W W` (`1` blue marble) dropped from **`0.15`** to **`0.065`** (`3 / 46`).

### Incorporating non-uniform prior information

So far, we treated all 5 bag compositions as equally plausible beforehand (a **uniform prior**). Now consider McElreath's next twist: suppose an insider at the marble factory tells you that **blue marbles are rare**, though every bag contains at least one marble of each color—specifically, for every **1** bag of `B B B W` the factory produces, it makes **2** bags of `B B W W` and **3** bags of `B W W W` (and **0** all-white or all-blue bags):


``` r
factory_prior <- c(0, 3, 2, 1, 0)

# Multiply ways to produce the data by prior factory counts, then normalize
unstd_posterior      <- marbles$ways_bwbb * factory_prior
marbles$post_factory <- round(unstd_posterior / sum(unstd_posterior), 3)

marbles[, c("bag", "ways_bwbb", "post_bwbb", "post_factory")]
```

``` output
      bag ways_bwbb post_bwbb post_factory
1 W W W W         0     0.000        0.000
2 B W W W         3     0.065        0.132
3 B B W W        16     0.348        0.471
4 B B B W        27     0.587        0.397
5 B B B B         0     0.000        0.000
```

Look at that general recipe—it is the **universal engine of Bayesian grid updating**:

1. Define your grid of parameter values (`prop_blue`).
2. Multiply **`prior * likelihood`** (unstandardized posterior) at every grid value.
3. Divide by **`sum(unstd_posterior)`** so the posterior probabilities sum to `1`!

Because `B B W W` bags are twice as common at the factory as `B B B W` bags, the prior pulls the peak posterior back from `B B B W` (`0.397`) to **`B B W W` (`0.471`)**.

### Visualizing the marble posteriors in Positron

Let's compare the uniform-prior posterior (`post_bwbb`) against the factory-prior posterior (`post_factory`) side by side in Positron's **Plots** pane using `barplot()`:


``` r
posterior_matrix <- rbind(
  `Uniform prior` = marbles$post_bwbb,
  `Factory prior` = marbles$post_factory
)
colnames(posterior_matrix) <- marbles$bag

barplot(
  posterior_matrix,
  beside = TRUE,
  col = c("#267c70", "#c88740"),
  border = NA,
  ylim = c(0, 0.7),
  xlab = "Bag composition (4 marbles)",
  ylab = "Posterior probability",
  main = "Posterior Plausibility After Observing B, W, B, B"
)
legend(
  "topleft",
  legend = c("Uniform prior", "Factory prior (0, 3, 2, 1, 0)"),
  fill = c("#267c70", "#c88740"),
  border = NA,
  bty = "n"
)
```

<img src="fig/02-bayes-rule-rendered-plot-marbles-posterior-1.png" alt="Grouped bar plot comparing posterior probabilities across the five marble bag compositions after observing B, W, B, B under a uniform prior versus the factory prior." style="display: block; margin: auto;" />

::::::::::::::::::::::::::::::::::::::::: callout

## R Refresher: Writing the same table pipeline with `dplyr`

If you prefer **`tidyverse`** pipelines, R 4.1+ includes the built-in native pipe **`|>`** (which works just like `%>%` from `magrittr`, passing the result on the left as the first argument to the function on the right):


``` r
library(tidyverse)

tibble(bag = c("W W W W", "B W W W", "B B W W", "B B B W", "B B B B"),
       blue = 0:4) |>
  mutate(
    white     = 4 - blue,
    ways_bwbb = (blue^3) * white,
    posterior = ways_bwbb / sum(ways_bwbb)
  )
```

::::::::::::::::::::::::::::::::::::::::::::::::::

### Looking ahead: From 4 marbles to *Bayes on Earth*

Pause and notice what we just estimated in the marble bag problem: the unknown **proportion of blue marbles** $p \in \{0, 0.25, 0.50, 0.75, 1\}$.

- If a bag had **100 marbles**, our grid of proportions $p = 0, 0.01, 0.02, \dots, 1.00$ would have `101` bars instead of `5`.
- If we shrink the grid spacing all the way to a **continuous proportion** $\theta \in [0, 1]$—such as **the proportion of Earth's surface covered by water ("blue") versus land ("white")**—our bar chart becomes the smooth **Beta posterior density curve** you will explore interactively in the very next episode (*Bayes on Earth*)!

::::::::::::::::::::::::::::::::::::::: challenge

## Exercise 2: Counting Paths vs. Binomial Likelihoods (`dbinom()`)

Suppose you pick up a different 4-marble bag (starting with a **uniform prior** over the 5 possible compositions `0:4` blue marbles) and draw 4 marbles with replacement, observing **`W, W, W, B`** (three white marbles and one blue marble).

1. Using vectorized R math (`blue <- 0:4` and `white <- 4 - blue`), compute the number of ways each bag can produce `W, W, W, B` and normalize to find the 5 posterior probabilities. Which bag composition is most plausible?
2. Instead of counting raw marble pathways, compute the **binomial probability** of observing `x = 1` blue draw out of `size = 4` draws for each bag's blue proportion `p <- (0:4) / 4` using R's built-in `dbinom(x = 1, size = 4, prob = p)`. Normalize `likelihood / sum(likelihood)`—how does it compare to your answer in Step 1?

::::::::::::::: solution

## Solution


``` r
blue  <- 0:4
white <- 4 - blue

# 1. Counting branching pathways for W, W, W, B
ways_wwwb <- (white^3) * blue
post_ways <- ways_wwwb / sum(ways_wwwb)

# 2. Using binomial probabilities dbinom() for 1 blue in 4 draws
p          <- blue / 4
likelihood <- dbinom(x = 1, size = 4, prob = p)
post_binom <- likelihood / sum(likelihood)

data.frame(
  bag        = c("W W W W", "B W W W", "B B W W", "B B B W", "B B B B"),
  prop_blue  = p,
  ways_wwwb  = ways_wwwb,
  post_ways  = round(post_ways, 4),
  post_binom = round(post_binom, 4)
)
```

``` output
      bag prop_blue ways_wwwb post_ways post_binom
1 W W W W      0.00         0    0.0000     0.0000
2 B W W W      0.25        27    0.5870     0.5870
3 B B W W      0.50        16    0.3478     0.3478
4 B B B W      0.75         3    0.0652     0.0652
5 B B B B      1.00         0    0.0000     0.0000
```

- **`B W W W` (`1` blue, `3` white; $p = 0.25$)** is the most plausible bag (`27 / 46 = 0.5870`), followed by `B B W W` (`0.3478`) and `B B B W` (`0.0652`), while `W W W W` and `B B B B` have strictly `0` probability.
- `post_ways` and `post_binom` are **identical**! Dividing each pathway count by $4^4 = 256$ (and multiplying by $\binom{4}{1} = 4$ orderings) cancels out completely when we normalize by `sum(...)`—showing why probability likelihoods are simply scaled pathway counts.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- **Bayes' Theorem** updates a prior probability $P(A)$ with the likelihood of observed evidence $P(B \mid A)$ to produce the posterior probability $P(A \mid B) = P(B \mid A) P(A) / P(B)$.
- Wrapping repeated formulas inside custom R functions (`function(arg1, arg2 = default) { ... }`) makes sequential updating (*"today's posterior is tomorrow's prior"*) and vectorized sensitivity checks effortless.
- McElreath's **blue and white marbles** example shows that Bayesian inference counts all the ways observed data can arise under each candidate conjecture: multiply `prior * likelihood` across a grid of hypotheses and divide by `sum(...)` to normalize.
- Moving from a 4-marble bag ($p \in \{0, 0.25, 0.5, 0.75, 1\}$) to a continuous proportion $\theta \in [0, 1]$ bridges discrete grid counting directly to continuous Beta-Binomial updating on the globe.

::::::::::::::::::::::::::::::::::::::::::::::::::
