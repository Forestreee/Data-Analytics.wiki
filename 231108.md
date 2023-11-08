# Google Data Analytics Professional
# [Foundations: Data, Data, Everywhere](https://www.coursera.org/learn/foundations-data?specialization=google-data-analytics)

# WEEK4 - Set up your toolbox
As you're learning, spreadsheets, query languages, and data visualization tools are all a big part of a data analyst’s job. In this part of the course, you’ll learn more about the basic concepts involved and explore some examples of how these tools work.

## Learning Objectives
* Describe spreadsheets, query languages, and data visualization tools, giving specific examples
* Demonstrate an understanding of the uses, basic features, and functions of a spreadsheet
* Explain the basic concepts involved in the use of SQL including specific examples of queries
* Identify the basic concepts involved in data visualization, giving specific examples

## Mastering spreadsheet basics
### Columns and rows and cells
> Speaking of keeping things in order, columns are organized vertically in a spreadsheet and are ordered by letter. And the rows are organized horizontally and are ordered by number. So when you talk about a specific cell, you name it by combining the column letter and the row number where the cell is located. For example, in this spreadsheet, the word row is in cell D3. 

<img width="1027" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/76c8994b-bb4b-447b-b460-762ad9a98800">

> Don't worry if your name doesn't fit in the cell, you can always make columns wider if you need to. All you have to do is click and drag the right edge of the column until your name fits. Or you can use the text wrapping feature, which will set cells to automatically change their height to allow the text in the cell to fit. To use this feature, select the cells, columns, or rows with text, then use the format menu to look at the text wrapping options. It is automatically set to allow the text to overflow out of the cell. The clip option will cut off the text in the cell so only the text that fits is visible.

We've added data. Now let's label it
This is important for organization. Adding labels to the top of the columns will make it easier to reference and find data later on when you're doing analysis. These column labels are usually called attributes. 

- Attribute: a characteristic or quality of data used to label a column in a table. 
> attributes are referred to as column names, column labels, headers, or the header row. 

<img width="321" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/253f9d32-fe94-4505-ac05-aecab4fc77cc">

***

Now we have three rows of data.
In a dataset, a row is also called an observation.
- Observation: All of the attributes for something contained in a row of a data table
 
<img width="325" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9fafcb7d-5038-4fdb-8077-d1dcc3274694">

In this case, row 3 is an observation of Willa Stein because we see all of her attributes in this row. 

So now we know spreadsheets let you do lots of things with data. You can store and organize data like we've done in this spreadsheet. But you can go even further and recognize existing data too. Here, I'll show you how. Let's say we want to organize our data by how many siblings each person has. There's a simple way to do that. 

<img width="330" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c87b2b43-c28c-4bf9-9957-e8d547d43f6f">

First, we'll need to select all of our columns with data so that all of it is reorganized together. Then we can go to our data menu. Here we have some options. Let's select sort range. This will let us choose how to organize the column. 

<img width="466" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e49a98f0-0f5e-403f-9674-7e93254a3bd8"> 

Next, we'll choose A to Z, which will organize our numbers in order from smallest to largest. Now, we want to watch out for header row, which is the word siblings, the attribute for this column. 

<img width="279" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8e461593-b236-4212-92ea-93f8bc7095e8">

We'll check this box. This makes sure the word siblings stays in place. Now we're ready to sort. Voila, we just reorganized our data by sorting it from the smallest number to the largest. 

As we go further, you discover lots of other ways to work with data in a spreadsheet, including functions and formulas. Let's finish with a quick example of a formula. You can think of formulas as one way of manipulating data in a spreadsheet. Formulas are like a calculator, but more powerful. 

- Formula: A set of instructions that performs a specific action using the data in a spreadsheet

<img width="428" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/343e805e-83a6-4ac8-b983-66d025168f40">
<img width="428" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bc8108da-c230-41eb-9adf-b59a5a8ab35a">

To do this, the formula uses cell references for the values it's calculating. Let me show you. Here we go. We'll click in the next cell in the siblings column. Then we'll type an equal sign. All formulas begin with this symbol. Next, we'll type in the cells we want to add together. In this case, we'll type in C2 plus C3 plus C4. 

## [Generating a chart from a spreadsheet](https://docs.google.com/spreadsheets/d/1iVmLwzSqX0KJZb_00bdKlKmanghvr8l4QkOywdEYPDc/edit#gid=307720553)
(click above pdf)
To make your chart descriptive, you used the Chart Editor' menu and updated the chart title. Going forward, if you continue to collect data, you can use this spreadsheet to do so! The spreadsheet is a natural choice for storing your data, and practice with professional tools will help you develop your skills and continue to refine your data analyst’s toolkit.

my answer: I guess spreadsheet not only helps in a way to clean up the messy data and organize in cells, it also gives charts to visualize them to see it more effectively. The reason I could make this chart by certain cells of the row and columns were because they could be ranged from each numbers and orders of cell, such as A1:A13, B1: B9.
> A spreadsheet helps you structure data in rows and columns, prepare data for analysis, and create custom data visualizations. To better analyze your data, you clean up your chart to make it more visually appealing and to clarify what data means by making your chart more descriptive. To do that, it’s important to add chart titles and axis titles. Ultimately, this is an essential skill to master because clear, descriptive data visualizations help data analysts be great storytellers.

