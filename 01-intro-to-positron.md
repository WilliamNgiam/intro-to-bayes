---
title: "Introduction to Positron and Project Structure"
teaching: 40
exercises: 20
source: Rmd
---

:::: instructor

- The main goal of this episode is to get every learner comfortable navigating **Positron** with **R**, working inside a neatly organized project directory (`data/`, `scripts/`, `outputs/`, `reports/`), and tracking their work with **Git** and **GitHub**.
- Go slowly when opening the project folder (**File > Open Folder...**) and have helpers circulate to confirm three things on every laptop:
  1. Positron's left **Explorer** sidebar displays `INTRO-TO-BAYES-WORKSHOP` as the open workspace, and `getwd()` in the R Console points to that exact folder.
  2. Every learner has created the `data/`, `scripts/`, and `outputs/` subfolders inside `intro-to-bayes-workshop`.
  3. Learners switch from the **Console** tab (`>` R prompt) to the **Terminal** tab (`$` shell prompt) before running `git` commands—typing `git init` inside the R Console instead of the Terminal is the most common beginner slip!

::::::::::::

::::::::::::::::::::::::::::::::::::::: objectives

- Navigate Positron's core regions for R workflows: **Explorer**, **Source Control**, **Editor**, **Console & Terminal**, **Variables**, **Data Explorer**, **Plots**, and **Help**.
- Open a project folder as a workspace in Positron (**File > Open Folder...**) and understand how the **working directory** and relative paths work.
- Set up a clean, reproducible project directory structure (`data/`, `scripts/`, `outputs/`, and `reports/`) for the rest of the workshop.
- Initialize a **Git** repository from Positron's **Terminal**, make local commits, connect to **GitHub**, and push and pull remote changes.
- Write and execute R scripts line by line, inspect data frames in Positron's **Data Explorer**, and save generated outputs to the `outputs/` folder.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- How do I find my way around Positron when working with R?
- How should I organize my project folders (`data/`, `scripts/`, `outputs/`) for reproducible data analysis?
- How do I track changes with Git in Positron and sync my project with GitHub?
- Why should I use relative paths inside an open project folder rather than `setwd()`?
- How do I run R scripts and inspect variables, data frames, and plots in Positron?

::::::::::::::::::::::::::::::::::::::::::::::::::

## Welcome to Positron

Now that you have **R** and **Positron** installed (see the previous episode if you still need to install any tools), let's take a tour of the Positron workspace and set up the project folder we will use for the rest of the workshop.

