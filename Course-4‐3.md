# Google Data Analytics Professional
# [Process Data from Dirty to Clean](https://www.coursera.org/learn/process-data/home/module/1)

# WEEK3 - Cleaning data with SQL
Knowing a variety of ways to clean data can make an analyst’s job much easier. In this part of the course, you’ll check out how to clean your data using SQL. You’ll explore queries and functions that you can use in SQL to clean and transform your data to get it ready for analysis.
## Learning Objectives
* Describe how SQL can be used to clean large datasets
* Compare spreadsheet data-cleaning functions to those associated with SQL in databases
* Develop basic SQL queries for use with databases
* Apply basic SQL functions for use in cleaning string variables in a database
* Apply basic SQL functions for transforming data variables 

## Using SQL to clean data
### Using SQL to clean data
Welcome back and great job on that last weekly challenge. Now that we know the difference between cleaning dirty data and some general data cleaning techniques, let's focus on data cleaning using SQL. 

<img width="419" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4d47fd81-8c72-47b8-a11e-8ccde4028284"> <br>
Coming up we'll learn about the different data cleaning functions in spreadsheets and SQL and how SQL can be used to clean large data sets. I'll also show you how to develop some basic search queries for databases and how to apply basic SQL functions for transforming data and cleaning strings. Cleaning your data is the last step in the data analysis process before you can move on to the actual analysis, and SQL has a lot of great tools that can help you do that.

But before we start cleaning databases, we'll take a closer look at SQL and when to use it. I'll see you there.


### Sally: For the love of SQL
Advertising agencies get money from their clients to advertise their brand. These agencies use our products, use certain Google platforms, advertising platforms, and I help them with how to best use those platforms, different strategies they can use to be best in class. A lot of the folks at the advertising agencies have reports that they have to send out to their clients. These reports take a lot of time to create and visualize, and so what I do is I help the practitioners and the analytics teams use a particular product that enables them to create those reports much faster and much easier. <br>
If you're going to start off as a data analyst, it opens tons of doors because everybody is tracking data, is using data, needs to use data, regardless of industry. Anywhere from health care, to advertising, to e-commerce, to entertainment, anything and everything, everybody uses data, so everybody needs you as a data analyst. <br>
<img width="405" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7ffe9e00-dabb-494e-9221-76beb8d854cf"> <br>
SQL makes our lives easier when we're analyzing lots of different data. It's only somewhat recently that the SQL programs that we use now can give us instant results for analyzing millions or billions of data. Years ago, maybe about five years ago or so, even though we could still analyze those millions of rows, we would end up having to wait fifteen minutes, thirty minutes for the queries to run. But now it's instantaneous, and so that's really exciting, and we can do so much more with that power. SQL has helped a lot in my career because it's one of those fundamental things you have to know as a data analyst. Back in the day, not everyone knew SQL, so knowing SQL was definitely a competitive advantage. Nowadays, I would say more people, maybe most people know it. <br>
<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e2f3d7bc-bf6c-4bd0-a4c3-5588d24ee26f"> <br>
It's a core skill and highly sought after by everybody. So, knowing SQL, becoming a data analyst makes you quite popular from recruiters, so I think that's really fun. I taught myself SQL, so my knowledge about SQL is something I hold near and dear, close to my heart since it's something that almost I've made for myself, and I feel so much satisfaction from it. So that's why I really like SQL. One of the fun things about SQL and another reason why I really enjoy using it is because when you type something in that query, and you just hit Control, Shift, Enter, or once you've run the query, you get the results almost instantly, depending on the platform you use. But it's fascinating to see if you think conceptually how much analysis the computer is doing for you based on that little bit of command code or a little bit of code you wrote, and it's just so powerful if you think about what's happening behind the scenes. So I think that's fun to look at. <br>
We live in a world of big data, and it keeps getting bigger. The computing power is also increasing exponentially. With all the data that we can track, the more and more we can track that data, the more and more we need data analysts. Our career prospects are basically skyrocketing. I'm Sally, I'm a measurement and analytical lead at Google.


### Understanding SQL capabilities
Hello, again. So before we go over all the ways data analysts use SQL to clean data, I want to formally introduce you to SQL. We've talked about SQL a lot already. You've seen some databases and some basic functions in SQL, and you've even seen how SQL can be used to process data. <br>