## More spreadsheet resources
[Google Sheets Training and Help](https://support.google.com/a/users/answer/9282959?visit_id=637361702049227170-1815413770&rd=1)

[Google Sheets Cheat Sheet](https://support.google.com/a/users/answer/9300022)

[Microsoft Excel for Windows Training](https://support.microsoft.com/en-us/office/excel-for-windows-training-9bc05390-e94c-46af-a5b3-d7c22f6990bb)

## Structured Query Language(SQL)
SQL
> 
- Store
- Organize
- Analyze

Examples include: MySQL, PostgreSQL, Microsoft SQL Server

But here's the thing, no matter which database you use, SQL basically works for the same in each. 
<img width="361" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/38ad855f-9147-4b1c-895e-620f34f43f33">

For example, in SQL, queries are universal. We've talked about queries before, but it never hurts to have a refresher. A query is a request for data or information from a database. 

- Query: A request for data or information from a database

<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/344da49d-db14-4051-863a-4b678afa924d">

(The database shown is BigQuery, which is covered in Course 3 of this certificate.)

Let's get started. We'll open our database and see how SQL can communicate with it to do some simple data task. First, let's select our dataset. We'll use an asterisk to select all of the data from the table. With that simple query, the database calls up the table we need.

<img width="547" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d4abead3-8f2d-4f19-bd4a-1c42a45dcd61">

<img width="544" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d873cc15-c8c4-4221-bf74-ab8371a7d018">

Magic. Let's add Where to our query to show how that changes what data we get. You can see the data now only shows, movies that are in the action genre. That's it, a basic query in SQL. 

> A data analyst uses a SQL query to retrieve information from a database. They add a WHERE statement to __filter__ the data based on certain conditions.

### [SQL Guide: Getting started](https://www.coursera.org/learn/foundations-data/supplement/simon/sql-guide-getting-started)
<img width="542" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/55cdfaef-1fa4-4442-8905-25421ade453b">
<img width="529" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9a8f0e44-2fc7-4179-8f3e-1416436bab0e">
<img width="544" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/737a76a6-d6ff-4237-9c7d-624322da060f">
<img width="542" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5667a28f-9960-49f7-9bf7-69be18afcd64">
<img width="542" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e01d2cad-e7c1-4bd3-b951-389c071d7c1f">
<img width="543" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6d80664b-0b03-4fd2-a75d-121fc3dbc4ff">

**Key takeaway**
The most important thing to remember is how to use SELECT, FROM, and WHERE in a query. Queries with multiple fields will become simpler after you practice writing your own SQL queries later in the program.

### [Endless SQL possibilites](https://www.coursera.org/learn/foundations-data/supplement/hCQCE/endless-sql-possibilities)
(click above reading link on coursera)

<img width="531" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3de7fac0-eab8-4e1d-91b0-18667358132f">

<img width="517" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e94350f7-8b05-4616-994c-f93fc35c8336">

<img width="542" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6c3a40c8-e3ed-4cb3-8544-cecf7bd91cee">

<img width="543" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/38ecc9a9-06f1-4560-b6f8-1678d217fdbc">

<img width="546" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d3061f4-0a2f-4f97-948d-ba50222512fb">

<img width="548" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4f134521-16b8-4382-bcc5-f0fb8fd0e6fe">

<img width="547" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6e5ad9cd-15c1-4a68-8cb5-d1e835244034">

With quick access to this kind of data using SQL, you can provide your manager with tons of different insights about employee data, including whether employee salaries across the business are equitable. Fortunately, the query shows only an additional two employees might need a salary adjustment and you share the results with your manager. 

Pulling the data, analyzing it, and implementing a solution might ultimately help improve employee satisfaction and loyalty. That makes SQL a pretty powerful tool. 


Resources to learn more
- [W3Schools SQL Tutorial](https://www.w3schools.com/sql/default.asp): If you would like to explore a detailed tutorial of SQL, this is the perfect place to start. This tutorial includes interactive examples you can edit, test, and recreate. Use it as a reference or complete the whole tutorial to practice using SQL. Click the green Start learning SQL now button or the Next button to begin the tutorial.
- [SQL Cheat Sheet](https://www.sqltutorial.org/sql-cheat-sheet/): For more advanced learners, go through this handy 3-page resource to gain an overview of additional SQL functions and formulas. By the time you are finished looking through the cheat sheet, you will know a lot more about the various SQL techniques and will be prepared to use it for business analysis and other tasks.

## Becoming a data viz whiz
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c24b6fcf-95c7-4755-b573-2a7fc5bae65a">

<img width="568" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2314a193-f50c-4840-8930-be7dd847ec60">

Crimean War in the 1850s, thousands of soldiers were dying every day, Nightingale wanted to find a way to reduce the number of deaths. After examining the data, she found that the majority of soldiers were dying from preventable conditions. To convince hospital administrators that they needed to focus on these conditions, she created a chart showing the number of deaths over several months. The much larger blue sections in the visualization represent the preventable deaths. Her work directly led to major changes in patient care. She did all of this over 150 years ago without a computer. One of the main reasons Nightingale created this visualization was to make the data easier to digest for her audience. She felt she'd be more successful convincing the stakeholders using visuals instead of just words and numbers. She was right, tables filled with data, while necessary for analysis, just aren't able to show trends and patterns as quickly and clearly as visualizations can. I ...