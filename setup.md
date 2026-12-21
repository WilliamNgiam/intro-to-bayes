---
title: Setup
---

## Setup instructions

Before attending the workshop, please install three programs—**R**, **Positron**, and **JAGS**—in that order, and then install the required **R packages** from inside Positron:

1. **[R](https://cran.r-project.org/)** is the underlying statistical computing language and engine.
2. **[Positron](https://positron.posit.co/)** is the graphical Integrated Development Environment (IDE) we use to write R scripts, explore data frames, and view plots. Install **R before Positron** so Positron detects your R installation automatically on first launch. (Optional: Positron will detect your RStudio installation automatically on first launch and use that to set-up your workspace.)
3. **[JAGS](https://sourceforge.net/projects/mcmc-jags/)** (*Just Another Gibbs Sampler*) is a standalone Markov chain Monte Carlo (MCMC) engine used for Bayesian parameter estimation and linear regression in Episodes 04 and 05. Install the standalone **JAGS** program *before* installing the `rjags` R package.

Follow the instructions below for your operating system, then complete the **Installing Workshop R Packages** step at the bottom.

::: tab

### macOS

1. Install or update R

- If you already have R installed, check your version by running `R.version.string` or `sessionInfo()` in R. Please ensure you have **R 4.2.0 or newer**.
- To install or update R, go to [CRAN for macOS](https://cran.r-project.org/bin/macosx/) and download the latest `.pkg` installer matching your Mac's processor:
  - **Apple Silicon (`arm64`)** for M1, M2, M3, or M4 Macs.
  - **Intel (`x86_64`)** for older Intel-based Macs.
- Double-click the downloaded `.pkg` file and follow the installer prompts.

2. Install Positron

- Go to the [Positron download page](https://positron.posit.co/download.html).
- Download the macOS `.dmg` installer, open it, and drag **Positron** into your `Applications` folder.
- Launch **Positron** from `Applications` to confirm it opens without error messages and starts an R session in the **Console** pane.

3. Install JAGS

- Go to [JAGS on SourceForge (Mac OS X)](https://sourceforge.net/projects/mcmc-jags/files/JAGS/5.x/Mac%20OS%20X/), download the latest `JAGS-5.x.y-universal.pkg` image, open it, and run the `.pkg` installer inside.
- *(Alternative if you use Homebrew in Terminal: `brew install jags`.)*

### Windows

1. Install or update R

- If you already have R installed, check your version by running `R.version.string` or `sessionInfo()` in R. Please ensure you have **R 4.2.0 or newer**.
- To install or update R, go to [CRAN for Windows](https://cran.r-project.org/bin/windows/base/), click **Download R-4.x.x for Windows**, and run the downloaded `.exe` installer with the default options.

2. Install Positron

- Go to the [Positron download page](https://positron.posit.co/download.html).
- Download the Windows `.exe` installer (the **User Installer** is recommended and does not require administrator privileges) and run it.
- Launch **Positron** to confirm it opens cleanly and starts an R session in the **Console** pane.

3. Install JAGS

- Go to [JAGS on SourceForge (Windows)](https://sourceforge.net/projects/mcmc-jags/files/JAGS/5.x/Windows/Rtools45/), download the latest `JAGS-5.x.y.exe`, and run the installer with the default settings.

### Linux (Ubuntu / Debian)

1. Install or update R

- Follow the instructions for your distribution on [CRAN for Linux](https://cloud.r-project.org/bin/linux/) to configure the official CRAN repository (distribution-default `r-base` packages are often out of date). Ensure you have **R 4.2.0 or newer**, and install both `r-base` and `r-base-dev`.
- On **Ubuntu / Debian**, also install the system libraries required to compile `tidyverse` packages:

```bash
sudo apt update
sudo apt install -y libcurl4-openssl-dev libssl-dev libxml2-dev libfontconfig1-dev
```

2. Install Positron

- Download the `.deb` (or `.rpm` for Fedora/RHEL) package matching your system architecture from the [Positron download page](https://positron.posit.co/download.html) and install it:

```bash
sudo apt install ./Positron-*.deb
```

- Launch **Positron** to confirm it detects R in the **Console** pane.

3. Install JAGS

- Install JAGS via your package manager:

```bash
sudo apt update && sudo apt install -y jags
```

:::

## Installing workshop R packages (for everyone)

After installing **R**, **Positron**, and **JAGS**, open **Positron** and check the **Console** pane at the bottom of the window (you should see the R startup banner and a `>` prompt; if not, click the **Interpreter picker** in the top-right corner and select **R**).

1. Run the following command in Positron's **R Console** to install all R packages used across the workshop (requires an internet connection):

```r
install.packages(c("tidyverse", "here", "BayesFactor", "rjags", "coda"))
```

2. Once installation finishes and the `>` prompt returns, verify that every package—including the connection between `rjags` and your system **JAGS** installation—loads without errors:

```r
R.version.string

library(tidyverse)
library(here)
library(BayesFactor)
library(rjags)
library(coda)
```

When `library(rjags)` runs, you should see **`Linked to JAGS 5.x.x`** and **`Loaded modules: basemod,bugs`** printed in the Console. All datasets used during the workshop are either built into R, embedded directly in the lesson, or simulated reproducibly in class—no separate data downloads are required!
