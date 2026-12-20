---
title: "Before We Start: Installing R and Positron"
teaching: 20
exercises: 10
source: Rmd
---

:::: instructor

- Ideally, learners complete the installations on this page *before* the workshop begins, so this episode serves as a quick conceptual welcome and a live verification check that **R**, **Positron**, **JAGS**, and the required R packages all launch without errors.
- Plan with helpers to circulate during the verification exercise—the two most common hiccups are:
  1. Installing Positron without installing R first (Positron's Console will show no R interpreter until R is installed).
  2. Installing the `rjags` R package before installing the standalone **JAGS** application on macOS or Windows (`library(rjags)` requires the system JAGS library).

::::::::::::

::::::::::::::::::::::::::::::::::::::: objectives

- Explain the difference between **R** (the programming language and statistical engine) and **Positron** (the Integrated Development Environment).
- Describe why script-based workflows in R support reproducible research.
- Install the current versions of **R**, **Positron**, and **JAGS** on macOS, Windows, or Linux.
- Install and verify the R packages used across the workshop (`tidyverse`, `here`, `BayesFactor`, `rjags`, and `coda`).

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- What are R and Positron, and why do we need to install both?
- Why use code scripts for statistical analysis instead of point-and-click menus?
- How do I install R, Positron, JAGS, and the required R packages on my computer?

::::::::::::::::::::::::::::::::::::::::::::::::::

## What is R? What is Positron?

The term **`R`** refers to both the statistical programming language and the software engine that executes code written in that language.

[**Positron**](https://positron.posit.co/) is a modern Integrated Development Environment (IDE) created by **Posit** (the team behind RStudio, Quarto, and the `tidyverse`) that makes writing R code, exploring datasets, and viewing plots much easier and more interactive.

To function properly, **Positron needs R installed on your computer**—R is the engine under the hood, while Positron is the dashboard and controls you interact with every day.

<figure>

<div class="row">

<div class="col-md-6">

<img src="fig/r-manual.jpeg" alt="Manual car gear shift representing working with base R alone." width="100%" style="display: block; margin: auto;" />

</div>

<div class="col-md-6">

<img src="fig/r-automatic.jpeg" alt="Automatic car gear shift representing the convenience of working with R inside Positron." width="100%" style="display: block; margin: auto;" />

</div>

</div>

<figcaption>

Positron extends what R can do and makes it much easier to write R scripts, explore tables, and inspect plots. <a href="https://unsplash.com/photos/D19rXKDUPYM">Left photo credit</a>; <a href="https://unsplash.com/photos/Wec3M4dY_LE">Right photo credit</a>.

</figcaption>

</figure>

## Why learn R for Bayesian statistics?

### Scripts beat pointing and clicking for reproducibility

The learning curve for writing code can feel steeper at first than clicking through menus in spreadsheet or GUI statistics software—but your analysis no longer depends on remembering a fragile sequence of button clicks. When new data arrive or a reviewer asks how a number was produced, you simply re-run your script.

Writing scripts also documents every decision in plain text—from data cleaning to prior choices—so collaborators (and your future self six months from now!) can inspect, verify, and build on your work.

### Rich ecosystem for Bayesian modeling and visualization

Beyond base R, more than 20,000 free, open-source packages on the **Comprehensive R Archive Network (CRAN)** extend R's capabilities. In this workshop, we will combine R's data manipulation and plotting tools (**`tidyverse`**) with dedicated Bayesian statistics tools—including **`BayesFactor`** for Bayes factor hypothesis testing and **`rjags`** / **`coda`** for flexible Markov chain Monte Carlo (MCMC) modeling.

## Installing R, Positron, and JAGS

Please install **R first**, then **Positron**, and finally **JAGS** (a standalone Gibbs-sampling engine used by R's `rjags` package in Episodes 04 and 05). Select the tab matching your operating system:

::: tab

### macOS

1. **Install R**
   - Go to [CRAN for macOS](https://cran.r-project.org/bin/macosx/).
   - Download the latest `.pkg` installer matching your Mac's processor:
     - **Apple Silicon (`arm64`)** for M1, M2, M3, or M4 Macs.
     - **Intel (`x86_64`)** for older Intel-based Macs.
   - Open the downloaded `.pkg` file and follow the prompts. *(ensure you have R 4.2 or newer).*
2. **Install Positron**
   - Go to the [Positron download page](https://positron.posit.co/download.html).
   - Download the macOS `.dmg` installer (Universal or matching your Mac architecture), open it, and drag **Positron** into your `Applications` folder.
3. **Install JAGS** *(required for Episodes 04 and 05)*
   - Download the latest `JAGS-4.x.y.dmg` from [JAGS on SourceForge (Mac OS X)](https://sourceforge.net/projects/mcmc-jags/files/JAGS/4.x/Mac%20OS%20X/) and run the `.pkg` installer inside.
   - *(Alternative if you use Homebrew in Terminal: `brew install jags`.)*

### Windows

1. **Install R**
   - Go to [CRAN for Windows](https://cran.r-project.org/bin/windows/base/) and click **Download R-4.x.x for Windows**.
   - Run the downloaded `.exe` file with the default options.
   - *(Already have R? Check `R.version.string` in R and update if your version is older than R 4.2.)*
2. **Install Positron**
   - Go to the [Positron download page](https://positron.posit.co/download.html).
   - Download the Windows `.exe` installer (the **User Installer** does not require administrator privileges) and run it.
3. **Install JAGS** *(required for Episodes 04 and 05)*
   - Go to [JAGS on SourceForge (Windows)](https://sourceforge.net/projects/mcmc-jags/files/JAGS/4.x/Windows/), download `JAGS-4.x.y.exe`, and run the installer.

### Linux (Ubuntu / Debian)

1. **Install R**
   - Follow [CRAN's Ubuntu/Debian instructions](https://cloud.r-project.org/bin/linux/) to add the current CRAN repository so you get a recent R release ($\ge$ 4.2), then install `r-base` and `r-base-dev`.
   - Install common system libraries required by `tidyverse` packages:
     ```bash
     sudo apt update
     sudo apt install -y libcurl4-openssl-dev libssl-dev libxml2-dev libfontconfig1-dev
     ```
2. **Install Positron**
   - Download the `.deb` (or `.rpm` on Fedora/RHEL) package for your architecture from the [Positron download page](https://positron.posit.co/download.html) and install it:
     ```bash
     sudo apt install ./Positron-*.deb
     ```
3. **Install JAGS** *(required for Episodes 04 and 05)*
   - Install JAGS from your distribution's package manager:
     ```bash
     sudo apt install -y jags
     ```

:::

## Installing the workshop R packages

Once R, Positron, and JAGS are installed:

1. Launch **Positron**.
2. Look at the **Console** pane at the bottom of the window. Positron automatically detects your R installation and starts an interactive R session displaying the R version banner and a `>` prompt.
   - *(If no session is active yet, click **Start Session** or the **Interpreter picker** in the top-right corner and select **R**.)*
3. Copy and paste the following command into Positron's **R Console** and press <kbd>Enter</kbd> (requires an internet connection):


``` r
install.packages(c("tidyverse", "here", "BayesFactor", "rjags", "coda"))
```

Depending on how many dependencies you already have installed, this may take a few minutes. Progress messages will scroll in the Console until the `>` prompt returns.

::::::::::::::::::::::::::::::::::::::::: callout

## What does each package do?

- **`tidyverse`**: A collection of packages (`readr`, `dplyr`, `tidyr`, `ggplot2`) for importing, wrangling, and plotting data.
- **`here`**: Builds reliable file paths relative to your project root folder across macOS, Windows, and Linux.
- **`BayesFactor`**: Computes Bayes factors and posterior samples for *t*-tests, ANOVAs, regression, and contingency tables.
- **`rjags` & `coda`**: Connect R to the **JAGS** MCMC engine and provide convergence diagnostics and posterior summaries for custom Bayesian models.

::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::: challenge

## Exercise: Verify Your Installation in Positron

Run the following lines in Positron's **R Console** to verify that your R version is up to date and that all required packages (including the link between `rjags` and system JAGS) load cleanly:


``` r
R.version.string

library(tidyverse)
library(here)
library(BayesFactor)
library(rjags)
library(coda)
```

::::::::::::::: solution

## What you should see

- `R.version.string` should report **R version 4.2.0 or newer**.
- `library(tidyverse)` prints the core attached packages (`ggplot2`, `dplyr`, `tidyr`, `readr`, etc.).
- `library(BayesFactor)` attaches `BayesFactor` and `coda`.
- `library(rjags)` prints **`Linked to JAGS 4.x.x`** and **`Loaded modules: basemod,bugs`**, confirming R can talk to your JAGS installation!
- If any package reports `Error in library(...) : there is no package called ...`, re-run `install.packages("package_name")` and check the Console output for error messages.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- **R** is the underlying statistical programming language and engine; **Positron** is the IDE we use to write scripts, inspect data, and view plots.
- Install **R** first, then **Positron**, and **JAGS** before installing the workshop R packages.
- Use `install.packages()` in Positron's R Console to install `tidyverse`, `here`, `BayesFactor`, `rjags`, and `coda`, and use `library()` to verify they load cleanly.

::::::::::::::::::::::::::::::::::::::::::::::::::
