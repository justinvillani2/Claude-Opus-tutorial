Tutorial: Using Claude Opus 5.5 as an R Coding Assistant
================
Justin Villani

- [Overview](#overview)
- [1. Setup](#1-setup)
- [2. Worked example](#2-worked-example)
  - [Step 1: Write your own code](#step-1-write-your-own-code)
  - [Step 2: Ask Claude to check and explain the
    code](#step-2-ask-claude-to-check-and-explain-the-code)
  - [Step 3: Run the code](#step-3-run-the-code)
  - [Step 4: Understand each line](#step-4-understand-each-line)
  - [Step 5: Check the results](#step-5-check-the-results)
- [3. Tips and pitfalls](#3-tips-and-pitfalls)
- [4. References](#4-references)

## Overview

This tutorial shows how to use **Claude Opus 5.5** (Anthropic) to check,
explain, and verify your own R code.

**Example analysis:** comparing gene expression between **kidney** and
**liver** samples with t-tests.

**What you will learn:**

- How to ask Claude to review your code and explain it line by line
- How to run the analysis in R
- How to ask Claude to improve a plot’s formatting and readability
- How to verify Claude’s feedback instead of trusting it blindly

**Time needed:** about 15 minutes

------------------------------------------------------------------------

## 1. Setup

**What you need:**

| Item | Details |
|----|----|
| Claude account | Sign up at <https://claude.ai>. I used a Pro plan. Choose **Opus 5.5** from the model menu. |
| R and RStudio | Any recent version. No extra packages are needed. |
| Data file | Download `tissue_gene_expression.csv` from this repo. |

**Before you start:** put the CSV in the same folder as this Rmd file.
This folder is your *working directory*. Check it in R with `getwd()`.

> **Note:** If you use the Claude API instead of the website, never post
> your API key online.

------------------------------------------------------------------------

## 2. Worked example

### Step 1: Write your own code

I wrote R code that compares gene expression between kidney and liver
samples. The full code is in Step 3.

### Step 2: Ask Claude to check and explain the code

Open a **new chat** with Claude Opus 5.5. Paste this prompt, followed by
your code:

> Claude, can you check my code, my thought process, and explain to me
> what each line of code means? Is my process correct?

**Claude’s response:**

<figure>
<img src="step2a.png" alt="Claude’s review of my code (part 1)" />
<figcaption aria-hidden="true">Claude’s review of my code (part
1)</figcaption>
</figure>

<figure>
<img src="step2b.png" alt="Claude’s review of my code (part 2)" />
<figcaption aria-hidden="true">Claude’s review of my code (part
2)</figcaption>
</figure>

**Summary of Claude’s feedback:**

- The code and the overall process are correct.
- `t.test()` uses **Welch’s t-test** by default, which does not assume
  the two groups have equal variances.
- The t-test assumes roughly normal values and independent samples,
  which is reasonable here.
- Correcting with BH was the right call: 500 tests at p \< 0.05 would
  give about 25 false positives by chance.
- `data` is also a built-in R function name, so a name like `expr` would
  be clearer.

### Step 3: Run the code

**3a. Load the data and keep only kidney and liver samples**

``` r
data <- read.csv("tissue_gene_expression.csv")
table(data$tissue)
```

    ## 
    ##  cerebellum       colon endometrium hippocampus      kidney       liver 
    ##          38          34          15          31          39          26 
    ##    placenta 
    ##           6

``` r
kid_liv <- data[data$tissue %in% c("kidney", "liver"), ]
```

**3b. Test one gene (MAML1) and plot it**

``` r
t.test(MAML1 ~ tissue, data = kid_liv)
```

    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  MAML1 by tissue
    ## t = 7.8597, df = 59.777, p-value = 8.706e-11
    ## alternative hypothesis: true difference in means between group kidney and group liver is not equal to 0
    ## 95 percent confidence interval:
    ##  0.2863212 0.4818325
    ## sample estimates:
    ## mean in group kidney  mean in group liver 
    ##             9.020834             8.636757

``` r
boxplot(MAML1 ~ tissue, data = kid_liv, main = "MAML1: kidney vs liver",
        ylab = "Expression")
```

![](Claude-Opus-tutorial_files/figure-gfm/one-gene-1.png)<!-- -->

**3c. Test all 500 genes and correct for multiple testing**

``` r
genes <- names(kid_liv)[-1]
pvals <- sapply(genes, function(g) t.test(kid_liv[[g]] ~ kid_liv$tissue)$p.value)
padj  <- p.adjust(pvals, method = "BH")
sum(padj < 0.05)
```

    ## [1] 323

``` r
head(sort(padj))
```

    ##       ARMCX2      TBC1D16        IKBKG      RARRES2         VAT1         CD14 
    ## 1.979894e-22 7.790898e-22 1.037369e-21 1.160679e-21 3.288036e-21 9.819813e-21

**3d. Ask Claude to improve the plot**

I asked Claude:

> Can you make this boxplot easier to read? Add colors, clearer axis
> labels, and show the individual samples.

<figure>
<img src="step3d.png" alt="Claude’s suggestions for the plot" />
<figcaption aria-hidden="true">Claude’s suggestions for the
plot</figcaption>
</figure>

``` r
boxplot(MAML1 ~ tissue, data = kid_liv,
        col = c("lightblue", "salmon"),          # one color per tissue
        main = "MAML1 expression: kidney vs liver",
                xlab = "Tissue", ylab = "MAML1 expression", outline = FALSE)
stripchart(MAML1 ~ tissue, data = kid_liv,
           vertical = TRUE, method = "jitter",   # spread points so they don't overlap
           pch = 16, add = TRUE)                 # solid dots, drawn on top of the boxplot
```

![](Claude-Opus-tutorial_files/figure-gfm/better-plot-1.png)<!-- -->

### Step 4: Understand each line

| Code | What it does |
|----|----|
| `read.csv("tissue_gene_expression.csv")` | Loads the data. Each row is a sample. The first column is the tissue; the other 500 columns are genes. |
| `table(data$tissue)` | Counts the samples in each tissue (39 kidney, 26 liver). |
| `data[data$tissue %in% c("kidney", "liver"), ]` | Keeps only kidney and liver rows. The blank after the comma keeps all columns. |
| `t.test(MAML1 ~ tissue, data = kid_liv)` | Compares MAML1 between the two tissues. `~` means “split by.” |
| `boxplot(MAML1 ~ tissue, ...)` | Plots MAML1 for each tissue side by side. |
| `names(kid_liv)[-1]` | Lists all column names except “tissue,” giving the 500 genes. |
| `sapply(genes, function(g) ...)` | Runs a t-test on every gene and keeps only the p-values. |
| `p.adjust(pvals, method = "BH")` | Corrects for testing 500 genes at once (Benjamini–Hochberg). |
| `sum(padj < 0.05)` | Counts the significant genes. |
| `head(sort(padj))` | Shows the most significant genes. |
| `outline = FALSE` | Hides the boxplot’s outlier circles, since the dots already show every sample. |
| `col = c("lightblue", "salmon")` | Gives each tissue’s box its own color. |
| `xlab =`, `ylab =` | Labels the x- and y-axes. |
| `stripchart(..., method = "jitter", add = TRUE)` | Draws each sample as a dot, spread sideways so dots don’t overlap, on top of the boxplot. |

### Step 5: Check the results

**Results:**

| Result | Value |
|----|----|
| MAML1 mean, kidney vs. liver | 9.02 vs. 8.64 |
| MAML1 t-test | t = 7.86, p = 8.7 × 10⁻¹¹ |
| Significant genes (BH-adjusted p \< 0.05) | 323 of 500 |
| Top genes | ARMCX2, TBC1D16, IKBKG, RARRES2, VAT1 |

**How I verified them:** I calculated the kidney and liver means for
MAML1 myself with `tapply()`, and they matched the t-test output (9.02
vs. 8.64). The boxplot also shows kidney higher than liver, matching the
direction of the t-test. The 323 significant genes also matched a
separate calculation Claude ran in Python.

------------------------------------------------------------------------

## 3. Tips and pitfalls

**Common errors**

- **“cannot open file”:** the CSV is not in your working directory.
  Check with `getwd()`, then go to *Session → Set Working Directory*.
- **Shared code breaks on other computers:** don’t include `setwd()`
  with your own file path.

**Working with Claude**

- **Always run the code yourself.** Claude can suggest functions or
  arguments that don’t exist.
- **Be specific.** Name the dataset, the variables, and the test you
  want checked.
- **Claude catches formatting problems too.** It spotted an invalid
  chunk label in my code that would have stopped the file from knitting.

**Privacy**

- **Never paste patient data or unpublished lab data** into Claude. Use
  public or simulated data.

------------------------------------------------------------------------

## 4. References

- [Claude Opus 5.5
  overview](https://platform.claude.com/docs/en/models/opus-5-5/overview)
  (Anthropic documentation)
- [Claude Opus 5.5 System
  Card](https://www.anthropic.com/claude-opus-5-5-system-card)
  (Anthropic)
- [Claude Help Center](https://support.claude.com)
- [R documentation for
  `t.test()`](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/t.test.html)
