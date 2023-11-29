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
<img width="456" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/42816965-3ce6-42a6-b61a-3d7798d46d21"> <br>
> [Using BigQuery](https://www.coursera.org/learn/data-preparation/supplement/DYOQK/using-bigquery) <br>
 -> Course3 Module3, Working with large datasets in SQL, Using BigQuery

<img width="471" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/470dd365-5690-41ec-a114-e33a8db46126"> <br>

<img width="474" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f02b6233-a4b8-45d0-ac42-87908ace5719"> <br>


### Widely used SQL queries
 Hey, welcome back! So far we've learned that SQL has some of the same tools as spreadsheets, but on a much larger scale. Here, we'll learn some of the most widely used SQL queries that you can start using for your own data cleaning and eventual analysis. Let's get started. 

We've talked about queries as requests you put into the database to ask it to do things for you. Queries are a big part of using SQL. It's a structured query language, after all. Queries can help you do a lot of things, but there are some common ones that data analysts use all the time. So let's start there. 

<img width="75" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/14d6fc14-9f81-42d3-beb8-82fa4b717d17"> <br>
First, I'll show you how to use the SELECT query. I've called this one out before but now I'll add some new things for us to try out. <br>
<img width="587" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c2e16534-ea26-46a0-b3e3-99611ace296e"> <br>
Right now the table viewer is blank because we haven't pulled anything from the database yet. 

For this example, the store we're working with, is hosting a giveaway for customer's in certain cities. 
<img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0130d5b6-b969-4a53-810a-751d526c6891"> <br>
We have a database containing customer information that we can use to narrow down which customers are eligible for the giveaway. So let's do that now. 

<img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6bd9d7c5-db73-459f-81ac-eef5289f5aaf"> <br>
We can use SELECT to specify exactly what data we want to interact with in a table, and if we combine SELECT with FROM we can pull data from any table in this database as long as they know what the columns and rows are named. 

<img width="591" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d04ce09e-0ded-4eb4-88c8-bec9d7ffcb2f"> <br>
We might want to pull the data about customer names and cities from one of the tables. To do that we can input SELECT name, comma city, FROM customer underscore data, customer underscore address to get this information from the customer underscore address table which lives in the customer underscore data data set.

> If you are following along with your own BigQuery dataset, you may have noticed there is some information missing before the customer_data.customer_address query line in the video. You can find the full Table ID in the top line of the DETAILS tab. <br>
Anytime an uploaded local dataset name is typed in the FROM section of a BigQuery query, the dataset and data table file path name will always be preceded by the project name. Here is a template of the file path structure: <br>
personal project name.customer_data.customer_address <br>
Where, your personally customized project name will be inserted before the dataset name. If you don't insert your personal project name, it may cause an error to occur in your query. <br>
Keep this technique in mind for future lessons anytime you are typing a local file path name in the FROM section of a query.

<img width="283" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cf7515de-10ac-4b23-9ba7-7238a17ac5c5"> <br>
 So SELECT and FROM help specify what data we want to extract from the database and use.

> <img width="404" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5b15ea24-081e-4e6d-babd-29cb633f9238"> <br>

 We can also insert new data into a database or update existing data. For example, maybe we have a new customer that we want to insert into this table. <br>
<img width="103" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/657492ea-84cc-4817-a5b4-0fb5319affdd"> <br>
We can use the insert into the query to put that information in. <br>
> <img width="884" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7051f4c4-0ef7-4924-97bd-953709ecc68b"> <br>
>> To set up a free trial account, follow the [step-by-step instructions](https://scribehow.com/shared/2e98bf922-42d6-48c2-998f-6057389d0ccb) referenced in the [Using BigQuery](https://www.coursera.org/learn/data-preparation/supplement/DYOQK/using-bigquery) reading.

<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/264324eb-7a3d-4d99-8bcf-1793b6bf86f6"> <br>
So let's start with where we're trying to insert this data: the customer underscore address table. We also want to specify which columns were adding this data too, by typing their names in the parentheses. 
<img width="398" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/11831eec-44f1-4798-8d2b-d1da73deb3dd"> <br>
That way the SQL can tell the database exactly where we're inputting new information. 
<img width="513" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5039e4a9-8352-4226-a432-01bd218b2a9b"> <br>
Then we'll tell it what values we're putting in.

<img width="508" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/abca567c-630b-4203-bd4c-454c4834f6aa"> <br>
Run the query and just like that it added it to our table for us. 

Now, let's say we just need to change the address of a customer. Well, we can tell the database to update it for us. <br>
<img width="511" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b7cfc6ea-faeb-4622-9082-f5f2da57881a"> <br>
To do that we need to tell it we're trying to update the customer underscore address table. Then we need to let it know what value we're trying to change. But we also need to tell it where we're making that change specifically so that it doesn't change every address in the table. <br>
<img width="505" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9b4f6d20-4117-459a-a6cc-d0ac2ac91a51"> <br>
There, now this one customer's address has been updated. 

> <img width="939" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3154ce42-488c-4dd9-b3bc-a8251eaa4a07"> <br>

<img width="172" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bfc02ec6-7db8-4373-8024-e1482ec6644e"> <br>
If we want to create a new table for this database, we can use the create table if not exists statement. Keep in mind just running a SQL query doesn't actually create a table for the data we extract, it just stores it in our local memory. To save it will need to download it as a spreadsheet or say the results into a new table. 

As a data analyst, there are a few situations where you might need to do just that. It really depends on what kind of data you're pulling and how often. If you're only using a total number of customers, you probably don't need a CSV file or new table in your database. <br>
If you're using the total number of customers per day to do something like track a weekend promotion in a store, you might download that data as a CSV file so you can visualize it in a spreadsheet, but if you're being asked to pull this trend on a regular basis, you can create a table that will automatically refresh with the query you've written. That way, you can directly download the results whenever you need them for a report. 

<img width="176" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/55e22865-23a2-4b91-8495-21ea1ad71a79"> <br>
Another good thing to keep in mind, if you're creating lots of tables within a database you'll want to use the drop table if exists statement to clean up after yourself, it's good housekeeping. <br>

You probably won't be deleting existing tables very often. After all, that's the company's data, and you don't want to delete important data from their database. But you can make sure you're cleaning up the tables you've personally made so that there aren't old or unused tables with redundant information cluttering the database. There, now you've seen some of the most widely used SQL queries in action. There are definitely more query keywords for you to learn and unique combinations that will help you work within databases, but this is a great place to start. <br>

Coming up we'll learn even more about queries and Sequel and how to use them to clean our data see you next time.


### Evan: Having fun with SQL
Hi, I'm Evan. I'm a learning portfolio manager here at Google. I don't think I'm a computer science or super engineering type, but I really, really like working with numbers, so actually, I went into accounting. And about after two years of accounting I said, "Wow, I really don't want to do all this by hand," so I took my first information systems class, where they taught me the language SQL or S-Q-L, and it completely opened up my mind. <br>
Between a working knowledge of spreadsheets where you change one cell and the whole spreadsheet changes because those amazing calculated fields and SQL where I can query billions of rows of data in a matter of second, I was completely sold on my love for data. I've dedicated my life and my career to just communicating that passion and getting folks excited about the things that they can do with their data. <br>
Why is SQL such an amazing first language to pick up? Well, there's so many things that you can do with it. I will first caveat and say, I am not a computer science major. I don't know deep down Java and Python, 
<img width="354" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4edde999-bf72-44b7-ab12-f794f531352e"> <br>
and I was a little bit apprehensive of learning a computer language. It's like a pseudo-programming language, but in reality, you can write your first SQL statement as you're going to find out here in just five minutes or less. <br>
SQL, honestly, it's one of those languages that's easy to learn and even more fun to master. I've been learning SQL for 15 years. I've been teaching it for 10. As you're going to see in some of these hands-on labs you'll be working through, it's very easy to return data from within a database or a data set. Just select whatever columns from whichever database that you're pulling from, and immediately you get the data back. <br>
Now, the really fun part is actually teasing apart and saying, I wonder if I change my query, add these more columns, filter this data set a different way, share with my colleagues. It's meant to be an interactive querying language, and "query" means "asking a question." <br>
If I can challenge you one thing, it's that the syntax for picking up SQL, much like the rules of a chess game, are very easy to pick up. But the hard part is actually not the syntax writing, much like with any programming language, but the actual what question do you want to ask of your data? <br>
<img width="335" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8ea8b2f4-05d2-49da-9440-6ce812024c1c"> <br>
What I would encourage you to do is be super curious about whatever data set that you're given. Spend a lot of time, even before you touch your keyboard, in thinking about what data set or what insights you can get from your data. And then start having fun. There's many different ways to write the same correct SQL statement, so try one out, share it with your friends and then start returning that data back for insights. Good luck. 


### Cleaning string variables using SQL
It's so great to have you back. Now that we know some basic SQL queries and spent some time working in a database, let's apply that knowledge to something else we've been talking about: preparing and cleaning data. 

You already know that cleaning and completing your data before you analyze it is an important step. Here, I'll show you some ways SQL can help you do just that, including how to remove duplicates, as well as four functions to help you clean string variables. 

Earlier, we covered how to remove duplicates in spreadsheets using the Remove Duplicates tool. <br>
<img width="320" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/23e1589e-0b0b-4129-aa49-dfc40006270d"> <br>
In SQL, we can do the same thing by including DISTINCT in our SELECT statement. 

For example, let's say the company we work for has a special promotion for customers in Ohio. <br>
<img width="527" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f012bcb2-9b39-4811-aa9b-14eef5bf297f"> <br>
We want to get the customer IDs of customers who live in Ohio. But some customer information has been entered multiple times. We can get these customer IDs by writing SELECT customer_id FROM customer_data.customer_address. 

> <img width="884" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d23db101-1cf2-4e35-a3aa-b3c65f605cbe">

<img width="500" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f61bde00-c3b3-48f7-9517-79ab0ffc1bdb"> <br>
This query will give us duplicates if they exist in the table. If customer ID 9080 shows up three times in our table, our results will have three of that customer ID.  <br>
<img width="522" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/89ac540e-bf3f-491d-9c52-4213fe87e84f"> <br>
But we don't want that. We want a list of all unique customer IDs. To do that, we add DISTINCT to our SELECT statement by writing, SELECT DISTINCT customer_id FROM customer_data.customer_address. <br>
Now, the customer ID 9080 will show up only once in our results. 

> <img width="545" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b350c617-69f3-4b63-83d3-0dc58c69ad01"> 

<img width="335" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/af105f19-961a-46eb-8224-23e3d7121d65"> <br>
You might remember we've talked before about text strings as a group of characters within a cell, commonly composed of letters, numbers, or both. These text strings need to be cleaned sometimes. Maybe they've been entered differently in different places across your database, and now they don't match.

In those cases, you'll need to clean them before you can analyze them. So here are some functions you can use in SQL to handle string variables. You might recognize some of these functions from when we talked about spreadsheets. Now it's time to see them work in a new way. Pull up the data set we shared right before this video. And you can follow along step-by-step with me during the rest of this video.

<img width="91" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/80e75375-a45b-4fd8-9d21-1a403a266b17"> <br>
The first function I want to show you is LENGTH, which we've encountered before. If we already know the length our string variables are supposed to be, we can use LENGTH to double-check that our string variables are consistent. <br>
<img width="55" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7a718aae-2f63-4865-af67-fb8992971161"> <br>
For some databases, this query is written as LEN, but it does the same thing. 

Let's say we're working with the customer_address table from our earlier example. We can make sure that all country codes have the same length by using LENGTH on each of these strings. So to write our SQL query, let's first start with SELECT and FROM.  <br>
<img width="536" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cda096a1-fbb4-45f2-9456-bce7e9845748"> <br>
We know our data comes from the customer_address table within the customer_data data set. So we add customer_data.customer_address after the FROM clause. Then under SELECT, we'll write LENGTH, and then the column we want to check, country. To remind ourselves what this is, we can label this column in our results as letters_in_country. So we add AS letters_in_country, after LENGTH(country). <br>
<img width="496" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fce54d0c-134f-4146-8f02-41e7db69ad53"> <br>
The result we get is a list of the number of letters in each country listed for each of our customers. It seems like almost all of them are 2s, which means the country field contains only two letters. <br>
<img width="452" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4f534cf8-4619-4bbf-b8a3-5f7706b84bfe"> <br>
But we notice one that has 3. That's not good. We want our data to be consistent.

So let's check out which countries were incorrectly listed in our table. <br>
<img width="538" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/918eda98-6e7d-4062-a98e-62848542b4d5"> <br>
We can do that by putting the LENGTH(country) function that we created into the WHERE clause. Because we're telling SQL to filter the data to show only customers whose country contains more than two letters. <br>
So now we'll write SELECT country FROM customer_data.customer_address WHERE LENGTH(country) greater than 2.
<img width="499" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eb15a741-bc8c-43f9-b4f4-5918bddceb83"> <br>
When we run this query, we now get the two countries where the number of letters is greater than the 2 we expect to find. The incorrectly listed countries show up as USA instead of US. If we created this table, then we could update our table so that this entry shows up as US instead of USA. But in this case, we didn't create this table, so we shouldn't update it. 

We still need to fix this problem so we can pull a list of all the customers in the US, including the two that have USA instead of US. <br>
<img width="101" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/995e5ee2-f038-41a6-a717-2ef5843db501"> <br>
The good news is that we can account for this error in our results by using the substring function in our SQL query. 

<img width="534" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c9a1c312-3e90-4b7a-be6c-8b306f9646b0"> <br>
To write our SQL query, let's start by writing the basic structure, SELECT, FROM, WHERE. We know our data is coming from the customer_address table from the customer_data data set.  <br>
So we type in customer_data.customer_address, after FROM.  <br>
Next, we tell SQL what data we want it to give us. We want all the customers in the US by their IDs. So we type in customer_id after SELECT. <br>
Finally, we want SQL to filter out only American customers. So we use the substring function after the WHERE clause. We're going to use the substring function to pull the first two letters of each country so that all of them are consistent and only contain two letters. To use the substring function, we first need to tell SQL the column where we found this error, country. Then we specify which letter to start with. We want SQL to pull the first two letters, so we're starting with the first letter, so we type in 1. Then we need to tell SQL how many letters, including this first letter, to pull. Since we want the first two letters, we need SQL to pull two total letters, so we type in 2. This will give us the first two letters of each country. We want US only, so we'll set this function to equals US. 

<img width="490" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/aa751233-1f15-4b3f-bb6f-fee53d32963d"> <br>
When we run this query, we get a list of all customer IDs of customers whose country is the US, including the customers that had USA instead of US. <br>
<img width="493" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fe33a2d6-e460-4feb-80dd-e1191ef28099"> <br>
Going through our results, it seems like we have a couple duplicates where the customer ID is shown multiple times. 

<img width="98" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/89dbaadb-d776-43a1-926a-b4dbffd078d4"> <br>
Remember how we get rid of duplicates? <br>
<img width="536" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e1f14282-3f3f-4992-8cfa-5bab3edbd78b"> <br>
We add DISTINCT before customer_id.<br>
<img width="487" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d85502a6-5d8c-45f3-a3d4-002362f5333d"> <br>
So now when we run this query, we have our final list of customer IDs of the customers who live in the US. 

<img width="72" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cecfb88b-b279-43ad-99f1-b50ac92e8ac5"> <br>
Finally, let's check out the TRIM function, which you've come across before. This is really useful if you find entries with extra spaces and need to eliminate those extra spaces for consistency. <br>
> <img width="537" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0286dbbb-c134-44e2-8327-2e16c23a3511"> <br>
For example, let's check out the state column in our customer_address table. Just like we did for the country column, we want to make sure the state column has the consistent number of letters. <br>
So let's use the LENGTH function again to learn if we have any state that has more than two letters, which is what we would expect to find in our data table. <br>
We start writing our SQL query by typing the basic SQL structure of SELECT, FROM, WHERE. We're working with the customer_address table in the customer_data data set. <br>
So we type in customer_data.customer_address after FROM. <br>
Next, we tell SQL what we want it to pull. We want it to give us any state that has more than two letters, so we type in state, after SELECT. <br>
Finally, we want SQL to filter for states that have more than two letters. This condition is written in the WHERE clause. So we type in LENGTH(state), and that it must be greater than 2 because we want the states that have more than two letters. <br>
<img width="507" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b3a7acc3-95f8-40c7-843d-1a9c6e6f9806"> <br>
We want to figure out what the incorrectly listed states look like, if we have any. When we run this query, we get one result. We have one state that has more than two letters. But hold on, how can this state that seems like it has two letters, O and H for Ohio, have more than two letters? <br>
<img width="535" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3b4ef9c8-6f93-4b94-aa4e-61e89dfbbbce"> <br>
We know that there are more than two characters because we used the LENGTH(state) > 2 statement in the WHERE clause when filtering out results. So that means the extra characters that SQL is counting must then be a space. <br>
<img width="425" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3bab5b5d-8565-48c9-bde6-f81479b9ef0c"> <br>
There must be a space after the H. 

This is where we would use the TRIM function. 

The TRIM function removes any spaces. So let's write a SQL query that accounts for this error. Let's say we want a list of all customer IDs of the customers who live in "OH" for Ohio. <br>
<img width="535" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/97ec2220-b0c3-4706-9dc3-c244d1664f25"> <br>
We start with the basic SQL structure: SELECT, FROM, WHERE. We know the data comes from the customer_address table in the customer_data data set, so we type in customer_data.customer_address after FROM. <br>
Next, we tell SQL what data we want. We want SQL to give us the customer IDs of customers who live in Ohio, so we type in customer_id after SELECT. <br>
Since we know we have some duplicate customer entries, we'll go ahead and type in DISTINCT before customer_id to remove any duplicate customer IDs from appearing in our results. <br>
Finally, we want SQL to give us the customer IDs of the customers who live in Ohio. We're asking SQL to filter the data, so this belongs in the WHERE clause. Here's where we'll use the TRIM function.  <br>
To use the TRIM function, we tell SQL the column we want to remove spaces from, which is state in our case. And we want only Ohio customers, so we type in = 'OH'.  <br>
<img width="483" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d672c3b2-4b6c-4032-8c8e-c8153a80deac"> <br>
That's it. We have all customer IDs of the customers who live in Ohio, including that customer with the extra space after the H.

> <img width="939" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/493ac286-3dd8-40da-94d9-7efc6deefdae">

Making sure that your string variables are complete and consistent will save you a lot of time later by avoiding errors or miscalculations. That's why we clean data in the first place. <br>
<img width="70" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/387df281-9254-4a91-a4b5-c7ea76c23a9e"> <br>
Hopefully functions like length, substring, and trim will give you the tools you need to start working with string variables in your own data sets. 

Next up, we'll check out some other ways you can work with strings and more advanced cleaning functions. Then you'll be ready to start working in SQL on your own. See you soon.


### Hands-On Activity: Clean data using SQL
<img width="446" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/556016c9-9d5b-4a48-af88-0f7a7e4581dc"> <br>
> link to data: [data](https://docs.google.com/spreadsheets/d/1sWKUDFJ_x5hA_12jSKS69YhbaJSKHJpDfv6LtmYbiFE/edit#gid=521164630)

<img width="443" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8b6f063c-114a-4348-ae9b-f936e262942c"> <br>
<img width="438" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0c720e73-d563-4b5b-949e-5b56abfc0aa0"> <br>
<img width="435" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e4eb1d03-b5a3-49cb-9e31-1f133316afe2"> <br>
<img width="446" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0abee8b8-6c94-4b2b-a3e0-e93abf07846e"> <br>
<img width="441" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1703a768-28eb-48f4-8fda-29c199b2c939"> <br>
<img width="448" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1f9b9f80-9bbb-43a7-acc8-7c08b5a7caa1"> <br>
> [data’s description](https://archive.ics.uci.edu/ml/datasets/Automobile) <br>
<img width="447" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d17ea782-172d-4396-8e38-9b7d515ed899"> <br>
<img width="443" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e057bda8-82f4-4c2c-9c3d-4319751d3ae3"> <br>
<img width="439" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/720de001-1f3c-4ebd-b036-6703513cf67f"> <br>
<img width="442" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a3722fb0-3598-4c9b-9c82-4a506eefe743"> <br>
<img width="442" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4c827228-3ef2-4bd2-8c81-ad403fd2ba74"> <br>
<img width="439" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4886c97b-a0d3-4973-aa8f-27da528bff23"> <br>
<img width="444" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0263e2d2-a9f6-4ada-b5e2-e583bd6e351a"> <br>
<img width="632" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b845da31-00ba-453f-9d5d-6de843ec6e46">


### Practice Quiz: SQL queries
<img width="665" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6e4ac415-d18e-4a74-82d2-6e78bca8000a"> <br>
<img width="659" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/abf2f6ef-5416-45bb-a1fe-14df7c661bd9"> <br>
<img width="660" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/71d0d459-9475-4fce-867a-f4b3b0775696">


## Transforming data
### Optional: Upload the store transactions dataset to BigQuery









### Advanced data-cleaning functions, part 1
Hi there and welcome back. So far we've gone over some basic SQL queries and functions that can help you clean your data. We've also checked out some ways you can deal with string variables in SQL to make your job easier. Get ready to learn more functions for dealing with strings in SQL. Trust me, these functions will be really helpful in your work as a data analyst. <br>

<img width="61" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3be18d5d-cf00-4cea-9a3d-0c17f5fb9a91"> <br>
Here, we'll check out strings again and learn how to use the cast function to correctly format data. When you import data that doesn't already exist in your SQL tables, the data types from the new dataset might not have been imported correctly. This is where the CAST function comes in handy. <br>
<img width="350" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0dc9e677-ae36-4647-aaa4-2cd8c9974584"> <br>
Basically, CAST can be used to convert anything from one data type to another. <br>


Let's check out an example. Imagine we're working with Lauren's Furniture Store. <br>
<img width="517" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/008bfabe-4f16-421f-97d2-19a9b2ee8425"> <br>
The owner has been collecting transaction data for the past year, <br>
<img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/89b4fab1-dfc7-4c38-987f-f982213d6ade"> <br>
but she just discovered that they can't actually organize their data because it hadn't been formatted correctly. So we'll help her by converting her data to make it useful again. For example, let's say we want to sort all purchases by purchase_price in descending order. That means we want the most expensive purchase to show up first in our results. <br>

<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1044a083-9c69-42fe-91ea-60b610a9aeed"> <br>
> To write the SQL query, we start with the basic SQL structure. SELECT, FROM, WHERE, we know the data is stored in the customer_purchase table in the customer_dataset. So we write customer_data.customer_purchase after FROM. <br>

> <img width="929" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/645e7792-c2e3-4a40-b9ab-3030474b7cf9"> <br>

> Next, we tell SQL what data to give us in the select clause. <br>

> We want to see the purchase_price data, so we type purchase_price after SELECT. <br>

> Next is the where clause. We are not filtering out any data since we want all purchase prices shown, so we can take out the where clause. <br>

> Finally, to sort the purchase_price in descending order, we type ORDER BY purchase_price DESC at the end of our query. Let's run this query. <br>

<img width="536" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b2c8af6e-ab17-4320-91a9-ff23986cd799"> <br>
We see that 89.85 shows up at the top with 799.99 below it, but we know that 799.99 is a bigger number than 89.85. The database doesn't recognize that these are numbers, so it didn't sort them that way. <br>

<img width="544" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3c009145-b990-4709-98ef-5abb91ba7f61"> <br>
If we go back to the customer_purchase table and take a look at its schema, we can see what data type the database thinks purchase_price is. It says here the database thinks purchase_price is a string, <br>
<img width="335" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/12dc36a6-160e-49b8-80c3-854429228680"> <br>
when in fact it is a float, which is a number that contains a decimal. That is why 89.85 shows up before 799.99. <br>
<img width="423" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fb9ed3bb-d0cc-489f-9833-cea492782239"> <br>
When we sort letters, we start from the first letter before moving on to the second letter. So if we want to sort the words apple and orange in descending order, we start with the first letters a and o. Since o comes after a, orange will show up first, then apple. <br>
<img width="449" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/43468b04-6f28-4a0f-80a3-061f4c2c64cf"> <br>
The database did the same with 89.85 and 799.99. <br>
<img width="452" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/870f603c-89b8-4961-bd95-9164dc6f8dfb"> <br>
It started with the first letter, which in this case was 8 and 7 respectively. Since 8 is bigger than 7, the database sorted 89.85 first and then 799.99 because the database treated these as text strings. The database doesn't recognize these strings as floats because they haven't been typecast to match that data type yet. <br>
<img width="425" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c3045b37-c26b-4fd5-a01d-5e92e0aaf96c"> <br>
Typecasting means converting data from one type to another, which is what we'll do with the CAST function. <br>

<img width="502" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/44e344e0-716d-4aba-8a10-58f319a7b722"> <br>
 We use the CAST function to replace purchase_price with a new purchase_price that the database recognizes as float instead of string. <br>
<img width="483" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/df0e7212-20c4-41e6-a01c-a11fd5d843fd"> <br>
We start by replacing purchase_price with CAST. Then we tell SQL the field we want to change, which is the purchase_price field. Next is a data type we want to change purchase_price to, which is the FLOAT data type. BigQuery stores numbers in a 64 bit system, so the FLOAT data type is referenced as float 64 in our query. This might be slightly different in other SQL platforms, but basically the 64 and float 64 just indicates that we're casting numbers in the 64 bit system as FLOATs. <br>
<img width="443" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e2d721d5-5a94-4234-b266-3700e2bf9499"> <br>
We also need to sort this new field so we change purchase_price after ORDER BY to CAST purchase_price as FLOAT64. This is how we use the cast function to allow SQL to recognize the purchase_price column as FLOATs instead of text strings. <br>
<img width="473" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ef28f13e-d2f3-4cfb-a6b4-f5e5140a13b2"> <br>
Now we can sort our purchases by purchase_price. And just like that, Lauren's Furniture Store has data that can actually be used for analysis. <br>

> <img width="939" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/728b2e72-8d88-491e-a4a5-de025650cd50">

As a data analyst, you'll be asked to locate and organize data a lot, which is why you want to make sure you convert between data types early on. Businesses like our Furniture Store are interested in timely sales data, and you need to be able to account for that in your analysis. The CAST function can be used to change strings into other data types too, like date and time. <br>
As a data analyst, you might find yourself using data from various sources. Part of your job is making sure the data from those sources is recognizable and usable in your database so that you won't run into any issues with your analysis. And now you know how to do that. The CAST function is one great tool you can use when you're cleaning data. 

And coming up, we'll cover some other advanced functions that you can add to your toolbox. See you soon.


### Advanced data-cleaning functions, part 2
Hey there. Great to see you again. So far, we've seen some SQL functions in action. 

<img width="71" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ad6ed8be-af39-46b0-bcfe-da92afb6d984"> <br>
Here, we'll go over more uses for CAST, and then learn about CONCAT and COALESCE. Let's get started. 
<img width="472" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40d8ad30-50ff-461c-b8a9-404ca32235cc"> <br>
Earlier we talked about the CAST function, which let us typecast text strings into floats. I called out that the CAST function can be used to change into other data types too. <br>

Let's check out another example of how you can use CAST in your own data work. We've got the transaction data we were working with from our Lauren's Furniture Store example. But now, we'll check out the purchase date field. <br>

The furniture store owner has asked us to look at purchases that occurred during their sales promotion period in December. Let's write a SQL query that will pull date and purchase_price for all purchases that occurred between December 1st, 2020, and December 31st, 2020. <br>

<img width="502" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cc02e950-7316-4b7d-b4f4-e5b7e60be32d"> <br>
> We start by writing the basic SQL structure: SELECT, FROM, and WHERE. 

> We know the data comes from the customer_purchase table in the customer_data dataset, so we write customer_data.customer_purchase after FROM. 

> <img width="904" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/20cdaa4f-66c0-4d1d-b48e-2460d7f42737">

> Next, we tell SQL what data to pull. Since we want date and purchase_price, we add them into the SELECT statement.

> Finally, we want SQL to filter for purchases that occurred in December only. We type date BETWEEN '2020-12-01' AND '2020-12-31' in the WHERE clause. 

<img width="459" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8749e1ae-1438-4a3d-9b4e-aa85ed9efffc"> <br>
Let's run the query. Four purchases occurred in December, but the date field looks odd. That's because the database recognizes this date field as datetime, which consists of the date and time. Our SQL query still works correctly, even if the date field is datetime instead of date. <br>
But we can tell SQL to convert the date field into the date data type so we see just the day and not the time. To do that, we use the CAST() function again. 

<img width="501" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7b426685-b1ea-4e35-90de-9df606c131aa"> <br>
We'll use the CAST() function to replace the date field in our SELECT statement with the new date field that will show the date and not the time. We can do that by typing CAST() and adding the date as the field we want to change. Then we tell SQL the data type we want instead, which is the date data type.
<img width="452" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1c17e059-fe77-4868-843e-17b18ea2b46f"> <br>
There. Now we can have cleaner results for purchases that occurred during the December sales period. CAST is a super useful function for cleaning and sorting data, which is why I wanted you to see it in action one more time.  <br>
<img width="437" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b55172df-af06-4b0b-8e42-9c1fd7e67dcd"> <br>
Next up, let's check out the CONCAT function. CONCAT lets you add strings together to create new text strings that can be used as unique keys. 


<img width="495" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/00595c80-0354-42df-b230-ebd742ed61fe"> <br>
 Going back to our customer_purchase table, we see that the furniture store sells different colors of the same product. The owner wants to know if customers prefer certain colors, so the owner can manage store inventory accordingly. <br>
<img width="436" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d11b61f6-c77e-4cda-9145-ab7203fea230"> <br>
The problem is, the product_code is the same, regardless of the product color. We need to find another way to separate products by color, so we can tell if customers prefer one color over the others. So we'll use CONCAT to produce a unique key that'll help us tell the products apart by color and count them more easily. <br>

<img width="501" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fabf78e6-236d-4c20-a115-7e9e3e0e5852"> <br>
> Let's write our SQL query by starting with the basic structure: SELECT, FROM, and WHERE. <br>

> We know our data comes from the customer_purchase table and the customer_data dataset. We type "customer_data.customer_purchase" after FROM. <br>

> Next, we tell SQL what data to pull. We use the CONCAT() function here to get that unique key of product and color. So we type CONCAT(), the first column we want, product_code, and the other column we want, product_color. <br>

> Finally, let's say we want to look at couches, so we filter for couches by typing product = 'couch' in the WHERE clause. <br>

<img width="384" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0b9dc2df-a494-476b-847c-0463a2722fc1"> <br>
Now we can count how many times each couch was purchased and figure out if customers preferred one color over the others. <br>

With CONCAT, the furniture store can find out which color couches are the most popular and order more. <br>


<img width="414" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cd023c88-d2d9-4f56-8283-e8ebeb67328c"> <br>
I've got one last advanced function to show you, COALESCE. COALESCE can be used to return non-null values in a list. Null values are missing values. If you have a field that's optional in your table, it'll have null in that field for rows that don't have appropriate values to put there. 

Let's open the customer_purchase table so I can show you what I mean. <br>
<img width="506" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0cc77264-44fc-4754-afe9-581b60f8bb6c"> <br>
In the customer_purchase table, we can see a couple rows where product information is missing. That is why we see nulls there. <br>
<img width="505" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ee9627ad-d2ab-498d-b0b0-9a28549f4b52"> <br>
But for the rows where product name is null, we see that there is product_code data that we can use instead. <br>
<img width="507" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4f556033-0f65-4354-87e0-080c6befb971"> <br>
We'd prefer SQL to show us the product name, like bed or couch, because it's easier for us to read. But if the product name doesn't exist, we can tell SQL to give us the product_code instead. That is where the COALESCE function comes into play. 

Let's say we wanted a list of all products that were sold. We want to use the product_name column to understand what kind of product was sold. <br>
<img width="504" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/51e29d60-d203-4654-8913-1b5372e24ead"> <br>
> We write our SQL query with the basic SQL structure: Select, From, AND Where. 

> We know our data comes from customer_purchase table and the customer_data dataset. We type "customer_data.customer_purchase" after FROM. 

> Next, we tell SQL the data we want. We want a list of product names, but if names aren't available, then give us the product code. Here is where we type "COALESCE." then we tell SQL which column to check first, product, and which column to check second if the first column is null, product_code. We'll name this new field as product_info. 

> Finally, we are not filtering out any data, so we can take out the WHERE clause. 

<img width="456" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8933cf4b-1fc1-40a8-8837-d94ba88e35b3"> <br>
This gives us product information for each purchase. Now we have a list of all products that were sold for the owner to review.  <br>
COALESCE can save you time when you're making calculations too by skipping any null values and keeping your math correct. Those were just some of the advanced functions you can use to clean your data and get it ready for the next step in the analysis process. You'll discover more as you continue working in SQL. But that's the end of this video and this module. Great work. We've covered a lot of ground. 

You learned the different data-cleaning functions in spreadsheets and SQL and the benefits of using SQL to deal with large datasets. We also added some SQL formulas and functions to your toolkit, and most importantly, we got to experience some of the ways that SQL can help you get data ready for your analysis. After this, you'll get to spend some time learning how to verify and report your cleaning results so that your data is squeaky clean and your stakeholders know it. 

But before that, you've got another weekly challenge to tackle. You've got this. Some of these concepts might seem challenging at first, but they'll become second nature to you as you progress in your career. It just takes time and practice. Speaking of practice, feel free to go back to any of these videos and rewatch or even try some of these commands on your own. Good luck. I'll see you again when you're ready.

<img width="426" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/96cfaa79-76fc-4f88-b421-35370fd1bd9b">


### Debugging SQL code

You’ve been learning how to use SQL to query databases and clean your data. When using a programming language, it’s common to make coding errors. For example, if you use improper syntax, the database won’t know what you’re trying to communicate. Everyone makes coding errors, from experienced programmers to new learners. So it’s helpful to know some strategies for resolving errors. 

Think about some of the errors you have encountered when working with SQL. Then, explain why you chose these errors. Next, write down your top three tips for resolving them. Feel free to find more information online before you start writing. 
[Stack Overflow](https://stackoverflow.com/) is a great place to start, or you can search online to find other helpful resources.

Please submit two or more paragraphs (150-200 words) in your written response. Then, go to the 
[discussion forum](https://www.coursera.org/learn/process-data/discussions) to read what other learners have written, and choose at least two posts to comment on and discuss.

Participation is optional


### Data cleaning with SQL
<img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2260181c-2ee0-4a25-b393-75afbb994768">

<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b03b1d72-73b9-4716-9273-31308b33e94e">

<img width="487" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4ca29441-bb01-4579-ad68-21df6411c92b">

<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1e6fd0fb-8145-408b-9b79-a96ed4b2ab58">


### Self-Reflection: Challenges with SQL
<img width="542" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/03e6ff2a-6788-4bc5-a3e8-1e1190d3129e">

<img width="523" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fc45d77a-3d79-4430-b7be-72591686238e">


## Module 3 challenge

<img width="534" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/87500bb9-6ffd-4028-a57b-d4ba2a6dd704">

<img width="534" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1c4bb2c2-31ed-42c7-b008-de297b3fb887">

<img width="540" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6002675f-6453-4a77-b886-955b4caaa980">

<img width="381" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8d0f9180-c70d-4e8a-ae8a-b80a3498e30b">

<img width="533" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5662223c-2d0b-4677-abe7-8f72abe7b4d1">

<img width="542" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/04b9e980-b5ae-476c-bde3-c6faeef32511">

<img width="544" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2f34b03f-fb47-4dc3-9afe-6a3810185f2b">

<img width="616" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/91bddcf2-3e48-438c-b73e-c9ff4f7c3678">

<img width="519" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dfc360ca-128e-493d-a143-8f46bb8de942">

<img width="541" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cfca95d5-859a-4c06-8c6e-f9359577f2d8">

<img width="528" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/976c37f9-cfdd-4e1d-b96d-657659ab23c0">


***


[Course 4 Module 3 Glossary](https://docs.google.com/document/d/1wSW8yJuNz6UQC0Q8SurFzeoFQA-UzHygkPPXQLOj7Gw/template/preview)



