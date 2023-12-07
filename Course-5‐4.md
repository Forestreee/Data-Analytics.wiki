# Google Data Analytics Professional
# [Analyze Data to Answer Questions](https://www.coursera.org/learn/analyze-data/home/module/1)

# WEEK4 - Performing data calcuations
Calculations are one of the more common tasks that data analysts complete during analysis. In this part of the course, you’ll explore formulas, functions, and pivot tables in spreadsheets and queries in SQL, all of which will help with your calculations. You’ll also learn about the benefits of using SQL to manage temporary tables.
## Learning Objectives
* Describe the use of functions to conduct basic calculations on data in spreadsheets
* Discuss the use of pivot tables to conduct calculations on data in spreadsheets
* Demonstrate an understanding of the use of SQL queries to complete calculations
* Explain the importance of the data-validation process for ensuring accuracy and consistency in analysis
* Discuss the use of SQL queries to manage temporary tables
* Reflect on how conditional statements can be used to create complex queries and functions
* Generate multiple points of summary based on a wide variety of conditions using COUNTIF, SUMIF, MAXIF, and AVERAGEIF


## Get started with data calculations
### Data calcuations
Hi. Good to have you back. Coming up, we're going to be reviewing some familiar concepts and then using those concepts to explore new ones. As a data analyst, you'll use key tools and processes over and over, but you'll also learn new things as you grow in your job. It could be anything from building a new kind of analysis to a time-saving shortcut. 

When I first got to Google, I relied on just a couple of programs and tools to access data and do my analysis. But I soon realized that I wasn't working as efficiently as I wanted to. Once I got comfortable pulling data and analyzing it using SQL, it allowed me to be a lot more efficient than before. And the better I got at SQL and pulling the data from data tables, the faster I completed my analysis. I was hooked. 

Over the next few videos, I will show you some ways to be as efficient as possible while completing calculations during your analysis.

<img width="373" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e7439c98-36fb-48d1-8956-3b37361bb3d5">

> We'll start by revisiting spreadsheets where we'll look at formulas for basic calculations. 

> Then we'll move into conditional formulas that use the IF function to check whether a condition is met through a calculation. 

> After that, we'll explore the multifunctional SUMPRODUCT function. Try saying that five times quickly! SUMPRODUCT adds and multiplies all in one step, so it's very useful.

> Next we'll take another look at pivot tables. If you've skipped around, and it's your first time learning about them, you'll get to know all about them. Pivot tables have tons of uses, including organizing your calculations. We'll then pivot to SQL, pun intended. 

> We'll show how queries and calculations go hand in hand in SQL.

> We'll also look at temporary tables in SQL, which are helpful for temporarily storing your data during analysis. 

We'll be covering lots of new concepts in these videos, so feel free to hit the pause button at any time to think through the problem or steps to try it on your own. And you can always review the videos as much as you need to.

So to recap, we'll have a little bit of a review, and then cover some all new concepts, all about calculations. Are you ready? Good. Me, too.



### Common calculations formulas
Hey there. You probably do a lot of calculations in your daily life. Maybe it's figuring out how much to tip someone or balancing your budget.

<img width="442" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/15179e90-fa47-4939-835f-36b51a7f02dd">
<img width="315" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eccf9207-fc92-4bb5-ae65-ae0f09fd46e6">
 You might do some of these calculations in your head or with paper and pencil or the calculator on your phone. You might even have shortcuts to use to make the calculations easier. You'll perform a lot of calculations as a data analyst too. But they'll involve more numbers in a wider range of calculations. That's where you'll put your data analyst tools to work. We'll show you how you could use formulas in a spreadsheet to complete some of the most basic calculations. Formulas are one of the many shortcuts that data analysts use. But rest assured, even though they're shortcuts, they'll still calculate with complete accuracy. We've covered a lot of these calculations earlier in the program. But if you skip that part and want a refresher, we'll review them here. These calculations will also be more advanced than the ones we've covered so far. But they'll also be closer to what you might use on the job. We'll be using Google Sheets in this video, but you can also use Excel. The steps might look a little different in Excel, but the outcomes will be the same. 

