# Google Data Analytics Professional
# [Analyze Data to Answer Questions](https://www.coursera.org/learn/analyze-data/home/module/1)

# WEEK2 - Formatting and adjusting data
As you move closer to analyzing your data, you’ll want to have the data formatted and ready to go. In this part of the course, you’ll learn all about converting and formatting data, including how SQL queries can help you combine data. You’ll also find out the value of feedback and support from your colleagues and how it can lead to new learning that you can apply to your work.
## Learning Objectives
* Demonstrate an understanding of what is involved in the conversion and formatting of data
* Demonstrate an understanding of the use of spreadsheets and SQL queries to combine multiple pieces of data
* Discuss the importance of seeking feedback and support from others

## Convert and format data
### Getting started with data formatting
Hey, it's great to have you back! You've learned so much already, and now you're ready to start analyzing data. Coming up, we'll cover some final things you'll need to do for your analysis to make sure your data is formatted and adjusted correctly.

We'll start converting and formatting your data; using data validation in spreadsheets; and conditional formatting. You'll also learn how to combine multiple pieces of data. And finally, we'll talk about how to get support during your analysis and find resources whenever you're stuck.

These skills will help make sure that your data analysis process is as smooth as possible. And even when it isn't, you'll know how to tackle any problems that might come up.

A big piece of being an analyst is troubleshooting and problem-solving. You're as good of an analyst as your ability to ask the right questions, which is why we'll spend some time learning about problem-solving strategies you can use during analysis. So whenever you're ready to start learning about data formatting and solving problems, head to the next video, and we'll get started.



### From on type to another
Hey there! So far, we've learned about typecasting data with SQL as a way of converting data from one type to another in databases. Now I want to check out another way to format data types within spreadsheets. In this video, we'll talk more about why making sure your data is formatted properly is so important and how to format numbers and convert units of measurement in your spreadsheets. Let's get started.

Sometimes, you need to convert data when you're working with spreadsheets. That might mean changing numbers into dates, strings, percentages, or even currency. It's important to double check that all of your data is in the right format for your analysis. Sometimes even after cleaning and processing data, it still might not be in the right format you need.

Let's think back to the table with movie data from before. 

