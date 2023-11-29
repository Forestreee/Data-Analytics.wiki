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







### Practice Quiz: SQL







## Learn basic SQL queries
### Optional: Upload the customer dataset to BigQuery








### Widely used SQL queries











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