>> _Would you like to follow along with the instructor using the same spreadsheet? To use the template for this spreadsheet, click the link below_ <br>
[Discount Variety Store-433, Monthly Sales](https://docs.google.com/spreadsheets/d/1lwz8hk7fBRMMgOG-Kk34JnBWSh2yEQ5aN8iJ--pb54Q/template/preview)

Let's try out some calculations with sales data from a discount store chain. 

<img width="531" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6221eccf-a43e-49cb-b6d3-ac5988f73aa0">
<img width="533" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4e9751c5-9312-4ed5-913d-ff70f75cad9c">
We'll look at data for one of the stores in the chain. Our objective: use the existing sales data to find any trends. This is a great way to see a lot of the ways formulas can be useful in your analysis.

<img width="492" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f1248af0-92f7-4197-8c06-9865b7f266c0">
 We'll start by finding annual sales over the years 2011-2020. The data is already organized in columns by month and in rows by year. But we don't have the total sales for each year yet. 

<img width="368" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f4f10cbe-9f49-43da-bc1b-ae720ddbe3a6">
We can use a sum function to help us figure that out. We'll add the sales from 2011 first. We'll add a heading for the annual sales column, then we can type our sum function and a formula. All formulas begin with an equal sign. We'll type that first, followed by sum and then an open parenthesis. After the open parenthesis, we need to tell the formula which cells are being added. In this case, we need data from the whole row which begins in cell B2. B2 is a cell reference we'll use. Instead of typing each cell one by one, we can put them in the formula quickly by selecting cell B2 and dragging the fill handle across the row to the last cell with sales data, M2. Now we'll complete the formula by closing the parentheses and pressing Enter.
<img width="356" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/16bcf3fc-1c6b-4f02-a64f-d0c3d5322a78">
Just like that, we've calculated the total sales for 2011. 

<img width="350" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/14a4c4c6-4b8c-4d1e-8c7c-1b1b5e733ab0">
Here's another shortcut we worked with in an earlier video. The fill handle is the tiny box in the corner of each sale. You can use it for lots of things like selecting multiple cells for a formula or continuing a pattern across several cells, the fill handle definitely qualifies as a shortcut. 
<img width="319" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bcf52447-28e1-4eb9-978e-c4641d092364">
We can use the formula we created to calculate the total sales for the other years in the dataset.
<img width="524" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c1f6c64f-cbbe-4b59-90c6-f5d28bb529f4">
All we have to do is drag the fill handle down the other cells in the annual sales column and we'll have total sales data for the rest of the years in the dataset. 

>> <img width="906" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/46a6e415-dd25-49be-b14f-02262bc5e351">

<br> 

Let's say, we also need to find the growth in annual sales from year to year. This would be a good time to think through the problem before we try to solve it. Do we have the data we need to solve this? Not yet. Thinking backwards like this helps us plan out the steps to move forward. 

<img width="360" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/61c96fb4-04ed-4b8c-ac5a-8a8ad22f9582">
The first step we'll need to do is calculate the total sales per year. Then we'll measure the rate of change between years.

<img width="287" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/61ae5f5e-085c-4729-a428-cb802da267b3">
 We'll start by labeling a new column. In this case, we won't need to use a function or parentheses, since we're only using data from two cells. We can just use the name of those cells, we'll type an equals sign and then click in "Cell N3", which automatically populates that sale in the formula. 
<img width="289" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c8933225-2062-4273-8754-bfe54e218fe1">
Next, we'll add a minus sign to the formula because we're subtracting to find the difference between two consecutive years. Clicking in "Cell N2" gives us the total from 2011, which we can then subtract from the total from 2012. Then we hit Enter and get our sales growth from 2011-2012.

<br>

 We're definitely getting some useful data here. Let's keep going. We can also use our sales growth to find the growth rate between the two years. We'll show this as a percentage. 
<img width="365" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5b41dd77-6e28-4576-852a-18d65b7d8b50">
We'll head our column with the percent sign and growth. 
<img width="398" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ca69886d-7045-4016-8870-77fdb9cff19e">
<img width="360" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e2f99778-756a-422d-885e-03a3025267e5">
To do this, we'll divide the total in cell O3 by the annual sales from 2011 in cell N2. A slash is a symbol that a formula recognizes as division, so we'll place that between the two cell references and presto, there's the growth rate.
<img width="533" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/56c4bc8b-a21a-4278-b5f3-658b95c14ee3">
<img width="360" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f7cb62c8-e755-4999-abc5-a689c143a52f">
 Growth rates are usually shown as percentages, which can be easier than a decimal to read and understand. Let's change this number to a percentage. Time for another shortcut. All we have to do is click the percent style button and our growth rate will become a percentage. 
<img width="365" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/db2cc6f9-1929-4fb5-a2f3-1680bbd9b38f">
We can select the cells for both the total growth and the growth rate to populate the rest of the two columns. <br>
We have some negative numbers, but that just means that there was negative growth from one year to the next. 

<br>

We've got just a few more things to calculate for our stakeholders. 
<img width="413" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8bf6c1ae-e163-4384-a217-3b1bb777c817">
Next step is finding the average sales. We want to compare sales between months to learn if there's a trend. We'll add this in a row instead of a column. This will line up our averages under each month.
<img width="255" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/28dfd78b-88d0-486c-ae32-780a5aa53e25">
<img width="250" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/57b9a484-0054-4d44-be5e-52d10b38bd5a">
To find our averages, will calculate the total and then divide that total by the number of values added to get it. We can do this by using the average function. Between our parentheses will select the cells that contain the sales data for January, B2 through B11.

<img width="532" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b94800dc-1435-40f6-be8f-bd071deff8c9">
<img width="530" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eca19045-f24b-481d-975e-10c829d30a94">
We'll duplicate that formula across the row through December to look for trends.

<img width="532" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2b48b415-eb8a-46b2-a3ae-4bfc85265ecb">
Right away, we know that summer months and December have the highest average sales.

<br>

Since our stakeholders will want to understand our findings quickly and easily, we'll add a little visualization to the data with conditional formatting. You'll learn more about data visualizations like conditional formatting soon. But here's a sneak peek. 

<img width="486" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fdabb618-0e0a-46b7-b98f-b469cae0eb55">
Conditional Formatting is a spreadsheet tool that changes how cells appear when values meet specific conditions.
 
<img width="436" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/893e2b5e-d00a-43ab-b9b2-a5d7eb633553">
Let's apply conditional formatting to the cells with the average sales by month.

<img width="492" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9498c4f6-8eac-473e-944c-66d2a1a6c5ca">

We'll use a color scale to show the range of averages. Well, the lowest monthly average remaining as white and we'll apply shades of green to the rest of the values.

<img width="532" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/601fb7aa-9116-4779-8606-04b146ae129a">
<img width="530" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dd3c9032-8cbf-4f85-8889-448876cc8536">
The brighter the green, the higher the average. 

<br>

Now, when we share our analysis with our stakeholders, they will be able to tell right away which months have the highest average sales. Just a couple more steps to complete our analysis. Now we need to find the minimum and maximum for average monthly sales. With the dataset this small, it might be easy to find the minimum and maximum values without a formula, but it's still good practice to use one. 

<img width="461" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/62989e83-fcb7-4e97-97aa-6110c34833ee">
Not to mention, using a formula helps prevent human error, will again rely on formulas with Functions to do these calculations, we'll start with the lowest monthly average.
<img width="492" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f005b6cb-c2c1-480c-a836-9d5b8a6b7079">
<img width="286" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/930959b7-2309-4db7-99eb-b01970c11425">
Our function here is MIN, followed by the cells with the average month B12 through M12.
<img width="461" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/44e4506d-6feb-4db1-a65e-d01ef39690ef">
After we press Enter, the lowest monthly average is calculated.

<img width="532" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e9dbf8d7-b3f4-4245-9e40-b0003b96a34b">
<img width="531" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/398b85fd-94ce-4ebf-8a6c-5ef0d7acc0c0">
 We can repeat the same steps to find the highest monthly average, in this formula will use the same data, but we'll replace MIN with MAX for maximum.
<img width="510" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/11bd65fc-7ac7-4137-9ffd-eb5fafad1aba">
For this store location, sales are strongest in December and weakest in January. 

We could share these findings with stakeholders if they've met our objectives. If they haven't, we might need to continue with our analysis. Either way, I hope you've learned how spreadsheet formulas can be valuable tools when doing calculations. Coming up, we'll check out more formulas. See you soon.

>> <img width="796" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/09a426a3-6ba0-464c-85e5-4122a1c1f523">



### Functions and conditions
Welcome back! One of the first calculations most kids learn how to do is counting. Soon after, they learn adding, and that doesn't go away. No matter what age we are, we're always counting or adding something, whether it's change at the grocery store or measurements in a recipe. Data analysts do a lot of counting and adding too. And with the amount of data you'll come across as a data analyst, you'll be grateful to have functions that can do the counting and adding for you. 

<img width="119" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/14d3bb84-9df0-4a4c-95cd-b9f54927a99b">
So let's learn how these functions COUNTIF and SUMIF can help you do calculations for your analysis more easily and accurately. 

<img width="217" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9e149658-0b28-4b44-97e8-4c95752a882d">
We'll start with the COUNTIF function. You might remember COUNTIF from some of the earlier videos about data cleaning. COUNTIF returns the number of cells that match a specified value. 

<img width="579" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0cea66e7-ab37-48e1-bcb6-b89199188656">
<img width="586" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/776519a8-ee6b-4c66-85ad-60cefe5cdcd1">
Earlier, we showed how COUNTIF can be used to find and count errors in a data set.

Here we'll only be counting. Just a reminder though, while we won't be actively searching for errors in this video, you'll still want to watch out for any data that doesn't look right when doing your own analysis. As a data analyst, you'll look for and fix errors every step of the way.

>> _If you would like to follow along with this video, click the link below_ <br>
[Kitchen Supplies, Transactions](https://docs.google.com/spreadsheets/d/1VCer_KDgTR_UoDA-OA0mr_zx6YS-cchqe5nuGTE6xnE/template/preview)

<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/55a06d23-25fe-4939-8a65-6e88be51f408">
For this example, we'll look at a sample of data from an online kitchen supplies retailer.
<img width="517" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ffb41fd5-3dd4-40a9-8b84-c60dd78fa267">
Our stakeholders have asked us to answer a few questions about the data to understand more about customer transactions, including the revenue they're bringing in. We've added the questions we need to answer to the spreadsheet.

<img width="528" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/589dd0fb-a73e-4b5c-adc4-54905d2ef930">
We'll set up a simple summary table, which is a table used to summarize statistical information about data.

<img width="511" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/109a490d-f829-4c20-ba4d-0d9493bf8d51">
 We'll use the questions to create the attributes for our table columns: count, revenue total, and average revenue per transaction.

<img width="317" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e296e6fb-5c39-46f1-a3cd-8960482e6895">
Each of our questions ask about transactions with one item or transactions with more than one item, so those will be the observations for our rows. 
We'll make Quantity the heading for our observations.
<img width="509" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bc2a6e27-fc94-49d2-93c7-56b2ea055d91">
We'll also add borders to make the summary table nice and clear.


The first question asks, **How many transactions include exactly one item?** To answer this, we'll add a formula using the COUNTIF function in cell G11. We'll begin with an equal sign, COUNTIF, and an open parenthesis.
<img width="512" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7e4788a0-8887-4bd6-a25a-cac97c376f2b">
Column B has data about quantity. So we'll select cells B3 through B50, followed by a comma.

<img width="147" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/400395f8-22cf-452f-a08a-e454828a86c3">
<img width="431" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/32afd2ac-3855-4f87-ac3e-43cb0bd3c265">

Next, we need to tell the formula the value that we're looking for in the cells we've selected. We want to tell the data to count the number of transactions if they equal 1. In this case, between quotation marks, we'll type an equal sign and the number 1 because that's the exact value we need to count. When we add a closed parenthesis and press enter, we get the total count for transactions with only one item, which is 25. 
<img width="211" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4f31f598-66db-4b13-9273-1e69205a419f">
<img width="286" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4cbaa17c-ff03-4724-bf16-24f806429d86">
We can follow the same steps to count values greater than one. But this time, because we only want values greater than 1, we'll type a greater than sign in our formula inside of an equals sign. 
Getting this information helps us compare the data about quantity.

>> <img width="915" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/65134223-0e62-44ff-881a-c895dab76f6d">

<br>

Okay, now we need to find out **how much total revenue each transaction type brought in**. Since the data isn't organized by quantity, we'll use the SUMIF function to help us add the revenue for transactions with one item and with one more item separately. 

<img width="470" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fa8a5ea2-337b-472b-80b9-864bfa858c86">
SUMIF is a function that adds numeric data based on one condition. 

<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f168dafc-a183-4711-b5cf-2026c158cd3b">
Building a formula with SUMIF is a bit different than one with COUNTIF. They both start the same way with an equal sign and the function, but a SUMIF formula contains the range of cells to be evaluated by your criteria, and the criteria(condition). In other words, SUMIF has a list of cells to check based on the criteria you set in the formula. Then the range where we want to add the numbers is placed in the formula if that range is different from the range being evaluated. There's commas between each of these parts. Adding a space after each comma is optional. 



So let's try this. In cell H11, we'll type our formula.
<img width="257" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/795dbd74-5042-4b3e-a1d8-4996144653a1">

The range to be evaluated is in column B, so we'll select those cells.
<img width="261" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8141187c-1053-43c7-ba67-9fd83963921f">
 
The condition we want the data to meet is for the values in the column to be equal to one. So we'll type a comma and then inside quotes an equal sign and the number one.
<img width="135" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba7c51d3-25f5-4ece-9689-781d8b847c52">
Then we'll select the range to be added based on whether the data from our first range is equal to one. This range is in column C, which lists the revenue for each transaction.

<img width="346" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d484037c-85fd-4eec-8c8a-95f573fc6737">
<img width="340" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/91c9f837-cfda-4df6-80b4-f1cd3bb9d812">
<img width="353" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4a27b736-ec20-475a-98fd-5df03588695b">
So every amount of revenue earned from a transaction with only one item will be added together. And there's our total. Since this is revenue, we'll change the format of the number to currency, so it shows up as dollars and cents.
So the transactions with exactly one item earned $1,555.00 in revenue. 

<img width="267" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ef7fa728-f264-4688-8237-82ea3665a320">

Let's see how much the transactions with more than one item earned.
<img width="379" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/55cc8ca3-59c1-458f-b3b2-23c1026e76f6">
Okay, let's check out the results. Just like with our COUNTIF examples, the second SUMIF formula will be the same as the first, except for the condition, which will make it greater than one.
When we run the formula, we discover that the revenue total is much higher, $4,735.00. This makes sense, since the revenue is coming from transactions with more than one item. Good news. 

<br>

To complete our objective, we'll do two more quick calculations. First, we'll find **the average revenue per transaction by dividing each total by its count**. This will show our stakeholders how much of a difference there is in revenue per transaction between one item and multiple item transactions. This information could be useful for lots of reasons. For example, figuring out whether to add a discount on purchases with more than one item to encourage customers to buy more. 

<img width="380" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ebfe28dd-c9f1-47ec-91c4-739e7f788436">
We'll put these calculations in the last column of our summary table. You might remember that we use a slash in a formula as the operator for division calculations.
<img width="377" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9e9772a4-e5e9-4762-867f-e008c12898db">
The average revenue for transactions with one item is $62.20.
<img width="379" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dbf244d2-c129-4ec4-9e10-071ba4172eac">
And the average revenue for transactions with more than one item is $205.87. 


And that's it for our analysis. Our summary table now gives the stakeholders and team members a snapshot of the analysis that's easy to understand. Our COUNTIF and SUMIF functions played a big role here. Using these functions to complete calculations, especially in large datasets, can help speed up your analysis. They can also make counting and adding a little more interesting. Nothing wrong with that. 

And coming up, we'll explore more functions to make your calculations run smoothly. Bye for now.



### Functions with multiple conditions
Hi, again. Data analysts love discovering new ways to work on their analysis, especially when those new ways simplify their work. I know I'm a big fan of learning new tricks to complete tricky tasks. Instead of trying to find a new way to do something every time I do an analysis, I try to learn from other people by asking questions and getting help when I need it. The people I work with like to use the phrase, stealing with pride. All this means is that you should feel no shame for using a process in your analysis that you learned from someone or somewhere else. Fellow team members, message board posts, online searches, I've used all of these resources for ideas. With pride! Of course, I always cite my sources when I do. That's a super important step to remember. 

The SUMPRODUCT function is also one of those tricks that analysts come across either on their own or from another source. You can also think of it as a shortcut for doing more complex calculations. We'll show you how SUMPRODUCT works and when you might use it to make your work life simpler. 

<img width="511" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/47dac0d0-eb65-4740-81eb-9a99dff61f50">
SUMPRODUCT is a function that multiplies arrays and returns the sum of those products. 
<img width="307" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/58779ff5-fbfe-412a-8cfb-95872b966bf6">
Here's what the SUMPRODUCT formula looks like; equal sign, the SUMPRODUCT followed by an open parenthesis and arrays being multiplied and then added together. Each array is separated by a comma. 

<img width="315" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a6c9b80f-1449-48ec-bec8-035cbd1e0232">
An array is kind of like a range in a spreadsheet. But keep in mind, an array is a collection of values in cells, not the cells themselves.

>> _To follow along using the same spreadsheet as the instructor, click the link below_ <br>
[Kitchen Supplies, Profit](https://docs.google.com/spreadsheets/d/1tew5mVmK-wkAxJVzS2nZul6IJvK4tdbDfm3IjJfVWsE/template/preview)


<img width="521" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/52d4ad73-1d82-470f-b10a-5d4fd12fe274">
 When added to a formula, the SUMPRODUCT function multiplies each of the values in two or more arrays together. 

<img width="436" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/030aeb64-9b13-4392-afdc-590d6aac5da0">
For example, each value in the array of cells B3 through B7 can be multiplied by its corresponding value in the array of cells C3 through C7. B3 times C3, B4 times C4, and so on. It will then return the sum of all of those multiplications. Let's check out an example using data from a kitchen supplies company. 

You might remember this example from our COUNTIF and SUMIF video. 
<img width="439" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/acc46f20-9633-45d6-be09-4639547cc21e">
We've been given some data about a product order, including the quantity of each product that was sold in the order and the unit price, which tells how much one of each product cost. 

Our job is to use the data in these two columns to find out the total revenue for this order. That's where SUMPRODUCT comes in. To find the total revenue, we need to do both addition and multiplication calculations. 

<img width="279" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0a4cdb00-f6b6-4804-b6de-fbfe13721992">
First off, we need to find the revenue that each item brought in separately. 

<img width="263" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/797ce962-e90e-403e-a18b-d9e779a36a9c">
If we did this without SUMPRODUCT, we'd have to multiply each quantity by its unit price: 50 times $1.25, 25 times $5, and so on. 

<img width="380" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ae55e100-ed50-4b5a-899b-9f88506cd819">
Then we'd have to add all of those revenue amounts together to get the total revenue. 

Fortunately, the SUMPRODUCT function does all of that for us. Let's add the label Total Revenue in cell G5 and then click G6 to input our formula. We'll then start our formula with an equal sign and the function followed by an open parenthesis. It's good to remind ourselves that the arrays we add to our formula should always be inside the parentheses. 
<img width="1082" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2ae4051a-677c-4687-b25c-32cdce198ae4">
<img width="171" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0afed7cd-9276-4da7-98e6-390b49ac23f2">
Next, we'll select cells B3 through B7 for the first array followed by a comma. The comma acts as a separator between the two arrays and the formula. Then, we'll select cell C3 through C7 for the second array, followed by a closed parenthesis to complete our formula.

<img width="269" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f4b76264-3544-473a-b7f7-bd111560dd93"> 
<img width="113" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40480355-677e-4c24-b892-6808c845ecfb">
 We don't need to include the brackets in our actual formula. We included them in the syntax example to clearly define each array for you. Then we press Enter to get our total revenue. Since we're dealing with revenue, we'll format the number as currency. We've learned the total revenue is $655. But that's not the actual profit from the sales of these kitchen supplies because we haven't included the profit margin in our calculations. 

<img width="518" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e8153fb9-095f-4754-bae9-53580ec2cd89">
The profit margin is a percentage that indicates how many cents of profit have been generated for each dollar of sale. 

<img width="579" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f2e74c75-c798-418f-92cf-6427f166d893">
In our dataset, product # 789 has a profit margin of 20 percent, meaning each product sold earns a total profit of $0.20 for every dollar. And just like the calculation for revenue, we can save time finding profit margin by using the SUMPRODUCT function. There's only one difference between the formula for profit margin and revenue in this spreadsheet. But it's an important difference. 

<img width="1218" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bd61ef78-a624-4db1-9633-2753bfc7a334">
To start, in cell G7 we type the same first part of the formula. Then we include the two arrays in the same way as well. But instead of ending our formula, we add another comma followed by another array. This time, we'll select the cells with a profit margin, D3 through D7. 

<img width="103" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/25fc92e4-e338-43b1-8e62-751f135654ef">
We'll finish our formula, and our calculation is complete.

The SUMPRODUCT function saved us from having to multiply each individual revenue amount by each profit margin percentage, then add each profit margin amount together. Using SUMPRODUCT for calculations is a time-saver and helps you avoid making mistakes. Definitely a trick worth remembering, and there's more worth remembering about calculations coming up next.

<img width="908" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/11652d78-3f35-42a4-9502-3c5bdadfa9cb">



### Hands-On Activity: Working with conditions










### Composite functions









### Practice Quiz: data calculations











## Pivot...pivot...pivot...
### Start working with pivot tables














### Pivot tables continued











### Elements of a pivot table











### Using pivot tables in analysis










### Hands-On Activity: Explore movie data with pivot tables










### Practice Quiz: pivot tables


















## Learn more SQL calculations
### Queries and calculations










### Optional: Upload the avocado dataset to BigQuery










### Embedding simple calculations in SQL










### Calculations with other statements












### Hands-On Activity: Calculations in SQL













### Calculations and queries













### Practice Quiz: SQL calculations













## The data-validation process
### Check and recheck








### Types of data validation










### Hands-On Activity: From spreadsheets to BigQuery











### Data Validation












### Learning Log: Finish your data analysis checklist











### Practice Quiz: data validation













## Using SQL with temporary tables
### Temporary tables
















### Hands-On Activity: Create temporary tables















### Multiple tables variations













### Working with temporary tables












### Your intermediate guide to SQL













### Using Connected with BigQuery












### Test your knowledge on using SQL with temporary tables












## Module 4 challenge





***


[ Course 5 Module 4 Glossary ]()