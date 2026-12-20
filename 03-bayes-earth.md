---
title: "Bayes on Earth: Updating Beliefs with Evidence"
teaching: 20
exercises: 15
source: Rmd
---

::::::::::::::::::::::::::::::::::::::: objectives

- Describe how Bayesian updating combines a prior distribution with observed data to form a posterior distribution.
- Explore how the posterior mean and 95% credible interval evolve as new observations arrive.
- Compare how different prior beliefs (weak, strong, or truncated) influence the posterior at small and large sample sizes.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- How do our beliefs about an unknown proportion change as we gather new observations?
- How much does our choice of prior matter when we have little data versus lots of data?
- What happens if a prior completely rules out the true value?

::::::::::::::::::::::::::::::::::::::::::::::::::

Inspired by Richard McElreath's classic globe-tossing example from *Statistical Rethinking*, the interactive explorer below lets you sample random points uniformly across the Earth's surface and watch a Beta prior update into a posterior distribution in real time.

Use the controls inside the explorer to draw single points or batches, adjust your prior parameters ($\alpha$ and $\beta$), try truncating the prior, or switch between sampling the whole Earth, a regional window, and continent comparisons.

<p style="margin-bottom: 0.75rem; font-size: 0.9rem;">
<a id="bayes-on-earth-link" href="files/bayes-on-earth.html" target="_blank" rel="noopener noreferrer">Open Bayes on Earth in a full browser tab ↗</a>
</p>

<div id="bayes-on-earth-container" style="width: 100%; margin: 0 0 1.5rem 0;">
<iframe id="bayes-on-earth-frame" src="files/bayes-on-earth.html" title="Bayes on Earth interactive Bayesian updating explorer" style="width: 100%; height: 1200px; border: 1px solid #e1e5dd; border-radius: 12px; background: #f7f7f1; display: block;"></iframe>
</div>

<script>
(function () {
  var frame = document.getElementById("bayes-on-earth-frame");
  var link = document.getElementById("bayes-on-earth-link");
  if (!frame) return;
  if (window.location.pathname.indexOf("/instructor/") !== -1) {
    var src = frame.getAttribute("src") || "";
    if (src.indexOf("../") !== 0) {
      frame.setAttribute("src", "../" + src);
      if (link) link.setAttribute("href", "../" + src);
    }
  }
  window.addEventListener("message", function (event) {
    if (event.source !== frame.contentWindow) return;
    if (event.data && event.data.type === "bayes-on-earth-height" && Number.isFinite(event.data.height)) {
      frame.style.height = Math.max(600, event.data.height) + "px";
    }
  });
})();
</script>

::::::::::::::::::::::::::::::::::::::: challenge

## Exercise 1: Updating from a Uniform Prior

1. Keep the experiment set to **Whole Earth** (water) and the prior set to **Uniform · Beta(1, 1)**, with the reference value hidden.
2. Click **Draw a point** one observation at a time for 10 draws. Before each click, predict how the posterior curve will shift if the next point lands on water versus land.
3. Now click **+100** and then **+1,000**. Watch what happens to the width of the 95% credible interval.
4. Click **Reveal map value** to compare your posterior against the proportion of water on the embedded map.

::::::::::::::: solution

## Discussion

- Individual draws can temporarily pull the posterior away from the true value, especially when the sample size is small.
- As the total number of observations grows, the posterior narrows around the true water proportion (approximately 71%) and the 95% credible interval shrinks substantially.
- With a $\text{Beta}(1, 1)$ prior and $s$ water observations and $f$ land observations, the posterior is simply $\text{Beta}(1 + s, 1 + f)$.

:::::::::::::::::::::::::

## Exercise 2: Same Data, Different Priors

1. Keep your existing sample (or draw 100 observations).
2. Without resetting the sample, switch **Your prior** between **Uniform · Beta(1, 1)**, **Water hunch · Beta(7, 3)**, and **Strong water belief · Beta(70, 30)**.
3. Drag the **Replay evidence** slider back to 5 observations, then 25, then 100, and compare how much each prior changes the posterior.

::::::::::::::: solution

## Discussion

- The prior has its strongest influence when the sample size is small, and a more concentrated prior like $\text{Beta}(70, 30)$ requires more data to overcome than $\text{Beta}(1, 1)$ or $\text{Beta}(7, 3)$.
- Because Bayesian updating is sequential, replaying the same observations under different priors shows how evidence gradually dominates the prior as observations accumulate.

:::::::::::::::::::::::::

## Exercise 3: Truncating the Prior

1. Set the prior back to **Uniform · Beta(1, 1)** and check **Truncate the prior** with **Lower = 0** and **Upper = 0.5**.
2. Click **Reveal map value** and draw several batches of **+100** observations.
3. Uncheck **Truncate the prior** to see the posterior for the exact same observations without the hard boundary.

::::::::::::::: solution

## Discussion

- A truncated prior assigns strictly zero probability outside $[0, 0.5]$. No matter how many observations you collect, Bayes' rule multiplies zero by the likelihood and still produces zero outside that interval.
- Instead of converging to the true proportion (~71%), the truncated posterior piles up against the upper boundary at 0.5. Removing the truncation immediately reveals where the evidence actually points.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- Each new observation updates a conjugate $\text{Beta}(\alpha, \beta)$ prior to a $\text{Beta}(\alpha + s, \beta + f)$ posterior.
- More observations reduce posterior uncertainty and narrow the 95% credible interval.
- Prior beliefs matter most when data are scarce, but assigning zero prior probability to a value makes it impossible for any amount of data to recover it.

::::::::::::::::::::::::::::::::::::::::::::::::::
