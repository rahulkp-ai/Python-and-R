# R Programming Schedule

---

## Day 1: Introduction, Setup & R Basics

**Focus:** Getting R and RStudio running and understanding core syntax, variables, and basic data types.

### 1. Setup & Environment

- [ ] What is R? Features and applications in statistics and data science
- [ ] Installing R and RStudio (Windows / macOS / Ubuntu)
- [ ] Touring the RStudio IDE: Console, Source Editor, Environment, Plots/Packages
- [ ] Installing and loading packages (`install.packages()`, `library()`)
- [ ] Comments and getting help (`?function`, `help()`)

### 2. Core Syntax & Data Types

- [ ] Variables and assignment operators (`<-`, `=`)
- [ ] Basic data types: `numeric`, `integer`, `character`, `logical`, `complex`
- [ ] Checking and converting types (`class()`, `typeof()`, `as.numeric()`, etc.)
- [ ] Basic Input & Output (`print()`, `cat()`, `readline()`)

---

## Day 2: Operators, Control Flow & Functions

**Focus:** Controlling program execution and writing reusable code.

### 1. Operators

- [ ] Arithmetic operators (`+`, `-`, `*`, `/`, `^`, `%%`, `%/%`)
- [ ] Relational operators (`==`, `!=`, `<`, `>`, `<=`, `>=`)
- [ ] Logical operators (`&`, `|`, `!`, `&&`, `||`)
- [ ] Assignment and special operators (`%in%`, `:`)

### 2. Control Statements & Functions

- [ ] Decision making: `if`, `if-else`, `else if`, and vectorized `ifelse()`
- [ ] Loops: `for`, `while`, `repeat`
- [ ] Loop control: `break` and `next`
- [ ] Writing custom functions: syntax, arguments, default values, and `return()`
- [ ] Variable scoping (local vs. global)

---

## Day 3: Vectors & Matrices

**Focus:** Mastering R's fundamental 1D and 2D homogeneous data structures.

### 1. Vectors

- [ ] Creating vectors using `c()`, `seq()`, and `rep()`
- [ ] Vector indexing (1-based indexing), slicing, and negative indexing
- [ ] Logical subsetting and named vectors
- [ ] Vectorized operations and recycling rule

### 2. Matrices & Arrays

- [ ] Creating matrices with `matrix()`, `rbind()`, and `cbind()`
- [ ] Matrix dimensions, row/column names (`dim()`, `rownames()`, `colnames()`)
- [ ] Matrix indexing and basic matrix algebra (`%*%`, `t()`, `solve()`)
- [ ] Brief overview of multi-dimensional `array()`

---

## Day 4: Lists, Factors & Data Frames

**Focus:** Working with heterogeneous and tabular data.

### 1. Lists & Factors

- [ ] Creating and accessing lists (`[]`, `[[]]`, `$`)
- [ ] Modifying and combining lists
- [ ] Creating and ordering `factor()` variables for categorical data
- [ ] Inspecting and renaming factor levels

### 2. Data Frames

- [ ] Creating data frames with `data.frame()`
- [ ] Exploring structure (`str()`, `summary()`, `head()`, `tail()`, `dim()`)
- [ ] Accessing, adding, and deleting columns and rows
- [ ] Subsetting data frames with base R (`subset()`)

---

## Day 5: Importing, Exporting & Cleaning Data

**Focus:** Bringing real-world data into R and preparing it for analysis.

### 1. Data I/O

- [ ] Working directories (`getwd()`, `setwd()`) and RStudio Projects
- [ ] Reading/writing CSV files (`read.csv()`, `write.csv()`, `readr::read_csv()`)
- [ ] Importing Excel files (`readxl`) and saving R objects (`saveRDS()`, `readRDS()`)

### 2. Data Cleaning Essentials

- [ ] Handling missing values (`NA`, `is.na()`, `na.omit()`, imputation)
- [ ] Identifying and removing duplicate rows
- [ ] String manipulation basics with `paste()`, `grep()`, `gsub()`, and `stringr`
- [ ] Working with dates and times using `lubridate`

---

## Day 6: Data Manipulation with `dplyr` & `tidyr`

**Focus:** Transforming and reshaping data efficiently using the Tidyverse.

### 1. Data Wrangling with `dplyr`

- [ ] Using the pipe operator (`|>` or `%>%`)
- [ ] Core verbs: `filter()`, `select()`, `arrange()`, `mutate()`
- [ ] Aggregating data with `group_by()` and `summarise()`
- [ ] Combining datasets using joins (`left_join()`, `inner_join()`, `full_join()`)

### 2. Tidying Data with `tidyr`

- [ ] Wide vs. long data formats
- [ ] Reshaping data with `pivot_longer()` and `pivot_wider()`
- [ ] Splitting and combining columns (`separate()`, `unite()`)

---

## Day 7: Data Visualization (`base` & `ggplot2`)

**Focus:** Creating informative, publication-ready charts.

### 1. Quick Plots in Base R

- [ ] Histograms (`hist()`), boxplots (`boxplot()`), bar plots (`barplot()`), scatter plots (`plot()`)

### 2. Grammar of Graphics with `ggplot2`

- [ ] Core layers: Data, Aesthetics (`aes()`), and Geometries (`geom_*`)
- [ ] Scatter plots (`geom_point()`), line charts (`geom_line()`), bar charts (`geom_bar()` / `geom_col()`)
- [ ] Distributions: `geom_histogram()`, `geom_density()`, `geom_boxplot()`
- [ ] Customizing labels, themes, colors, legends, and faceting (`facet_wrap()`)
- [ ] Saving high-resolution plots with `ggsave()`

---

## Day 8: Probability & Statistical Analysis in R

**Focus:** Running core statistical summaries and hypothesis tests.

### 1. Descriptive Statistics & Distributions

- [ ] Mean, median, variance, standard deviation, quantiles, and correlation (`cor()`)
- [ ] Probability distributions (`rnorm()`, `dnorm()`, `pnorm()`, `rbinom()`)

### 2. Hypothesis Testing

- [ ] One-sample, two-sample, and paired t-tests (`t.test()`)
- [ ] Chi-square test of independence (`chisq.test()`)
- [ ] Analysis of Variance — ANOVA (`aov()`)
- [ ] Interpreting p-values and confidence intervals

---

## Day 9: Regression & Intro to Machine Learning

**Focus:** Building predictive models in R.

### 1. Regression Models

- [ ] Simple and multiple linear regression (`lm()`)
- [ ] Interpreting model summaries ($R^2$, coefficients, residuals) and diagnostic plots
- [ ] Logistic regression for classification (`glm(..., family = "binomial")`)

### 2. Machine Learning Basics

- [ ] Train/test data splitting
- [ ] Decision Trees (`rpart`) and Random Forests (`randomForest`)
- [ ] Model evaluation: confusion matrix, accuracy, and RMSE

---

## Day 10: Reporting, Reproducibility & Mini-Project

**Focus:** Sharing insights cleanly and tying all skills together.

### 1. Reproducible Reporting

- [ ] Creating dynamic reports with **R Markdown** / **Quarto**
- [ ] Mixing narrative text, code chunks, tables, and embedded `ggplot2` charts
- [ ] Rendering reports to HTML or PDF

### 2. Capstone Mini-Project

- [ ] Choose a real dataset (e.g., `mtcars`, `iris`, or a Kaggle CSV)
- [ ] Clean and transform the data using `dplyr` / `tidyr`
- [ ] Produce at least 3 visualizations with `ggplot2`
- [ ] Fit one statistical or predictive model and summarize findings in an R Markdown/Quarto report

---
