**Welcome!**

_Written for the Oeconomica 2019-2020 Cohort. Credit to [UCLA IDRE]( https://stats.idre.ucla.edu/r/seminars/introduction-to-regression-in-r/) for the dataset and structure._

Things you be comfortable with:
* R basics (you know how to call functions, subset data, etc.)
* dplyr/tidyverse basics 

If you came to the prior two Oeconomica training sessions, you should be set. You do not need to have any prior knowledge of regressions.


## What is a Regression?

* Some quick visual intuition.
* Ordinary Least Squares (OLS) and 'linear' regression

Why regression? Data -> Model to Predict/Estimate -> Real World Decision
* Prediction: How much will Dean Boyer have to pay when he buys the lake?
* Causality: Does a UChicago degree increase your future salary?

Model:
_y = b0 + x1*b1 + e_

We don't know the model in reality. We would like to know it, though, so we'll try to to come up with our best guess of it using the data available.

## Data

First, lets get our dataset:

Option 1:
`d <- read.csv("https://stats.idre.ucla.edu/wp-content/uploads/2019/02/elemapi2v2.csv")`

Option 2: Visit the link and download the dataset. Then:

`setwd('~/Downloads')` 

`data <- read.csv('elemapi2v2.csv')`


### Understanding/Visualizing the Data

Always your first step.

`summary(data)`

But what does this mean?

* snum:          school number
* dnum:          district number 
* api00:         api 2000, Academic performance index in 2000
* api99:         api 1999, Academic performance index in 1999
* growth:        growth from 1999 to 2000
* meals:         percentage of students who gets free meals
* ell:           english language learners
* yr_rnd:        year round school
* mobility:      percentage 1st year in school
* acs_k3:        avg class size k-3
* acs_46:        avg class size 4-6
* not_hsg:       parent not hsg
* hsg:           parent hsg
* some_col:      parent some college
* col_grad:      parent college grad
* grad_sch:      parent grad school
* avg_ed:        avg parent ed
* full:          percentage teachers with full credential
* emer:          percentage of teachers with emergency credential
* enroll:        number of students
* mealcat:       Percentage free meals in 3 categories

You are encouraged to pick your own variables that you think might be linked for the rest of the analysis.

Some histograms:

`hist(data$api00)`

`hist(data$ell)`

Some scatterplots:

`plot(data$ell,data$api00, pch = 20)`

Can you guess what the relationship is?

Also consider: boxplots, color for 3rd dimension etc.

## Simple Linear Regression

The standard call: `lm(y ~ x)`

`m1 <- lm(api00 ~ ell, data = data)`

To see output: `summary(m1)`

What is a residual? `error = y_actual - y_predicted`

* What matters: Coefficients, standard errors, p-values. 
* What doesn't matter (for us right now): Residual Standard errors, F-stats. 
* What never matters: R squared

(Errors are normally distributed, mean 0, some constant sd)

(Hypothesis testing)

To see under the hood: `ls(m1)` and then `m1$THING`

Confidence intervals: `confint(m1)`

Now, redo your scatter plot and then run this line of code:

`abline(m1, col = "blue")`

### Regression Diagnostics

We figure things out by looking at our measured error - the residual:

`plot(data$ell,m1$residuals, pch = 20)`

Errors should be random, and so should look random. In particular, look out for:
* outliers
* nonlinearities - any shape remaining?
* heteroskedasticity - are errors more dispersed in some places than others?

How do we fix this? Maybe later

Try `m1 <- lm(api00 ~ enroll, data = data)` and then graph the relationship (x,y) and residuals (x,residual) on a scatterplot. Why might this regression be deceiving?

### Variable Transformation

**Handling missing data:**

`small <- data %>%`

`  filter(!is.na(acs_46) & !is.na(api00))`

`plot(small$acs_46,small$api00, pch = 20)`

`m3 <- lm(api00 ~ acs_46, data = small)`

`summary(m3)`

`abline(m3, col = 'blue')`

`plot(small$acs_46,m3$residuals, pch = 20)`

**Top Coding**:
`small <- data %>%`

`  filter(!is.na(acs_46) & !is.na(api00)) %>%`

`  filter(small$acs_46 < 40)`

**Direct Transforms**:
* log (interpretation)
* percentages 
* polynomial (interpretation)


## Multiple Linear Regression

Oftentimes, we want to control for other effects:

`m2 <- lm(api00 ~  ell + col_grad, data = data)`

Interpretation: holding all else constant!

### Interactions:

First, `m4 <- lm(api00 ~  ell + yr_rnd, data = data)`

Notice anything different about `yr_rnd` as a variable (descriptives!)? Does our interpretation change?

Now interact:

`m4 <- lm(api00 ~  ell*yr_rnd, data = data)`
 
How do we interpret this? Slopes vs. intercepts. When not binary? 

## Causality

* Experiments
* Clever econometrics
* Otherwise, you have a long, long road ahead of you

Controlling for all `Z` such that `Z` affects both `Y` and `X`, reverse causality, and other sources of fun

* Instrumental Variables:  Rainfall, or draft number etc.
* Regression Discontinuity: Dell, Querubin (2017) - bombs and supercomputers or Asher, Novosad (2018) - roads and populations, also spatial
* Event study: Draca, Manchin, Witt (2011) - police and crime
* Difference in Difference: Card (1990) - Mariel Boatlift and Wages


* 