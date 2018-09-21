We'll assume that you have no coding experience whatsoever.
By the end of this tutorial, we will have built a simple spreadsheet that tells us whether we can hit our fundraising goal this year or not, and if so, how many hours of work it will take.

# Setting Up
Start by creating a new Google Spreadsheet (can be in your Drive).

Title the sheet `Opportunities` and create the following headers: `Name`, `Amount`, `Status`, `Year`, and `Amount`.
Then, freeze the first row (View -> Freeze -> 1 row). 

Your spreadsheet should look like this:
![](https://image.ibb.co/jGzQn9/Screen_Shot_2018_09_13_at_5_32_13_PM.png)

Then, fill in some sample data. You can reference my [spreadsheet](https://docs.google.com/spreadsheets/d/1raZVLZpQhytAgDsXehxwx0m4bO0u6hSsKYv9Fz8TpgY/edit#gid=0) if you're too lazy to do it yourself, or want to take a look at what the finished data/code will look like. Just make sure that you only use two years - "2018" and "2019", and two statuses - "In Progress" and "Funded".

Make a new sheet titled `Results`. Fill it out so it looks like this:
![](https://image.ibb.co/gxcQLU/Screen_Shot_2018_09_13_at_5_42_34_PM.png)

Next, go to (Insert -> Drawing) and make a nice looking button. I suggest the `Shape` tool + some text.

Now, we'll open up the Script editor.
Go to the menu, and select (Tools -> Script editor)

# Coding!

You'll see an intimidating screen that looks like this:

![](https://image.ibb.co/gfhBS9/Screen_Shot_2018_09_13_at_5_48_25_PM.png)

You might see this and ask: "What is a function?"

Well, good thing you asked. A function _executes_ or _runs_ some code, completing a task. For our simple task today, everything will be contained within one function, meaning everything will be place between these two brackets: "{" and "}" - the beginning and the end of the function. We will be calling plenty of them today.

Let's give the function a good name. Change it from `myFunction` to `calculate`

## Hello World
We want our code to work as quickly as possible, so we're first going to type one line of code:

    Browser.msgBox("Hello World!")

Remember to place it between the brackets! 

(Tip: Programming is an extremely delicate art. If you make even one typo, you can break the entire program. However, I encourage you to not copy and paste from this guide, because a lot of the learning will come from typing it out yourself and understanding why things are typed the way they are)

Next, go back to the spreadsheet, and right-click on the button. Click on the three dots, then `Assign Script`. Assign it the script `calculate` (or whatever you renamed the function to).

Now, click on the button. Go through the set-up instructions (give it permission, link your account etc.), and then there should be some magic.

## Variables and Spreadsheets

"What's a variable?" you might ask next, reading the header title. Good question! 
A variable is piece of information that is temporarily stored inside the computer - you need to define it, to give it a value, and then you can call on it later to retrieve the value, or change it. 
This might not seem very impressive, but it turns out to be an extremely powerful capability.

We're going to create a new variable right now. Type this, in the line above your `Hello World`:

    var year = 2018

This defines a variable named `year` with a value of "2018"
Alone, this variable doesn't do very much.

Let's make a second variable to see it in action! Try typing this right above the `Hello World`:

    var message = "This is pretty cool!"

Whenever we want to set a variable equal to some text, we need to surround it in quotes. (Note that we don't have to do this with numbers!)
Then, edit the `Hello World` line to say:

    Browser.msgBox(message)

Now, go back to the spreadsheet and press the button. What happened?

Next, define a variable named "opportunities" that is equal to this: `SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Opportunities")`

Then, define a variable named "results" that is equal to this: `SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Results")`

What do these variables do? They each correspond to a Sheet within our ActiveSpreadsheet (this is the Google Sheet). You'll see precisely what that means in a second.


Let's say we want our Message Box to display the funding goal in 2019. How might we do that?
Let's add another variable, like so:
    
    var goal2019 = results.getRange(2,3).getValue()

(Note: From now on, always leave the `Hello World` code at the very _bottom_ of the function)

Next, edit the `Hello World` line so that it will display the value. Can you figure out how to do this?

**Challenge:** Make the message box also display text describing the value. (Hint: You can add text and a variable with the `+` sign)

## Control Statements and Cell Manipulation

Let's say we wanted to display the funding goal for each year. How would you do this?

Your first instinct might be to copy and paste our current code, and then modify it slightly so that the copy works for the 2018 value. Easy! This will work (try it if you have time to check your understanding!), but imagine if we had 20, or 200 years to go through. All of a sudden, this task doesn't sound so fun. 

Our solution today will be a **while** loop. A **while** loop will repeatedly execute a section of code, so long as a certain **condition** is _true_. 

In our case, we want to run our `Hello World` section of code **while** the year is less than or equal to 2019. Thus, our condition will look something like this: `(year <= 2019)`

Now, take the lines of your code beginning with `var goal2019` and `Browser.msgBox`, and surround them with a **while** loop like this:

    while (year <= 2019) {
      var goal2019 = results.getRange(2,3).getValue()
      Browser.msgBox("2019 goal: " + goal2019)
    }

See these brackets "{" "}"? By keeping our code within those brackets, we tell the program that this is the section of the code to repeat. We keep our **condition** inside the parentheses, right after the **while**.

But, this program still won't do what we want. Go ahead and modify your code so that it looks like this:

    while (year <= 2019) {
      var goal = results.getRange(2,year - 2016).getValue()
      Browser.msgBox(year + " goal: " + goal)
      year = year + 1
    }

Stare at it **while** you don't understand it, because it might be a bit hard to get at first. Some explanation is in order here. What does `results.getRange(2, year - 2016).getValue()` mean? 

First, `results.getRange(row, column)` gives us a specific cell within the sheet "Results" corresponding to the `row` and `column` that we give it. So, in this case, if `year` = "2018", then `results.getRange(2, year - 2016)` gives us the cell on the 2nd row and 2nd column (because 2018 - 2016 = 2). Take a look at the spreadsheet - this happens to be where the "Target Funding" for 2018 is! 

Next, we need to call the additional function `getValue()`, because the computer needs to know what to do with the cell (we could have called other functions, to change its value, make its text bold, or any number of other things). Thus, put together, it looks like: `results.getRange(2, year - 2016).getValue()`

You might be wondering, what about 2019? The brilliant thing about the **while** loop is that when we call it the second time, `year` = 2019 (why?). This time around, `results.getRange(2, year - 2016).getValue()` doesn't give us the cell on the 2nd row and the 2nd column, but instead, the cell on the 2nd row and the 3rd column. This is precisely what we want again!

Now, try running it. Does it work?

**Comprehension Check:** If you put 2021 in column D, with $1,000,000 Target Funding, will the program still properly report the data for all years? Why or why not? What if you put it in column E instead?

### Current Funding

Our next goal is to fill in row 3 of the sheet, called Current Funding. What will this involve? We will need the program to do a few things:
1. Find each donation in 2018 that is "Funded", and take the sum
2. Place that sum into the correct cell
3. Repeat this for 2019

This is going to require a new technique! The is the **if** statement. The **if** statement runs a section of code **if** the **condition** you give it is _true_.

For instance, you can try modifying your code to look like:

    while (year <= 2019) {
      var goal = results.getRange(2,year - 2016).getValue()
      if (year < 2019) {
        Browser.msgBox(year + " goal: " + goal)
      }
      year = year + 1
    }

Try running the code. Does it do what you would expect it to? **If** so, great! Delete the **if** statement. **If** not, keep looking at it until it makes sense.

Two quick things before we dive into it - first, to **set** the value of a cell to something different, we use the function `setValue()`. Remember `getValue()` from before? Yeah, it's like that. So:

     results.getRange(3,year - 2016).setValue(10)

will set the value of the cell on the 3rd row, (year - 2016) column to 10.

Second, to add more conditions, we can use an `and` or an `or` statement. They look like this: `&&` for `and`, and `||` for `or`. So, if we wanted to check if a `number` is both greater than 5 `and` less than 8, we would type this as our condition:

     (5 < number && number < 8)

Note that this won't work:

     (5 < number < 8)

Also, if we want to compare whether two things are `equal`, we use `==` to check, not `=`. Why? Because `=` is how we tell the program that we are forcing one thing to equal another. `==` is how we tell the computer to check whether two things are equal. So, to see whether our `number` is `equal` to 7, our condition would be:

     (number == 7)

We now have all the tools we need to get correctly fill out our "Current Funding". Hold on, because things are about to get complicated. If you're feeling particularly adventurous, you can go ahead and try to do it yourself. For the rest of us mortals, here's how we'll go about it:

Remember our 3 steps?
1. Find each donation in 2018 that is "Funded", and take the sum
2. Place that sum into the correct cell
3. Repeat this for 2019

Ok, let's work on step 1 first. How do we find each donation in 2018 that matches our **condition**? One way to do this is to use a **while** loop that checks **if** each row matches our **condition**.

That means we're going to need a variable that tracks which `row` we're currently on. Let's place it at the top of our original **while** loop and set it equal to 2 initially (why?)

Now, we need a **condition** for our **while** loop so it knows when to end. We can cheat a bit here and directly tell it what the maximum number of rows is (in my case, 9). We want to increase our `row` one at a time until it is less than or equal to the maximum. So, our new code should look something like this:

    var row = 2
    
    while (row <= 9) {
      row = row + 1
    }

(You can delete the `Hello World` line now, especially if you're going to be debugging and playing around with the code a lot)

We now have a program that will loop through each `row`, but how do we check if the donation in that `row` is of the correct "Year" and "Status"? This is where we'll need to write up an **if** statement. 

Take a few minutes and see if you can do it yourself or not.

![](https://www.probytes.net/wp-content/uploads/2018/01/20.png)

Did you manage to get it? Here's one solution that works:

      if (opportunities.getRange(row,4).getValue() == 2018 && opportunities.getRange(row,3).getValue() == "Funded") {
      }

Great, all we need now is a way to track how much "Current Funding" is at after each row. Maybe this one will be easier? 

(Hint: create a variable called `currentFunding` and set it equal to 0 outside of the second **while** loop)

![](https://s3.amazonaws.com/codementor_content/2015-Aug-week2/confusedfry.png)

That's step 1 complete. Now, let's do step 2:
> 2. Place that sum into the correct cell 

You should be able to do this in one line of code.

(Hint: Remember our function `setValue()`?)

Ok, time for step 3:
> 3. Repeat this for 2019

Let's make use of the **while** loop that we initially made, shall we? The one that has `(year <= 2019)` as its condition? You should only need to edit a few spots, and not add any new code to make this work.

![](https://s3.amazonaws.com/codementor_content/2015-Aug-week2/dunno.png)

All done? Congratulations! You've just learned the basics of how to code. Now, let's try applying these basics to the rest of the project.

## Everything Else

You now know everything you need to code up the rest of the spreadsheet yourself! 

Some requirements:
* Funding Gap = Target Funding - Current Funding
* Hours to Meet Goal should be a number when it is possible to meet the goal, and the text "Impossible to meet goal" when it is not.

Try working in pairs to finish up the project, and feel free to ask for help.



## Next Steps

Managed to finish it all? Congratulations, adulations, and much applause is in order! The good news is that the first hour of learning to code is always the hardest, and you got through it.

The even better news? There's still so much to learn out there! 

Google Scripts is built off of Javascript, so learning the basics of that is a good place to start. [w3schools](https://www.w3schools.com/js/) has a beginner friendly tutorial, but there are many others online. 

After you've learned about objects, I would recommend picking a project you're interested in and making it happen. Something like a trivia game, or a text-based RPG, are (relatively) simple and fun places to start.



## The Actual Code

    function calculate() {
      var year = 2018
      var message = "This is pretty cool!"

      var opportunities = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Opportunities")  
      var results = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Results")
  
      while (year <= 2019) {
    
        var currentFunding = 0
        var progressFunding = 0
        var hours = 0
        var row = 2
    
        while (row <= 9) {
          if (opportunities.getRange(row,4).getValue() == year && opportunities.getRange(row,3).getValue() == "Funded") {
       
            currentFunding = currentFunding + opportunities.getRange(row,2).getValue()
        
          } else if (opportunities.getRange(row,4).getValue() == year && opportunities.getRange(row,3).getValue() == "In Progress") {
            progressFunding += opportunities.getRange(row,2).getValue()
            hours += opportunities.getRange(row,5).getValue()
          }
      
         row = row + 1 
        }
    
        results.getRange(3,year - 2016).setValue(currentFunding)
    
        results.getRange(4,year - 2016).setValue(results.getRange(2,year - 2016).getValue() - currentFunding)
    
        if (progressFunding + currentFunding < results.getRange(2,year - 2016).getValue()) {
          results.getRange(5,year - 2016).setValue("Impossible to meet goal")
        } else {
          results.getRange(5,year - 2016).setValue(hours)
        }
      
    
        var goal = results.getRange(2,year - 2016).getValue()
        Browser.msgBox(year + " goal: " + goal)
        year = year + 1
      }
  
    }