<img width="46" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8c433a83-ee5e-4548-8c91-f6071cda6dcb"> <br>
<img width="157" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dcc2ee8f-64c0-47f9-be44-4a982300cbcf"> <br>
But now let's actually define SQL. SQL is a structured query language that analysts use to work with databases. Data analysts usually use SQL to deal with large datasets because it can handle huge amounts of data. And I mean trillions of rows. That's a lot of rows to wrap your head around. So let me give you an idea about how much data that really is.

<img width="322" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8ef6eacf-a05a-4bef-bebe-0f5c0969b4ce"> <img width="314" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8385546c-d405-445e-91bc-1a9f91e50734"> <br>
 Imagine a data set that contains the names of all 8 billion people in the world. It would take the average person 101 years to read all 8 billion names. SQL can process this in seconds. Personally, I think that's pretty cool. Other tools like spreadsheets might take a really long time to process that much data, which is one of the main reasons data analysts choose to use SQL, when dealing with big datasets. Let me give you a short history on SQL. Development on SQL actually began in the early 70s.

<img width="407" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f41f3378-4d5b-4887-bc4d-6b2801ea5f03"> <br>
In 1970, Edgar F.Codd developed the theory about relational databases. You might remember learning about relational databases a while back. This is a database that contains a series of tables that can be connected to form relationships. <br>
<img width="84" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/590c5385-6ba8-4f87-a11f-3bdc52a32726"> <br>
At the time IBM was using a relational database management system called System R. Well, IBM computer scientists were trying to figure out a way to manipulate and retrieve data from IBM System R. <br>
<img width="79" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/45b19881-7ffc-45ef-8e1a-c8e44f6aa211"> <br>
Their first query language was hard to use. So they quickly moved on to the next version, SQL. <br>
In 1979, after extensive testing SQL, now just spelled S-Q-L, was released publicly. By 1986, SQL had become the standard language for relational database communication, and it still is. This is another reason why data analysts choose SQL. It's a well-known standard within the community. <br>

The first time I used SQL to pull data from a real database was for my first job as a data analyst. I didn't have any background knowledge about SQL before that. I only found out about it because it was a requirement for that job. The recruiter for that position gave me a week to learn it. So I went online and researched it and ended up teaching myself SQL. They actually gave me a written test as part of the job application process. I had to write SQL queries and functions on a whiteboard. But I've been using SQL ever since. And I really like it. And just like I learned SQL on my own, I wanted to remind you that you can figure things out yourself too. There are tons of great online resources for learning. So don't let one job requirement stand in your way without doing some research first. <br>

Now that we know a little more about why analysts choose to work with SQL when they're handling a lot of data and a little bit about the history of SQL, we'll move on and learn some practical applications for it. Coming up next, we'll check out some of the tools we learned in spreadsheets and figure out if any of those apply to working in SQL. Spoiler alert, they do. See you soon. <br>

<img width="817" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0ac111ea-e9bc-4181-a13f-fcd892e97229">


### Using SQL as a junior data analyst
<img width="543" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bd8c36f1-15f4-4819-94a0-0d5c5dd6041b">

**The business task and context** <br>
<img width="541" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/af76b131-6ad7-4556-ab9d-aa94ac2148ea">

**Spreadsheets functions and formulas or SQL queries?** <br>
<img width="545" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/85d31896-7758-49fc-9c34-b3c8060346e9">

Spreadsheets and SQL both have their advantages and disadvantages:

| **Features of Spreadsheets**               | **Features of SQL Databases**               |
|--------------------------------------------|---------------------------------------------|
| Smaller data sets                          | Larger datasets                             |
| Enter data manually                        | Access tables across a database             |
| Create graphs and visualizations in the same program | Prepare data for further analysis in another software |
| Built-in spell check and other useful functions | Fast and powerful functionality             |
| Best when working solo on a project        | Great for collaborative work and tracking queries run by all users |

When it comes down to it, where the data lives will decide which tool you use. If you are working with data that is already in a spreadsheet, that is most likely where you will perform your analysis. And if you are working with data stored in a database, SQL will be the best tool for you to use for your analysis. You will learn more about SQL coming up, so that you will be ready to tackle any business problem with the best tool possible. 


