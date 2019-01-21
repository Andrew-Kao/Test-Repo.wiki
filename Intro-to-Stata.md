_This guide was written for UChicago's 2019 Oeconomica Cohort_

Stata is one of the programming languages that economists tend to favor when doing their work. As languages go, it is rather beginner friendly, but holds enough depth such that it can do (almost) anything that you'd want it to. 

Today, we're going to work through a simple example to get a feel for the language. By the end of the session, we'll have analyzed some data and done some economics!

## Accessing Stata: vLab

Stata does not come cheap. A standard license can cost you hundreds per year. Luckily, uChicago gives us a way to access Stata without paying for it; the downside is that it's a little annoying to get to. 

[vLab](https://academictech.uchicago.edu/vlab/) is how you're going to be accessing Stata today. I'll give you a few minutes to go through the website and set up the process. For reference, my Remote Desktop client looks like this when set up:

![](https://i.ibb.co/sQkP5kr/Screenshot-2019-01-08-at-7-13-06-PM.png)

Now, open up Stata (you can search for it in the Start menu), and we're ready to get going!

It's important to note that data on the server is temporary! Always back-up/save the files elsewhere when done, or you will lose your work. 


## Stata Basics and Loading Data

When you first open up Stata, you'll see a window with several sections. The large window in the center is called `Results` and is where the results of your work will be displayed. Right beneath it is the section called `Command`, where you can directly input commands to be executed.

In fact, you can try inputting the command `pwd` right now, and see what shows up in the `Results` section. It should return to you a file path, which is the location of your Working Directory. The Working Directory is the current default folder that Stata will use, so if you want to reference a file or anything, you'll usually want to place it in your Working Directory (or change your Working Directory to the folder containing the project with all your files).

Just as how Excel uses .xlsx for its own files, Stata uses .dta to store and read its files. Loading in a .dta is easy - just write `use filename` and the job is done. Keep in mind that Stata can only use one dataset at a time, so if you `use file1`, then you can't `use file2`, because Stata will get mad and tell you that this isn't allowed. This is an unfortunate limitation, and it means that whenever you want to `use` a new dataset, you have to specify the option `clear` for it to work; so `use file2, clear` is valid.

> A quick aside: Oftentimes, you won't be handed a .dta file to work with. See the Stata command `import delim`, which will let you handle CSVs and similar delimited file types, or just `import` more generally.

One really great thing about Stata is that it has tons of documentation. To access it, just type `help`. You can use this in conjunction with other functions, so `help use` will tell you how to use the `use` function. If you're ever confused about something, this should be the first thing you turn to.

Since we're just doing the basics today, we'll be using one of the default datasets provided by Stata. To load it, type 

`sysuse census, clear`

You might be slightly underwhelmed. Nothing really happened! However, if you look on the right side, under the sections `Variables` and `Properties`, you'll see that it's now filled with relevant information about the dataset! In Stata, a Variable is the name of a column, while an Observation is a row. In this case, each observation of our census dataset is a US State, with the variables corresponding to their names.

***

What if we actually want to see the data, like in a table? There are two ways to do this:
1. Press Data Browser in the menubar at the top of the screen
2. Type `br` (short for browse)
 
Both will pull up a new window containing the data itself. You can even directly edit the data here if you wish to, but we'll soon see much more powerful ways to do that than manual cell by cell edits.

It's often good practice to take a look at your data to get a sense of it before doing any analytical work. (Moreover, you'll want to run through descriptive statistics too, which is what we'll be covering in the next section)



***

The Do File Editor

So far, all we've done is use the command line. Normally, we want to execute many commands in sequence, and it would be tedious (and error prone!) to replicate this process by hand. Stata lets us create .do files which is just a sequence of commands that can be executed multiple times and easily edited.

To access the do file editor, just press the button labelled "Do-file Editor" on the menubar. For now, type in the line of code that will let us use the census data (remember to clear!) and try running it by pressing the `Do` button at the top right.

## Descriptive Statistics

The first step of any analysis process will involve understanding what your data actually is. To do that, you'll need some descriptives... for instance, what if wanted to know more about my pop variable? What's the largest number, or the average, or standard deviation?

The command `summary` is great for this purpose. Try adding `su pop` (su is short for summary) to your do file and running it again. What does the output show?

You can also get more detail like so: `su pop, d`

Note that summary only works on numeric variables.

Sometimes, you want to know all the values that a variable can take on, or how frequently some values appear compared to others. The `tabulate` function is great for this.

Try adding in the line `tab region` to your do file and see the output.

***

Sometimes, you don't want to view the entire dataset. Let's say we only wanted to know the distribution of large states by region, where large here means a population of over 1,000,000.

In that case, we can write `tab region if pop > 1000000`. You can add additional conditions, separating them using `&` (for and), and `|` (for or)

Other times, you'll want to see data for different segments at the same time. For instance, what if we wanted a summary of population by region? Here's where we use the `by` option. Oftentimes, you'll want to use `sort` in conjunction with `by`, or `bysort` (this is an idiosyncrasy of Stata. Just do it, or you'll see that Stata gets mad at you).

Try the line `bys region: su pop`  (bys is short for bysort)

***

That covers the bulk of basic data descriptives! With these tools, you can play around and figure out what your data is like in many scenarios. You might also want a snazzy visualization so that you (and others) can understand your data better, and we'll get to that later.

When you have time, also check out these related commands:
- describe
- codebook
- inspect

## Manipulating & Cleaning Data

Oftentimes, you won't have all of the variables that you would want from the original dataset, and you will have to manipulate your current data in order to get it into a form that would be suitable for your final analysis.

What if, for instance, you wanted to know the death rate per year? We can construct this variable using the `generate` command like so:

`gen deathRate = death/pop`

With generate, you can use most basic mathematical commands as expected. Others, such as as floor/ceiling function, or remainders, or logs, etc. can be used to (use the `help` function to find out the exact command name/specification if you're ever in doubt).

The `deathRate` variable that we have right now isn't terribly informative, since it's not like a typical person will have a .5% chance of dying. If we make the assumption that only people over the age of 65 die (which is strong, but properly not super far from the truth numerically), then we might want to overwrite our prior `deathRate` variable like so:

`replace deathRate = death/pop65p`

This is all good, but what if you come back to your dataset in the future? You might forget this new definition of `deathRate` and assume it's the old one! This is why it's important to document the changes that you make. One easy way to do this is to use the `label` command, like so:

`label var deathRate "Death rate for those over 65"`

If you go back to the main command line screen, you'll see the label appears on the right for your ease of use.

- keep, drop
- missing
- egen
- _n and _N and [_n - 1]

You can also compare two variables against each other
- twoway tab  (after gen _n or something like that)

## Regressions

## Visualizations

## Final Thoughts

Stata's great documentation extends to an extremely user friendly tutorial as well, which you can find [here](https://www.stata.com/manuals13/gsw1.pdf). It covers a lot of the basics here, and then goes further in the other manuals. They're well written and accessible to people with no programming experience.

Some suggested further topics to explore:
- local and global variables (and tempfiles): these give you much more power. You can start using loops, and generally write much more dynamic code once you understand these
- append and merge
- collapse and reshape
- program