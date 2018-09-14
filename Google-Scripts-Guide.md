We'll assume that you have no coding experience whatsoever.
By the end of this tutorial, we will have built a simple spreadsheet that tells us whether we can hit our fundraising goal this year or not, and if so, how many hours of work it will take.

# Setting Up
Start by creating a new Google Spreadsheet (can be in your Drive).

Title the sheet `Opportunities` and create the following headers: `Name`, `Amount`, `Status`, `Year`, and `Amount`.
Then, freeze the first row (View -> Freeze -> 1 row). 

Your spreadsheet should look like this:
![](https://image.ibb.co/jGzQn9/Screen_Shot_2018_09_13_at_5_32_13_PM.png)

Then, fill in some sample data. You can reference my [spreadsheet](https://docs.google.com/spreadsheets/d/1raZVLZpQhytAgDsXehxwx0m4bO0u6hSsKYv9Fz8TpgY/edit#gid=0) if you're too lazy to do it yourself, or want to take a look at what the finished data/code will look like.

Make a new sheet titled `Results`. Fill it out so it looks like this:
![](https://image.ibb.co/gxcQLU/Screen_Shot_2018_09_13_at_5_42_34_PM.png)

Next, go to (Insert -> Drawing) and make a nice looking button. I suggest the `Shape` tool + some text.

Now, we'll open up the Script editor.
Go to the menu, and select (Tools -> Script editor)

# Coding!

You'll see an intimidating screen that looks like this:

![](https://image.ibb.co/gfhBS9/Screen_Shot_2018_09_13_at_5_48_25_PM.png)

You might see this and ask: "What is a function?"

Well, good thing you asked. A function _executes_ or _runs_ some code, completing a task. For our simple task today, everything will be contained within one function, meaning everything will be place between these two brackets: "{" and "}" - the beginning and the end of the function. We will be calling plenty 

Let's give the function a good name. Change it from `myFunction` to `calculate`

## Hello World
We want our code to work as quickly as possible, so we're first going to type one line of code:
> Browser.msgBox("Hello World!")
Remember to place it between the brackets!

Next, go back to the spreadsheet, and right-click on the button. Click on the three dots, then `Assign Script`. Assign it the script `calculate` (or whatever you renamed the function to).

Now, click on the button. Go through the set-up instructions (give it permission, link your account etc.), and then there should be some magic.

## Variables and Spreadsheets

"What's a variable?" you might ask next, reading the header title. Good question! 
A variable is piece of information that is temporarily stored inside the computer - you need to define it, to give it a value, and then you can call on it later to retrieve the value, or change it. 
This might not seem very impressive, but it turns out to be an extremely powerful capability.

We're going to create a new variable right now. Type this, in the line above your `Hello World`:
> var year = 2018

This defines a variable named `year` with a value of "2018"
Alone, this variable doesn't do very much.

Let's make a second variable to see it in action! Try typing this right above the `Hello World`:
> var message = "This is pretty cool!"

Whenever we want to set a variable equal to some text, we need to surround it in quotes. (Note that we don't have to do this with numbers!)
Then, edit the `Hello World` line to say:
> Browser.msgBox(message)

Now, go back to the spreadsheet and press the button. What happened?

Next, define a variable named "opportunities" that is equal to this: `SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Opportunities")`

Then, define a variable named "results" that is equal to this: `SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Results")`

What do these variables do? They each correspond to a Sheet within our ActiveSpreadsheet (this is the Google Sheet). You'll see precisely what that means in a second.


Let's say we want our Message Box to display the funding goal in 2019. How might we do that?
Let's add another variable, like so:
> var goal2019 = results.getRange(2,3).getValue()
(Note: From now on, always leave the `Hello World` code at the very _bottom_ of the function)