### Spreadsheets versus SQL
Hey there. So far we've learned about both spreadsheets and SQL. While there's lots of differences between spreadsheets and SQL, you'll find some similarities too. Let's check out what spreadsheets and SQL have in common and how they're different. 

Spreadsheets and SQL actually have a lot in common. 
<img width="419" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f78f0d18-ce53-4f6a-b63a-2f27af0b83bd">
Specifically, there's tools you can use in both spreadsheets and SQL to achieve similar results. We've already learned about some tools for cleaning data in spreadsheets, which means you already know some tools that you can use in SQL. For example, you can still perform arithmetic, use formulas and join data when you're using SQL, so we'll build on the skills we've learned in spreadsheets and use them to do even more complex work in SQL. 

Here's an example of what I mean by more complex work. If we were working with health data for a hospital, we'd need to be able to access and process a lot of data. We might need demographic data, like patients' names, birthdays, and addresses, information about their insurance or past visits, public health data or even user-generated data to add to their patient records. 
<img width="370" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7228b7ba-76bf-4fa0-9e68-59ccf3104c70">
All of this data is being stored in different places, maybe even in different formats, and each location might have millions of rows and hundreds of related tables. This is way too much data to input manually, even for just one hospital. That's where SQL comes in handy. Instead of having to look at each individual data source and record it in our spreadsheet, we can use SQL to pull all this information from different locations in our database. 

Now, let's say we want to find something specific in all this data, like how many patients with a certain diagnosis came in today. 

In a spreadsheet, we can use the COUNTIF function to find that out, 
<img width="157" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c7689148-5518-4db8-a067-b0488dd2e5f4">
or we can combine the COUNT and WHERE queries in SQL to find out how many rows match our search criteria. This will give us similar results but works with a much larger and more complex set of data. 

Next, let's talk about how spreadsheets and SQL are different. First, it's important to understand that spreadsheets and SQL are different things. 
> <img width="449" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b0ebc500-f7cf-453a-8eb1-772559826d34">

> Spreadsheets are generated with a program like Excel or Google Sheets. These programs are designed to execute certain built-in functions. / SQL on the other hand is a language that can be used to interact with database programs, like Oracle MySQL or Microsoft SQL Server. 
The differences between the two are mostly in how they're used. If a data analyst was given data in the form of a spreadsheet they'll probably do their data cleaning and analysis within that spreadsheet, but if they're working with a large data set with more than a million rows or multiple files within a database, it's easier, faster and more repeatable to use SQL. 

> SQL can access and use a lot more data because it can pull information from different sources in the database automatically, unlike spreadsheets which only have access to the data you input. This also means that data is stored in multiple places. 

> A data analyst might use spreadsheets stored locally on their hard drive or their personal cloud when they're working alone, but if they're on a larger team with multiple analysts who need to access and use data stored across a database, SQL might be a more useful tool. 

> Because of these differences, spreadsheets and SQL are used for different things. As you already know, spreadsheets are good for smaller data sets and when you're working independently. 

> Plus, spreadsheets have built-in functionalities, like spell check that can be really handy. SQL is great for working with larger data sets, even trillions of rows of data. Because SQL has been the standard language for communicating with databases for so long, it can be adapted and used for multiple database programs. SQL also records changes in queries, which makes it easy to track changes across your team if you're working collaboratively. 

Next, we'll learn more queries and functions in SQL that will give you some new tools to work with. You might even learn how to use spreadsheet tools in brand new ways. See you next time.

<img width="857" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b153ca54-d78b-45ea-8ced-34a86a901e3f"> <br> 
<img width="860" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cefbf330-b6c2-4875-8462-dcfb21f99cd8">


### SQL dialects and their uses
<img width="550" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1f078bb-20ae-4404-8969-d1dae13a737b">