> Would you like to follow along with the instructor using the same spreadsheet? To use the template for this spreadsheet, click the link below <br>
[Movie Data Starter Project](https://docs.google.com/spreadsheets/d/1FLaUmMn62YlHYihV6pK1DJqWcFYCnuoqoxFWmm_o5b0/template/preview)

<img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/24e19856-f237-49a0-89f6-ae636fb2ce82"> <br>
There were a lot of different data types that included numbers, such as dates, budgets, and text strings, like actors' names.

<img width="583" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/19cc7eac-cee7-4cb4-af0f-9676d4c2d372"> <br>
These are distinct values, but the spreadsheet doesn't always automatically know that. 

Here's an example. Let's say you wanted to sort the movies in this spreadsheet by most recent. If the spreadsheet cast them as strings instead of dates, it might sort them alphabetically. Until you change the data type, you won't be able to sort them the way you want. It's also possible that your datasets contain inconsistent units of measurement that you'll need to convert. <br>
Like say, a table that includes both US dollars and English pounds. That's why it's important to check those data types again, so you don't run into any problems during the actual analysis. <br>
Think about the incorrectly cast dates in our movie table. If your boss needed a list of the 20 most recent movies, but your spreadsheet was organized alphabetically instead of by the most recent, you wouldn't be giving her the list of movies she needed. 

<img width="469" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/15e272a8-f2f6-4650-9ab1-d3a1a613b5f4"> <br>
Incorrectly formatted data can lead to time-consuming mistakes in your analysis and might end up affecting your stakeholders' decision-making.


But taking the time early on to convert and format your data can help you avoid that. <br>
And now that you know why you'll need to convert data types while working in spreadsheets, let's find out how.

First, let me show you a really useful menu for specifying data types in spreadsheets. 

<img width="544" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8bd1a9fe-6ef4-4c26-93a5-56825ac07469"> <br>
Here's the movie data table we use before, but now the money columns aren't typed as currency. On the toolbar at the top of the sheet, you'll find a menu that can help you convert these numbers into specific data types. It gives you a lot of choices just from the drop-down menu, such as number, currency, date, percentage.... And if you click to open the full menu, there's even more options, including one for a custom number format. We know that we want these columns to be in currency format, so let's do that. 

<img width="533" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/294d6cf1-f2d1-46de-816e-94bec29ab3a9"> <br>
All I have to do is select this column and then hit the currency shortcut.

<img width="528" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3119261e-57e7-4a82-8e67-0e1c34f6c8d1"> <br>
And now it's all typed correctly. But it doesn't stop there. 

<br>

You can go even further and convert the unit of measurement you're using. 

> Would you like to follow along with the instructor using the same spreadsheet? To use the template for this spreadsheet, click the link below <br>
[Weather Table - Data for CONVERT](https://docs.google.com/spreadsheets/d/15VeWQLQ5lUKvywYJL-0cGqmehvE8OH8W9cOlJ2P0J_I/template/preview)

<img width="546" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/af348eb9-4392-4f08-b1c8-191d4d6e0ae3"> <br>
For this example, let's check out a different table. 

<img width="541" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/738a6e99-8fee-4512-b0d9-49d8d4b2cc8d"> <br>
Imagine that you're working with a weather channel to gather data about daily temperatures. You have a table with some data about daily observations on the temperature, wind speed, and precipitation in this area. 

<img width="543" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7afcb5ce-01a3-4d59-ba8a-0ccaba7b14a2"> <br>
Right now, the temperatures are in Fahrenheit, but for your analysis you need them to be in Celsius. No problem. All you need to do is use the CONVERT function to change the unit of measurement. 

<img width="581" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/817eaee7-cb2e-49c9-ac31-a1f0e3d26993"> <br>
We'll use this empty column here. Here's the first temperature in the table. We'll input the CONVERT function in our new column to change it to Celsius. Then we need to put what cell we want converted. And finally, we're going to convert. 

<img width="531" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/46eefe47-d066-4bac-ac64-bb915576c159"> <br>
And presto! Now this cell has the right unit of measurement for your analysis. 

<img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/72341342-1b5e-4960-8e1f-f03449372f82"> <br>
You can simply apply it to the rest of this column. Now this temperature data is all in Celsius, and your unit of measurement is consistent across the table. 

And here's another tip. When adding data to tables using a formula, go back and paste the data in as values afterwards. That way they're locked in. Otherwise the cell stays as a formula and could get confusing when you start working with the data. So let's do that now.  <br>
<img width="572" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9748851d-a8db-4750-bb0b-5b2e47572ddd"> <br>
We'll copy the values and then right click in a new column. <br>
<img width="577" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3ffe12e1-8b0e-4213-9b58-8e6115edf843"> <br>
There's an option for "Paste special." And there's an option to "Paste values only." <br>
<img width="408" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4a10175c-1d49-4722-8d76-d4340075fb89"> <br>
<img width="447" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/53ea41b8-2db3-49b4-b935-4e323c1cbcfc"> <br>
And now we have the static values in this column. 


Making sure your data is in the right format before you start analysis is so important. Do this, and your analysis will return the kinds of answers you're really searching for. 


> For details on the correct syntax, refer to the [Google Help Center documentation for CONVERT](https://support.google.com/docs/answer/6055540?hl=en). <br>
**If you're following along, do you want more practice?** <br>
Try converting the wind speed in Column D from miles per hour (mph) to meters per second (m/s) using CONVERT.  In cell H2, enter: <br>
**=CONVERT(D2, "mph", "m/s")** <br>
You can check if your conversion is correct by entering 8.5248 in a metric conversion tool, [metric-conversions.org/speed/miles-per-hour-to-meters-per-second.htm](https://www.metric-conversions.org/speed/miles-per-hour-to-meters-per-second.htm). <br>
After filling the rest of Column H, your spreadsheet will appear like below. You can also copy and paste values only into Column I (not shown) as you did in Column G for the converted temperatures. <br>
<img width="929" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/20cb7e39-38e5-474a-8048-da89f71cbc83">


And now you know some ways to typecast numbers and convert units of measurement in spreadsheets. You can feel confident your data is formatted the right way.

Next up, we'll talk more about adjusting your data for analysis and data validation. See you soon.

<img width="800" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f57c63d7-6cc3-4823-afad-dcdb0cdd8c8d">



### Converting data in spreadsheets
<img width="640" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c34928c8-5094-448b-8825-e948885d9b08">

As a data analyst, there are lots of scenarios when you might need to convert data in a spreadsheet:

**String to date** <br>
- [How to convert text to date in Excel](https://www.ablebits.com/office-addins-blog/2015/03/26/excel-convert-text-date/#:~:text=Excel%20DATEVALUE%20function%20%2D%20change%20text,Excel%20recognizes%20as%20a%20date.&text=So%2C%20the%20formula%20to%20convert,stored%20as%20a%20text%20string.)
: Transforming a series of numbers into dates is a common scenario you will encounter. This resource will help you learn how to use Excel functions to convert text and numbers to dates, and how to turn text strings into dates without a formula. 
- [Google Sheets: Change date format:](https://www.ablebits.com/office-addins-blog/2019/08/13/google-sheets-change-date-format/)
 If you are working with Google Sheets, this resource will demonstrate how to convert your text strings to dates and how to apply the different date formats available in Google Sheets.

**String to numbers** <br>
- [How to convert text to number in Excel: ](https://www.ablebits.com/office-addins-blog/2018/07/18/excel-convert-text-to-number/)
Even though you will have values in your spreadsheet that resemble numbers, they may not actually be numbers. This conversion is important because it will allow your numbers to add up and be used in formulas without errors in Excel. 
- [How to convert text to numbers in Google Sheets: ](https://productivityspot.com/convert-text-to-numbers-google-sheets/)
This resource is useful if you are working in Google Sheets; it will demonstrate how to convert text strings to numbers in Google Sheets. It also includes multiple formulas you can apply to your own sheets, so you can find the method that works best for you. 

**Combining columns** <br>
- [Convert text from two or more cells: ](https://support.microsoft.com/en-us/office/combine-text-from-two-or-more-cells-into-one-cell-81ba0946-ce78-42ed-b3c3-21340eb164a6)
Sometimes you may need to merge text from two or more cells. This Microsoft Support page guides you through two distinct ways you can accomplish this task without losing or altering your data. It also includes a step-by-step video tutorial to help guide you through the process.
- [How to split or combine cells in Google Sheets: ](https://www.techrepublic.com/article/how-to-split-or-combine-text-cells-with-google-sheets/)
This guide will demonstrate how to to split or combine cells using Google Sheets specifically. If you are using Google Sheets, this is a useful resource to reference if you need to combine cells. It includes an example using real data. 

**Number to percentage** <br>
- [Format numbers as percentages:](https://support.microsoft.com/en-us/office/format-numbers-as-percentages-de49167b-d603-4450-bcaa-31fba6c7b6b4)
 Formatting numbers as percentages is a useful skill to have on any project. This Microsoft Support page will provide several techniques and tips for how to display your numbers as percentages. 
- [TO_PERCENT:](https://support.google.com/docs/answer/3094284?hl=en)
 This Google Sheets support page demonstrates how to use the TO_PERCENT formula to convert numbers to percentages. It also includes links to other formulas that can help you convert strings.

**Pro tip**: Keep in mind that you may have lots of columns of data that require different formats. Consistency is key, and best practice is to make sure an entire column has the same format. 


**Additional resources** <br>
If you find yourself needing to convert other types of data, you can find resources on 
[Microsoft Support ](https://support.microsoft.com/) for Excel or [Google Docs Editor Help](https://support.google.com/docs/?hl=en#topic=1382883) for Google Sheets.

Converting data is quick and easy, and the same functions can be used again and again. You can also keep these links bookmarked for future use, so you will always have them ready in case any of these issues arise. Now that you know how to convert data, you are on your way to becoming a successful data analyst.



### Hands-On Activity: Combine multiple pieces of data
<img width="561" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7f581f26-886e-45ba-9df8-702a91ae6dd9"> <br>
> [CONCAT Function Exercise Spreadsheet](https://docs.google.com/spreadsheets/d/1Na9M4xb-3CA746BHECX75n3B9V04pxLo0xNs9i8jMNo/template/preview)

<img width="559" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4bb145be-b868-47a0-a5eb-62b3e0b86463">

<img width="591" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/66fbb72a-2bae-4916-97e0-e57a0e267a99">

<img width="590" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2182e2d5-b7c4-4b0e-a1cc-92349115049a">

<img width="588" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/375f03e6-a63f-4696-a331-27dd0f1296cc">

<img width="591" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/00522961-903e-463c-bb00-b87bdc0374ac">

<img width="587" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4928c09e-a57b-42e9-bc34-f1096dcc1d11">

<img width="587" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a415ec95-2aa4-4b6b-a0b4-a58863c805a6">

<img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0a7d84f9-319e-4db5-88d6-b3e14daa3962">



### Data validation
Welcome back! While we're learning about formatting data, I want to talk to you about another spreadsheet feature: data validation. In this video, I'll teach you a little bit about data validation and show you how to use it. For now, when I say data validation, I'm talking about the function, which is different from the data validation process. We'll get into that later on. 

<img width="447" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/03b4317a-5889-4855-960e-1eba09aafd61"> <br>
But first, let's talk about what data validation does in spreadsheets. Basically, it allows you to control what can and can't be entered in your worksheet. 

<img width="369" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/617e553b-538a-49c2-a118-cd647ab359b2"> <br> 
> Usually, data validation is used to add drop-down lists to cells with predetermined options for users to choose from. <br>
If you have a spreadsheet with a lot of collaborators, this can make it easier for them to interact with your table. You can think of it like a multiple-choice question on a quiz. Since you control what's being entered into the worksheet, it cuts down on how much data cleaning you have to do later on. 

Let's figure out how we might do that. For this example, we'll work on a project with a lot of milestones and deadlines to keep track of. 

Would you like to follow along with the instructor using the same spreadsheet? To use the spreadsheet template, click the link below <br> 
[Project Spreadsheet - for Data Validation](https://docs.google.com/spreadsheets/d/1ickWmdIkqf_X4yISh6F9vt6P5jj6bjc8-z3_mxJ3Axo/template/preview#gid=1265595766)

<img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/90aceab3-e643-4b26-9c6a-3300d2f92651"> <br>
Let's say our team has a spreadsheet that tracks everyone's progress. But instead of making everyone write in where they are in their task individually, we can provide a drop-down menu with multiple options, like "Not Yet Started," "In Progress," and "Ready." 

<img width="477" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e5b98871-8c97-47ca-918b-221d126a54df"> <br>
So we'll select the column that we want to add the drop-down menus to, in this case, the "Status" column. Then we'll go to the Data pull-down menu here at the top and click "Data validation."

>> <img width="836" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/16f748fd-5c05-45c0-83ff-65917092710c"> <br>
<img width="844" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d8c50fdf-66fc-43f6-b30c-a94f8258fd12"> <br>
<img width="916" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8b203069-cbfe-4ff4-8d6f-a3b52e174275"> <br>
<img width="908" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/38eddb12-dc67-4d0d-ba5f-793dd8e991fe">


<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4020d0f1-83a3-46f9-8a24-7abb1f7b28c5"> <br>
 This brings up a pop-up menu with options for data validation. In this case, we know that we want to add a list of items for other users to choose from. So we'll select the "list of items" option from the possible criteria and type in the selections we want to create. 

<img width="439" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7f7ddd27-2494-4f1e-b25c-82e6ac7642cc"> <br>
Then hit Save, and now all of those cells have drop-down menus that we can use to easily mark progress for each task. 

<img width="371" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c6385c6d-66cc-4275-be9c-1cc1cb4a577a"> <br>
But there's other things that you can do with data validation and spreadsheets, too, like creating custom check boxes. To do this, let's select the cells under the "Review" column to make a checkbox that will let us know if tasks have been approved or not. 

>> _We will be using column E to create checkboxes. Follow along as we create them!_


<img width="447" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4a23360d-d80a-4d8f-825a-e0785e5e899d"> <br>
We'll go back to the data validation menu. But instead of choosing "List from a range," we'll choose "Checkbox." There's an option to use custom cell values. Let's choose that and put in "Approved" and "Not approved." 

<img width="318" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5639b586-cb6b-4a7a-ace7-75d11e1fa80a"> <br>
Now these tasks can be checked off by whoever's reviewing them, like a project manager, for example. 


<img width="368" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/68a79d3f-0eec-4559-8f2d-a7174a866c96"> <br>
Another way we can use data validation is to protect structured data and formulas. 
The more people that are working together in a spreadsheet, the more likely someone can accidentally break a formula. 

<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d03c237-0307-4a67-8744-d8471c72177e"> <br>
But good news: the data validation menu has an option to reject invalid inputs, which helps make sure our custom tools will continue to run correctly, even if someone puts the wrong data in by mistake. 

<img width="373" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/defd3367-947b-4e6a-a3dd-ad5cb2972248"> <br>
All right, now you know three uses for data validation in your spreadsheets: adding drop-down lists, creating custom checkboxes, and protecting structured data and formulas.

 Data validation can help your team track progress, protect your tables from breaking when working in big teams, and help you customize tables to your needs. 

Coming up, we'll learn more about conditional formatting and some ways you can use conditional formatting and data validation together. See you soon!


<img width="739" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0499a434-8092-44db-b3e5-132775829946">
> https://support.google.com/docs/answer/186103?hl=en&co=GENIE.Platform%3DDesktop



### Conditional formatting
Hi again. 

<img width="435" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/51faa422-70f2-4511-a1ba-2e98a98629b8">
So earlier we talked about conditional formatting as a spreadsheet tool that changes how cells appear when values meet specific conditions. This lets you add visual cues to your spreadsheets that make it easier to understand your table at a glance, and it makes the information in the worksheet clearer to your stakeholders. 

In this video, we'll take that even further by combining conditional formatting and data validation to create custom tools for our spreadsheets. So far, we've used conditional formatting to highlight empty cells that still needed data so that we could quickly pinpoint what information our table was missing and add it in. Now, let's build on that by using it to make our scheduling table easier to read at a glance.

>> If you followed along with the instructor in the Data Validation video, click Continue and use the same spreadsheet to continue following along. <br> 
If you didn't previously follow along, or hopped around videos, click the link below <br>
[Project Spreadsheet - for Conditional Formatting](https://docs.google.com/spreadsheets/d/1n-DgzjmR3dAZwBTI0XtvQHNrkwxYGOGxdcZTpxzA6LQ/template/preview#gid=1265595766)


<img width="380" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6e5b6a8e-8f42-4381-9c88-d46554e44af0">
Here's a table we worked with when we covered data validation. It's tracking the status of different tasks on our project for our team to check on. 

<img width="438" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c2202585-da8e-4a18-9ef7-197153ba2ce5">
But now there's even more tasks than the last time we looked at it. This table has useful information, but it takes a second to understand. 
<img width="438" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c2202585-da8e-4a18-9ef7-197153ba2ce5">
Right now we don't have a visual on how many tasks are in progress or how many upcoming deadlines there are. But if we color-coded those elements of the table, we could quickly see key pieces of data really easily. 

<img width="295" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e75eebe8-7fcb-4250-8413-2c5a2aa691ab">
<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bf0c2112-9824-42be-885b-8fe34fd866e2">
Let's start with the Status column, column C. In the last example, we created these drop- down menus with the data validation tool. Now we can use conditional formatting to add some color. Let's go to the conditional formatting option under the Format menu.

<img width="262" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/56038c51-e900-4c23-abe6-3beb67d3b6cc">
This brings up a sidebar where we can select our range rule in formatting style. We need to decide which rows to apply our formatting to when the condition we set is met. 

<img width="468" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3fa82ee7-fb0e-404c-9fff-f58a8c8e41d1">
We can click this button in the range options to select all of the rows we're applying the formatting to instead of typing it in. Now that we have those cells selected, we can choose the rule that we want to apply to these cells. 

<img width="463" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/38e6322b-f2e7-433e-9a0e-623a88bf4f8e">
We already have drop-down menus with specific text. So we can choose "Format Cells if... Text is exactly" from the rules. For our first rule, let's write "Not Yet Started" as the text condition. 

<img width="476" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8d429aa6-64ed-4326-8b70-0cadf32bf1ae">
Then we'll choose a color to apply to those cells that have "Not Yet Started" in them. Let's use red. Now all cells that have "Not Yet Started" selected from the drop- down menu will be red.

<img width="375" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3100cfbb-7ce2-47f3-b87b-7fda2a122c2a">
<img width="378" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/54771aa9-e734-4dd0-867d-11143ab2fa0c">
<img width="336" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/58ad8990-4f58-42c6-89d4-1c6f35d013f2">
<img width="340" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1a21fe7f-a905-4ec5-b861-5817e451a996">
Let's hit the "Add another rule" button to add conditional formatting to other status options. Let's add the condition "In Progress" next. We can make that one yellow. And then we'll add one last rule for "Ready." Let's choose green. 

<img width="445" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/62ff9e81-2064-4f1f-a335-accc9c85e56b">
And there. Now we have an easy-to-understand visual cue that tells us how many tasks are in progress, and how many are completed. 


<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ec221605-6ddd-4b3f-87d1-69d6cfdd7d58">
We can also combine data validation and conditional formatting to track upcoming deadlines. We have a column of dates called "Review By This Date." First, let's use the data validation functionality to make sure users only enter valid dates. We'll go back to the Data dropdown at the top, pull up Data validation, and select Date as our criteria.

<img width="454" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5cf0256a-d3aa-4b91-8415-5c2839a849fa">
Then we can go to the Format menu at the top. Go down to conditional formatting and open the sidebar again. We'll click the "Select range" icon and select the "Review By This Date" column. Now under Format rules, we can select "Date is after," which will give us another option. Let's choose "today."
And finally, let's choose the color for these cells. So if the date listed in these rows is after today, it'll be filled in orange. You can also choose a specific locked date if needed. But for now, let's go with today. 

Now all of the upcoming review dates have an easy-to-see color code, so anyone using this table can quickly reference these deadlines. You'll find that some spreadsheet programs, like Excel, have built-in color codes that you can use, too. 

And there you go. Now you know how to use data validation and conditional formatting to create custom tools and visual cues that make your information easy to understand. There's a lot of different ways to use these tools, so feel free to experiment with them in your own spreadsheets. 

Coming up, we'll keep learning about new tools for spreadsheets and SQL. Bye for now.

<img width="820" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/98c069ee-a4f7-4b6d-98aa-0ef236f24883">



### Identify conditional formatting use cases
Recently, you've been learning about uses for conditional formatting, such as indicating a task’s status by highlighting it red, yellow, or green. Now it’s your turn to think of examples of when you could use conditional formatting in the real world. You may even discover how your life and work can become easier with this practical and useful tool. 

Write two or more paragraphs (100-150 words) describing three times when you could use conditional formatting. Then, visit the [discussion forum](https://www.coursera.org/learn/analyze-data/discussions) to read what other learners have written, and engage in at least two discussions about their posts.




### Transforming data in SQL
<img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/313e1e29-4d60-4140-b7d2-4ab1f775b242"> <br>
> hashtags: CAST, COERCION, UNIX_DATE 

**Common conversions** <br>
<img width="619" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8e4370b0-6058-4a88-aeb2-d5858efe4ae0"> <br>
> [Conversion Rules in Standard SQL](https://cloud.google.com/bigquery/docs/reference/standard-sql/conversion_rules)


**The CAST function (syntax and examples)** <br>
<img width="613" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/08a58e69-828c-4439-bcd8-d1549ad66bc5">


**Converting a number to a string** <br>
<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9988bfd0-c3af-4476-b2ee-0b541fb77a6e">

**Converting a string to a number** <br>
<img width="614" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c01c3039-a449-4527-8ddd-a77c667ed47a">

**Converting a date to a string** <br>
<img width="608" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/108d7490-c079-4e36-af1e-c8ab6a17d951">

**Converting a date to a datetime** <br>
<img width="616" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f0666515-fead-46b3-b09e-973d1da38f60">

**The SAFE_CAST function** <br>
<img width="615" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e1592a0e-8eba-42b1-90c9-5947d85e9b5c">

**More information** <br>
Browse these resources for more information about data conversion using other SQL dialects (instead of BigQuery): <br>
- [CAST and CONVERT](https://docs.microsoft.com/en-us/sql/t-sql/functions/cast-and-convert-transact-sql?view=sql-server-ver15): SQL Server reference documentation
- [MySQL CAST Functions and Operators](https://dev.mysql.com/doc/refman/8.0/en/cast-functions.html): MySQL reference documentation
- [How to: SQL Type Casting](https://www.blendo.co/blog/how-to-sql-type-casting/): Blog about type casting that has links to other SQL short guides



### Practice Quiz: converting and formatting data
<img width="589" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8ce74cf6-a9f4-4d76-a64d-6dad642ebeea">



## Combine multiple datasets
### Optional: Prepare to use the bike sharing dataset in BigQuery










### Merging and multiple sources
Great to see you back. 

<img width="85" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8307659d-bbfa-4d71-9eb7-9958bc9a7bbe"> <br>
In this video, we'll build on what we've learned about concatenate and import range by exploring a new SQL query concat. 

<img width="410" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/512cb701-7c8b-4276-a0b3-003e87a90026"> <br>
You might remember that concatenate is a function that joins together two or more text strings and as a quick reminder a text strings. 

<img width="404" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/df9637bb-fbf3-45a3-9689-7acba9626b8b"> <br>
As a quick reminder a text string is a group of characters within a cell, most often composed of letters. 

<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ce082850-4bd8-4c65-b042-439ad1953134"> <br>
You've seen how that works within a single spreadsheet. 

But there's a similar function in Sequel that allows you to join multiple text strings for multiple sources, concat. Let's use concat to combine strings from multiple tables to create new strings. For this example, we'll use open data from City Bike which is a public bicycle-sharing system in New York. As you've learned earlier open data initiatives have created a ton of data for analysts to use. 

<img width="347" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/da49c611-12a7-4c67-b6c3-e6bd96da8cc2"> <br>
Openness or open data is free access usage and sharing of data. It's a great resource if you want to practice or experiment with the data analysis tools you've been learning here. You have open access to the New York City bike-sharing data which has information about the use of shared bikes across the city. 

Now we can use concat to pull and concatenate data from different columns stored here. The first thing we need to do is figure out which columns we need, that way we can tell SQL where the strings we want are. 

<img width="477" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c38b6193-b988-4c0f-b6c3-cd0d2997429c"> <br>
<img width="474" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0d6b4118-2604-40f3-a3d2-d4773dd469c4"> <br>
For example, the bike sharing company has two different kinds of customers one-time paying customers and subscribers. 

Let's say we want to find out what routes are most popular with different user types. To do that, we need to create strings of recognizable route names that we can count in sort. We know that the information we need is in the stations and trips table, so we'll start building our query from there. 

<img width="500" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6148a1a3-b82f-4630-a6e0-3190c4709a1f"> <br>
> First we'll input SELECT user type to let SQL know that we want the user type as a column. Then we'll use CONCAT to combine the names of the beginning and ending stations for each trip in a new column. This will create one column based on the routes people take. We also need to input a title for this new column, we'll type in AS route to name the route column using those beginning and ending station names we combined with CONCAT. This will make these route names easy for us to read and understand. 

> After that, we want SQL to count the number of trips, so we'll input COUNT to do that, we can use an asterisk to tell it's a count of the number of rows in the data we're selecting. In this case, each row represents a trip which is why we can just count all of the rows we've selected. We'll name this output as n u m _ trips. 

> Now let's also get the average trip duration for each route. In this case, we don't need the exact average, so we can use the round function to round up. We'll put that first, and then in the parentheses, use average(AVG) to get the average trip duration. We'll also want this data to be an integer form for this calculation, so input cast as int 64. Bigquery stores numbers and a 64-bit memory system, which is why there's a 64 after integer in this case.

>> _The instructor is about to say "divide by the number of rows." This is incorrect. Instead, this query divides by 60, which is the number of seconds in a minute. Dividing by 60 returns the output "duration" in minutes instead of seconds._

> Next will divide it by the number of rows until it how far we want it to round, two decimal places. We'll name this output AS duration. Next, we'll need to tell SQL where this information is stored, so we'll use from and the location we're pulling it from.

>> <img width="434" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1574745f-904a-42b7-af15-cbb064fcef03">

> Since we're using count and average functions and our select clause, we have to use GROUP BY to group together summary rows. Let's GROUP BY the start station, the end station, and the user type for this query. 

> Finally, we'll use ORDER BY to tell it how we want to organize this data. For this, we want to figure out the most common trips, so we can input the number of trips column (num_trips) and use DESC to put it in descending order.

> Finally, we only want the top 10. So let's add limit 10.


<img width="658" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1dd68bde-91e3-4e67-a764-955cb5b14109"> <br>
And now thanks to concat, we can easily read these route names and trace them back to real places, and we can see which kind of customers are taking which route, which could help the bike-sharing company understand their user base and different parts of the city and where to keep more bikes for people to rent. 

Being able to combine multiple pieces of data can give you new ways to organize and analyze data and there's a lot of different tools to help you do that. Now you've seen concat in action and later, you will come across another similar query join. 

But up next we'll talk more about working with strings, see you soon! 



### Strings in spreadsheets
Hey, welcome back. So far we've worked with strings in both SQL and spreadsheets before, and we've learned that they usually have similar functions. 

<img width="95" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/daa2c692-ece9-48f9-9670-5db10712ed0e">
In this video, we'll take another look at LEN, LEFT, RIGHT and FIND.

>> _If these directions do not work for the version of Excel that you have._ <br>
_Visit this free online training center, [Microsoft Excel for Windows Training](https://support.microsoft.com/en-us/office/excel-video-training-9bc05390-e94c-46af-a5b3-d7c22f6990bb), you will find everything you need to know, all in one place._

You've come across these functions used in SQL, but now you'll find out how they work in spreadsheets. 

>> Would you like to follow along with the instructor using the same spreadsheet? To use the template for the spreadsheet, click the link below <br> 
(NOTE: this is a large dataset and loading times may take longer than normal) <br> 
[Citi Bike Trip Data](https://docs.google.com/spreadsheets/d/1ZetYs2n7csR1pI92hOuMfV_RXmxbOh1UOOxx1KdDv0E/template/preview?usp=sharing&resourcekey=0-qpI7g9md35n648x5jgNwaQ)

<img width="634" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cbf935c0-6c21-4821-80a5-587c8e41da62">
Going back to our bike sharing dataset, let's check out one of their spreadsheets. This is one of the Trip Data spreadsheets. 

<img width="636" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f492987f-2bfa-4877-86c9-4ee6678dce46">
In the starttime and stoptime columns, there are strings that contain information about date and time of each ride.

This is all useful data, but chances are we'll only need part of the strings to make a formula or answer a question. For example, these strings contain multiple data points, like date and time. <br>
But if we're trying to find the average time between start times, we won't need the date. We can actually use LEN, LEFT and RIGHT, and FIND to split the timestamps into separate columns if we want.

>> Using Excel? <br>
_Visit this free online training center, [Microsoft Excel for Windows Training](https://support.microsoft.com/en-us/office/excel-video-training-9bc05390-e94c-46af-a5b3-d7c22f6990bb), you will find everything you need to know, all in one place._

 Let's build a simple formula to separate the dates in these strings. We know that LEN tells us the length of a string. Let's check how long these datetime strings are now. To start, we'll input the first part of the formula.
> <img width="622" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/95846529-410f-4bcf-8192-12542da884e5">
And then we'll just select one of the cells with the datetime string in it. These strings are 19 characters long. 

We can use the FIND function to locate specific characters in a string. Keep in mind, this is case-sensitive. So if you're using FIND to pull a substring, make sure that you've input the substring correctly. We notice that all of the datetime strings have a space separating the date and the timestamp. So we can actually use FIND to figure out where the date ends. 
> <img width="635" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/998849de-066d-4e5c-9ea2-4324b445cd45">
Okay, seems like the space is the 11th character in this string. So the timestamp substring will start at character 12. 

We can use the LEFT and RIGHT functions to select which parts of the string we want to isolate in a new column. 
> <img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1398cff6-2e6f-4dab-b1f3-46210c4de612">
<img width="580" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/730e5e98-40f7-4ab6-ab1d-03281fc3c328">
We'll use RIGHT on one of these cells to indicate that we want to grab the right side.

> <img width="582" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7a73c85a-57f5-4a28-b1fb-8412f06ff0fd">
<img width="583" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f2df8a5f-a054-47f8-9267-fe0908e52643">
And like we've come across before, LEFT actually works exactly the same way. Now we can apply that to the rest of column C to pull those timestamps.

As a data analyst, being able to work with strings is a key skill, especially when you find yourself working with data from outside sources. 
<img width="116" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/462a9add-80f0-4093-af26-05545cfbbd84">
Hopefully, you're a little bit more comfortable applying LEN, RIGHT, LEFT and FIND functions in both SQL and spreadsheets. 

Later on, we'll use these functions to perform even more complicated formulas, so feel free to try them out on some data yourself, maybe even some open data like we've been using today. See you later.

<img width="718" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/da0f5d17-23ee-42c9-98ea-e1b764398073">



### Manipulating strings in SQL
<img width="639" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/14fca4b5-0eb3-4551-aad3-a74ad9b20988">

**CONCAT at work** <br>
<img width="635" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/27844add-b310-4265-97d0-c8eeefb7419d">

 
**Practice makes perfect** <br>
W3 Schools is an excellent resource for interactive SQL learning, and the following links will guide you through transforming your data using SQL:

- [SQL functions](https://www.w3schools.com/sql/sql_ref_sqlserver.asp): This is a comprehensive list of functions to get you started. Click on each function, where you will learn about the definition, usage, examples, and even be able to create and run your own query for practice. Try it out for yourself!   

- [SQL Keywords](https://www.w3schools.com/sql/sql_ref_keywords.asp): This is a helpful SQL keywords reference to bookmark as you increase your knowledge of SQL. This list of keywords are reserved words that you will use as your need to perform different operations in the database grows.

- While this reading went through the basics of each of these functions, there is still more to learn, and you can even combine your own strings. <br> 
1. Practice using [CONCAT](https://www.w3schools.com/sql/func_sqlserver_concat.asp)
2. Practice using [CONCAT WS](https://www.w3schools.com/sql/func_sqlserver_concat_ws.asp)
3. Practice using [CONCAT with +](https://www.w3schools.com/sql/func_sqlserver_concat_with_plus.asp)

**Pro tip**: The functions presented in the resources above may be applied in slightly different ways depending on the database that you are using (e.g. mySQL versus SQL Server). But, the general description provided for each function will prepare you to customize how you use these functions as needed. 



### SQL Syntax
<img width="459" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8e6fdf28-b7e6-4dec-8982-00124e27d82e">

<img width="587" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4d7ec602-93c3-478a-9198-94677c06165a">

<img width="582" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/60321246-2795-4deb-9f23-35aae3b4a87b">


<img width="463" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bccd0d32-9c55-4005-b7c4-3d2f3a836cc5">



### Learning Log: A data analysis checklist
<img width="560" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6d9b4413-79eb-48ca-8f64-9fb7a0fc288a"> <br>
> [Start a data analysis checklist](https://docs.google.com/document/d/1s1zN6I-NCGOaTz07GE4KEiXsO-1PbCxp-t9rhm8sYyQ/template/preview)


**Reflection** <br>
When you’re finished, think about the process of creating your checklist. Write 3-5 sentences (60-100 words) in your learning log answering the following questions: <br> 
- Did making a checklist help you better understand the data analysis process?
- How can you adapt your checklist to fit each new project? <br> 
When you’ve finished your entry in the learning log template, make sure to save the document so your response is somewhere accessible. This will help you continue applying data analysis to your everyday life. You will also be able to track your progress and growth as a data analyst.



### Test your knowledge on combining multiple datasets
<img width="593" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b9980021-9062-478b-91ec-090525b1d96e">
<img width="595" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ec8ff0c3-b977-4e34-a3b7-6ce1b854129a">



## Get support during analysis
### What to do when you get stuck
Hi there. Data analysts spend a lot of time problem-solving, and that means there's going to be times when you get stuck, but the trick is knowing what to do when that happens. 

<img width="409" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a961660f-c962-4d8a-bcd1-2a2cf8048918">
In this video, we'll talk about the importance of knowing how to get help, whether that means asking someone else for help or searching the internet for answers. 

Asking other people about a problem you're having can help you find new solutions that move a project forward. It's always a good idea to reach out to your peers and mentors, especially if they're working with you on that project. 
Your team members have valuable knowledge and insight that can help you find the solution you need to get unstuck. Sometimes we spend a lot of time spinning our wheels saying, "I can do this myself," but we can be way more productive if we engage with other people, find new resources to lean on, and try to get as many voices as we can involved. 

<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/564aee08-759b-4188-be91-c1fcaaa1b9d2">
For example, let's say you're working with the bike trip time data from the previous videos. Maybe you're trying to find the average time between bike rides in a given month. 

<img width="403" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f69b7114-edf8-4c81-9931-eaca15f938d6">
Calculating the difference between bike rides before midnight is easy, but you can run into a problem if the elapsed time crosses into the next day. 

<img width="406" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/75e37187-44f6-4304-8d29-99d535926dca">
<img width="393" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/30e6df3f-c3f3-41e1-b759-019b52e3e3ad">
If someone went on a bike ride at 11:00 PM, but the next ride wasn't until 06:00 AM, your formula would return a negative number because the end time is less than the start time. 

<img width="419" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/10146514-a07c-4c16-bec5-9309afcd0f1c">
You know that you can add one minus the start time if two bike rides start and end on different days, but that formula won't work on times that happened in the same day, and it's pretty inefficient to scroll through every bike ride to pinpoint these special cases. 

>> <img width="929" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d6171ea2-4692-4ace-8e14-ff7cb4568674"> <br>
**Note**: If the units of measurement in the timestamp columns are expressed in hours, adding 1 (day) to the formula would incorrectly calculate the results as a negative value, thus causing an error in the cell. <br>
**Update**: Since 1 day = 24 hours, you could substitute the number "24" to satisfy the following statement: <br> 
_Add 24 minus the start time to the formula that's being used for the multi-day trip; then try to apply to another trip that happened in the same day._

You need to find a way to build a conditional formula, but you aren't sure how. You decide to check in with other analysts working on your team to see if they have any ideas. 

<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3de3b0e4-6c78-4bc2-a6fa-82e135f56ab1">
You could send them a quick email, or stop by their desk, to find out if they have a minute to talk it over with you. Turns out they had a similar problem on a previous project, and they're able to show you a conditional formula that you could use to speed up your calculations. Great! 

<img width="344" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fdb61e10-8d73-4945-ad8a-39c8f00a7641">

They suggest using an IF formula like this. This basically says that, "if the end time is larger than the start time, replace the standard end time minus start time formula with one minus start time plus end time." 

>> **Updated Formula:** <br>
As a result of the different units of measurement as described in the last pop-up, the following formula would calculate the correct solution: <br>
**=IF(end>start, end-start, 24+end-start)**

Now it's also possible that your team members don't have an answer; that's okay too. There's definitely someone else with the same problem asking the same questions online. Knowing how to find solutions online is an incredibly valuable problem-solving tool for data analysis.


<img width="499" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/49dc4676-353d-477f-98a3-d0f3e87f3fdd">
<img width="430" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/219cc4ad-b183-4964-8d2a-8a06a41e0bcc">

 There's also all kinds of forums where spreadsheet users can ask questions, and you never know what you can turn up with just a basic search. 


<img width="570" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7e615746-6287-437b-853b-86b3595f907b">
For example, let's say you look at "calculate number of hours between times" spreadsheets and find a helpful walk-through for a more complicated formula using MOD. 

<img width="172" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/80f215a0-ea27-4d08-a296-f8a57c49c390">
This flips the negative values into positive ones, solving your calculation problem. 

Whether you're asking someone you know or searching the internet for answers, reaching out for help can give you some really interesting solutions and new ways to solve problems for future analysis. 

Coming up, we'll learn even more about searching for solutions online. See you soon.



### Advanced spreadsheet tips and tricks
<img width="643" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a3e78a8c-4a50-4d83-9dbb-322ed8eaf81e">

**Google Sheets** <br>
- [Keyboard shortcuts for Google Sheets:](https://support.google.com/docs/answer/181110) This is a great resource for quickly learning a range of keyboard shortcuts that can make regular tasks quicker and easier, like navigating your spreadsheet or accessing formulas and functions. This list contains shortcuts for the desktop and mobile versions of Google Sheets so that you can apply them to your work no matter what device you are using. 

- [List of Google Sheets Functions](https://support.google.com/docs/table/25273?hl=en): This is a comprehensive list of the Google Sheets functions and syntax. Each function is listed with a link to learn more.

- [23 Must-Know Google Sheet Formulas](https://blog.golayer.io/google-sheets/google-sheets-formulas): This blog article from Layer summarizes and describes 20 of the most useful Google Sheets formulas.

- [18 Google Sheets Formula Tips and Techniques:](https://www.benlcollins.com/spreadsheets/google-sheets-formulas-techniques/) These are tips for using Google Sheets shortcuts when working with formulas.

<br>

**Excel** <br>
- [Keyboard shortcuts in Excel](https://support.microsoft.com/en-us/office/keyboard-shortcuts-in-excel-1798d9d5-842a-42b8-9c99-9b7213f0040f?ui=en-US&rs=en-US&ad=US):
 Earlier in this list, you were provided with a resource for keyboard shortcuts in Google Sheets. Similarly, this resource provides a list of keyboard shortcuts in Excel that will make performing regular spreadsheet tasks more efficient. This includes keyboard shortcuts for both desktop and mobile versions of Excel, so you can apply them no matter what platform you are working on. 

- [222 Excel shortcuts](https://exceljet.net/shortcuts): A compilation of shortcuts includes links to more detailed explanations about how to use them. This is a great way to quickly reference keyboard shortcuts. The list has been organized by functionality, so you can go directly to the sections that are most useful to you. 

- [List of spreadsheet functions:](https://exceljet.net/excel-functions) This is a comprehensive list of Excel spreadsheet functions with links to more detailed explanations. This is a useful resource to save so that you can reference it often; that way, you’ll have access to functions and examples that you can apply to your work. 

- [List of spreadsheet formulas:](https://exceljet.net/formulas) Similar to the previous resource, this comprehensive list of Excel spreadsheet formulas with links to more detailed explanations and can be saved and referenced any time you need to check out a formula for your analysis. 

- [Essential Excel Skills for Analyzing Data](https://learntocodewith.me/posts/excel-skills/): This blog post includes more advanced functionalities of some spreadsheet tools that you have previously learned about, like pivot tables and conditional formatting. These skills have been identified as particularly useful for data analysis. Each section includes a how-to video that will take you through the process of using these functions step-by-step, so that you can apply them to your own analysis. 

- [Advanced Spreadsheet Skills:](https://www.slideshare.net/markjhonoxillo/advanced-spreadsheet-skills) Mark Jhon C. Oxillo’s presentation starts with a basic overview of spreadsheet but also includes advanced functions and exercises to help you apply formulas to actual data in Excel. This is a great way to review some basic concepts and practice the skills you have been learning so far.

<img width="630" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5869f5a8-b6cc-4cbc-934b-5827eb58d39c">



### Layla: All about the analyze phase
Hi. My name is Layla, and I'm an analytical lead at Google. An analytical lead is someone who helps advertisers understand the value of their advertising dollars. We also help them understand if they were to spend another dollar on ads, where should they spend that dollar, and what could they expect to get from it. The skill set involved in this kind of role has all to do with being able to look at a dataset and make sense of it, and then tell a story to people who maybe don't have that same experience level with data. <br>
What's going on in the data? What's driving growth for your client or your company? What could they do more of or less of to drive more of what they want to happen? The analyze stage is like preparing a fabulous meal. You have done all the cleaning and the preparing and the cooking, and you're finally able to take a bite and to see if what you're originally hoping to happen or what you were expecting, to see if that is really the case. Is it delicious? Is it exactly like you expected? Or is the consistency a little off and you need to add a little bit more salt? The analysis stage begins once you've prepped and cleaned your data. You don't want to have those blank fields that will throw you off or duplicate entries that will enlarge your dataset beyond what's actually true. <br>
<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e039e49e-47e0-4804-ae7d-082bbe5997c9"> <br>
The analyze stage is where you become the expert about your dataset. Here, you're going to understand all of the different fields. You're going to understand their averages, potentially the median of the data. You're going to understand how different rows in your data differ from each other. And it's where you're going to gain the confidence to be able to explain your findings to an audience that maybe does not have the same level of expertise with data that you have. <br>

 When I analyze data, I often like to use SQL and spreadsheets. You can use these tools to, for example, sort your data and understand which entries are larger than others. Or to understand how many times something happens by selecting the distinct entries. Here, you can also filter out data that you are specifically interested in analyzing, or in a spreadsheet, use conditional formatting to show which entries show a more positive outcome and which ones are maybe more negative. <br>
Using SQL and spreadsheets to help you through the analyze phase are absolutely crucial. With these tools, you can format your dataset in a way that is digestible and then begin to tell a story with the data. <br>
My favorite part of working in a spreadsheet is when you finally have that data that you want cleaned up and exported from your SQL query. Then you get to turn it into a pivot table and chart out exactly the cut of data that you were interested in looking at in the first place and explore the trends that are happening there. <br>
When you get to do that, you basically unlock a whole world of information and you get to pick what story that you actually want to tell with your data without just saying, "This is the largest number; that's the smallest number." Here, you have to show what is happening over time potentially or what you should expect to see in the future.



### Running into challenges? Not to worry!
Welcome back. Earlier, we talked a little bit about finding resources online to help you figure out solutions to problems during analysis. The internet has so much knowledge and advice to offer, but you need to know how to find it. 

In this video, we'll talk more about finding answers online. You might think that great data analysts don't regularly rely on outside resources, but that's a myth. The best data analysts know that finding answers to their problems online can be empowering and give them new knowledge for the future. 

<img width="453" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f70ce3c4-2292-44b4-afd7-b54e7fd61b04"> <br>
Being able to find new ideas and combine them with what you already know can help you come up with some amazing things. Don't be afraid to turn to the internet to find your answers. It's a great resource that lots of analysts use. Me included. 

But let's talk more about how you can make sure you're using web resources in the best way possible. There's a combination of best practices that you can use to guide your search for answers online. <br>
<img width="435" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/50330cb6-9f59-42dc-9342-f26f8bb75ab4"> <br>
> By practicing the thinking skills we've learned in this program, using the right data analytics terms, and your basic knowledge of analysis tools, you have everything you need to find answers and apply them to your own work. 

And it starts with how you approach a problem mentally. You've learned about different kinds of thinking skills and how to practice them in your data analysis work. From analytical to mathematical, to structured thinking. <br>
<img width="423" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/03de4871-a8a0-4c8a-a78d-b15a42001e87"> <br>
This helps build your mental model, or your thought process, and the way you approach a problem. 

Data analysts use these thinking skills to approach a problem logically and break it into smaller parts. Building this into your own problem-solving process can help you pinpoint specific questions, which you can use to find resources more easily. <br>
> For example, maybe you keep running into an error in your analysis. You narrow it down to two possibilities: your formula or the data itself. You double check your formula, and you see that it's correct. So now you know that you need to make sure that data has been entered correctly. You consider the problem logically and track it down to the source, using your mental model. 

<img width="120" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a56f621c-8108-4165-b174-681dcedeae72"> <br>
Next, it's important to use the right terms when searching for solutions.  <br>
<img width="439" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f862d077-7735-4668-8845-f1f659817ff4"> <br>
Knowing how to frame data analytics questions with the same language other analysts are using will help you get more search results, and it'll help you understand what other analysts are saying. 

> For example, maybe you need to use the left four characters of a string for a column in SQL. How would you search for this? <br>
<img width="142" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9345b64b-8570-400d-94a0-a54583697ce8"> <br>
Searching for "four characters in a column" is a little vague and might not bring up specific resources. <br>
<img width="106" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3a1ef5c2-ca6d-4576-a2ee-19eba4a1521e"> <br>
But "left string query SQL" uses some keywords that other data analysts are also using to talk about these things. 

<img width="152" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6a26ce43-a863-48e6-842c-9f899fd04714"> <br>
On top of being able to use the right terms to search online, you also need to be familiar with basic tools. That way, when an online resource is walking you through a new function and a tool that you've used before, you'll know how those tools work. <br>
> For example, if you find a spreadsheet formula online, you need to understand how formulas work to apply it to your own spreadsheet, or maybe the dataset you're working with is too large for a single spreadsheet, and you'll need to switch to SQL. Having a variety of tools in your toolkit is important as a data analyst, but just as important is knowing when to use them. 

If you find yourself stuck on a problem, it can be a good idea to take a step back and reconsider how you're approaching a task. We've covered a lot of tools that you can use as a data analyst throughout this program. 

Later, you'll learn one more, R. We'll talk about R more later on, but here's a sneak peak to get you excited for it. 

<img width="467" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3a70667d-eed8-4a85-9eca-a5790190edc8"> <br>
<img width="449" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5b770761-e8e9-4311-840f-ccff2593ec80"> <br>
R is another programming language, but it's not a database language like SQL. It's a programming language frequently used for statistical analysis, visualization, and other data analysis. R is a little different from other tools we've been working with, but it's a great complement for the tools you're already using, and it will give you more potential solutions when you run into problems.

<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/49428b22-3c25-49b7-895b-f398b58a887a"> <br>
<img width="136" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/15c2dfe7-ca81-48bb-acba-cfdcb99c2f35"> <br>
Using the thinking skills we've learned throughout this program, the right terms, and your understanding of different analysis tools, we'll get you ready for the next steps of this process: actually searching for answers online. 

There's a lot of resources like program support websites and forums where other data analysts are asking and answering questions. 

In an earlier video, we ran into a problem trying to calculate the time elapse between bike rides and the bike-sharing data. <br>
<img width="428" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b97888ea-d6fa-47aa-864e-b57ca784f5c4"> <br>
<img width="410" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0d839f09-d2f9-40ee-8d25-e198c5d3e304"> <br>
<img width="350" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ebd409c1-d387-4dea-9bb4-5451ce4bf3bd"> <br>
Maybe our first search, "Calculate time in spreadsheets," didn't turn up the answers we needed. By thinking about our specific question and how other data analysts might be asking it, we could change that search into "Conditional formula for calculating elapsed time in spreadsheets." Now, we have more specific solutions to our problem. 

<img width="152" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ccd0e247-45e4-4097-8a04-acb6e88304f1"> <br>
Finally, being able to modify example code to fit your own needs is so useful. Understanding the syntax of formulas and functions for different tools will allow you to take what you learned online and make it work for you, and maybe even build on it to create a whole new solution. <br>
> For example, the MOD formula we built to account for trips that started and ended on different days in our bike-sharing data. 

The MOD formula we found online wasn't created for the data we were working with. But because we are familiar with spreadsheet tools, we were able to apply it to our data and use it as a solution to our problem. Great data analysts know how to find and use resources online to help them build new solutions to problems they face. <br>
By using the thinking skills you've already learned in this program and using your knowledge of data analytics tools and terms, you can, too. Once you've found some answers to your problems, you can build them into your analysis work to get past any challenge you might face.



### When to use which tool
Hello there. In these videos, you've been introduced to spreadsheets, SQL, and so many other tools. We've also talked about choosing the right tool before you start a project. But sometimes you find yourself stuck on a problem during your data analysis. That might mean it's time to reconsider which tool you're using for the job. 

<img width="370" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b84b192e-c16d-46ed-9653-d4d8ba559630"> <br>
For example, if you're working with a simple spreadsheet, maybe five to ten rows and a few columns, then pivot tables are a great way to visualize that data. But if that spreadsheet is more than a million rows, it'll start to crash, making a pivot table hard to complete. 

<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ef0e2c6f-f2fc-41f2-b37c-405ed732e6ab"> <br>
When you find yourself working with a huge spreadsheet that keeps crashing, you might switch to SQL to pull the data you need from different locations in a database instead of from a single spreadsheet. You might remember that SQL can handle trillions of rows of data and is now a standard language for working with database programs. SQL is great for querying, updating, and optimizing data. But trying to analyze your data with only SQL can get complicated. 

As you continue to progress as a data analyst, you might find yourself spending a lot of time building long, nested queries and then debugging them. It might be time to consider another tool, R. R is a new tool that you'll work with later on, but for now, I'll tell you a little bit about it so that you can start getting excited.

<img width="414" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/65b95398-68e8-4781-a0e4-f7b5af49ecd6"> <br>
R is another programming language, but it's not a database language like SQL. It's a programming language frequently used for statistical analysis, visualization, and other data analysis. R is a little different from other tools we've been working with, but it's a great complement for the tools you're already using. With R, you'll be able to analyze and visualize data in all kinds of new ways. We'll talk about R more later on, but I hope this sneak peek gives you an exciting first look. 

Having a variety of tools in your tool kit is important as a data analyst, but just as important is knowing when to use them. If you find yourself stuck on a problem, it can be a good idea to take a step back and reconsider how you're approaching a task. <br>
 "Do you have too much data for a single spreadsheet? Switch to SQL." <br>
"Are you spending more time debugging queries than actually analyzing data? Maybe you should consider R." <br>

You also know how to find answers online now. So if you ever run into a problem and need to try a different tool, a quick search can be really helpful. There might be resources online, or someone else may have had the same problem and posted about it. This is great if you start feeling stuck on a problem, and you might even find a new way to use a tool you're already familiar with. That brings us to the end of this module. Great job. 

We've covered a lot of information. We learned about converting and formatting data, how to combine multiple pieces of data, and how to search for help when you need support during your analysis. 

Coming up next, you'll take on the weekly challenge. As always, feel free to go back over anything we've learned from these past videos. Then I'll see you for the next video. Good luck.

<img width="490" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/60b61f77-00bd-4dbc-98aa-80807a443d80">




### Self-Reflection: Stack Overflow













## Module 2 challenge

















***


[Course 5 Module 2 Glossary]()