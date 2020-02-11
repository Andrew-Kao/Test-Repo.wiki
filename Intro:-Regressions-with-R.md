**Welcome!**

_Written for the Oeconomica 2019-2020 Cohort_

Things you be comfortable with:
* R basics (you know how to call functions, subset data, etc.)
* dplyr/tidyverse basics 
If you came to the prior two Oeconomica training sessions, you should be set.


## What is a Regression?

* Some quick visual intuition.
* Ordinary Least Squares (OLS) and 'linear' regression

Model:
_y = b0 + x1*b1 + e_



## Data

First, lets get our dataset:

Option 1:
`d <- read.csv("https://stats.idre.ucla.edu/wp-content/uploads/2019/02/elemapi2v2.csv")`

Option 2: Visit the link and download the dataset. Then:

`setwd('~/Downloads') 

data <- read.csv('elemapi2v2.csv')`