[**Positron**](https://positron.posit.co/) combines a modern, fast code editor with dedicated tools built specifically for data analysis and statistical modeling in R:

- **Everything in one window**: Write R scripts, execute commands in the R Console, browse project folders, manage Git version control, inspect objects in memory, and view statistical graphics side by side.
- **Folder-first projects**: Unlike RStudio (which uses `.Rproj` files), Positron treats **any folder you open** (**File > Open Folder...**) as a self-contained project workspace and automatically starts R in that folder's working directory.
- **Interactive Data Explorer**: View, sort, filter, and check summary distributions of any R data frame in a rich spreadsheet view without modifying the underlying data.

## A tour of the Positron interface

Launch **Positron**. Its window is divided into four main areas:

1. **Activity Bar & Primary Sidebar (Left)**
The main icons you will use from the sidebar are:
   - **Explorer** (folder icon): Browse, create, rename, and organize files and folders in your project.
   - **Search** (magnifying glass): Search for text or function names across every script in your project folder.
   - **Source Control** (branch icon) and **Extensions** (blocks icon): Manage Git/GitHub version control and optional editor extensions.
   - *Coming from RStudio?* If you already have RStudio keyboard shortcuts in muscle memory, open Settings (<kbd>Ctrl</kbd> + <kbd>,</kbd> on Windows/Linux or <kbd>Cmd</kbd> + <kbd>,</kbd> on macOS) and search for **`RStudio Keymap`** to enable classic RStudio shortcuts!
2. **Editor Pane (Top Center)**
   - Where you write and save R scripts (`.R`) and R Markdown or Quarto documents (`.Rmd` / `.qmd`). Open a new file by pressing "New" in the top-left and simply selecting a file (such as a .R file for now).
   - Place your cursor on a line (or highlight multiple lines) and press <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (Windows/Linux) or <kbd>Cmd</kbd> + <kbd>Return</kbd> (macOS) to run the code in the R Console and advance to the next line.
3. **Console & Terminal Panel (Bottom Center)**
   - **Console**: Your live interactive R session. Using the **Interpreter picker** at the top of the Console (or top-right corner of the window), you can start a session or restart a clean R session (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>0</kbd>).
   - **Terminal**: Direct access to your operating system's command-line shell, rooted in your open project folder—where you can run system commands like `git`.
4. **Session Sidebar: Variables, Plots & Help (Right)**
   - **Variables**: Lists every object currently stored in R's memory (values, vectors, lists, models, and data frames). Click the **table icon** next to any data frame to open it in Positron's **Data Explorer**.
   - **Plots**: Displays R graphics and MCMC diagnostic plots, with toolbar buttons to step backward/forward through plot history, zoom, or export images.
   - **Help**: Displays R package and function documentation whenever you run `?function_name` (for example, `?round` or `?ttestBF`).

## Organizing a neat project directory structure

Before writing a single line of analysis code, it is good scientific practice to keep all files related to a study organized inside **one self-contained project folder**—called your **working directory**—with a clear, predictable subfolder layout.

### Opening your workshop folder in Positron

1. In Positron, click **File > Open Folder...**
2. Navigate to a convenient place on your computer (such as `Documents`), create a new folder named **`intro-to-bayes-workshop`**, and click **Open**.
   - *(If Positron asks "Do you trust the authors of the files in this folder?", click **Yes, I trust the authors**.)*
3. Check two places to confirm you are inside your project:
   - The **Explorer** sidebar on the left now shows **`INTRO-TO-BAYES-WORKSHOP`** at the top.
   - In the **R Console** at the bottom, type `getwd()` and press <kbd>Enter</kbd>—R prints the path ending in `intro-to-bayes-workshop`:


``` r
getwd()
```

### A clean folder layout for reproducible research

Across the rest of this workshop (and in your own research projects), we will organize our project folder using the following directory structure:

```text
intro-to-bayes-workshop/
├── README.md              # Brief description of the project, datasets, and script order
├── data/                  # Raw, read-only data files (NEVER modified or overwritten!)
├── scripts/               # R scripts numbered in order (e.g., 01_explore.R, 02_ttest.R)
├── outputs/               # Everything generated by your scripts
│   ├── data/              # Cleaned datasets, simulated tables, and MCMC summary CSVs
│   └── figures/           # Saved plots and posterior visualizations (.png, .pdf, .svg)
└── reports/               # R Markdown (.Rmd) or Quarto (.qmd) manuscripts and notes
```

Why separate folders this way?

- **Protect raw data (`data/` is read-only)**: For scientific transparency and provenance, raw data should *never* be edited by hand or overwritten by a script. All cleaning, filtering, and recoding happen through R scripts so every transformation is documented.
- **Keep generated files disposable (`outputs/`)**: Because everything inside `outputs/data/` and `outputs/figures/` is produced by code in `scripts/`, you could delete the entire `outputs/` folder tomorrow and regenerate every table and figure cleanly by re-running your scripts!
- **Number your scripts (`scripts/`)**: Prefixing script filenames with `01_`, `02_`, `03_` makes the analysis pipeline obvious at a glance to collaborators and your future self.

### Creating the folders from R in Positron

You can create subfolders by clicking the **New Folder** icon at the top of Positron's **Explorer** sidebar, or even faster by running `dir.create()` in Positron's **R Console** (keep all folder names lowercase for consistency across operating systems):


``` r
dir.create("data")
dir.create("scripts")
dir.create("outputs")
dir.create("outputs/data")
dir.create("outputs/figures")
dir.create("reports")
```

Watch Positron's **Explorer** sidebar on the left—all of your new folders appear immediately!

::::::::::::::::::::::::::::::::::::::::: callout

## Relative paths vs. `setwd()`

Once your project folder is open in Positron, always refer to files using **relative paths** measured from the root of `intro-to-bayes-workshop/`—for example:

- `"data/experiment_raw.csv"`
- `"outputs/data/cleaned_scores.csv"`
- `"outputs/figures/posterior_plot.png"`

Avoid putting hardcoded absolute paths like `setwd("C:/Users/Will/Desktop/workshop")` inside your scripts! Absolute paths break immediately on anyone else's computer (or even on your own computer if you rename or move the folder), whereas relative paths—or `here::here("outputs", "data", "cleaned_scores.csv")`—work everywhere.

::::::::::::::::::::::::::::::::::::::::::::::::::

## Version control with Git and GitHub in Positron

Now that our project folder is structured, let's put it under **version control** so every script and update we create during the workshop is tracked and backed up.

- **Git** is a version control system on your computer that records snapshots (**commits**) of your files over time—eliminating clutter like `analysis_final_v2_REAL.R` and letting you inspect or revert changes anytime.
- **[GitHub](https://github.com/)** hosts a remote copy of your Git repository online so you can back up your work, share reproducible code alongside papers, and collaborate across computers.

::::::::::::::::::::::::::::::::::::::::: callout

## Before starting: Check Git and your GitHub account

- Make sure you have a free account on [github.com](https://github.com/) and **Git** installed on your computer (pre-installed or available via Xcode Command Line Tools on macOS, `apt` on Linux, or [git-scm.com](https://git-scm.com/) on Windows).
- Notice the two tabs side by side in Positron's bottom panel: **Console** runs **R** commands (`>` prompt), whereas **Terminal** runs system shell commands like **`git`**. Switch to the **Terminal** tab (<kbd>Ctrl</kbd> + <kbd>&#96;</kbd>) whenever running `git` commands!

::::::::::::::::::::::::::::::::::::::::::::::::::

### 1. Configure Git and make your first commit in Positron's Terminal

Click the **Terminal** tab in Positron's bottom panel (next to **Console**). Notice that the terminal automatically opens inside your `intro-to-bayes-workshop` directory!

First, check that Git is available and tell Git your name and email address (if you have not configured Git on this computer before) so your commits are labeled properly:

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global init.defaultBranch main
```

Now initialize a new Git repository inside `intro-to-bayes-workshop`:

```bash
git init
```

Because **Git tracks files rather than empty folders**, let's create two helpful starter files right from **R** (or via **File > New File...**): a short `README.md` describing our folder structure and a `.gitignore` file telling Git to ignore temporary R session files:


``` r
writeLines(
  c("# Intro to Bayes Workshop", "", "Scripts and Bayesian analyses in Positron."),
  "README.md"
)
writeLines(c(".Rhistory", ".RData", ".DS_Store"), ".gitignore")
```

Switch back to the **Terminal** tab and run the core three-step Git workflow (**status $\rightarrow$ stage $\rightarrow$ commit**):

```bash
# 1. Inspect untracked and modified files
git status

# 2. Stage README.md and .gitignore for the next snapshot
git add README.md .gitignore

# 3. Record a permanent commit snapshot with a clear message
git commit -m "Initialize workshop project structure"
```

### 2. Connect to GitHub and push/pull remote changes

Because Positron is built on the Visual Studio Code foundation, its built-in **Source Control** view and GitHub authentication follow the exact workflow in the [VS Code Source Control Quickstart: Pushing and pulling remote changes](https://code.visualstudio.com/docs/sourcecontrol/quickstart#_pushing-and-pulling-remote-changes).

#### Publishing your repository to GitHub

1. Click the **Source Control** icon in Positron's left Activity Bar (the branching icon, or press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> on Windows/Linux / <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> on macOS).
2. Click **Publish Branch** (or open the Command Palette with <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> and select **`Publish to GitHub`**).
3. When prompted to sign in to GitHub, click **Allow**, authorize Positron in your web browser, and return to Positron.
4. Choose **Publish to GitHub private repository** (or **public repository** if you want it publicly visible) for `intro-to-bayes-workshop`.

Positron automatically creates the repository under your GitHub account, links it as your remote (`origin`), sets up upstream tracking for `main`, and pushes your initial commit!

*(Prefer linking a repository you already created on github.com from the Terminal? You can run `git remote add origin https://github.com/<your-username>/intro-to-bayes-workshop.git` followed by `git push -u origin main`.)*

#### Pushing and pulling remote changes

Once your local project is connected to GitHub, commits you make stay on your laptop until you push them. Following the [Pushing and pulling remote changes guide](https://code.visualstudio.com/docs/sourcecontrol/quickstart#_pushing-and-pulling-remote-changes), you can synchronize using either Positron's **Source Control** interface or the **Terminal**:

- **Staging and committing new edits**: After saving a file, you can either run `git add <file>` and `git commit -m "Message"` in the **Terminal**, or open the **Source Control** view, click **`+`** (*Stage Changes*) next to the file, type a commit message at the top, and click **Commit**.
- **Push** (*upload local commits to GitHub*): In the **Source Control** view, open **More Actions (`...`) > Push**—or run `git push` in the **Terminal**.
- **Pull** (*download and integrate remote commits from GitHub*): Open **More Actions (`...`) > Pull**—or run `git pull` in the **Terminal** (`Fetch` checks for remote updates without modifying your local files).
- **Sync Changes** (*pull then push in one click*): Click the **Sync Changes** button in the **Source Control** view (or the branch sync indicator showing incoming `↓` and outgoing `↑` commit counts in Positron's bottom-left Status Bar) to pull any remote updates from GitHub and push your local commits in one step!

## Interacting with R in Positron

Now switch Positron's bottom panel back from **Terminal** to the **Console** tab so you see R's `>` prompt. There are two ways to run R commands in Positron:

1. **Directly in the Console** (bottom panel): Great for quick one-off checks (like `?mean`, `getwd()`, or `list.files()`), though commands typed only in the Console are not saved when you close Positron.
2. **From an R script in the Editor** (top panel): The standard reproducible workflow. Save your commands in a `.R` file inside `scripts/` and send lines to the Console using <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (Windows/Linux) or <kbd>Cmd</kbd> + <kbd>Return</kbd> (macOS).

### Understanding R Console prompts

- **`>` (Ready prompt)**: R is ready for your next command.
- **`+` (Continuation prompt)**: R is still waiting for you to finish an incomplete command—almost always because of an unclosed parenthesis `(` or quotation mark `"`. If you get stuck at a `+` prompt, click inside the Console and press <kbd>Esc</kbd> to cancel and return to `>`.
- **Clearing the Console**: Press <kbd>Ctrl</kbd> + <kbd>L</kbd> inside the Console to clear old printed text without deleting any variables in memory.

### Creating your first script in `scripts/`

Let's walk through a complete mini-workflow in Positron:

1. Click **File > New File... > R File**.
2. Press <kbd>Ctrl</kbd> + <kbd>S</kbd> (or <kbd>Cmd</kbd> + <kbd>S</kbd> on macOS) and save the file inside your `scripts/` folder as **`scripts/01_positron_tour.R`**.

::::::::::::::::::::::::::::::::::::::: challenge

## Exercise 1: Verify Your Project Directory Structure

In Positron's **R Console**, run `getwd()` and `list.dirs(recursive = TRUE)` to confirm your workspace layout. Which folders appear in the output?

::::::::::::::: solution

## Solution


``` r
getwd()
list.dirs(recursive = TRUE)
```

`getwd()` should end in `intro-to-bayes-workshop`, and `list.dirs(recursive = TRUE)` should list your project folders (along with `.git` entries if `all.files` is enabled, though `list.dirs()` hides dot-folders like `.git` by default):

```text
[1] "."                 "./data"            "./outputs"
[4] "./outputs/data"    "./outputs/figures" "./reports"
[7] "./scripts"
```

If any folder is missing, create it with `dir.create("folder_name")` before moving on.

:::::::::::::::::::::::::

## Exercise 2: Scripts, Data Explorer, Plots, and Syncing with GitHub

Type (or paste) the following R code into your **`scripts/01_positron_tour.R`** file and execute it line by line with <kbd>Ctrl</kbd> + <kbd>Enter</kbd> / <kbd>Cmd</kbd> + <kbd>Return</kbd>:


``` r
# Simulate 25 draws from a Beta(7, 3) distribution
set.seed(42)
beta_preview <- data.frame(
  draw = 1:25,
  theta = round(rbeta(25, shape1 = 7, shape2 = 3), 3)
)

# Inspect the first 6 rows in the Console
head(beta_preview)
```

``` output
  draw theta
1    1 0.787
2    2 0.635
3    3 0.583
4    4 0.628
5    5 0.717
6    6 0.382
```

``` r
# Plot the draws in Positron's Plots pane
plot(
  beta_preview$draw,
  beta_preview$theta,
  pch = 19,
  col = "#15594f",
  ylim = c(0, 1),
  xlab = "Draw number",
  ylab = "Sampled proportion (theta)",
  main = "25 Draws from a Beta(7, 3) Distribution"
)
```

<img src="fig/01-intro-to-positron-rendered-ex2-positron-workflow-1.png" alt="Scatter plot of 25 draws from a Beta(7, 3) distribution clustered around the theoretical mean of 0.70." style="display: block; margin: auto;" />

Now save the generated table into `outputs/data/` from your script:


``` r
write.csv(beta_preview, file = "outputs/data/beta_preview.csv", row.names = FALSE)
```

1. Find `beta_preview` in Positron's **Variables** pane (right sidebar) and click its **table icon** to open the **Data Explorer**. Click the `theta` column header to sort descending—what is the largest sampled value?
2. Expand `outputs/data/` in Positron's **Explorer** sidebar (left) to verify `beta_preview.csv` was saved in the right place.
3. Save `scripts/01_positron_tour.R`, then commit and push your new script (and generated CSV) to GitHub using either Positron's **Terminal** (`git add`, `git commit`, `git push`) or the **Source Control** view (**Commit** $\rightarrow$ **Sync Changes**). Refresh your repository page on `github.com` to confirm your files appear online!

::::::::::::::: solution

## Solution


``` r
max(beta_preview$theta)
```

``` output
[1] 0.964
```

1. Clicking the table icon next to `beta_preview` opens Positron's **Data Explorer**, displaying `25` rows, `2` columns, and summary column profiles at the top. Sorting `theta` from highest to lowest shows the largest value is **`0.964`**.
2. In the **Plots** pane, the scatter plot shows the 25 draws clustered around the $\text{Beta}(7, 3)$ theoretical mean of $7 / (7 + 3) = 0.70$, and `outputs/data/beta_preview.csv` appears cleanly inside `outputs/data/` while leaving `data/` untouched.
3. In Positron's **Terminal** (or via **Source Control** + **Sync Changes**):

```bash
git status
git add scripts/01_positron_tour.R outputs/data/beta_preview.csv
git commit -m "Add first Positron tour script and Beta preview output"
git push
```

Refreshing `github.com/<your-username>/intro-to-bayes-workshop` shows both `scripts/01_positron_tour.R` and `outputs/data/beta_preview.csv` backed up in your remote repository!

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- Opening a folder in Positron (**File > Open Folder...**) establishes your project workspace and sets R's working directory automatically—no `.Rproj` files or `setwd()` calls needed.
- Organize every project with separate folders for read-only raw **`data/`**, numbered **`scripts/`**, disposable generated **`outputs/`** (`outputs/data/` and `outputs/figures/`), and **`reports/`**.
- Use Positron's **Terminal** tab (`git init`, `git status`, `git add`, `git commit`, `git push` / `git pull`) and **Source Control** view (**Publish to GitHub** and **Sync Changes**) to version-control your project and back it up on GitHub.
- Run code from saved `.R` scripts using <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (Windows/Linux) or <kbd>Cmd</kbd> + <kbd>Return</kbd> (macOS), and inspect objects using Positron's **Variables** pane, **Data Explorer**, **Plots** pane, and **Help** pane.

::::::::::::::::::::::::::::::::::::::::::::::::::