**More information** <br>
You may not need to know every SQL dialect, but it is useful to know that these different dialects exist. If you are interested in learning more about SQL dialects and when they are used, you can check out these resources for more information: <br>
- LearnSQL’s blog, [What Is a SQL Dialect, and Which One Should You Learn?](https://learnsql.com/blog/what-sql-dialect-to-learn/)

- Software Testing Help’s article, [Differences Between SQL Vs MySQL vs SQL Server](https://www.softwaretestinghelp.com/sql-vs-mysql-vs-sql-server/)

- Datacamp’s blog, [SQL Server, PostgreSQL, MySQL... what's the difference? Where do I start?](https://www.datacamp.com/community/blog/sql-differences) <br>
Note that there is an error in this blog article. The comparison table incorrectly states that SQlite uses subqueries instead of window functions. Refer to the [SQLite Window Functions](https://sqlite.org/windowfunctions.html) documentation for proper clarification.

- SQL Tutorial’s tutorial, [What is SQL](https://www.sqltutorial.org/what-is-sql/)


### Hands-On Activity: Processing time with SQL
<img width="555" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0a8b8a55-f4ac-4a7d-bd33-26e89dc82b47"> <br>

<img width="547" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b08df0ab-743d-4375-9a67-7980c529d9a6">

<img width="558" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fad9ac26-ecd5-4bb4-b209-c72f0365488f">

<img width="546" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1301edaa-ff73-49de-b987-651bea898d2c">

<img width="543" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/07c8ed3a-23e9-40c7-8725-5697b912e168">


### Practice Quiz: SQL
<img width="487" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/54ee7840-fc9e-4199-8777-862c02d5830f">

<img width="522" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1a1cc9c4-d4b2-410d-b150-efbda66887cc">


## Learn basic SQL queries
### Optional: Upload the customer dataset to BigQuery
<img width="456" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/42816965-3ce6-42a6-b61a-3d7798d46d21">
> [Using BigQuery](https://www.coursera.org/learn/data-preparation/supplement/DYOQK/using-bigquery) -> Course3 Module3, Working with large datasets in SQL, Using BigQuery

<img width="471" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/470dd365-5690-41ec-a114-e33a8db46126">

<img width="474" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f02b6233-a4b8-45d0-ac42-87908ace5719">


### Widely used SQL queries
 Hey, welcome back! So far we've learned that SQL has some of the same tools as spreadsheets, but on a much larger scale. Here, we'll learn some of the most widely used SQL queries that you can start using for your own data cleaning and eventual analysis. Let's get started. 

We've talked about queries as requests you put into the database to ask it to do things for you. Queries are a big part of using SQL. It's a structured query language, after all. Queries can help you do a lot of things, but there are some common ones that data analysts use all the time. So let's start there. 

<img width="75" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/14d6fc14-9f81-42d3-beb8-82fa4b717d17">
First, I'll show you how to use the SELECT query. I've called this one out before but now I'll add some new things for us to try out. 
<img width="587" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c2e16534-ea26-46a0-b3e3-99611ace296e">
Right now the table viewer is blank because we haven't pulled anything from the database yet. 

For this example, the store we're working with, is hosting a giveaway for customer's in certain cities. 
<img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0130d5b6-b969-4a53-810a-751d526c6891">
We have a database containing customer information that we can use to narrow down which customers are eligible for the giveaway. So let's do that now. 

<img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6bd9d7c5-db73-459f-81ac-eef5289f5aaf">
We can use SELECT to specify exactly what data we want to interact with in a table, and if we combine SELECT with FROM we can pull data from any table in this database as long as they know what the columns and rows are named. 

<img width="591" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d04ce09e-0ded-4eb4-88c8-bec9d7ffcb2f">
We might want to pull the data about customer names and cities from one of the tables. To do that we can input SELECT name, comma city, FROM customer underscore data, customer underscore address to get this information from the customer underscore address table which lives in the customer underscore data data set.

> If you are following along with your own BigQuery dataset, you may have noticed there is some information missing before the customer_data.customer_address query line in the video. You can find the full Table ID in the top line of the DETAILS tab. <br>
Anytime an uploaded local dataset name is typed in the FROM section of a BigQuery query, the dataset and data table file path name will always be preceded by the project name. Here is a template of the file path structure: <br>
personal project name.customer_data.customer_address <br>
Where, your personally customized project name will be inserted before the dataset name. If you don't insert your personal project name, it may cause an error to occur in your query. <br>
Keep this technique in mind for future lessons anytime you are typing a local file path name in the FROM section of a query.

<img width="283" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cf7515de-10ac-4b23-9ba7-7238a17ac5c5">
 So SELECT and FROM help specify what data we want to extract from the database and use.

> <img width="404" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5b15ea24-081e-4e6d-babd-29cb633f9238">

 We can also insert new data into a database or update existing data. For example, maybe we have a new customer that we want to insert into this table. 
<img width="103" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/657492ea-84cc-4817-a5b4-0fb5319affdd">
We can use the insert into the query to put that information in.
> <img width="884" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7051f4c4-0ef7-4924-97bd-953709ecc68b"> <br>
To set up a free trial account, follow the [step-by-step instructions](https://scribehow.com/shared/2e98bf922-42d6-48c2-998f-6057389d0ccb) referenced in the [Using BigQuery](https://www.coursera.org/learn/data-preparation/supplement/DYOQK/using-bigquery) reading.

<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/264324eb-7a3d-4d99-8bcf-1793b6bf86f6">
So let's start with where we're trying to insert this data: the customer underscore address table. We also want to specify which columns were adding this data too, by typing their names in the parentheses. 
<img width="398" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/11831eec-44f1-4798-8d2b-d1da73deb3dd">
That way the SQL can tell the database exactly where we're inputting new information. 
<img width="513" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5039e4a9-8352-4226-a432-01bd218b2a9b">
Then we'll tell it what values we're putting in.

<img width="508" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/abca567c-630b-4203-bd4c-454c4834f6aa">
Run the query and just like that it added it to our table for us. 

Now, let's say we just need to change the address of a customer. Well, we can tell the database to update it for us. 
<img width="511" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b7cfc6ea-faeb-4622-9082-f5f2da57881a">
To do that we need to tell it we're trying to update the customer underscore address table. Then we need to let it know what value we're trying to change. But we also need to tell it where we're making that change specifically so that it doesn't change every address in the table. 
<img width="505" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9b4f6d20-4117-459a-a6cc-d0ac2ac91a51"> 
There, now this one customer's address has been updated. 

> <img width="939" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3154ce42-488c-4dd9-b3bc-a8251eaa4a07">

<img width="172" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bfc02ec6-7db8-4373-8024-e1482ec6644e">
If we want to create a new table for this database, we can use the create table if not exists statement. Keep in mind just running a SQL query doesn't actually create a table for the data we extract, it just stores it in our local memory. To save it will need to download it as a spreadsheet or say the results into a new table. 

As a data analyst, there are a few situations where you might need to do just that. It really depends on what kind of data you're pulling and how often. If you're only using a total number of customers, you probably don't need a CSV file or new table in your database. 
If you're using the total number of customers per day to do something like track a weekend promotion in a store, you might download that data as a CSV file so you can visualize it in a spreadsheet, but if you're being asked to pull this trend on a regular basis, you can create a table that will automatically refresh with the query you've written. That way, you can directly download the results whenever you need them for a report. 

<img width="176" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/55e22865-23a2-4b91-8495-21ea1ad71a79">
Another good thing to keep in mind, if you're creating lots of tables within a database you'll want to use the drop table if exists statement to clean up after yourself, it's good housekeeping. 

You probably won't be deleting existing tables very often. After all, that's the company's data, and you don't want to delete important data from their database. But you can make sure you're cleaning up the tables you've personally made so that there aren't old or unused tables with redundant information cluttering the database. There, now you've seen some of the most widely used SQL queries in action. There are definitely more query keywords for you to learn and unique combinations that will help you work within databases, but this is a great place to start. 

Coming up we'll learn even more about queries and Sequel and how to use them to clean our data see you next time.











### Evan: Having fun with SQL












### Cleaning string variables using SQL














### Hands-On Activity: Clean data using SQL








### Practice Quiz: SQL queries









## Transforming data
### Optional: Upload the store transactions dataset to BigQuery









### Advanced data-cleaning functions, part 1











### Advanced data-cleaning functions, part 2













### Debugging SQL code













### Data cleaning with SQL












### Self-Reflection: Challenges with SQL













## Module 3 challenge
















***



[Course 4 Module 3 Glossary]()























