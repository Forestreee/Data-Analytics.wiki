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

<img width="442" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/15179e90-fa47-4939-835f-36b51a7f02dd"> <br>
<img width="315" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eccf9207-fc92-4bb5-ae65-ae0f09fd46e6"> <br>
 You might do some of these calculations in your head or with paper and pencil or the calculator on your phone. You might even have shortcuts to use to make the calculations easier. You'll perform a lot of calculations as a data analyst too. But they'll involve more numbers in a wider range of calculations. That's where you'll put your data analyst tools to work. We'll show you how you could use formulas in a spreadsheet to complete some of the most basic calculations. Formulas are one of the many shortcuts that data analysts use. But rest assured, even though they're shortcuts, they'll still calculate with complete accuracy. We've covered a lot of these calculations earlier in the program. But if you skip that part and want a refresher, we'll review them here. These calculations will also be more advanced than the ones we've covered so far. But they'll also be closer to what you might use on the job. We'll be using Google Sheets in this video, but you can also use Excel. The steps might look a little different in Excel, but the outcomes will be the same. 

>> _Would you like to follow along with the instructor using the same spreadsheet? To use the template for this spreadsheet, click the link below_ <br>
[Discount Variety Store-433, Monthly Sales](https://docs.google.com/spreadsheets/d/1lwz8hk7fBRMMgOG-Kk34JnBWSh2yEQ5aN8iJ--pb54Q/template/preview)

Let's try out some calculations with sales data from a discount store chain. 

<img width="531" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6221eccf-a43e-49cb-b6d3-ac5988f73aa0"> <br>
<img width="533" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4e9751c5-9312-4ed5-913d-ff70f75cad9c"> <br>
We'll look at data for one of the stores in the chain. Our objective: use the existing sales data to find any trends. This is a great way to see a lot of the ways formulas can be useful in your analysis.

<img width="492" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f1248af0-92f7-4197-8c06-9865b7f266c0"> <br>
 We'll start by finding annual sales over the years 2011-2020. The data is already organized in columns by month and in rows by year. But we don't have the total sales for each year yet. 

<img width="368" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f4f10cbe-9f49-43da-bc1b-ae720ddbe3a6"> <br>
We can use a sum function to help us figure that out. We'll add the sales from 2011 first. We'll add a heading for the annual sales column, then we can type our sum function and a formula. All formulas begin with an equal sign. We'll type that first, followed by sum and then an open parenthesis. After the open parenthesis, we need to tell the formula which cells are being added. In this case, we need data from the whole row which begins in cell B2. B2 is a cell reference we'll use. Instead of typing each cell one by one, we can put them in the formula quickly by selecting cell B2 and dragging the fill handle across the row to the last cell with sales data, M2. Now we'll complete the formula by closing the parentheses and pressing Enter. <br>
<img width="356" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/16bcf3fc-1c6b-4f02-a64f-d0c3d5322a78"> <br>
Just like that, we've calculated the total sales for 2011. 

<img width="350" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/14a4c4c6-4b8c-4d1e-8c7c-1b1b5e733ab0"> <br>
Here's another shortcut we worked with in an earlier video. The fill handle is the tiny box in the corner of each sale. You can use it for lots of things like selecting multiple cells for a formula or continuing a pattern across several cells, the fill handle definitely qualifies as a shortcut.  <br>
<img width="319" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bcf52447-28e1-4eb9-978e-c4641d092364"> <br>
We can use the formula we created to calculate the total sales for the other years in the dataset. <br>
<img width="524" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c1f6c64f-cbbe-4b59-90c6-f5d28bb529f4"> <br>
All we have to do is drag the fill handle down the other cells in the annual sales column and we'll have total sales data for the rest of the years in the dataset. 

>> <img width="906" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/46a6e415-dd25-49be-b14f-02262bc5e351">

<br> 

Let's say, we also need to find the growth in annual sales from year to year. This would be a good time to think through the problem before we try to solve it. Do we have the data we need to solve this? Not yet. Thinking backwards like this helps us plan out the steps to move forward. 

<img width="360" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/61c96fb4-04ed-4b8c-ac5a-8a8ad22f9582"> <br>
The first step we'll need to do is calculate the total sales per year. Then we'll measure the rate of change between years.

<img width="287" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/61ae5f5e-085c-4729-a428-cb802da267b3"> <br>
 We'll start by labeling a new column. In this case, we won't need to use a function or parentheses, since we're only using data from two cells. We can just use the name of those cells, we'll type an equals sign and then click in "Cell N3", which automatically populates that sale in the formula.  <br>
<img width="289" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c8933225-2062-4273-8754-bfe54e218fe1"> <br>
Next, we'll add a minus sign to the formula because we're subtracting to find the difference between two consecutive years. Clicking in "Cell N2" gives us the total from 2011, which we can then subtract from the total from 2012. Then we hit Enter and get our sales growth from 2011-2012.

<br>

 We're definitely getting some useful data here. Let's keep going. We can also use our sales growth to find the growth rate between the two years. We'll show this as a percentage.  <br>
<img width="365" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5b41dd77-6e28-4576-852a-18d65b7d8b50"> <br>
We'll head our column with the percent sign and growth.  <br>
<img width="398" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ca69886d-7045-4016-8870-77fdb9cff19e"> <br>
<img width="360" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e2f99778-756a-422d-885e-03a3025267e5"> <br>
To do this, we'll divide the total in cell O3 by the annual sales from 2011 in cell N2. A slash is a symbol that a formula recognizes as division, so we'll place that between the two cell references and presto, there's the growth rate. <br>
<img width="533" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/56c4bc8b-a21a-4278-b5f3-658b95c14ee3"> <br>
<img width="360" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f7cb62c8-e755-4999-abc5-a689c143a52f"> <br>
 Growth rates are usually shown as percentages, which can be easier than a decimal to read and understand. Let's change this number to a percentage. Time for another shortcut. All we have to do is click the percent style button and our growth rate will become a percentage.  <br>
<img width="365" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/db2cc6f9-1929-4fb5-a2f3-1680bbd9b38f"> <br>
We can select the cells for both the total growth and the growth rate to populate the rest of the two columns. <br>
We have some negative numbers, but that just means that there was negative growth from one year to the next. 

<br>

We've got just a few more things to calculate for our stakeholders. <br>
<img width="413" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8bf6c1ae-e163-4384-a217-3b1bb777c817"> <br>
Next step is finding the average sales. We want to compare sales between months to learn if there's a trend. We'll add this in a row instead of a column. This will line up our averages under each month. <br>
<img width="255" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/28dfd78b-88d0-486c-ae32-780a5aa53e25"> <br>
<img width="250" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/57b9a484-0054-4d44-be5e-52d10b38bd5a"> <br>
To find our averages, will calculate the total and then divide that total by the number of values added to get it. We can do this by using the average function. Between our parentheses will select the cells that contain the sales data for January, B2 through B11.

<img width="532" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b94800dc-1435-40f6-be8f-bd071deff8c9"> <br>
<img width="530" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eca19045-f24b-481d-975e-10c829d30a94"> <br>
We'll duplicate that formula across the row through December to look for trends.

<img width="532" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2b48b415-eb8a-46b2-a3ae-4bfc85265ecb"> <br>
Right away, we know that summer months and December have the highest average sales.

<br>

Since our stakeholders will want to understand our findings quickly and easily, we'll add a little visualization to the data with conditional formatting. You'll learn more about data visualizations like conditional formatting soon. But here's a sneak peek. 

<img width="486" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fdabb618-0e0a-46b7-b98f-b469cae0eb55"> <br>
Conditional Formatting is a spreadsheet tool that changes how cells appear when values meet specific conditions.
 
<img width="436" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/893e2b5e-d00a-43ab-b9b2-a5d7eb633553"> <br>
Let's apply conditional formatting to the cells with the average sales by month.

<img width="492" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9498c4f6-8eac-473e-944c-66d2a1a6c5ca">

We'll use a color scale to show the range of averages. Well, the lowest monthly average remaining as white and we'll apply shades of green to the rest of the values.

<img width="532" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/601fb7aa-9116-4779-8606-04b146ae129a"> <br>
<img width="530" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dd3c9032-8cbf-4f85-8889-448876cc8536"> <br>
The brighter the green, the higher the average. 

<br>

Now, when we share our analysis with our stakeholders, they will be able to tell right away which months have the highest average sales. Just a couple more steps to complete our analysis. Now we need to find the minimum and maximum for average monthly sales. With the dataset this small, it might be easy to find the minimum and maximum values without a formula, but it's still good practice to use one. 

<img width="461" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/62989e83-fcb7-4e97-97aa-6110c34833ee"> <br>
Not to mention, using a formula helps prevent human error, will again rely on formulas with Functions to do these calculations, we'll start with the lowest monthly average. <br>
<img width="492" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f005b6cb-c2c1-480c-a836-9d5b8a6b7079"> <br>
<img width="286" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/930959b7-2309-4db7-99eb-b01970c11425"> <br>
Our function here is MIN, followed by the cells with the average month B12 through M12. <br>
<img width="461" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/44e4506d-6feb-4db1-a65e-d01ef39690ef"> <br>
After we press Enter, the lowest monthly average is calculated.

<img width="532" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e9dbf8d7-b3f4-4245-9e40-b0003b96a34b"> <br>
<img width="531" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/398b85fd-94ce-4ebf-8a6c-5ef0d7acc0c0"> <br>
 We can repeat the same steps to find the highest monthly average, in this formula will use the same data, but we'll replace MIN with MAX for maximum. <br>
<img width="510" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/11bd65fc-7ac7-4137-9ffd-eb5fafad1aba"> <br>
For this store location, sales are strongest in December and weakest in January. 

We could share these findings with stakeholders if they've met our objectives. If they haven't, we might need to continue with our analysis. Either way, I hope you've learned how spreadsheet formulas can be valuable tools when doing calculations. Coming up, we'll check out more formulas. See you soon.

>> <img width="796" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/09a426a3-6ba0-464c-85e5-4122a1c1f523">



### Functions and conditions
Welcome back! One of the first calculations most kids learn how to do is counting. Soon after, they learn adding, and that doesn't go away. No matter what age we are, we're always counting or adding something, whether it's change at the grocery store or measurements in a recipe. Data analysts do a lot of counting and adding too. And with the amount of data you'll come across as a data analyst, you'll be grateful to have functions that can do the counting and adding for you. 

<img width="119" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/14d3bb84-9df0-4a4c-95cd-b9f54927a99b"> <br>
So let's learn how these functions COUNTIF and SUMIF can help you do calculations for your analysis more easily and accurately. 

<img width="217" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9e149658-0b28-4b44-97e8-4c95752a882d"> <br>
We'll start with the COUNTIF function. You might remember COUNTIF from some of the earlier videos about data cleaning. COUNTIF returns the number of cells that match a specified value. 

<img width="579" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0cea66e7-ab37-48e1-bcb6-b89199188656"> <br>
<img width="586" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/776519a8-ee6b-4c66-85ad-60cefe5cdcd1"> <br>
Earlier, we showed how COUNTIF can be used to find and count errors in a data set.

Here we'll only be counting. Just a reminder though, while we won't be actively searching for errors in this video, you'll still want to watch out for any data that doesn't look right when doing your own analysis. As a data analyst, you'll look for and fix errors every step of the way.

>> _If you would like to follow along with this video, click the link below_ <br>
[Kitchen Supplies, Transactions](https://docs.google.com/spreadsheets/d/1VCer_KDgTR_UoDA-OA0mr_zx6YS-cchqe5nuGTE6xnE/template/preview)

<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/55a06d23-25fe-4939-8a65-6e88be51f408"> <br>
For this example, we'll look at a sample of data from an online kitchen supplies retailer. <br>
<img width="517" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ffb41fd5-3dd4-40a9-8b84-c60dd78fa267"> <br>
Our stakeholders have asked us to answer a few questions about the data to understand more about customer transactions, including the revenue they're bringing in. We've added the questions we need to answer to the spreadsheet.

<img width="528" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/589dd0fb-a73e-4b5c-adc4-54905d2ef930"> <br>
We'll set up a simple summary table, which is a table used to summarize statistical information about data.

<img width="511" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/109a490d-f829-4c20-ba4d-0d9493bf8d51"> <br>
 We'll use the questions to create the attributes for our table columns: count, revenue total, and average revenue per transaction.

<img width="317" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e296e6fb-5c39-46f1-a3cd-8960482e6895"> <br>
Each of our questions ask about transactions with one item or transactions with more than one item, so those will be the observations for our rows.  <br>
We'll make Quantity the heading for our observations. <br>
<img width="509" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bc2a6e27-fc94-49d2-93c7-56b2ea055d91"> <br>
We'll also add borders to make the summary table nice and clear.


The first question asks, **How many transactions include exactly one item?** To answer this, we'll add a formula using the COUNTIF function in cell G11. We'll begin with an equal sign, COUNTIF, and an open parenthesis. <br>
<img width="512" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7e4788a0-8887-4bd6-a25a-cac97c376f2b"> <br>
Column B has data about quantity. So we'll select cells B3 through B50, followed by a comma.

<img width="147" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/400395f8-22cf-452f-a08a-e454828a86c3"> <br>
<img width="431" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/32afd2ac-3855-4f87-ac3e-43cb0bd3c265">

Next, we need to tell the formula the value that we're looking for in the cells we've selected. We want to tell the data to count the number of transactions if they equal 1. In this case, between quotation marks, we'll type an equal sign and the number 1 because that's the exact value we need to count. When we add a closed parenthesis and press enter, we get the total count for transactions with only one item, which is 25. <br>
<img width="211" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4f31f598-66db-4b13-9273-1e69205a419f"> <br>
<img width="286" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4cbaa17c-ff03-4724-bf16-24f806429d86"> <br>
We can follow the same steps to count values greater than one. But this time, because we only want values greater than 1, we'll type a greater than sign in our formula inside of an equals sign.  <br>
Getting this information helps us compare the data about quantity.

>> <img width="915" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/65134223-0e62-44ff-881a-c895dab76f6d">

<br>

Okay, now we need to find out **how much total revenue each transaction type brought in**. Since the data isn't organized by quantity, we'll use the SUMIF function to help us add the revenue for transactions with one item and with one more item separately. 

<img width="470" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fa8a5ea2-337b-472b-80b9-864bfa858c86"> <br>
SUMIF is a function that adds numeric data based on one condition. 

<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f168dafc-a183-4711-b5cf-2026c158cd3b"> <br>
Building a formula with SUMIF is a bit different than one with COUNTIF. They both start the same way with an equal sign and the function, but a SUMIF formula contains the range of cells to be evaluated by your criteria, and the criteria(condition). In other words, SUMIF has a list of cells to check based on the criteria you set in the formula. Then the range where we want to add the numbers is placed in the formula if that range is different from the range being evaluated. There's commas between each of these parts. Adding a space after each comma is optional. 



So let's try this. In cell H11, we'll type our formula. <br>
<img width="257" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/795dbd74-5042-4b3e-a1d8-4996144653a1">

The range to be evaluated is in column B, so we'll select those cells. <br>
<img width="261" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8141187c-1053-43c7-ba67-9fd83963921f">
 
The condition we want the data to meet is for the values in the column to be equal to one. So we'll type a comma and then inside quotes an equal sign and the number one. <br>
<img width="135" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba7c51d3-25f5-4ece-9689-781d8b847c52"> <br>
Then we'll select the range to be added based on whether the data from our first range is equal to one. This range is in column C, which lists the revenue for each transaction. 

<img width="346" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d484037c-85fd-4eec-8c8a-95f573fc6737"> <br>
<img width="340" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/91c9f837-cfda-4df6-80b4-f1cd3bb9d812"> <br>
<img width="353" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4a27b736-ec20-475a-98fd-5df03588695b"> <br>
So every amount of revenue earned from a transaction with only one item will be added together. And there's our total. Since this is revenue, we'll change the format of the number to currency, so it shows up as dollars and cents. <br>
So the transactions with exactly one item earned $1,555.00 in revenue. 

<img width="267" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ef7fa728-f264-4688-8237-82ea3665a320">

Let's see how much the transactions with more than one item earned. <br>
<img width="379" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/55cc8ca3-59c1-458f-b3b2-23c1026e76f6"> <br>
Okay, let's check out the results. Just like with our COUNTIF examples, the second SUMIF formula will be the same as the first, except for the condition, which will make it greater than one. <br>
When we run the formula, we discover that the revenue total is much higher, $4,735.00. This makes sense, since the revenue is coming from transactions with more than one item. Good news. 

<br>

To complete our objective, we'll do two more quick calculations. First, we'll find **the average revenue per transaction by dividing each total by its count**. This will show our stakeholders how much of a difference there is in revenue per transaction between one item and multiple item transactions. This information could be useful for lots of reasons. For example, figuring out whether to add a discount on purchases with more than one item to encourage customers to buy more. 

<img width="380" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ebfe28dd-c9f1-47ec-91c4-739e7f788436"> <br>
We'll put these calculations in the last column of our summary table. You might remember that we use a slash in a formula as the operator for division calculations. <br>
<img width="377" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9e9772a4-e5e9-4762-867f-e008c12898db"> <br>
The average revenue for transactions with one item is $62.20. <br>
<img width="379" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dbf244d2-c129-4ec4-9e10-071ba4172eac"> <br>
And the average revenue for transactions with more than one item is $205.87. 


And that's it for our analysis. Our summary table now gives the stakeholders and team members a snapshot of the analysis that's easy to understand. Our COUNTIF and SUMIF functions played a big role here. Using these functions to complete calculations, especially in large datasets, can help speed up your analysis. They can also make counting and adding a little more interesting. Nothing wrong with that. 

And coming up, we'll explore more functions to make your calculations run smoothly. Bye for now.



### Functions with multiple conditions

<img width="599" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/237f3f8d-60a5-4645-8e7d-3a31c44d3ae6">

**SUMIF to SUMIFS** <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/216fddcb-780b-4185-b455-dfe5fd43780d"> <br> 
- The basic syntax of a SUMIF function is: =SUMIF(range, criterion, sum_range)
- The basic syntax is: =SUMIFS(sum_range, criteria_range1, criterion1, [criteria_range2, criterion2, ...])

COUNTIF to COUNTIFS
<img width="605" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/569652e4-7bc0-4c4d-a2c1-10e959058b0a"> <br> 
- The basic syntax for COUNTIF is: =COUNTIF(range, criterion)
- COUNTIFS has the same basic syntax as SUMIFS: =COUNTIFS(criteria_range1, criterion1, [criteria_range2, criterion2, ...])


**For more information** <br> 
SUMIFS and COUNTIFS are just two examples of functions with multiple conditions. They help demonstrate how multiple conditions can be built into the basic syntax of a function. But, there are other functions with multiple conditions that you can use in your data analysis. There are a lot of resources available online to help you get started with these other functions:

- [How to use the Excel IFS function](https://exceljet.net/excel-functions/excel-ifs-function): This resource includes an explanation and example of the IFS function in Excel. This is a great reference if you are interested in learning more about IFS. The example is a useful way to understand this function and how it can be used. 

- [VLOOKUP in Excel with multiple criteria](https://exceljet.net/formula/vlookup-with-multiple-criteria): Similar to the previous resource, this resource goes into more detail about how to use VLOOKUP with multiple criteria. Being able to apply VLOOKUP with multiple criteria will be a useful skill, so check out this resource for more guidance on how you can start using it on your own spreadsheet data.  

- [INDEX and MATCH in Excel with multiple criteria](https://exceljet.net/formula/index-and-match-with-multiple-criteria): This resource explains how to use the INDEX and MATCH functions with multiple criteria. It also includes an example which helps demonstrate how these functions work with multiple criteria and actual data. 

- [Using IF with AND, OR, and NOT functions in Excel](https://support.microsoft.com/en-us/office/using-if-with-and-or-and-not-functions-d895f58c-b36c-419e-b1f2-5c193a236d97): This resource combines IF with AND, OR, and NOT functions to create more complex functions. By combining these functions, you can perform your tasks more efficiently and cover more criteria at once.



### Hands-On Activity: Working with conditions










### Composite functions
Hi, again. Data analysts love discovering new ways to work on their analysis, especially when those new ways simplify their work. I know I'm a big fan of learning new tricks to complete tricky tasks. Instead of trying to find a new way to do something every time I do an analysis, I try to learn from other people by asking questions and getting help when I need it. The people I work with like to use the phrase, stealing with pride. All this means is that you should feel no shame for using a process in your analysis that you learned from someone or somewhere else. Fellow team members, message board posts, online searches, I've used all of these resources for ideas. With pride! Of course, I always cite my sources when I do. That's a super important step to remember. 

The SUMPRODUCT function is also one of those tricks that analysts come across either on their own or from another source. You can also think of it as a shortcut for doing more complex calculations. We'll show you how SUMPRODUCT works and when you might use it to make your work life simpler. 

<img width="511" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/47dac0d0-eb65-4740-81eb-9a99dff61f50"> <br>
SUMPRODUCT is a function that multiplies arrays and returns the sum of those products.  <br>
<img width="307" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/58779ff5-fbfe-412a-8cfb-95872b966bf6"> <br>
Here's what the SUMPRODUCT formula looks like; equal sign, the SUMPRODUCT followed by an open parenthesis and arrays being multiplied and then added together. Each array is separated by a comma. 

<img width="315" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a6c9b80f-1449-48ec-bec8-035cbd1e0232"> <br>
An array is kind of like a range in a spreadsheet. But keep in mind, an array is a collection of values in cells, not the cells themselves.

>> _To follow along using the same spreadsheet as the instructor, click the link below_ <br>
[Kitchen Supplies, Profit](https://docs.google.com/spreadsheets/d/1tew5mVmK-wkAxJVzS2nZul6IJvK4tdbDfm3IjJfVWsE/template/preview)


<img width="521" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/52d4ad73-1d82-470f-b10a-5d4fd12fe274"> <br>
 When added to a formula, the SUMPRODUCT function multiplies each of the values in two or more arrays together. 

<img width="436" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/030aeb64-9b13-4392-afdc-590d6aac5da0"> <br>
For example, each value in the array of cells B3 through B7 can be multiplied by its corresponding value in the array of cells C3 through C7. B3 times C3, B4 times C4, and so on. It will then return the sum of all of those multiplications. Let's check out an example using data from a kitchen supplies company. 

You might remember this example from our COUNTIF and SUMIF video.  <br>
<img width="439" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/acc46f20-9633-45d6-be09-4639547cc21e"> <br> 
We've been given some data about a product order, including the quantity of each product that was sold in the order and the unit price, which tells how much one of each product cost. 

Our job is to use the data in these two columns to find out the total revenue for this order. That's where SUMPRODUCT comes in. To find the total revenue, we need to do both addition and multiplication calculations. 

<img width="279" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0a4cdb00-f6b6-4804-b6de-fbfe13721992"> <br>
First off, we need to find the revenue that each item brought in separately. 

<img width="263" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/797ce962-e90e-403e-a18b-d9e779a36a9c"> <br>
If we did this without SUMPRODUCT, we'd have to multiply each quantity by its unit price: 50 times $1.25, 25 times $5, and so on. 

<img width="380" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ae55e100-ed50-4b5a-899b-9f88506cd819"> <br>
Then we'd have to add all of those revenue amounts together to get the total revenue. 

Fortunately, the SUMPRODUCT function does all of that for us. Let's add the label Total Revenue in cell G5 and then click G6 to input our formula. We'll then start our formula with an equal sign and the function followed by an open parenthesis. It's good to remind ourselves that the arrays we add to our formula should always be inside the parentheses.  <br>
<img width="1082" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2ae4051a-677c-4687-b25c-32cdce198ae4"> <br> 
<img width="171" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0afed7cd-9276-4da7-98e6-390b49ac23f2"> <br> 
Next, we'll select cells B3 through B7 for the first array followed by a comma. The comma acts as a separator between the two arrays and the formula. Then, we'll select cell C3 through C7 for the second array, followed by a closed parenthesis to complete our formula.

<img width="269" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f4b76264-3544-473a-b7f7-bd111560dd93">  <br>
<img width="113" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40480355-677e-4c24-b892-6808c845ecfb">  <br>
 We don't need to include the brackets in our actual formula. We included them in the syntax example to clearly define each array for you. Then we press Enter to get our total revenue. Since we're dealing with revenue, we'll format the number as currency. We've learned the total revenue is $655. But that's not the actual profit from the sales of these kitchen supplies because we haven't included the profit margin in our calculations. 

<img width="518" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e8153fb9-095f-4754-bae9-53580ec2cd89"> <br>
The profit margin is a percentage that indicates how many cents of profit have been generated for each dollar of sale. 

<img width="579" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f2e74c75-c798-418f-92cf-6427f166d893"> <br>
In our dataset, product # 789 has a profit margin of 20 percent, meaning each product sold earns a total profit of $0.20 for every dollar. And just like the calculation for revenue, we can save time finding profit margin by using the SUMPRODUCT function. There's only one difference between the formula for profit margin and revenue in this spreadsheet. But it's an important difference. 

<img width="1218" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bd61ef78-a624-4db1-9633-2753bfc7a334"> <br>
To start, in cell G7 we type the same first part of the formula. Then we include the two arrays in the same way as well. But instead of ending our formula, we add another comma followed by another array. This time, we'll select the cells with a profit margin, D3 through D7. 

<img width="103" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/25fc92e4-e338-43b1-8e62-751f135654ef"> <br>
We'll finish our formula, and our calculation is complete.

The SUMPRODUCT function saved us from having to multiply each individual revenue amount by each profit margin percentage, then add each profit margin amount together. Using SUMPRODUCT for calculations is a time-saver and helps you avoid making mistakes. Definitely a trick worth remembering, and there's more worth remembering about calculations coming up next.

<img width="908" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/11652d78-3f35-42a4-9502-3c5bdadfa9cb">



### Practice Quiz: data calculations
<img width="488" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9e09c992-c767-4c51-bd5a-a1505e974e06">

<img width="518" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2a86b972-a820-4c7f-95bf-c4d1ae90bf4f">

<img width="495" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/601c8fb9-f4dc-47b8-b393-78f7c4792aa8">

[Costmetics Inc](https://docs.google.com/spreadsheets/d/1-b93qBD7zoJHX6y3xC1MHbSO7LzreiKkV039BzxlZGk/edit?resourcekey=0-jRB0tRBWm7e6r_sZ--Zdzg#gid=0)



## Pivot...pivot...pivot...
### Start working with pivot tables
Hey, there. By now, we've learned a lot about functions and formulas. They are very helpful tools for your toolbox and great for finding shortcuts to complete calculations. But there's another tool out there that does some of the same things in a spreadsheet: the pivot table. 

<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d6d37a8-9372-42f5-b79b-83089af19647"> <br>
As a quick reminder, pivot tables let you view data in multiple ways to find insights and trends. We've talked before about how pivot tables help with cleaning and organizing your data including sorting and grouping data. But pivot tables can also help with calculations. For example, they're great for quickly calculating sums and averages. 

Let's revisit our movie data set to show you how pivot tables and calculations worked hand in hand. Earlier, we summarized and organized this data in pivot tables. We'll do that here too. But in this case, the organization is a bonus to using pivot tables for calculations. You can do these steps in Excel as well, though some of the steps might look different. If you're using Excel, you can check out the reading after this video for more details about pivot tables and Excel spreadsheets. 

>> Would you like to follow along with the instructor using the same spreadsheet? To use the template for the spreadsheet, click the link below <br> 
[Movie Data Starter Project](https://docs.google.com/spreadsheets/d/1FLaUmMn62YlHYihV6pK1DJqWcFYCnuoqoxFWmm_o5b0/template/preview)

<img width="534" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6b1efca5-5fec-4241-9f9e-2bb9d18e104e"> <br>
In this example, your manager ask you to find some trends to help them think through new movie ideas using revenue calculations. This spreadsheet has data about movies from several years ago. So it probably wouldn't be as useful right now. Still, the steps we take to analyze the data absolutely apply then and now. So let's get into it. 

> First, we need to find out how much revenue was generated each year.

> A pivot table is a good way to organize this. So we'll build a pivot table to show this. 

> In our pivot table, we can also find the average revenue per movie.  

> We can then check our findings for some possible trends. 

<img width="584" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/64a5e386-33af-4af1-995b-6e32798b7be0"> <br>
<img width="451" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba38fc31-0249-4227-aa57-a785a06378ce"> <br> 
We'll start by finding the revenue generated each year. This gives us the release date for each movie in column B and the box office revenue in column N. <br>
<img width="584" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5d32e7da-bdd2-4526-abb9-344f39a06ba0"> <br>
Instead of reorganizing the table by year and building a formula to calculate the revenue per year, we'll create a pivot table. 

>> The menu option has slightly changed. To insert a pivot table select Insert and Pivot Table.

<img width="586" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/51b3c315-6350-450a-8f9e-8b9ac6424a4f"> <br>
<img width="374" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8ca5ed24-ff00-4227-9800-cf9ab3aeeab5">

Well, at the pivot table in a new sheet keeping the data range of cell A1 to cell N509.


Adding a new sheet is especially helpful when working in a large dataset like this. It helps keep our calculations together in one place and separate from the rest of the data.  <br>
<img width="578" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/32d02db7-1224-403e-8e00-adb104f18c97"> <br>
We'll rename this sheet **revenue** to call out where our calculations are, both for ourselves and for anyone else on our team who might need our analysis.  <br>

<img width="268" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1282a571-6486-4746-a348-f0343b676d1f"> <br>
<img width="206" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/193ac06e-8ee6-4791-a02a-b7f9af1b377e"> <br>
Now we can build our pivot table, starting with the rows. We'll sort the rows by release date to find out the revenue for each year. You might notice this creates a row for every date on which one or more movies in this dataset was released. 

<img width="316" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ae7d9e4c-f58d-44fb-a9b3-d1275b6f5c4c"> <br>
<img width="387" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0c0c3d52-9b6b-47c5-b094-6182ff5e7785"> <br>
<img width="279" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ea99d92e-fc63-441e-a1af-07b2beee4d89"> <br>
Since we only need the years, we'll right-click in one of the cells in the release date column to create a pivot date group and group by year. Now we have rows, one for each year in which these movies were released. 

>> <img width="675" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2c5345de-1a03-4b98-ac1a-b905b30a5746">

<br> 

<img width="213" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9b7b63b2-7a50-4436-8f7f-c15c20f862e3"> <br>
Next, we want to work with the values. Well, at the box office revenue data here.  <br>
<img width="353" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1bcbcb12-2016-4410-90b9-42fa7eb3ee59"> <br>
This populates the columns next to the release dates with the total box office revenue and each year. <br>
<img width="230" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/34f4c375-3d74-4bc8-910f-9ca6d63d63b9"> <br>
These calculations are automatic because the pivot table is already set to summarize the data using the sum function. So no need to change this setting.

<img width="226" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4fde3ca2-c4b2-46a3-a9fc-a6e79d583307"> <br>
<img width="231" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bcdfdad1-36a9-4727-bcef-44f4a3ee7121"> <br>
 There are other functions and the summarized by menu though, such as min for the minimum amount of revenue each year and count for the number of movies that generated revenue in each year. 

>> <img width="911" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1416dafd-95e5-44cb-9ff1-2ec78b1b00ab">


Okay, let's check out what we've got here. <br>
<img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7e819c72-223a-4f67-875b-0ea902b5f12a"> <br>
<img width="394" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3410c1c4-1174-40a2-adfe-f5d320f50a6e"> <br>
This data shows that 2014 have the highest revenue, while 2016 have the lowest. 

This might be useful information, but finding the average revenue per movie would most likely be more useful since there was a different number of movies released each year. So we'll add another column for the average revenue earned by each year's movie.  <br>
<img width="562" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2cce7c32-49d3-4b58-b032-ad684668e831">  <br>
We can do this in the same pivot table. We'll add another value and change the function that we use to summarize from sum to average.

<img width="517" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8825a40f-4281-4402-a863-f1e4e637e3d9">  <br>
The average function gives us the average revenue per year for the movies in the dataset.  <br>
<img width="523" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/76852ad1-f768-4960-b90f-2eafd248c1e0">  <br>
We can see that the average revenue in 2015 was much lower than the other years. <br>
<br>
Since this data stands out so much, let's keep exploring to find out why. Taking your analysis to another level like this is a sign of a great analyst. When you're in your job, you want to answer the questions that your manager and stakeholders ask. But you also want to answer the ones that come up while you're doing your analysis. So let's try to figure this out. 


<img width="236" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/db232a8c-8832-4654-87d8-3efddb3cf67a">  <br>
First, we'll know how many movies from each year were included in the dataset, we'll add a new value and use the count function this time.  <br>
<img width="536" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/19d28fe3-c0d8-449f-83c7-56dfaea9cea1">  <br>
This shows us that there are more movies in the data set from 2015 than from any other year. But 2015 still has the second lowest total box office revenue.   <br>
This could mean a few things. It's likely that a lot of the movies from 2015 just didn't earn much revenue compared to the other years, which would bring down the overall average revenue. Even if the total revenue remained on par with the other years. 

We'll explore just this one possibility here. But you can always go further when you analyze data in your own job. It will depend on your objectives and the questions you need to answer. 

<img width="535" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/22537ef8-d2bb-4961-a1e6-073f30a784aa"> <br>
<img width="537" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/be6a2693-9204-44e9-885c-2f72e23f3155"> <br>
<img width="560" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ad3994f3-ea00-49af-aa2c-5a784c47de13"> <br>
For now let's copy and paste our pivot table so we can test our hypothesis.

<img width="587" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d6a5380c-47ba-41c0-9ec7-57b13ee5e75f"> <br>
<img width="458" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a2001be9-8944-44ca-8efb-52265f83acc1"> <br>
We'll rename the columns and our copy table to differentiate them from our original table. We'll name them based on the data we'll be looking at, which I'll explain in the next video.

Now our copied pivot table is ready for us to test our hypothesis. Next, we're going to use filters to find out how many movies earned less than $10 million revenue in 2015. Then we'll also create a calculated field to determine what percentage of the total movies from that year they represent. I'll be here when you're ready to learn more about pivot tables.



### Pivot tables continued
Welcome back. In the last video, we created a pivot table of movie data and revenue calculations to help our manager think through new movie ideas. We used our pivot table to make some initial observations about annual revenue. We also discovered that the average revenue for 2015 was lower than other years even though more movies were released that year. We hypothesized that this was because more movies that earn less than $10 million in revenue were released in 2015. To test this theory, we created a copy of our original pivot table. Now we are going to apply filters in calculated fields to explore the data more. Let's get started. 

<img width="582" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9d837bd4-07ab-43fc-b9a6-d93a96839d70"> <br>
<img width="564" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5cab4bd9-2f01-45ca-abec-bc9c8eb80b7d"> <br>
<img width="563" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/65c74b39-77f8-41d7-94e2-435c7c849412"> <br>
You all remember that the filter option lets us view only the values we need. We'll select a cell in our copied pivot table and add a filter to the box office revenue column. The filter will then be applied to the entire table. When we open the status menu, we can choose to filter the data to show specific values.

<img width="564" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/399d18c5-aa82-43ca-80ae-4cb23a08a4dd"> <br>
<img width="561" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f235d1ac-7825-41d4-9ee3-b436f9805ea1"> <br>
<img width="557" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3ce045fd-0e48-4038-aa8e-1c1cd14d973b"> <br>
But in our case, we want to filter by condition so we can figure out how many movies in each year earn less than $10 million. The condition we'll use in our filter is less than and our value will be $10 million which is why we renamed these columns earlier. We'll type our number in a dollar and cents format so the condition matches the data in our pivot table. This might not be necessary, but it prevents potential errors from happening. 

<img width="562" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f9415b7f-675b-4fcb-bd03-6296233b6486"> <br>
Now we know that 20 movies released in 2015 made less than $10 million. This seems like a high number compared to the other years. But keep in mind, there were more movies from our data set released in 2015. 

<br>

Before we move on, let's use a calculated field to verify our average because it was copied from another pivot table before we filtered it. That way we can check that it's correct. 

<img width="563" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0d5edb04-c1e4-4e71-8841-69ecf2c44dd0"> <br>
<img width="560" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/31fc628a-3a47-449d-8adb-831d31edbd1d"> <br>
<img width="559" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d84417c7-5dfd-4a4c-bde8-e729f0d94b91"> <br>
We'll create a customized column called a calculated field using our values menu.

<img width="498" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6edb12ee-8b8c-42de-829c-770eba8640ec"> <br>
 A calculated field is a new field within a pivot table that carries out certain calculations based on the values of other fields. You can do this in Excel too using field settings and the create formula menu. 

<img width="202" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d08c602c-5bae-4750-9f22-b4c06350b227"> <br>
<img width="196" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/39f7353b-32e2-4f1f-9f45-1ec764fe41fa"> <br>
For the formula in our calculated field, we'll use the sum function and divide the sum of the box office revenue data from our original table by the count of the same data. 

<img width="491" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/72b14ed4-d364-4926-a372-4363450eb710"> <br>
<img width="500" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0fb343d3-0d79-4dc2-9f7f-c5f526fb48ff"> <br>
Because we applied our filter to this pivot table earlier, this formula will only return the average revenue of movies under $10 million. That worked.

 We were able to check the accuracy of some of our data before analyzing it. Always a good thing. But it's still difficult to tell how much of an impact these lower earning movies had on the average revenue. 

<br>

Let's run a quick formula to find the percentage of movies for each year that earned less than $10 million. This will make it easier to compare from year to year. Instead of a calculated field, we'll add this as a formula in a new column, that way we can pull data from both of our pivot tables. 

<img width="373" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1a264b83-1550-4e36-9579-1e78df8aabbc"> <br>
We'll put a header for our table in cell G10 and name it percent of total movies. <br>
<img width="348" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/57183bff-8b4b-4f7d-b265-864a07f9eb97"> <br>
 Then we'll add our formula to the next cell in the column. Divide the number of movies in the copy table by the number of movies in the original table.  <br>
<img width="368" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0cbf1570-26bb-439f-850b-272b66fbfdcb"> <br>
Then we'll use the fill handle in the cell with a formula and drag it to apply the formula to the rest of the years.  <br>
<img width="384" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bf1e78f7-a8bc-4e42-b332-a0a4cab42b56"> <br>
Finally, we'll format these numbers as percentages. 

<img width="363" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c718d72b-54dc-4eff-8795-2304266e5fda"> <br>
Now our analysis shows that 16 percent of the movies released in 2015 earned less than $10 million of revenue. The other years are all close to 10 percent. This is one possible explanation for why the average revenue is comparatively low in 2015. <br>

<br>

In real life, we'd most likely need to take our analysis even further depending on our goals. But for now, we're all set. You've learned how you can use pivot tables to perform data calculations. It will take practice, but pivot tables are worth it because they do more than calculate. They organize and filter data too. 

<img width="149" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d86d2d07-2908-4f28-bb14-ea8fc9bdf1b1"> <br>
Together we've covered functions, formulas, and pivot tables. All great tools to use in analysis. With practice and experience, it will feel like you've used them forever. Just take your time getting to know how they work. Keep exploring these videos and the readings. Great work.


> <img width="897" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0282f928-a2fb-41a5-b2e6-f7afbad5c8cf">



### Elements of a pivot table
<img width="600" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/86b9917f-3d89-4e4a-81a9-6fe4dd311f88">

<img width="597" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f305b17d-5d3d-4bf7-957b-ae1df52e5f40"> <br> 
> [Working with pivot tables](https://www.coursera.org/learn/analyze-data/lecture/Jl8cZ/working-with-pivot-tables)

<img width="601" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a7b19993-5437-46d4-829a-8a33b4747e2f">


**Using pivot tables for analysis** <br>
<img width="605" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2a836f24-d969-404f-8778-213c247c1a73">

<img width="603" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1de2b571-20f7-489a-946a-3c43a709ebd3">



### Using pivot tables in analysis
<img width="602" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ffef5941-b089-4dcb-b13e-47bf6f5b62fa">

**Create your pivot table** <br>
<img width="601" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1bb92d1a-5640-4ce0-8a10-5f6bedb3e9e7">

<img width="595" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a5bb9727-111a-4804-9c67-75ec0dbd0fcf">

<img width="590" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b0fb4420-00d8-47d0-9485-dac7d3f0a637">


**Using your pivot table for analysis** <br> 

You can perform a wide range of analysis tasks with your pivot tables to quickly draw meaningful insights from your data, including performing calculations, sorting, and filtering your data. Below is a list of online resources that will help you learn about performing basic calculations in pivot tables as well as resources for learning about sorting and filtering data in your pivot tables

<br> 

**Perform calculations**
| Resource                                          | Description                                                                                                                                                   |
|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Calculate values in a pivot table (Microsoft Excel)](link) | Microsoft Support’s introduction to calculations in Excel pivot tables. This is a useful starting point if you are learning how to perform calculations with pivot tables specifically in Excel. |
| [Create and use pivot tables (Google Sheets)](link) | This guide is focused on using pivot tables in Google Sheets and it provides instructions for creating calculated fields. This is a quick how-to guide you can save and reference as a quick reminder on how to add calculated fields. |
| [Pivot table calculated field example](link) | This resource includes a detailed example of a pivot table being used for calculations. This step-by-step process demonstrates how calculated fields work and provides you with some idea of how they can be used for analysis. |
| [All about calculated field in pivot tables (Google Sheets)](link) | This is a comprehensive guide to calculated fields for Google Sheets. If you are working with Sheets and are interested in learning more about pivot tables, this is a great resource. |
| [Pivot table calculated fields: step-by-step tutorial](link) | This tutorial for creating your own calculated fields in pivot tables is a really useful resource to save and bookmark for when you start to apply calculated fields to your own spreadsheets. |
| [Pivot tables in Google Sheets](link) | This beginner’s guide covers the basics of pivot tables and calculated fields in Google Sheets and uses examples and how-to videos to help demonstrate these concepts. |



**Sort your date**
| Resource                                            | Description                                                                                                                                                                      |
|-----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Sort data in a pivot table or PivotChart (Microsoft Excel)](link) | Microsoft Support's how-to guide to sorting data in pivot tables. This is a useful reference if you are working with Excel and are interested in checking out how filtering will appear in Excel specifically. |
| [Customize a pivot table (Google Sheets)](link)     | This guide from Google Support focuses on sorting pivot tables in Google Sheets. This is a useful, quick reference if you are working on sorting data in Sheets and need a step-by-step guide. |
| [Pivot tables - Sorting data](link)                 | This tutorial for sorting data in pivot tables includes an example with real data that demonstrates how sorting in Excel pivot tables works. This example is a great way to experience the entire process from start to finish. |
| [How to sort pivot table columns](link)             | This detailed guide uses real data to demonstrate how the sorting process for Google Sheet pivot tables will work. This is a great resource if you need a slightly more detailed guide with screenshots of the actual Sheets environment. |
| [How to sort a pivot table by value](link)          | This source uses an example to explain sorting by value in pivot tables. It includes a video, which is a useful guide if you need a demonstration of the process. |
| [Pivot table ascending and descending order](link)  | This 1-minute beginner’s guide is a great way to brush up on sorting in pivot tables if you are interested in a quick refresher. |




**Filter your data**
| Resource                                            | Description                                                                                                                                                                                      |
|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Filter data in a pivot table (Microsoft Excel)](link) | This resource from the Microsoft Support page provides an explanation of filtering data in pivot tables in Excel. If you are working in Excel spreadsheets, this is a great resource to have bookmarked for quick reference. |
| [Customize a pivot table (Google Sheets)](link)     | This is the Google Support page on filtering pivot table data. This is a useful resource if you are working with pivot tables in Google Sheets and need a quick resource to review the process. |
| [How to filter Excel pivot table data](link)        | This how-to guide for filtering data in pivot tables demonstrates the filtering process in an Excel spreadsheet with data and includes tips and reminders for when you start using these tools on your own. |
| [Filter multiple values in pivot table](link)       | This guide includes details about how to filter for multiple values in Google Sheet pivot tables. This resource expands some of the functionality that you have already learned and sets you up to create more complex filters in Google Sheets. |



**Format your data**
| Resource                                                | Description                                                                                                                                                                                                                         |
|---------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Design the layout and format of a PivotTable (Microsoft Excel)](link) | This Microsoft Support article describes how to change the format of the PivotTable by applying a predefined style, banded rows, and conditional formatting.                                                                      |
| [Create and edit pivot tables (Google Sheets)](link)    | This Help Center article provides information about how to edit a pivot table to change its style, and group data.                                                                                                                 |


Pivot tables are a powerful tool that you can use to quickly perform calculations and gain meaningful insights into your data directly from the spreadsheet file you are working in! By using pivot table tools to calculate, sort, and filter your data, you can immediately make high-level observations about your data that you can share with stakeholders in reports. 

But, like most tools we have covered in this course, the best way to learn is to practice. This was just a small taste of what you can do with pivot tables, but the more you work with pivot tables, the more you will discover.  




### Hands-On Activity: Explore movie data with pivot tables










### Practice Quiz: using pivot tables
<img width="515" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/925a22ab-e6b8-444e-a65d-015650b90987">

<img width="518" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dcbf638a-1d4a-4f44-a39f-1a0e49fd44d5">

<img width="513" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2653d2e8-3bc7-4375-b8da-189a36b34015">
















## Learn more SQL calculations
### Queries and calculations
By now, you probably know that there's more than one way to do the daily task of a data analyst. Calculations are no exception. As we've shown in earlier videos, you can complete the same calculations in lots of different ways in spreadsheets. You can also complete them using SQL. 

In this video, we'll give you an overview of how SQL calculations compare to spreadsheet calculations. Let's look at the arithmetic operators that are used in both spreadsheets and SQL. 

<img width="515" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/844ba031-464a-46b8-a764-a80eaca7a34a"> <br>
An operator is a symbol that names the type of operation or calculation to be performed in a formula. 

<img width="186" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/86c813eb-6073-43bb-ad46-d669956e8587"> <br>
As you learned earlier, the four basic arithmetic operators in spreadsheet formulas are the plus sign for addition, the minus or hyphen for subtraction, the asterisk for multiplication, and the forward slash for division. These same operators calculate data in the same way when writing queries in SQL. The operators are embedded in the queries when pulling data from a database. Just like spreadsheet formulas, there's a few different ways to perform calculations using queries. 

Let's look at the syntax for one possible query.

<img width="419" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/33dc85b8-d9d4-4a4e-b0e0-4ec7665527ce"> <br>
 The syntax of a query is its structure. It should include all the specific details of the data you want to pull into a new table where those details should be placed. 

<img width="347" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/50367ced-ed9a-45ef-b4bd-b73363ff320e"> <br>
If you want to add values from two columns of a table, you start with the SELECT command, followed by the name of your first column, then the name of your second column. Then you'd add the names of both columns with a plus sign between them. After that, you'd type AS followed by the name you'd like to give the column with the added totals. Finally, you then complete your query by typing FROM and then the name of the table that you're pulling the data from. 

<img width="408" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cdb35273-f858-4fb9-8284-a971f6c2bb0f"> <br>
Running this query would get you a table showing the two columns whose values are being added together plus a new column showing the sums of those values. The operator in this query is a plus sign since values are being added. 

If you needed to subtract, multiply, or divide, you'd follow the same steps using the appropriate operators. If you need to use more than one arithmetic operator in a calculation, you'd use parentheses to control the order of the calculations. 

<img width="507" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/95b4210f-81ff-43fa-b706-386d423e011c"> <br>
If we included column C in our query, we could place parentheses around column A plus column B. We then add an asterisk if we're multiplying followed by column C. 

<img width="518" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/34e20368-a621-40e2-b8e0-a781e2af023e"> <br>
This query would return in a new column, the sum of the values in column A and B multiplied by the values in column C.

 Now, let's say you **only wanted the remainder from a division calculation**. Well, you need a different operator for this, the modulo operator. 

<img width="546" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4cf21fdc-b1da-4af5-93af-6fecdd9b76b3"> <br>
The modulo operator is represented by the percent symbol. This is an operator that returns the remainder when one number is divided by another. 


In a spreadsheet, you could complete the same calculation using the MOD function. This brings us to another similarity between calculations in spreadsheets and SQL. A lot of times, you can use functions instead of operators to complete calculations. <br>
<img width="377" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6bf70019-8c9c-4e8a-8bd5-797821064097"> <br>
For example, the SUM function can complete addition problems in spreadsheets and SQL. The AVERAGE function in a spreadsheet is the same as the AVG function in SQL. They both return the average value of a set of numbers. In SQL, these functions are considered aggregate functions because they perform a calculation on one or more values and return a single value. 

You'll learn more about how they're used with the GROUP BY command in a query soon. Those are the basics of SQL calculations. Knowing how to write a query for a calculation is a good first step. Stay with us, and you'll learn more about calculations in SQL. Bye for now.


> <img width="913" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a80c3ae0-aa2f-43da-9f9a-43115ee7340f">

> <img width="741" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/76050679-5e7b-41f5-a66d-fd6ed48ed75d">



### Optional: Upload the avocado dataset to BigQuery










### Embedding simple calculations in SQL
Hi again! Earlier, we showed you how to perform calculations in SQL. There are a few different ways, and embedding them in queries is a very useful one. When you include a calculation in a query with other commands, you can do more work faster. Here's a basic query syntax that we talked about: <br>

<img width="474" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/db43884b-a382-4657-b968-076fddbb61de"> <br>
```
SELECT column1, column2, (column1 / column2) AS new_column
FROM table_name;
```
we start with SELECT, and then the names of the columns we want to use in our calculations. Then we add in calculation details, including an operator like a forward slash for division. Next, we type AS, followed by the new column's name to label the column with the calculated values. Finally, we end our query with the FROM command and the name of the table that we're pulling data from.

<br>

Now, let's take it to the next level with some embedded calculations that uses syntax like this one. Even better, we'll do this with some data about avocados. Sorry, those of you aren't avocado lovers like me. Okay, Let's started. Feel free to continue watching to show you the steps using bigquery. If you're joining us, open up your tool of choice for using SQL. Be sure to look through the instructions and the reading right before this video to help you get started. Okay, data is already loaded so we can jump right in.


<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0b38481b-29cf-4d7d-bbe5-58a2a0797268"> <br>
Our goal is to find out the total number of bags of avocados on each date at each location using this data. There's already a column that shows us the total, but we want to make sure we understand how that total is calculated. 

We want to make sure that the total column is just small, large, and extra-large bags added together. So, we'll add the values in those three columns together in our query and then compare them to the total bags column in the dataset.

<img width="123" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/63e3fd47-bc1f-4fd6-b59d-a1bf99c82a3d"> <br>
Let's start with the SELECT command, where we pull certain columns from the table. After SELECT, we'll list the column names: Date, Region, Small_Bags, Large_Bags, XLarge_Bags, Total_Bags. We'll use underscores in column names to avoid potential issues with spaces.


<img width="483" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6a6a02eb-7659-429e-878b-f0b7e58c223c"> <br>
Underscores are the lines used to underline words and connect text characters. Using spaces can confuse certain servers and applications, so using underscores instead helps avoid potential issues while keeping the names readable.

<img width="372" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8e1ff07d-a61c-49bb-b3c7-a494b701d5ae"> <br>
Now, we'll add the calculation to the query using the names of the three columns with plus signs between them: Small_Bags + Large_Bags + XLarge_Bags. Since we want this calculation in a new column, we'll use the AS command to name the column Total_Bags_Calc. We've added the word "calc" so we can compare the columns. <br>
<img width="366" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/313582cb-461c-428d-a8ba-f8c5dad7da96">

Now, we'll finish our query with **FROM** and the name of the dataset and subset we're pulling from: avocado_data.avocado_prices.


>> <img width="926" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/133e4b29-4e24-410b-b94d-bccba3ff0a54"> <br>
**personal project name**.avocado_data.avocado_prices <br>
ref: ["Optional: uploading the avocado dataset to BigQuery."](https://www.coursera.org/teach/analyze-data/gawUVgp9EeuyHQ758rw-Yw/content/item/supplement/7Khvl)


<img width="600" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba3d5390-b4dc-4250-bb98-a57c07ae0ab3"> <br>
<img width="592" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/43c7c6ce-1f6e-401c-b70e-334dbca72e61">

Let's run the query. In the "total_bags_calc" column, the data shows the sum of each date for the number of small, large, and extra-large bags of avocados sold at each location. If we compare this to the "total_bags" column, we learn that the values are the same. This lets us know that the data we want to use is the right data. 

<br>

Now that we have verified the total number of bags, we can use those values in another query. We need to find what percent of the total number of bags were small bags. This information might help stakeholders make decisions on how to package avocados or which size bag to run a sale on. Our job is to get that information to the stakeholders, so we'll set up a new query.

<img width="311" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3936a582-b29b-4731-a66f-71b8aa7bb573"> <br>
For this new query, we'll select the date, region, total_bags, and small_bags columns. Next we'll set up a new column starting with our calculation. To find the percentage of small bags, we need to first divide the number of small bags by the number of total bags using a slash as the operator. We'll put this part of the calculation in parentheses, and then multiply the result by 100. We'll use the AS command to name this new column "small_bags_percent." <br>
We'll put this part of the calculation and parentheses to let the server know that this calculation should be performed first. Then we'll multiply this total by a 100 using an asterisk as our operator. Multiplying by 100 gives us a value that's a percentage instead of a decimal. Percentages usually make it easier for people to understand quickly when you share results with them. We'll use the AS command to name this new column Small_Bags_Percent. Then we'll add from and the name of the set we're pulling from(avocado_data.avocado_prices), and we'll run our query. 

<img width="514" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3c8703ed-379e-402f-87a9-5e933830ccd4"> <br>
Oops, we got an error in our results, it says that we can't divide by zero. Since we're finding percentages dividing by 0 won't work, this means that somewhere in the data set there's a total bags equal to zero. We'll have to fix this in our query. 

<img width="322" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/35d6028f-7f4d-4288-805b-3810f7859eac"> <br>
We can fix this using the WHERE command. WHERE lets us add a condition to our calculation. So after we type where, we'll type Total_Bags followed by a less than sign and then a greater than sign(<>). These symbols tell the server that the values were calculating should not be equal to the value we specify. In this case, that value is zero, so we'll add a zero to our query. 

<img width="472" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/07e3639f-e0e3-4368-8888-0c34adca1f1c"> <br>
Now, when we run the query you'll notice our new column shows the percent of small bags in the total bags count. 

<img width="381" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/714d5efb-6723-4a03-82fd-c811a1c0cecc"> <br>
We get the same results if we use an exclamation mark followed by an equal sign in place of the less than and greater than signs.  <br>
<img width="505" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0db2b5c1-6a7e-43d5-9874-ed489b4c8908"> <br>
Know that this is one way for doing it. But there are functions such as safe DIVIDE that also allow you to avoid this error.

 Those are just a couple of examples to get you started, but with SQL, you can complete just about any calculation you want during your analysis. Embedding the calculations in your queries will help you keep your analysis organized while getting your results. The calculation methods we showed you here are just the beginning so look for more coming up. See you soon!

> <img width="892" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/38ee9f85-37c3-4df5-a8c7-3aa88f84bee6">

> <img width="904" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cdd71f1b-785f-4321-b6c1-d178cdf588b5">



### Calculations with other statements
Hey, good to see you! As a data analyst, you'll find that your calculations come in all shapes and sizes. Earlier, we showed you how to do some of the more basic calculations in SQL. While basic calculations are great, sometimes you'll need to group data before completing calculations. 

<img width="133" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1bb5063d-b0cc-4a48-9421-764ba896e3d9"> <br>
The GROUP BY and ORDER BY commands help you do this.

<img width="113" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ad7470b3-d1bc-4de7-b08c-5d5ae14d87ab"> <br>
 These commands are usually paired with aggregate functions like SUM or COUNT. We'll show you how you can use these commands and functions to calculate and summarize data from groups of rows in a table.

Let's explore the GROUP BY command first. 

<img width="583" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a3e0af9d-05c2-4633-9b28-4ddc37f7806d"> <br>
GROUP BY is a command that groups rows that have the same values from a table into summary rows.  <br>
<img width="144" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8dc77abe-6004-45ef-b29e-8c18e78a7a7e"> <br>
The GROUP BY command is used with SELECT statements, and a basic SELECT FROM or SELECT FROM WHERE query group comes at the end of the query.

Alright, let's try using GROUP BY. We'll work with a database with data from a bike-sharing system. We want to find out how many rides people took on these bikes per year. 

>> <img width="932" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/32402fee-a255-4612-82b6-9065f3884cea">

<img width="635" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/151f1cf6-0292-43d3-b206-33254b283178"> <br>
This data has several columns, but for this task, we only need the start time column. Since this dataset is not organized by date and the start time column isn't organized by year, we'll need to include steps in our code to organize it. We also want the total number of rides each year, so we'll need to include a calculation in our query for this. Depending on the questions we've been tasked with answering, this might be the first step of many in our analysis.

<img width="203" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b8f96956-3558-44f8-aae9-c6e223fa9b04"> <br>
We'll start our query with the SELECT command. We'll then add EXTRACT to our query. 

<img width="505" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a7635cce-3df6-444b-b0e7-3b2ad184df5d"> <br>
The EXTRACT command lets us pull one part of a given date to use. We'll extract the year from the start time column. 


<img width="368" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/79731fdc-d0ac-4ddb-ac90-b53ab435cece">

To do this, we'll add an open parenthesis followed by YEAR, which lets the server know the part of the date we need. Then, we'll add the FROM command and start time so we can get the year from all of the start times in that column. We'll close the parentheses and then use AS and the word "year" to name the column we're creating.

On the next line of our query, we'll use the aggregate function COUNT, followed by an asterisk in parentheses. This will count the bike rides in the start time column, using the asterisk to make sure that all the start times are counted in the data. Then, we'll name our column "number_of_rides" with underscores between each word. Instead of spaces, we'll add FROM and the database we're pulling from. In this case, that's **bigquery-public-data.new_york_city.citibike_trips**.

And here's our GROUP BY command. We'll use this to group the data by year. So, type GROUP BY followed by year. We can further organize our results by using the ORDER BY command. Adding this after GROUP BY orders the results. We'll add year to order the data by year. It's good to know that by default, ORDER BY sorts data in ascending order. 

<img width="325" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/88086c2f-548a-4345-8752-add274c434dc"> <br>
Now we can run our query to get the results. The years are ordered starting with 2013 and ending with 2016. 

<img width="352" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b0c3f5dd-ae47-4c96-ac00-53947f9fa797">  <br>
<img width="330" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f013f603-fb86-40f2-a031-a90784ecba6d">

If we want to change this to descending order, we can add the keyword DESC to the end of the query and run it again.

But whichever order you use, the GROUP BY and ORDER BY commands are great for helping us complete and organize a calculation for our analysis. This is one way to include calculations when aggregating data, and it's just one of many ways that SQL helps keep your analysis running smoothly and moving forward. There's still more to come on calculations and SQL.

 Coming up, we'll learn more about data validation. See you soon!

> <img width="925" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7ec38ee5-51f7-499f-ad1d-fd5bebb3b816">

> <img width="903" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b06cb08d-fbf3-4067-bf43-150a5d51cd3e">




### Hands-On Activity: Calculations in SQL













### Calculations and queries (Discussion Prompt)













### Practice Quiz: SQL calculations
<img width="644" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/06662e9a-a497-4c3f-8982-aeea32d0cb04"> 

<img width="643" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bf4b2a35-58ae-471e-bda5-b5cc7892869c">



## The data-validation process
### Check and recheck
Hi, again. Earlier, we covered data validation, a spreadsheet function that adds drop-down lists to cells. Using data validation lets you control what can and can't be entered into your worksheet. One of its uses is protecting structured data and formulas in your spreadsheets.  

<img width="580" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f0f56691-22f7-4dc4-b770-357899e6ef5d"> <br>
But as useful as it is, the data validation function is just one part of a larger data validation process. This process involves checking and rechecking the quality of your data so that it is complete, accurate, secure, and consistent. 

While the data validation process is a form of data cleaning, you should use it throughout your analysis. If this all sounds familiar to you, that's good. Ensuring you have good data is super important. And in my opinion, it's kind of fun because you can pair your knowledge of the business with your technical skills. This will help you understand your data, check that it's clean, and make sure you're aligning with your business objectives. In other words, it's what you do to make sure your data makes sense.

Keep in mind, you'll build your business knowledge with time and experience. And here's a pro tip. Asking as many questions as possible whenever you need to will make this much easier. 

<img width="644" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1081a3f0-47ad-46c4-bc69-372b9e8386fb"> <br>
Okay, let's say we're analyzing some data for a furniture retailer. We want to check that the values in the purchase price column are always equal to the number of items sold times the product price.

<img width="499" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3c1c620e-39d0-4a6a-81cc-eb33f65ff8c1"> <br>
<img width="508" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b15909d4-f7b7-4e6d-b5d1-f2034a73b7c3"> <br>
<img width="525" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cf081d19-3a36-46b9-bb45-ba4afed3dcb1"> <br>
 So we'll add a formula in a new column to recalculate the purchase prices using a multiplication formula.

<img width="532" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d3a86f3b-6696-4963-8014-a86028fe71a5">

Now, comparing the totals, there's at least one value that doesn't match the value in the purchase price column. We need to find an answer to help us move forward with our analysis.

By doing some research and asking questions, we find that there's a discount of 30% when customers buy five or more of certain items. If we hadn't run this check, we could have missed this completely.

You've learned that as an analyst, calculations are a big part of your job. So it's important that whenever you do calculations, you always check to make sure you've done them in the right way. Sometimes you'll run data validation checks that are common-sense checks. 

<img width="631" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b9d883f3-e46c-4ee7-baf1-cf89f36d6946"> <br>
For example, let's say you're working on an analysis to figure out the effectiveness of in-store promotions for a business that's only open on weekdays.

You check to make sure that there's no sales data for Saturday and Sundays. If your data does show sales on weekends, it might not be a problem with the data itself. It might not even be a problem at all. There might be a good reason. Maybe your business hosts special events on Saturdays and Sundays. Then you would have sales for those weekends. You still might want to leave out the weekend sales in your analysis if your objective is only to look at the weekdays. 

 But doing this data validation might save you from miscalculations and other errors in your analysis. You should always do data validation no matter what analysis tool you're using.


<img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/27e8db29-9f65-4faa-991f-9f323840c079"> <br>
 In an earlier video, we used SQL to analyze some data about avocados. One of the queries was a check to make sure the data showing the total number of bags was the sum of small, large, and extra-large bags.

<img width="623" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/263c027c-a6ec-4e04-a7cb-4c8bc8b2c445"> <br>
 By running this query, we were able to determine that the total number column was accurate. We compared our two columns briefly in that video. 

<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/26c2eeea-746d-4402-90f0-79c242f2afe6"> <br>
But to be absolutely sure that there's no issues with the data values in those columns, we could have also run another query. 

<br>

<img width="241" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c7bdd485-8337-4591-bceb-9a2466fed8fa"> <br>
In this query, we would select all using the asterisk, and FROM the avocado prices data set. <br>
In our WHERE clause, we'd also type out where our calculated total does not equal the total bags column. If no values are returned, we can be sure that the values in the Total Bags column are accurate. 

>> <img width="444" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e8e50bf9-325e-4e80-8268-214c41157753"> <br>
Total_Bags != Total_Bags_Calc

And that led us to continue our analysis.

<br>

<img width="384" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5924e004-93d5-4612-8bec-731d0e262fae"> <br>
<img width="520" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7e48c956-2559-40e7-96df-4805474fe4f3"> <br>
But when we tried to find what percent of the total number of bags was small, we ran into a small problem. We received an error message about dividing by zero. We fixed that error by adjusting our query. If we had linked that query to a presentation that went to our stakeholders, they'd show us the divide by zero error instead of the figures we wanted. 

By building in these types of checks as part of your data validation process, you can avoid errors in your analysis and complete your business objectives to make everyone happy. And trust me. It's a great feeling when you do. And another great feeling is knowing that you've made it through another video and learned something new. And we have more where that came from coming soon. See you.

> <img width="890" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4de31c32-8a95-427b-93a3-9e415a059390">


SELECT Date, Region, Total_Bags, Small_Bags, (Small_Bags / Total_Bags) * 100 AS Small_Bags_Percent
FROM avocado_data.avocado_prices


### Types of data validation
<img width="607" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7972f5b4-cda1-4697-b47b-ae188cf22e9e">

<img width="619" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d86fd60b-19ff-4615-a12b-17bbf29c3204">

<img width="606" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/07136365-a1c6-45af-91b7-649c36be1e1c">

=> Data type / Data range / Data contraints / Data consistencty / Data structure / Code validation



### Hands-On Activity: From spreadsheets to BigQuery











### Data Validation
<img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0cb0540a-3dcd-4de3-8cff-56d432fe73a7">

<img width="571" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5c3183f5-5c69-4635-a53c-8ad967af7399"> <br>
- Validating a data type means checking that the data matches the data type defined for the field.
- In this example, Ivan needs to validate that the type of data is correctly defined for the field.

<img width="570" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5f7f32fc-b2d4-40f1-b0dd-42902dc32642"> <br>
- Validating a data range means checking that the data falls within an acceptable range of values defined for the field.
- In this example, Ivan needs to validate that data falls within an acceptable range of values defined for the field

<img width="570" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6dd1d74f-d01c-4ef3-81de-e507de80bef0"> <br>
- Validating data constraints means checking that data meets certain conditions or criteria, such as type of characters.
- In this example, Ivan needs to validate that data meets certain conditions or criteria, such as type of characters.

<img width="568" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8da618cc-2904-4afb-8908-761f00f228ca"> <br>
- Validating data consistency means checking that the data makes sense in the context of other related data.
- In this example, Ivan needs to validate the consistency of data relative to other similar data.


<img width="573" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/818803c0-348b-4683-ad33-563e095837b3"> <br>
- Validating data structure means checking that the data follows or conforms to a set structure, such as MP3 files or HTML code.
- In this example, Ivan needs to validate data is properly structured to ensure files show up correctly when queried.

<img width="571" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d68393f5-497a-49c8-9193-5321d0c17d06"> <br>
- Code validation means checking that the application code systematically performs any of the previously mentioned validations during user data input.
- Ivan needs to validate that code within the system performs previously mentioned validations during user data input.

<img width="410" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3664480a-df82-4760-83a6-69f92b2a89dd">



### Learning Log: Finish your data analysis checklist
<img width="614" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/276ad977-d48b-4213-b07b-621693fdeb25">

**Complete your checklist** <br>
<img width="606" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c1650ab1-e0cd-418d-8cc9-17496f2ed6c2">


Process Phase <br> 
Step X: Cleaning data <br> 
- Is each variable one column?
- Is each observation one row?

**Break down every phase of the data analysis process** <br> 
- What are the high-level steps you need to take? How can the phases of analysis help you organize the whole process?
- What specific details are necessary to complete these high-level steps?
- How can you simplify each step as you go? Are there any shortcuts that can help you?
- Are there any steps you might be most at risk of forgetting? If so, how can your checklist remind you to complete these steps?


**Access your learning log** <br> 
[Finish your data analysis checklist](https://docs.google.com/document/d/1Z_LnzbETTc3UtpR1V2qDp7IX8Se1cY4w3gAinH_x9mU/template/preview)


**Reflection** <br>
<img width="599" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5c5a1b59-0299-4556-ac56-dd5c626ca8a2">
- Review your checklist and compare it to the tasks and activities related to this course. How is your checklist similar to or different from the organization of the course? 
- How does creating a checklist help you develop your data analysis skills? 
- How will your checklist help you analyze your own data? 
- What else could you use your checklist for?



### Practice Quiz: data validation
<img width="639" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/81fac2c9-c536-4da5-afaa-c91c5821530d">

<img width="641" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5e45bbfb-1628-44ac-bbae-3a9c762f7f96">



## Using SQL with temporary tables
### Temporary tables
Hello again! Know if you're like me, you always have sticky notes available nearby to write a reminder or figure out a quick math problem. Sticky notes are useful and important, but they're also disposable since you usually only need them for a short time before you recycle them. Data analysts have their own version of sticky notes when they're working in SQL; they're called temporary tables, and we're here to find out what they're all about.

<img width="507" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba9a9e94-6409-4fdb-b8d1-e0fe9a590a51"> <br>
A temporary table is a database table that is created and exists temporarily on a database server. <br>
Temp tables, as we call them, store subsets of data from standard data tables for a certain period, and then they're automatically deleted when you end your SQL database session. Since temp tables aren't stored permanently, they're useful when you only need a table for a short time to complete analysis tasks like calculations.

<img width="634" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9d3a172b-f233-40c8-a75b-eb7115878f59"> <br>
For example, you might have a lot of tables you're performing calculations on at the same time.  <br>
<img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1eb750f6-4e0d-49af-9420-3bd21c274a9f"> <br>
<img width="281" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b4edaa7b-b7cc-4d5e-a976-d0ee9b9c1372"> <br>
<img width="269" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9db722f7-2fde-4d07-8e7c-633b3dab49b7"> <br>
If you have a query that needs to join, seven or eight of them, you could join the two or three tables having the fewest number of rows and store their output in a temp table. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/47a71f9e-4af9-47a1-b84f-2a90714f390b"> <br>
You could then join this temp table to one of the other bigger tables.

<br>

 Another example is when you have lots of different databases you're running queries on; you can run these initial queries in each separate database and then use a temp table to collect the results of all these queries. The final report query would then run on the temporary table. You might not be able to make use of this reporting structure without temporary tables.

They're also useful if you've got a large number of records in a table, and you need to work with a small subset of those records repeatedly to complete some calculations or other analysis. So, instead of filtering the data over and over to return the subset, you can filter the data once and store it in a temporary table. Then you can run your queries using the temporary table you've created.


<img width="646" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4d79fe6e-f7af-4f36-b003-f218f6aa59f1"> <br>
<img width="643" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/af25347f-8230-47d2-9787-4eee320bec7d"> <br>
Imagine that you've been asked to analyze data about the bike-sharing system we looked at earlier. You only need to analyze the data for bike trips that were over 60 minutes or longer, but you have several questions to answer about the specific data. Using a temporary table will let you run several queries about this data without having to keep filtering it.


> <img width="868" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0c1296b0-f6a6-407c-93a6-441d64c0795e">


There are different ways to create temporary tables in SQL depending on the relational database management system you're using. We'll explore some of these options soon. For this scenario, we'll use BigQuery. We'll apply a WITH clause to our query. 

<img width="577" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1a2a0073-a0e6-49fe-b9d3-d8941157ce53"> <br>
The WITH clause is a type of temporary table that you can query from multiple times. The WITH clause approximates a temporary table. Basically, this means, it creates something that does the same thing as a temporary table, even if it doesn't add a table to the database you're working in for others to see, you can still see your results, and anyone who needs to review your work can see the code that led to your results.


Let's get this query started. 

<img width="326" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eb3d2fc0-fd6c-4144-bfbc-05759e63c7fa"> <br>
> We'll start this query with the WITH command. We'll then name our temp table "trips_over_one_hour." 

> Then we'll use the SELECT FROM WHERE structure for a subquery. We'll type SELECT followed by an asterisk. The asterisk means you're selecting all the columns in the table. 

> Now we'll type the FROM command and name the database that we're pulling from: `bigquery-public-data.new_york_citibike_trips`. 

> Next, we'll add a WHERE clause with the condition that the length of the bike trips we need in our temp table are greater than or equal to 60 minutes. In the query, it goes like this: `trip_duration >= 60`. Finally, we'll add a close parentheses on a new line to end our subquery, and that sets up our temporary table.


Now we can run queries that will only return results for trips that lasted 60 minutes or longer. Let's try one. Since we're working in our version of a temp table, we don't need to open a new query. Instead, we'll label our queries before we add our code to describe what we're doing. 


<img width="331" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5a95a762-af7a-4986-8909-d8672dee6362"> <br>
For this query, we'll type two hashtags. This tells the server that this is a description and not part of the code. Next, we'll add the query description: "How many trips are 60 plus minutes long?". Then we'll add our query: SELECT, then on a new line, COUNT with an asterisk in parentheses and AS followed by CNT to name the column with our count. Next, we'll add FROM and the name we're using for our version of a temporary table: "trips_over_one_hour."

<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fc043e66-0bbf-46d0-8392-7008da467a3d"> <br>
When we run our query, the results show the total number of bike trips from the dataset that lasted 60 minutes or longer. We can keep running queries on this temp table over and over as long as we're looking to analyze bike trips that were 60 minutes and over. 

<img width="568" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0c8b4aec-9522-4f43-9957-0094a231e07a"> <br>
If you need to end your session and start a new runtime later, most servers store the code used in temp tables; you'll just need to recreate the table by running the code.

When you use temporary tables, you make your own work more efficient. Naming and using temp tables can help you deal with a lot of data in a more streamlined way. So you don't get lost repeating query after query with the same code that you could just include in a temp table. And here's another bonus to using temp tables: they can help your fellow team members too. With temp tables, your code is usually less complicated and easier to read and understand, which your team will appreciate. Once you start to explore temporary tables on your own, you might not be able to stop. Don't say I didn't warn you. 

Coming up, we'll explore even more things you can do with temp tables. See you soon!



### Hands-On Activity: Create temporary tables















### Multiple tables variations
Hello there. Earlier we introduced you to temporary tables. They're a great resource to use during your analysis because they help you keep your SQL code organized and efficient. You learned how to use a WITH clause to create a type of temporary table. 

Now, we'll get into some other ways you can create temp tables along with the pros and cons they present. That's one of the great things about data analytics. There's almost always more than one way to get your analysis done. 

The SELECT INTO statement is a good example of how to get a temp table done. This statement copies data from one table into a new table but it doesn't add the new table to the database. It's useful if you want to make a copy of a table with a specific condition, like a query with a WHERE clause. 

<img width="486" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dd4bd778-cf07-4b3a-ac1b-e294977051f3"> <br>
So far, we've been using BigQuery to show you how SQL works. But BigQuery doesn't currently recognize the SELECT INTO command.  <br>
<img width="308" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/21eeeee9-f25c-40b0-84c7-cd09ae8b38aa"> <br>
Instead, here's an example of how a SELECT INTO statement might look in another RDBMS. In the statement, a new table named Africa Sales is created using the data from the global sales database about the African region. 

Using SELECT INTO is a good practice when you want to keep the database uncluttered and you don't need other people using the table. Now, if lots of people will be using the same table, then the CREATE TABLE statement might be the better option. This statement does add the table into the database.

<img width="360" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/50dc405c-1194-48ad-915f-5b1ae18069e0"> <br>
 If everyone needs access to the Africa Sales table, your query would start with CREATE TABLE, followed by the same SELECT-FROM-WHERE query as in the SELECT INTO statement. 

In most relational database management systems or RDBMSs, you can add metadata to describe the data that's contained in the table you've created. This can help make the table easier to understand for anyone using it. 

<img width="167" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cef0c9eb-337f-41d4-958c-844a125a542e"> <br>
The CREATE TABLE statement is also useful for tables that are more complex. 
For example, if the code's difficult to replicate, then making a temp table in this way means it'll be safe for you to access later. 

<img width="540" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a902415d-e730-4329-ae1f-b52550e65e8c"> <br>
The way you create a temporary table using the WITH clause or a SELECT INTO or CREATE TABLE statement is usually up to you and your needs. The more you work in SQL, the more you might have preferences as well, especially since there's more than one way to create temporary tables. 

<img width="538" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/37e83d6d-13b5-42d4-9d74-32be3bdf8aeb"> <br>
You may also find that you're working in an RDBMS that uses a different syntax. For example, you might need to use a CREATE TEMP TABLE statement instead of CREATE TABLE. Here's some good news. The syntax that you need for each unique RDBMS is usually pretty easy to find with a quick online search. 

But no matter how or where you create temporary tables, there isn't much downside to them. It's good to note though that sometimes building a temp table can interrupt your workflow. Again, that will depend on your objectives and your preferences. You can repeat your code over and over instead of making a temp table but that usually leaves your queries less readable and more vulnerable to typos.

 As you continue exploring the world of data analytics, you'll find that temporary tables are just one of the many resources you'll be able to use. The more you use them, the easier it'll be to navigate that world.

> <img width="788" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/91f8ba13-28b4-4937-998a-185350dc4f7e">



### Working with temporary tables
**Temporary tables** are exactly what they sound like—temporary tables in a SQL database that aren’t stored permanently. In this reading, you will learn the methods to create temporary tables using SQL commands. You will also learn a few best practices to follow when working with temporary tables. 

**A quick refresher on what you have already learned about temporary tables** <br>
- They are automatically deleted from the database when you end your SQL session.
- They can be used as a holding area for storing values if you are making a series of calculations. This is sometimes referred to as **pre-processing** of the data.
- They can collect the results of multiple, separate queries. This is sometimes referred to as data **staging**. Staging is useful if you need to perform a query on the collected data or merge the collected data.
- They can store a filtered subset of the database. You don’t need to select and filter the data each time you work with it. In addition, using fewer SQL commands helps to keep your data clean.

It is important to point out that each database has its own unique set of commands to create and manage temporary tables. We have been working with BigQuery, so we will focus on the commands that work well in that environment. The rest of this reading will go over the ways to create temporary tables, primarily in BigQuery.

<img width="391" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/73c04f1d-ac7a-4989-8418-1b6dc2c5df09">

**Temporary table creation in BigQuery** <br>
<img width="591" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/db4bf4cc-f0d4-46cd-825d-54d2404a6b01">


**Temporary table creation in other databases (not supported in BigQuery)** <br>
<img width="581" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2e0483f8-40f7-485f-957d-11b439a510b9">


**User-managed temporary table creation** <br>
<img width="591" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c7a1badd-dc02-47c5-800d-ff4b364948b1">


**Best practices when working with temporary tables** <br>
- **Global vs. local temporary tables**: Global temporary tables are made available to all database users and are deleted when all connections that use them have closed. Local temporary tables are made available only to the user whose query or connection established the temporary table. You will most likely be working with local temporary tables. If you have created a local temporary table and are the only person using it, you can drop the temporary table after you are done using it.

- **Dropping temporary tables after use**: Dropping a temporary table is a little different from deleting a temporary table. Dropping a temporary table not only removes the information contained in the rows of the table, but removes the table variable definitions (columns) themselves. Deleting a temporary table removes the rows of the table but leaves the table definition and columns ready to be used again. Although local temporary tables are dropped after you end your SQL session, it may not happen immediately. If a lot of processing is happening in the database, dropping your temporary tables after using them is a good practice to keep the database running smoothly. 

**For more information** <br>
- [BigQuery Documentation for Temporary Tables](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#temporary_tables): Documentation has the syntax to create temporary tables in BigQuery

- [How to use temporary tables via WITH in Google BigQuery](https://www.pascallandau.com/bigquery-snippets/use-temporary-tables-with-named-subquery/?utm_source=blog&utm_medium=rss&utm_campaign=development-feed): Article describes how to use WITH 

- [Introduction to Temporary Tables in SQL Server](https://codingsight.com/introduction-to-temporary-tables-in-sql-server/): Article describes how to use SELECT INTO and CREATE TABLE 

- [SQL Server Temporary Tables](https://www.sqlservertutorial.net/sql-server-basics/sql-server-temporary-tables/): Article describes temporary table creation and removal

- [Choosing Between Table Variables and Temporary Tables](https://www.red-gate.com/hub/product-learning/sql-prompt/choosing-table-variables-temporary-tables): Article describes the differences between passing variables in SQL statements vs. using temporary tables



### Your intermediate guide to SQL
As you get more comfortable with SQL, you'll be able to take on even more advanced queries. 

This in-depth guide will give you a more detailed introduction to some of the SQL functions you have already learned, and give you some new tools to work with. Be sure to keep it handy as you progress in your SQL learning journey:

[Your-Intermediate-Guide-to-SQL.pdf](https://d3c33hcgiwev3.cloudfront.net/BsaAoIwwQLKGgKCMMOCyFw_d522c0a682164c5dbaa4e2b507f01df1_Your-Intermediate-Guide-to-SQL.pdf?Expires=1702339200&Signature=JIrbanma6UIs4HbhmFsEKDcFgVDcCANHbFfYDzBPhzVpjhOAYZRMuCabPj1CFr~ScS-VTS32IyTevX2bc4XuQ9wqhjZ~SoVQNIUPMNGM--ifMxayRuG8AnK8v1fcvR9AWT~XZLppZlM~iI6Hi6iYUVW~dGLLFB8PPQEpPyf9J9o_&Key-Pair-Id=APKAJLTNE6QMUY6HBC5A)



### Using Connected Sheets with BigQuery
In this reading, you will learn about Connected Sheets, a tool that allows data professionals to use basic spreadsheet functions to analyze large datasets housed in BigQuery. With Connected Sheets users don’t need to know SQL. Instead, anyone, not just data professionals,  can generate insights with basic spreadsheet operations such as formulas, charts, and pivot tables.

<img width="621" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0217ea5f-68f3-434a-b8d4-e93e54f18972">

<br>

**Why would a data analytics professional use Connected Sheets?** <br>
As a data analytics professional, Connected Sheets can help with several tasks, such as: <br>
- Collaborating with partners, analysts, or other stakeholders in a familiar spreadsheet interface;
- Ensuring a single source of truth for data analysis without additional .csv exports; 
- Defining variables so that all users are working with the same data; 
- Sharing insights with your team in a secure environment; and
- Streamlining your reporting and dashboard workflows. <br>
Many teams and industries benefit from Connected Sheets such as finance, marketing, and operations teams. 

A few example use cases of Connected Sheets include: <br>
- **Business planning**: A user can build and prepare datasets, and then find insights from the data. For example, a data analyst can analyze sales data to determine which products sell better in different locations.
- **Customer service**: A user can find out which stores have the most complaints per 10,000 customers.
- **Sales**: A user can create internal finance and sales reports. After completing, they can share revenue reports with sales reps.
- **Logistics, fulfillment, and delivery**: A user can run real-time inventory management and intelligent analytics tools.

<br>

**Connected Sheets benefits**

**Collaborate with teammates and stakeholders** <br>
Since Connects Sheets lives in Google Workspace, you can easily collaborate with other teammates and stakeholders in your company. If you’d like to limit access, you also control permissions for who can view, edit, or share the data. 

**Do more with familiar tools** <br>
With Connected Sheets, you can access billions of rows of BigQuery data directly in Sheets. This direct access makes it easier for all employees to track, forecast, and analyze their data to get to better decisions faster. 

**Easily visualize data** <br>
You can unlock insights from your BigQuery datasets using features you’re already familiar with in Sheets, such as pivot tables, charts, and formulas. These features help visualize large datasets more easily than using a more advanced language such as SQL. However, if you know SQL, you may prefer to use it in certain situations.

**Up to date data** <br>
With Connected Sheets, data professionals can ensure they are making decisions based on a single source of truth by setting up automatic refreshes of BigQuery data in Sheets. 

**Less data integrity and security risk** <br>
While users can access big data with Connected Sheets, they won’t be able to accidentally manipulate or jeopardize the integrity of the data. There’s less security risk because data isn’t stored on individual workstations, it’s stored in the cloud. 

<br> 

**Connected Sheets shortcomings**

**Limited free pricing tier** <br>
A shortcoming of Connected Sheets is that for the free pricing tier, users only receive 1 terabyte (TB) of processed query data each month. To process more data, you will need to move to a paid tier.

**Data must be housed in BigQuery** <br>
Another shortcoming is that you will need access to your data set in BigQuery. Without access to BigQuery, you won’t be able to analyze data in Connected Sheets.

**Query will fail with large results** <br>
A third shortcoming is that the Connected Sheets query will fail if the results are too large. Your query will fail if your pivot table has a significant amount of results, which could be anywhere from 30,000 to 50,000. To reduce your results, you can use filters or limit the number of rows per breakout.

<br>

**Key takeaways** <br>
Connected Sheets provides a tremendous opportunity to analyze large data sets without specialized skills like SQL. Use familiar spreadsheet skills such as pivot tables, charts, and formulas to analyze the data. For junior data analysts in particular, Connected Sheets can help them perform key tasks within BigQuery and increase their marketable skills. 

**Resources for more information** <br>
- [Get started with BigQuery data in Google Sheets](https://support.google.com/docs/answer/9702507)
- [Insights at scale with Google Sheets](https://www.youtube.com/watch?v=jMKxhOJogEE)
- [Connected Sheets product announcement](https://workspace.google.com/blog/product-announcements/connected-sheets-is-generally-available)



### Practice Quiz: using SQL with temporary tables
<img width="648" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1c9c20a0-8b9d-4e40-a588-dd2d89a55d41">

<img width="643" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6356940d-40e9-464c-9e5b-0de65772aaef">



## Module 4 challenge





***


[ Course 5 Module 4 Glossary ]()







