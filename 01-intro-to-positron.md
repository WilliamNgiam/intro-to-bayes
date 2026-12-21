---
title: "Introduction to Positron and Project Structure"
teaching: 30
exercises: 15
source: Rmd
---

:::: instructor

- The main goal of this episode is to get every learner comfortable navigating **Positron** with **R** and working inside a single, neatly organized project directory (`data/`, `scripts/`, `outputs/`, `reports/`) that they will use across the remaining episodes.
- Go slowly when opening the project folder (**File > Open Folder...**) and have helpers circulate to confirm two things on every laptop:
  1. Positron's left **Explorer** sidebar displays `INTRO-TO-BAYES-WORKSHOP` as the open workspace, and `getwd()` in the R Console points to that exact folder.
  2. Every learner has created the `data/`, `scripts/`, and `outputs/` subfolders inside `intro-to-bayes-workshop`.

::::::::::::

::::::::::::::::::::::::::::::::::::::: objectives

- Navigate Positron's core regions for R workflows: **Explorer**, **Editor**, **Console**, **Variables**, **Data Explorer**, **Plots**, and **Help**.
- Open a project folder as a workspace in Positron (**File > Open Folder...**) and understand how the **working directory** and relative paths work.
- Set up a clean, reproducible project directory structure (`data/`, `scripts/`, `outputs/`, and `reports/`) for the rest of the workshop.
- Write and execute R scripts line by line, inspect data frames in Positron's **Data Explorer**, and save generated outputs to the `outputs/` folder.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- How do I find my way around Positron when working with R?
- How should I organize my project folders (`data/`, `scripts/`, `outputs/`) for reproducible data analysis?
- Why should I use relative paths inside an open project folder rather than `setwd()`?
- How do I run R scripts and inspect variables, data frames, and plots in Positron?

::::::::::::::::::::::::::::::::::::::::::::::::::

## Welcome to Positron

Now that you have **R** and **Positron** installed (see the previous episode if you still need to install any tools), let's take a tour of the Positron workspace and set up the project folder we will use for the rest of the workshop.

[**Positron**](https://positron.posit.co/) combines a modern, fast code editor with dedicated tools built specifically for data analysis and statistical modeling in R:

- **Everything in one window**: Write R scripts, execute commands in the R Console, browse project folders, inspect objects in memory, and view statistical graphics side by side.
- **Folder-first projects**: Unlike RStudio (which uses `.Rproj` files), Positron treats **any folder you open** (**File > Open Folder...**) as a self-contained project workspace and automatically starts R in that folder's working directory.
- **Interactive Data Explorer**: View, sort, filter, and check summary distributions of any R data frame in a rich spreadsheet view without modifying the underlying data.

## A tour of the Positron interface

Launch **Positron**. Its window is divided into four main areas:

1. **Activity Bar & Primary Sidebar (Left)**
The main icons you will use from the sidebar are:
   - **Explorer** (folder icon): Browse, create, rename, and organize files and folders in your project.
   - **Search** (magnifying glass): Search for text or function names across every script in your project folder.
   - **Source Control** (branch icon) and **Extensions** (blocks icon): Manage Git version control and optional editor extensions.
   - *Coming from RStudio?* If you already have RStudio keyboard shortcuts in muscle memory, open Settings (<kbd>Ctrl</kbd> + <kbd>,</kbd> on Windows/Linux or <kbd>Cmd</kbd> + <kbd>,</kbd> on macOS) and search for **`RStudio Keymap`** to enable classic RStudio shortcuts!
2. **Editor Pane (Top Center)**
   - Where you write and save R scripts (`.R`) and R Markdown or Quarto documents (`.Rmd` / `.qmd`). Open a new file by pressing "New" in the top-left and simply selecting a file (such as a .R file for now).
   - Place your cursor on a line (or highlight multiple lines) and press <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (Windows/Linux) or <kbd>Cmd</kbd> + <kbd>Return</kbd> (macOS) to run the code in the R Console and advance to the next line.
3. **Console & Terminal Panel (Bottom Center)**
   - **Console**: Your live interactive R session. Using the **Interpreter picker** at the top of the Console (or top-right corner of the window), you can start a session or restart a clean R session (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>0</kbd>).
   - **Terminal**: Direct access to your operating system's command-line shell, rooted in your open project folder.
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

## Interacting with R in Positron

There are two ways to run R commands in Positron:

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

`getwd()` should end in `intro-to-bayes-workshop`, and `list.dirs(recursive = TRUE)` should list:

```text
[1] "."                 "./data"            "./outputs"
[4] "./outputs/data"    "./outputs/figures" "./reports"
[7] "./scripts"
```

If any folder is missing, create it with `dir.create("folder_name")` before moving on.

:::::::::::::::::::::::::

## Exercise 2: Scripts, Data Explorer, Plots, and Saving to `outputs/`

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
2. Expand `outputs/data/` in Positron's **Explorer** sidebar (left) to verify `beta_preview.csv` was saved in the right place!

::::::::::::::: solution

## Solution


``` r
max(beta_preview$theta)
```

``` output
[1] 0.964
```

1. Clicking the table icon next to `beta_preview` opens Positron's **Data Explorer**, displaying `25` rows, `2` columns, and summary column profiles at the top. Sorting `theta` from highest to lowest shows the largest value is **`0.964`**.
2. In the **Plots** pane, the scatter plot shows the 25 draws clustered around the $\text{Beta}(7, 3)$ theoretical mean of $7 / (7 + 3) = 0.70$, and `outputs/data/beta_preview.csv` appears cleanly inside `outputs/data/` while leaving `data/` untouched!

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- Opening a folder in Positron (**File > Open Folder...**) establishes your project workspace and sets R's working directory automatically—no `.Rproj` files or `setwd()` calls needed.
- Organize every project with separate folders for read-only raw **`data/`**, numbered **`scripts/`**, disposable generated **`outputs/`** (`outputs/data/` and `outputs/figures/`), and **`reports/`**.
- Run code from saved `.R` scripts using <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (Windows/Linux) or <kbd>Cmd</kbd> + <kbd>Return</kbd> (macOS) for reproducible analyses.
- Use Positron's **Variables** pane, interactive **Data Explorer**, **Plots** pane, and **Help** pane (`?function`) to inspect your R objects and outputs as you work.

::::::::::::::::::::::::::::::::::::::::::::::::::
