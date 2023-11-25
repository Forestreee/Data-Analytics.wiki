# Google Data Analytics Professional
# [Prepare Data for Exploration](https://www.coursera.org/learn/data-preparation/home/module/1)

# WEEK3 - Databases: Where data lives
When you’re analyzing data, you’ll access much of the data from a database. It’s where data lives. In this part of the course, you’ll learn all about databases, including how to access them and extract, filter, and sort the data they contain. You’ll also check out metadata to discover the different types and how analysts use them.
## Learning Objectives
* Describe databases with references to their functions and components.
* Explain metadata as it relates to databases.
* Discuss the importance of metadata and how it relates to the work of a data analyst.
* Recall the issues and steps involved in accessing data from multiple sources.
* Explain the use of filters and sorting functionality in spreadsheets.
* Demonstrate how to use spreadsheet functionality to import and inspect a given set of data.
* Demonstrate how to use SQL functions to extract data from a given database.

## Working with databases
### All about databases
So far, you've seen how data can be gathered and analyzed to solve all kinds of problems. Next step, we're going to learn all about databases. 

<img width="430" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6829dbd1-8d72-4c72-bf99-ffb3d2066e41"> <br>
> As a refresher, a database is a collection of data stored in a computer system, but storage is just the beginning.

You'll discover how databases make it possible to find the exact piece of information you need for your analysis. You'll also learn how to sort data in order to zoom in on what you need to generate insightful reports and much more. 

Then we'll go even deeper, and I mean really, really deep. I'm talking about metadata. You've probably heard someone say, wow that's so meta. Usually they're talking about something referencing back to itself or being completely self aware. 
> For example if a character in a book knows she's in a book, that's meta. If you make a documentary about making documentaries, that's also meta.  And here at Google, I constantly analyze how I analyze data. That's definitely meta.
>> I do that to give my work a quality check to make sure my methods are fair. And to be certain that I'm paying attention to any biases that might affect the outcome. As an analyst, you should do this too. Sometimes we get a little too close to our data. So stepping back and asking ourselves if our processes make sense is key. 

But let's back up just a bit and define metadata. <br>
<img width="147" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f0490d5a-d1c1-421a-b7cc-33a724408d49"> <br>
 Metadata is data about data. Like I said: deep. 

<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4d10f202-7cf8-4783-a314-6000b97f8c4d"> <br> 
> Metadata is extremely important when working with databases. Think of it like a reference guide. 
<img width="477" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40193e12-60af-47a1-a1ed-97536514a0aa"> <br> 
<img width="479" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5ffdfa3c-60e8-4276-afeb-2a31353f9532"> <br> 
> Without the guide all you have is a bunch of data with no context explaining what it means. Metadata tells you where the data comes from, when and how it was created, and what it's all about.

Up next, you'll learn how to take data from a database or another source and bring it into a spreadsheet. You'll do this either by importing it directly or by using SQL to generate the request. And once you have data in a spreadsheet, the possibilities are endless. <br>
Everything we're about to cover is a very important part of the prepare phase of the data analysis process. It's how data analysts figure out which kind of data is going to be most helpful to them. 

<img width="79" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/52a7da04-bf7d-4fb4-9e2f-765a7f2601d3"> <br>
 If you have the right data, you're much more likely to be able to solve your business problems successfully. 


### Database features
Databases are essential tools for data analysts. I use them constantly. Just about all of the data I access is stored within databases. Databases store and organize data, making it much easier for data analysts to manage and access information. They help us get insights faster, make data-driven decisions, and solve problems. <br>

 You've already heard a bit about what databases are and how they're used by data analysts. Now let's learn more about database features and components. Here's a simple database structure. 

<img width="394" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a401d366-2a8a-4ad7-8691-93d4f6ad2b40"> <br>
> It contains tables with information from a car manufacturer. The top level includes car dealerships, product details, and repair parts. Then if you drill down to the next level by selecting one of those tables, you'll find more specific details about each item. 
>> <img width="436" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a04f74b1-8364-4bcd-ab61-4fe919c21da6"> <br> 
This is called a relational database. A relational database is a database that contains a series of related tables that can be connected via their relationships. 
>>> <img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a3f8da92-175f-4e97-aae7-058a434b1cd1"> <br> 
For two tables to have a relationship, one or more of the same fields must exist inside both tables. For example, here, branch ID exists in this table and this one. If a field exists within both tables, we can use it to connect the tables together. The branch ID field is the key to connecting these tables. 

>>> <img width="408" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0eedac0d-f2ee-4efa-887e-0b760d33e222"> <br>
There are two types of keys. A primary key is an identifier that references a column in which each value is unique. You can think of it as a unique identifier for each row in a table. <br>
<img width="400" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d61027d-68ee-4309-ae7b-9021447c5731"> <br>
For our dealership table with information about the different dealership branches, branch ID is the primary key. Similarly, for the product details table about each car, VIN is our primary key. <br>
 As an analyst you may need to create tables. If you do decide to include a primary key, it should be unique, meaning no two rows can have the same primary key. Also, it cannot be null or blank. 

>>> <img width="380" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a9a4c426-74cb-4deb-a527-8c5caa0d7ebd"> <br>
There are also foreign keys. A foreign key is a field within a table that's a primary key in another table. In other words, a foreign key is how one table can be connected to another. <br>
<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e42242c8-2b57-4dce-9dfa-d28dccce7fc4"> <br>
Because our repair parts table contains information about each car part, the primary key is part ID. Each row in our repair parts table represents one unique part. <br>

>>> <img width="397" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/11bee41d-9df0-49f7-a4ae-316c2a48946e"> <br> 
All the other keys in this table, such as the VIN, are the foreign keys that allow the repair parts table to be connected to the other tables. 

As you can see, a table can only have one primary key but it can have multiple foreign keys. 

Understanding primary and foreign keys can be tricky, so you'll have more opportunities to practice coming up. <br>
<img width="425" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ad5300ee-582a-4946-b60d-a24b6cdd48fc"> <br>
But as a general summary, a primary key is used to ensure data in a specific column is unique. It uniquely identifies a record in a relational database table. Only one primary key is allowed in a table and they cannot contain null or blank values. 

<img width="419" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/41f30a4d-3bc6-469e-bd25-a6aabfcc27f7"> <br>
And a foreign key is a column or group of columns in a relational database table that provides a link between the data and two tables. It refers to the field in a table that's the primary key of another table. Lastly, it's important to note that more than one foreign key is allowed to exist in a table. 

 And coming up, you'll begin practicing how to access and analyze data from actual databases. That will be a great opportunity to improve your understanding of primary and foreign keys, database organization and how you might use databases in your future analytics career.

<img width="852" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c0eecf75-9898-4e21-970a-88dea3befe9b"> <br>
<img width="514" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f2c87fa7-9ddc-49d5-ba91-19c11551b8ee"> <br>
<img width="359" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8645b960-2629-4e0f-a55d-c7606cacd42a">


### Databases in data analytics
Databases enable analysts to manipulate, store, and process data. This helps them search through data a lot more efficiently to get the best insights. <br>
<img width="368" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/54f3f4ac-3d02-46cc-abff-3b51b379c679">

**Relational databases**
A relational database is a database that contains a series of tables that can be connected to show relationships. Basically, they allow data analysts to organize and link data based on what the data has in common.  

In a non-relational table, you will find all of the possible variables you might be interested in analyzing all grouped together. This can make it really hard to sort through. This is one reason why relational databases are so common in data analysis: they simplify a lot of analysis processes and make data easier to find and use across an entire database. 

- **Database Normalization**
**Normalization** is a process of organizing data in a relational database. For example, creating tables and establishing relationships between those tables. It is applied to eliminate data redundancy, increase data integrity, and reduce complexity in a database.

**The key to relational databases** <br>
Tables in a relational database are connected by the fields they have in common. You might remember learning about primary and foreign keys before. As a quick refresher, a **primary key** is an identifier that references a column in which each value is unique. In other words, it's a column of a table that is used to uniquely identify each record within that table. The value assigned to the primary key in a particular row must be unique within the entire table. For example, if customer_id is the primary key for the customer table, no two customers will ever have the same customer_id. 

By contrast, a **foreign key** is a field within a table that is a primary key in another table. A table can have only one primary key, but it can have multiple foreign keys. These keys are what create the relationships between tables in a relational database, which helps organize and connect data across multiple tables in the database. 

Some tables don't require a primary key. For example, a revenue table can have multiple foreign keys and not have a primary key. A primary key may also be constructed using multiple columns of a table. This type of primary key is called a **composite key**. For example, if customer_id and location_id are two columns of a composite key for a customer table, the values assigned to those fields in any given row must be unique within the entire table. <br>
<img width="645" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40ccd59a-017f-4ef3-a441-1832a7ebf42b">

**SQL? You’re speaking my language**
Databases use a special language to communicate called a query language. **Structured Query Language** (SQL) is a type of query language that lets data analysts communicate with a database. So, a data analyst will use SQL to create a query to view the specific data that they want from within the larger set. In a relational database, data analysts can write queries to get data from the related tables. SQL is a powerful tool for working with databases — which is why you are going to learn more about it coming up! 


### Primary and Foreign Keys
<img width="449" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4ec84aca-a09f-46ef-9baa-6c77cd34ba43">

<img width="156" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7037e616-0ba0-4117-926b-990b6f1b7a02"> <br>
> A table can only have one.
>> **A primary key** is unique and can only exist once within a given table. It cannot contain null or blank values.

<img width="132" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5dfd1e10-65c3-4c25-b39b-24e7624d210c"><br>
> A table can have many.
>> **A foreign key** is a field that is a primary key in another table. Tables can contain multiple foreign keys.

<img width="212" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/90b1c61a-0e6c-4d54-b349-28ef67fe8bd8"> <br>
> This cannot have null or blank values.
>> A primary key is unique and can only exist once within a given table. It cannot contain null or blank values.

<img width="219" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/04f84a10-ac4d-4379-9607-cb78d830ff23"> <br>
> This is a field in a table that is a primary key in another table. 
>> A foreign key is a field that is a primary key in another table. Tables can contain multiple foreign keys.

<img width="180" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/29aba86d-1322-465c-a3ce-2f9e0453cb61"> <br>
> This is used to connect tables in relational databases.
Both primary and foreign keys connect tables in relational databases. Tables can only have one primary key, but can have multiple foreign keys.

<img width="216" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0f28c707-195f-407d-a143-651c6d4cd4e7"> <br>
> This is a column with unique values for each row within a table.
>> A primary key is unique and can only exist once within a given table. It cannot contain null or blank values.


### Inspecting a dataset: A guided, hands-on tour
As a data analyst, you'll use data to answer questions and solve problems. When you analyze data and draw conclusions, you are generating insights that can influence business decisions, drive positive change, and help your stakeholders meet their goals. 

Before you begin an analysis, it’s important to inspect your data to determine if it contains the specific information you need to answer your stakeholders’ questions. In any given dataset, it may be the case that: <br> 
- The data is not there (you have sandwich data, but you need pizza data)
- The data is insufficient (you have pizza data for June 1-7, but you need data for the entire month of June)
- The data is incorrect (your pizza data lists the cost of a slice as $250, which makes you question the validity of the dataset) <br>
Inspecting your dataset will help you pinpoint what questions are answerable and what data is still missing. You may be able to recover this data from an external source or at least recommend to your stakeholders that another data source be used. 

In this reading, imagine you’re a data analyst inspecting spreadsheet data to determine if it’s possible to answer your stakeholders’ questions. 

**The scenario** <br>
You are a data analyst working for an ice cream company. Management is interested in improving the company's ice cream sales.

The company has been collecting data about its sales—but not a lot. The available data is from an internal data source and is based on sales for 2019. You’ve been asked to review the data and provide some insight into the company’s ice cream sales. Ideally, management would like answers to the following questions: <br>
1. What is the most popular flavor of ice cream?
2. How does temperature affect sales?
3. How do weekends and holidays affect sales?
4. How does profitability differ for new versus returning customers?

**Download the data** <br>
You can download the data to follow along with this reading. To use the template for the sales data, click the link below and select “Use Template.” 

Link to template: [Ice Cream Sales](https://docs.google.com/spreadsheets/d/1OA466-eLmDvnik5nOSuf8L7DJaH69NAD7aZvFHVIF6M/edit?resourcekey=0-LTncKa9MTRPSmCp4xaiucg#gid=146348375)


**Inspect the data**

**Question 1: What is the most popular flavor of ice cream?** <br> 
To discover the most popular flavor, you first need to define what is meant by "popular." Is the most popular flavor the one that generated the most revenue in 2019? Or is it the flavor that had the largest number of units sold in 2019? Sometimes your measurement choices are limited by what data you have—you can review your spreadsheet to find out if either of these definitions of “popular” make sense based on the available data.  

Click the flavors tab on your spreadsheet to view the relevant data. The flavors sheet has three columns and 209 rows of data. The column headers are week, units sold, and flavor. This dataset did not come with a data description, so you have to figure out the significance of the columns on your own. Based on the data, you deduce that these columns provide information about the number of units sold for each ice cream flavor, by week, in 2019

<img width="244" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5df69579-5833-4fea-9865-81f76a7c6637"> <br>

In this case, you can discover what the most popular flavor is by using units sold as your measure. In particular, you can use the units sold column to calculate the total number of units sold during the year for each flavor. Unfortunately, the dataset does not provide the annual sales amount by flavor. In this case, your next step would be to ask your stakeholders if the annual sales per flavor data is available from another source. If not, you can add a statement about the current data’s limitations to your analysis. 


**Question 2: How does temperature affect sales?** <br>
To explore your second question, you click the temperatures tab and check out the data. The temperatures sheet has two columns and 366 rows of data. The column headers are temperature and sales. The data may show total 2019 sales per temperature (for instance, the first entry might sum up $39.69 in sales for three separate days that each had a high of 60 degrees). Or, the data may show  a snapshot of sales and temperature for each day in 2019 (for instance, the first entry might refer to a single day with a high of 60 degrees and $39.69 in sales).

<img width="179" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7c588027-7753-4d9a-937e-326741e2462a">

So, which is it? It’s probably a daily snapshot because there are 365 entries for temperature, and multiple rows with the same temperature and different sales values. This implies that each entry is for a single day and not a summary of multiple days. However, without more information, you can’t be certain. Plus, you don’t know if the current data is listed in consecutive order by date or in a different order. Your next step would be to contact the owner of the dataset for clarification. 

If it turns out that temperature does affect sales, you’ll be able to offer your stakeholders an insight such as the following: “When daily highs are above X degrees, average ice cream sales increase by Y amount. So the business should plan on increasing inventory during these times to maximize sales.”


**Question 3: How do weekends and holidays affect sales?** <br>
Next, you click on the **sales** tab to view the data about dates of sale. The **sales** sheet has two columns and 366 rows of data. The column headers are **date** and **sales**. This data is most likely total daily sales in 2019, as sales are recorded for each date in 2019. 

<img width="181" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8cb031df-c910-4c09-856d-d6b280f77cfb">

You can use this data to determine whether a specific date falls on a weekend or holiday and add a column to your sheet that reflects this information. Then, you can find out whether sales on the weekends and holidays are greater than sales on other days. This will be useful to know for inventory planning and marketing purposes. 


**Question 4: How does profitability differ for new customers versus returning customers?** <br>
Your dataset does not contain sales data related to new customers. Without this data, you won’t be able to answer your final question. However, it may be the case that the company collects customer data and stores it in a different data table. 

If so, your next step would be to find out how to access the company’s customer data. You can then join the revenue sales data to the customer data table to categorize each sale as from a new or returning customer and analyze the difference in profitability between the two sets of customers. This information will help your stakeholders develop marketing campaigns for specific types of customers to increase brand loyalty and overall profitability. 


**Conclusion**
When working on analytics projects, you won’t always have all the necessary or relevant data at your disposal.  In many of these cases, you can turn to other data sources to fill in the gaps. 

 Despite the limitations of your dataset, it’s still possible to offer your stakeholders some valuable insights. For next steps, your best plan of action will be to take the initiative to ask questions, identify other relevant datasets, or do some research on your own.  No matter what data you’re working with, carefully inspecting your data makes a big impact on the overall quality of your analysis. 


### Practice Quiz: database
<img width="531" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/289b64f0-4214-40e0-9eb2-1f540c3a86c5"> <br>
<img width="516" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/25930119-b353-4a1a-a43f-2dfece51875d"> <br>
<img width="567" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/11b58947-64b8-4b0b-b6f7-6075ef82661c">


## Managing data with metadata
### Exploring metadata
Now that you understand the different ways to organize data in a database, let's talk about how you can describe that data. 

We'll start exploring metadata, which is a very important aspect of database management. Metadata is an abstract concept, though. Let's kick things off with a simple, everyday example. <br>
Did you know that every time a photo is taken with a smartphone, data is automatically collected and stored within that photo? 
<img width="319" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ee886a4d-f0fc-4f98-a2ce-f5b1b1c592bc"> 
<br>  Take a look. Here's a cute shot of my friend's dogs, Rudy and Matilda.
<img width="303" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5b6efaa3-dea0-463f-bca6-0f9d71979340"> <br>
Choose any photo on your computer.  On your photo, right-click on "Get Info" or "Properties." <br>
<img width="384" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/19be85d3-9982-4a22-9a79-444881b8f140"> <br>
This will give you the photo's metadata, which may tell you the type of file it is; the date and time it was taken; the geolocation, or where it was taken; what kind of device was used to take the photo; and much more.

Pretty amazing, right? Here's another example. <br>
<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a465c0d8-58ca-426a-b040-0e507e55bf47"> <br>
<img width="407" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/183fe615-9905-4e1f-8884-7ca2d49e2b9c"> <br>
Every time you send or receive an email, metadata is sent right along with that message. You can find it by clicking on "Show Original" or "View Message Details." <br>
<img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9db8f921-afb8-42a2-b448-2b76566507f9"> <br>
An email message's metadata includes its subject, who it's from, who it's to, and the date and time it was sent. The metadata even knows how quickly it was delivered after the sender pressed, "Send." 

<img width="146" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f2308552-86cc-4ad8-9c9e-3bb2ebb4562a"> <br>
Metadata is information that's used to describe the data that's contained in something, like a photo or an email. Keep in mind that metadata is not the data itself. Instead, it's data about the data. 

<img width="435" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f0e1ddd2-cb3a-4471-920b-f4e1503b23fd"> <br>
In data analytics, metadata helps data analysts interpret the contents of the data within a database. That's why metadata is so important when working with databases. It tells an analyst what the data is all about. That makes it possible to put the data to work solving problems and making data-driven decisions.

<img width="361" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5ea65645-8386-4010-91ac-d67833c50a0e"> <br>
As a data analyst, there are three common types of metadata that you'll come across: descriptive, structural, and administrative. 

<img width="418" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4587ef87-a796-4f01-a419-0dfb5a8a1378"> <br>
Descriptive metadata is metadata that describes a piece of data and can be used to identify it at a later point in time. For instance, the descriptive metadata of a book in a library would include the code you see on its spine, known as a unique International Standard Book Number, also called the ISBN. It would also include the book's author and title. 

<img width="416" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8116dd5c-011b-402f-8f0c-2fcb2b5566f5"> <br>
Next is structural metadata, which is metadata that indicates how a piece of data is organized and whether it's part of one or more than one data collection. 

Let's head back to the library. <br>
<img width="181" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cdf9b741-bef9-4a36-b32c-bae5a6d77317"> <br>
An example of structural data would be how the pages of a book are put together to create different chapters. 

It's important to note that structural metadata also keeps track of the relationship between two things. For example, it can show us that the digital document of a book manuscript was actually the original version of a now printed book. Finally, we have administrative metadata. 

<img width="390" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1bd50244-7235-4fc8-bc0e-d03eb57c670e"> <br>
Administrative metadata is metadata that indicates the technical source of a digital asset. <br>
<img width="370" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5042038d-6521-4c14-b325-e46cc78d742b"> <br>
When we looked at the metadata inside the photo, that was administrative metadata. It shows you the type of file it was, the date and time it was taken, and much more. 

Here's one final thought to help you understand metadata. If you're on your way to the library to pick out a book, you could research a book's title, author, length, and number of chapters. That's all metadata, and it can tell you a lot about the book, but you have to actually read the book to know what it's all about. 

Likewise, you can read about data analytics, but you have to take this course to earn the Google Data Analytics certificate. Keep moving forward to gain that new perspective.


### Metadata is as important as the data itself
Data analytics, by design, is a field that thrives on collecting and organizing data. In this reading, you are going to learn about how to analyze and thoroughly understand every aspect of your data.

<img width="270" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ec1dba1b-0633-4034-a16e-5a44741006cc">

Take a look at any data you find. What is it? Where did it come from? Is it useful? How do you know? This is where metadata comes in to provide a deeper understanding of the data. To put it simply, **metadata** is data about data. In database management, it provides information about other data and helps data analysts interpret the contents of the data within a database.

Regardless of whether you are working with a large or small quantity of data, metadata is the mark of a knowledgeable analytics team, helping to communicate about data across the business and making it easier to reuse data. In essence, metadata tells the who, what, when, where, which, how, and why of data.


**Elements of metadata** <br>
Before looking at metadata examples, it is important to understand what type of information metadata typically provides.

_**Title and description**_ <br>
What is the name of the file or website you are examining? What type of content does it contain?

_**Tags and categories**_ <br>
What is the general overview of the data that you have? Is the data indexed or described in a specific way? 

_**Who created it and when**_ <br>
Where did the data come from, and when was it created? Is it recent, or has it existed for a long time?

_**Who last modified it and when**_ <br>
Were any changes made to the data?  If yes, were the modifications recent?

_**Who can access or update it**_ <br>
Is this dataset public? Are special permissions needed to customize or modify the dataset?


**Examples of metadata** <br>
In today’s digital world, metadata is everywhere, and it is becoming a more common practice to provide metadata on a lot of media and information you interact with. Here are some real-world examples of where to find metadata:

**Photos** <br>
Whenever a photo is captured with a camera, metadata such as camera filename, date, time, and geolocation are gathered and saved with it.

**Emails** <br>
When an email is sent or received, there is lots of visible metadata such as subject line, the sender, the recipient and date and time sent. There is also hidden metadata that includes server names, IP addresses, HTML format, and software details.

**Spreadsheets and documents** <br>
Spreadsheets and documents are already filled with a considerable amount of data so it is no surprise that metadata would also accompany them. Titles, author, creation date, number of pages, user comments as well as names of tabs, tables, and columns are all metadata that one can find in spreadsheets and documents. 

**Websites** <br>
Every web page has a number of standard metadata fields, such as tags and categories, site creator’s name, web page title and description, time of creation and any iconography. 

**Digital files** <br>
Usually, if you right click on any computer file, you will see its metadata. This could consist of file name, file size, date of creation and modification, and type of file. 

**Books** <br>
Metadata is not only digital. Every book has a number of standard metadata on the covers and inside that will inform you of its title, author’s name, a table of contents, publisher information, copyright description, index, and a brief description of the book’s contents.


**Data as you know it** <br>
Knowing the content and context of your data, as well as how it is structured, is very valuable in your career as a data analyst. When analyzing data, it is important to always understand the full picture. It is not just about the data you are viewing, but how that data comes together. Metadata ensures that you are able to find, use, preserve, and reuse data in the future. Remember, it will be your responsibility to manage and make use of data in its entirety; metadata is as important as the data itself.


### Using metadata as an analyst
Now that you know what metadata is, it's time to explore why data analysts use it. You already know that data needs to be identified and described before it can help you solve a problem or make an effective business decision. 

Putting data into context is probably the most valuable thing that metadata does, but there are still many more benefits of using metadata. Here's one. <br>
<img width="341" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d50075e4-1e41-403a-9bf8-704fecc68a9e"> <br>
Metadata creates a single source of truth by keeping things consistent and uniform. We data analysts love consistency. We always aim for this kind of uniformity in our data and our databases. After all, data that's uniform can be organized, classified, stored, accessed, and used effectively. Plus, when a database is consistent, it's so much easier to discover relationships between the data inside it and the data elsewhere.

<img width="392" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/87afba8b-35d9-4568-abbe-b92aa824eee2"> <br>
Metadata also makes data more reliable by making sure it's accurate, precise, relevant, and timely. This also makes it easier for data analysts to identify the root causes of any problems that might pop up. The bottom line is, when the data we work with is high quality, it makes things easier and improves our results. 

<img width="389" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6f88dd5b-8599-45da-a6a0-e967eccb0e09"> <br> 
One of the ways data analysts make sure their data is consistent and reliable is by using something called a metadata repository. A metadata repository is a database specifically created to store metadata. <br>
Metadata repositories can be stored in a physical location, or they can be virtual, like data that exists in the cloud. These repositories describe where metadata came from, keep it in an accessible form so it can be used quickly and easily, and keep it in a common structure for everyone who may need to use it. 

<img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f4fa59e7-37dd-462b-a2bb-af7308725938"> <br>
Metadata repositories make it easier and faster to bring together multiple sources for data analysis.  <br>
<img width="400" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4638c206-f3a3-44e2-8907-9fb491ef60ff"> <br>
They do this by describing the state and location of the metadata, the structure of the tables inside, and how data flows through the repository. They even keep track of who accesses the metadata and when.

Here's a real-world example. As a healthcare analyst at Google, I use second and third-party data. As you learned, second-party data is data that's collected by a group directly from its audience and then sold. <br>
Third-party data comes from outside sources, which are not the original collectors of that data. They get it from websites or programs that pull the data from the various platforms where it was originally generated. It's a bit complex, but the main thing to remember is that third party data doesn't come from inside your own business.

 If my team needs to work with data that wasn't created at Google, that means we sometimes don't know very much about its quality and credibility, but we need to be certain that our data can be trusted and was collected responsibly. After all, if the data is unreliable, our results can be unreliable too. That's why understanding the metadata of the external database is so important. It lets us confirm that the data is clean, accurate, relevant, and timely. This is particularly important if the data comes from another organization. <br>
One other important step when working with external data is confirming that we're allowed to use it. We'll often reach out to the owner to make sure we can access or purchase it. 

To sum up, metadata repositories are useful for all these reasons. Plus, they help ensure that my team is pulling the right content for the particular project and using it appropriately. We can confirm this because the metadata clearly describes how and when the data was collected, how it's organized, and much more. 

 Soon you'll learn even more about using metadata in data analytics, and if you're finding metadata particularly fascinating, you'll discover some really exciting career choices that focus on metadata. Stay tuned.

<img width="852" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3a9324f3-97f9-4e9c-a5e4-3365960f7e83"> <br>
<img width="847" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7fbab9cf-f435-4beb-8928-898918de1774">


### Metadata management
Metadata and metadata repositories are very powerful tools in the data analyst toolbox. As we discussed previously, data analysts use them to create a single source of truth, keep data consistent and uniform, and ensure that the data we work with is accurate, precise, relevant, and timely. These tools also make it easier to access and use data by standardizing our processes.

We'll explore more components of metadata and learn how metadata analysts work to keep things organized. <br>
We know that the amount of data out there continues to grow, but lots of businesses just aren't using their data. Sometimes, they don't know what they have, sometimes they can't find it or sometimes a business just doesn't trust it. <br>
Especially in bigger companies, data can span numerous different processes and systems. And pulling together data from so many places can be a big challenge. 


<img width="92" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/aa44a57a-d714-4dab-ae0d-8394e6181098"> <br>
<img width="190" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e1d1475e-91e1-4f32-b88b-1fd5b652bddb"> <br>
<img width="167" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0c2910bf-f093-4741-b411-8497691d8e5c"> <br>
For example, let's say a company starts out with a traditional data storage system in its offices. <br>

<img width="185" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a62efe13-5c8c-4245-baf8-4a0b6cd524dd"> <br>
But then, as the amount of data it owns continues to expand, cloud storage is needed too. <br>

<img width="256" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c3daf76d-fe86-4ba3-94e0-98043c92b3e6"> <br>
Plus, this company could also be accessing and using second or third party data from a partner organization. <br>
Each of these systems has its own rules and requirements, so each organizes the data in a completely different way, adding even more complexity. It's no wonder so many organizations struggle to find the right data at the right moment. 

<img width="424" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2fb852cd-09bb-4921-8ef5-d291820135c6"> <br>  
On the other hand, metadata is stored in a single, central location and it gives the company standardized information about all of its data. 
> This is done in two ways. <br>
>> <img width="250" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/287f3d5b-269f-46fd-aa23-f950d548dafd"> <br>
First, metadata includes information about where each system is located and where the data sets are located within those systems. <br>
Second, the metadata describes how all of the data is connected between the various systems. 

Another important aspect of metadata is something called data governance. <br>
<img width="391" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8ac0588b-31b1-4943-83d7-55fecbdd9e3d"> <br>
 Another important aspect of metadata is something called data governance. <br>
Data governance is a process to ensure the formal management of a company’s data assets. This gives an organization better control of their data and helps a company manage issues related to data security and privacy, integrity, usability, and internal and external data flows. <br>
 It's important to note that data governance is about more than just standardizing terminology and procedures. It's about the roles and responsibilities of the people who work with the metadata every day.

<img width="313" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9f5ee834-ff02-4895-9c8d-ce04500be190"> <br>
<img width="217" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fd9bd7a0-39dd-4f81-9a73-c0d2d06f323a">
These are metadata specialists, and they organize and maintain company data, ensuring that it's of the highest possible quality. These people create basic metadata identification and discovery information, describe the way different data sets work together, and explain the many different types of data resources. 

<img width="389" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8fc4514d-23ed-4b65-a677-47685b664302"> <br>
Metadata specialists also create very important standards that everyone follows and the models used to organize the data. <br>
There's one thing they all have in common. Whether they work at a tech company, a nonprofit association, or a financial institution, metadata analysts are great team players. 
<img width="226" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/56312aad-69b9-49e9-9a8f-b82e7e6cb2c0"> <br>
They're passionate about making data accessible by sharing with colleagues and other stakeholders. 

 If you're looking for a role that encourages you to explore all the data that the digital world has to offer, following the path to becoming a metadata analyst may be the right choice for you. <br>
But either way, businesses of all kinds face market trends and competition, and they need to understand why one process works while another doesn't. Data analytics allows them to answer key questions and keep improving.


### Megan: Fun with metadata
"My name is Megan, and I am an agency measurement lead here at Google. Basically, I help to demystify measurement and analytics for advertising agencies. So people that are tasked with executing media plans for advertisers but also people that are interested in measuring the impact that media is having for their clients. So I've been doing this for about 17 years now and have seen a lot of evolution in the space from data availability, from different modeling techniques becoming more advanced but also more accessible, and it's just been a really cool journey to see how it's evolved, how analytics has become more mainstream, and how people are getting more excited about it. <br>
<img width="376" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b7226c75-f2d1-4f1b-8d5b-5c8a5e5f118d"> <br> 
Metadata is basically the key to your larger data set. It helps describe what's in the rows and columns of the data that you'll be working with. Metadata is kind of a shorthand or a CliffsNotes version of a much more complex set of information. It can be helpful in just kind of helping you get a handle on what's in a single data set that you may have access to.

It's an important part of the discovery process of any analytics project as you're working with either a client or a vendor to understand the resources that you'll have to address a problem and what might be missing. It just gives you the keys to unlock that data in a really simple and straightforward way and is a great communication tool. <br>

When I was working for an advertiser, one of the things that we were trying to do was build something called a data lake. So essentially, this is bringing together all of the sources of data that you might want to use in an analysis into one place, which can be really, really tricky. <br>
One of the benefits of metadata was figuring out where we had sources that may overlap, where we had data sources that had things in common. And what the unique pieces of information were that we were getting from each of those data sets. <br>
<img width="425" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/808c498c-e701-4347-9208-e2deaef9c295"> <br>
 So as we thought about tackling this really huge and important project, we were able to use metadata to quickly and easily get to the basic constructs that we were trying to tackle. <br>
 When you're working with people who maybe don't have analytics as their day job, getting that "aha" moment, helping them understand how measurement and analytics are tools that can help them achieve their goals, is really important. And just getting to that idea of you made something that was previously inaccessible a little bit more accessible for that team and something they feel comfortable putting into practice is really important and really kind of a great way to come out of a partnership."


### Practice Quiz: metadata
<img width="564" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/61da9abc-d882-45ae-a0f3-ad1e87909dfb"> <br>
<img width="525" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/96e62656-ba19-4c8c-a3e4-5afb977a4327"> <br>
<img width="564" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dbfd080d-d72f-4a56-80c5-10c6f888f258"> <br>
<img width="562" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/83b778aa-7c7f-4eb3-88cc-b214ee8fcb52">


## Accessing different data
### Working with more data sources
we'll discuss the different places data analysts go to connect with data. There's all kinds of data out there and it's important to know how to access it. 

<img width="416" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dc289a8b-799b-4998-90f8-cb387a86ab4a"> <br>
Earlier, you learn that there are two basic types of data used by data analysts: internal and external. Internal data is data that lives within a company's own systems. It's typically also generated from within the company. You may also hear internal data described as primary data. 

<img width="354" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0cd0eef0-5cab-41ba-8db1-b89840e72f8a"> <br>
External data is data that lives and is generated outside an organization. It can come from a variety of places, including other businesses, government sources, the media, professional associations, schools, and more. External data is sometimes called secondary data. <br>

Gathering internal data can be complicated. Depending on your data analytics project, you might need data from lots of different sources and departments, including sales, marketing, customer relationship management, finance, human resources, and even data archives. 

But the effort is worth it. Internal data has plenty of advantages for a business. It provides information that's relevant to problems you're trying to solve, and it's free to access because the company already owns it. <br>
With internal data, analysts can work on all data projects without ever looking beyond their own walls. But sometimes internal data doesn't give you the full picture. <br>
 In those cases, data analysts can turn to external data and apply that information to their analysis. For instance, as healthcare analysts, we often partner with other healthcare organizations or nonprofits and use their data to create deeper analyses and add some more industry-level perspective.

 Earlier, you learned that openness has created a lot of data for analysts to use, largely through open data initiatives. <br>
<img width="344" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2e8bc54c-4a44-4b13-9802-03dd4eae09e6"> <br>
 As a reminder, openness or open data refers to the free access, usage and sharing of data. 
> <img width="443" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a46eac13-5a47-4f80-96aa-77c5b068ffb9"> <br>
<img width="438" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/be33fa0d-5e5d-42e7-a221-147f67bdc798"> <br>
 For example, the United States government makes hundreds of thousands of data sets available to the public on Data.gov. These data sets contain information on weather patterns, educational progress, crime rates, transportation, and much more. There are lots of reasons for these open data initiatives. <br>
One is to make government activities more transparent, like letting the public see where money is spent. It also helps educate citizens about voting and local issues. <br>
Open data also improves public service by giving people ways to be a part of public planning or provide feedback to the government. <br>
Finally, open data leads to innovation and economic growth by helping people and companies better understand their markets.

Google actually hosts lots of public databases with information on science, transportation, economics, climate, and more. <br>
As an example, a bike sharing company could use traffic data from within our public transportation database to see where the roads are busiest, then choose those locations for their bikes in order to reduce cars on the road and give people another transportation option. 

Now you're familiar with internal and external data and how you can access both. Coming up, we'll learn how to import all the data you collect from different sources into a spreadsheet.


### From external source to a spreadsheet

When you work with spreadsheets, there are a few different ways to import data. This reading covers how you can import data from external sources, specifically: <br>
- Other spreadsheets
- CSV files
- HTML tables (in web pages) 

**Importing data from other spreadsheets**
In a lot of cases, you might have an existing spreadsheet open and need to add additional data from another spreadsheet. 

**Google Sheets**
In Google Sheets, you can use the IMPORTRANGE function. It enables you to specify a range of cells in the other spreadsheet to duplicate in the spreadsheet you are working in. You must allow access to the spreadsheet containing the data the first time you import the data.

_**The URL shown below is for syntax purposes only. Don't enter it in your own spreadsheet. Replace it with a URL to a spreadsheet you have created so you can control access to it by clicking the Allow access button.**_

<img width="542" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1c1396b6-c574-4437-839d-2b18e11109b3"> <br>

Refer to the Google Help Center's [IMPORTRANGE](https://support.google.com/docs/answer/3093340?hl=en&ref_topic=9199554)
 page for more information about the syntax. There is also an example of its use later in the program in [Advanced functions for speedy data cleaning](https://www.coursera.org/learn/process-data/supplement/PLnRS/advanced-functions-for-speedy-data-cleaning).


**Microsoft Excel**
To import data from another spreadsheet, do the following:  

**Step 1**: Select **Data** from the main menu. <br>
**Step 2**: Click **Get Data**, and then select **From File** within the toolbar. In the drop down, choose **From Excel Workbook** <br>
**Step 3**: Browse for and select the spreadsheet file and then click **Import**. <br>
**Step 4**: In the Navigator, select which worksheet to import. <br>
**Step 5**: Click **Load** to import all the data in the worksheet; or click **Transform Data** to open the Power Query Editor to adjust the columns and rows of data you want to import. <br> 
**Step 6**: If you clicked Transform Data, click **Close & Load** and then select one of the two options: <br>
- **Close & Load** - import the data to a new worksheet
- **Close & Load to**... - import the data to an existing worksheet <br>
If these directions do not work for the version of Excel that you have. Visit this free online training center, [Microsoft Excel for Windows Training](https://support.microsoft.com/en-us/office/excel-video-training-9bc05390-e94c-46af-a5b3-d7c22f6990bb), you will find everything you need to know, all in one place. <br>
If you are using Numbers, search the [Numbers User Guide](https://support.apple.com/guide/numbers/welcome/mac) for directions.


**Importing data from CSV files**

**Google Sheets** <br>
**Step 1**: Open the File menu in your spreadsheet and select Import to open the Import file window. <br>
<img width="318" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/22626d18-d22e-4291-80e5-e13bdc9d1ce6"> <br>

**Step 2**: Select Upload and then select the CSV file you want to import.
<img width="562" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/34281aac-8754-4270-9388-b9a75d8cd023">

**Step 3**:  From here, you will have a few options. For **Import location**, you can choose to replace the current spreadsheet, create a new spreadsheet, insert the CSV data as a new sheet, add the data to the current spreadsheet, or replace the data in a specific cell. The data will be inserted as plain text only if you uncheck the Convert text to numbers, dates, and formulas checkbox, which is the default setting. Sometimes a CSV file uses a separator like a semi-colon or even a blank space instead of a comma. For **Separator type**, you can select Tab or Comma, or select Custom to enter another character that is being used as the separator. <br>
<img width="479" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c2711a74-8f15-41b2-b914-e48c4a44977d">

**Step 4**: Select **Import data**. The data in the CSV file will be loaded into your sheet, and you can begin using it!

**Note**: You can also use the **IMPORTDATA** function in a spreadsheet cell to import data using the URL to a CSV file. Refer to Google Help Center's 
[IMPORTDATA](https://support.google.com/docs/answer/3093335?hl=en) page for more information and the syntax.


**Microsoft Excel** <br>
**Step 1**: Open a new or existing spreadsheet

**Step 2**: Click Data in the main menu and select the **From Text/CSV** option.

**Step 3**: Browse for and select the CSV file and then click **Import**.

**Step 4**: From here, you will have a few options. You can change the delimiter from a comma to another character such as a semicolon. You can also turn automatic data type detection on or off. And, finally, you can transform your data by clicking **Transform Data** to open the Power Query Editor.

**Step 5**: In most cases, accept the default settings in the previous step and click **Load** to load the data in the CSV file to the spreadsheet. The data in the CSV file will be loaded into the spreadsheet, and you can begin working with the data.

If these directions do not work for the version of Excel that you have. Visit this free online training center, [Microsoft Excel for Windows Training](https://support.microsoft.com/en-us/office/excel-video-training-9bc05390-e94c-46af-a5b3-d7c22f6990bb), you will find everything you need to know, all in one place.

If you are using Numbers, search the [Numbers User Guide](https://support.apple.com/guide/numbers/welcome/mac) for directions.


**Google Sheets** <br>
In Google Sheets, you can use the IMPORTHTML function. It enables you to import the data from an HTML table (or list) on a web page. <br>
<img width="543" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7b9eabc1-fc00-4c41-b1f4-09b2533358cd"> <br>
Refer to the Google Help Center's [IMPORTHTML](https://support.google.com/docs/answer/3093339?hl=en) page for more information about the syntax. If you are importing a list, replace "table" with "list" in the above example. The number 4 is the index that refers to the order of the tables on a web page. It is like a pointer indicating which table on the page you want to import the data from. 

_**You can try this yourself!**_  In blank worksheets, copy and paste each of the following IMPORTHTML functions into cell A1 and watch what happens. You will actually be importing the data from four different HTML tables in a Wikipedia article: [Demographics of India](https://en.wikipedia.org/wiki/Demographics_of_India). You can compare your imported data with the tables in the article. <br>
- =IMPORTHTML("http://en.wikipedia.org/wiki/Demographics_of_India","table",1)
- =IMPORTHTML("http://en.wikipedia.org/wiki/Demographics_of_India","table",2)
- =IMPORTHTML("http://en.wikipedia.org/wiki/Demographics_of_India","table",3)
- =IMPORTHTML("http://en.wikipedia.org/wiki/Demographics_of_India","table",4)


**Microsoft Excel**
You can import data from web pages using the **From Web** option: 

**Step 1**: Open a new or existing spreadsheet.

**Step 2**: Click Data in the main menu and select the From Web option. 

**Step 3**: Enter the URL and click OK.

**Step 4**: In the Navigator, select which table to import.

**Step 5**: Click Load to load the data from the table into your spreadsheet.

If these directions do not work for the version of Excel that you have. Visit this free online training center, [Microsoft Excel for Windows Training](https://support.microsoft.com/en-us/office/excel-video-training-9bc05390-e94c-46af-a5b3-d7c22f6990bb), you will find everything you need to know, all in one place.

If you are using Numbers, search the [Numbers User Guide](https://support.apple.com/guide/numbers/welcome/mac) for directions.


### Importing data from spreadsheets and databases
At this point, you've learned all about internal and external data, and how to prepare it for use. Now, we'll go through the process of actually importing data from different sources. Sometimes you want to upload a spreadsheet from your files, such as a CSV file. 

<img width="419" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/67102e89-ca3e-45cb-977d-2a10c2e0d05c"> <br>
CSV stands for comma-separated values. A CSV file saves data in a table format. Now, let's bring that file into a fresh spreadsheet. <br> 
<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fcd4820e-f012-4a7a-b2c6-85e728bfb7f7"> <br> 
We'll start by selecting a file, then import. Then we'll choose to upload a file. <br> 
<img width="175" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/87e80820-833e-4d99-8261-075e305a5fb1"> <br> 
Navigate to it, open it and insert it as a new sheet. CSV files use plain text and they're delineated by characters. So each column or field is clearly distinct from another when importing. As you learned, CSVs are comma-separated, and usually the spreadsheet app will auto-detect those separations.
 
<img width="260" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2877b87b-efe0-4c90-92b1-18cdea6c8fa0"> <br>
 But sometimes, you might need to indicate that the separator is another character or a space by selecting the different options in this window. <br> 
Also, if you are planning to work with the data set, you would usually convert to text, numbers or other options here. But plain text is okay for reporting purposes. So we can leave those fields alone. Finally, select Import data.

<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/83681311-ebf8-4d69-b087-637dbfec5c6b">
Now our CSV file's ready to work with in our spreadsheet. <br>
I spend most of my time at work analyzing spreadsheets full of healthcare information. I typically start by looking at a larger data set. Then I pull a subset of it into a spreadsheet so I can work with it. Maybe I want to analyze year over year growth in user demand on Google Search for certain healthcare services, like telemedicine. Or maybe I want to look at data sets from external healthcare organizations or agencies for more insight into this trend. <br> 
 For example, with telemedicine, maybe I'll look at a spreadsheet that lists telemedicine providers. There are so many ways spreadsheets can help you find the insights you need. One source I use a lot is the World Health Organization's data repository.

> _The WHO data repository may change from time to time. Go to https://www.who.int/data/gho for the latest information and data._
>> <img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c9e0840d-9ff5-4e15-afb5-0d1631f7a03f"> <br> 
This is a place where anybody can access open-source data. <br>  
<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/514d198d-f4ed-471c-8878-35ba125bf50a"> <br> 
As you can see, there's tons of data available. You can search by theme, category, indicator and country. <br>  
<img width="285" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/699dfa55-da1c-4039-a5bf-cee83bfdea2a"> <br> 
You can also access World Health Organization metadata if you want to learn more about the data in the repository. <br>
<img width="476" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1820318b-d745-4294-b424-60c4717b0c7d"> <br>
 For our example, we'll look at medical doctors by country and year. <br>
<img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/53871e7c-c14d-406e-a2e9-e6fb114dd377"> <br>
This information would be useful for a data analysis project looking into how many doctors are available to treat patients within a certain population compared to other populations. <br>
<img width="448" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a2b99ef8-3236-4a34-a30c-225f694bc8a4"> <br>
To get this data, we'll start on this webpage, which contains the data set we want. Then we'll download the data as a CSV file. <br>
<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/52b58950-6e1b-4397-b883-87df6c8ded8f"> <br>
Then open a new spreadsheet and import the file by selecting File, Import. Next, upload your file and select Import Data. <br>
<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f15e3284-a74e-4af2-8502-188c47a3f969"> <br>After reviewing the data to make sure it looks clean, we can title it and begin our work.

 I know this is a lot of information to take in, but you'll get much more comfortable with this the more you practice. Coming up, we'll learn how to sort and filter your data to focus on the information relevant to you.

<img width="400" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1a33b8df-83e0-4dc1-8f3d-c38aee92c2d3"> <br>
<img width="419" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/78c46509-2865-486c-89f4-3583c81cf012"> <br>
> CSV files use plain text and are delineated by characters, such as a comma. A delineator indicates a boundary or separation between two things.


### Exploring public datasets

**Open data** helps create a lot of **public datasets** that you can access to make data-driven decisions. Here are some resources you can use to start searching for public datasets on your own: <br>
- The [Google Cloud Public Datasets](https://cloud.google.com/public-datasets)
 allow data analysts access to high-demand public datasets, and make it easy to uncover insights in the cloud. <br>
- The [Dataset Search](https://datasetsearch.research.google.com/)
 can help you find available datasets online with keyword searches. <br> 
- [Kaggle](https://www.kaggle.com/datasets?utm_medium=paid&utm_source=google.com+search&utm_campaign=datasets&gclid=CjwKCAiAt9z-BRBCEiwA_bWv-L6PpACh6RzmrJjQjmNGCCE7kky1FCtc6Jf1qld-4NwDMYL0WsUyxBoCdwAQAvD_BwE) has an Open Data search function that can help you find datasets to practice with. <br> 
- Finally, [BigQuery](https://cloud.google.com/bigquery/public-data) hosts 150+ public datasets you can access and use. 


**Public health datasets** <br>
1. [Global Health Observatory data](https://www.who.int/data/collections): You can search for datasets from this page or explore featured data collections from the World Health Organization. <br>
2. [The Cancer Imaging Archive (TCIA) dataset](https://cloud.google.com/healthcare/docs/resources/public-datasets/tcia): Just like the earlier dataset, this data is hosted by the Google Cloud Public Datasets and can be uploaded to BigQuery. <br> 
3. [1000 Genomes](https://cloud.google.com/life-sciences/docs/resources/public-datasets/1000-genomes): This is another dataset from the Google Cloud Public resources that can be uploaded to BigQuery.


**Public climate datasets** <br>
1. [National Climatic Data Center](https://www.ncei.noaa.gov/products): The NCDC Quick Links page has a selection of datasets you can explore. <br>
2. [NOAA Public Dataset Gallery](https://www.climate.gov/maps-data/datasets): The NOAA Public Dataset Gallery contains a searchable collection of public datasets.


**Public social-political datasets** <br>
1. [UNICEF State of the World’s Children](https://data.unicef.org/resources/dataset/sowc-2019-statistical-tables/)
: This dataset from UNICEF includes a collection of tables that can be downloaded. <br>
2. [CPS Labor Force Statistics](https://www.bls.gov/cps/tables.htm)
: This page contains links to several available datasets that you can explore. <br> 
3. [The Stanford Open Policing Project](https://openpolicing.stanford.edu/)
: This dataset can be downloaded as a .CSV file for your own use. 


### Practice Quiz: accessing data sources
<img width="309" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/368f9e26-e96d-40b6-bcb0-333012414906"> <br>
<img width="493" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9b1277a7-9028-4a0b-aaee-9ccf19d0cc88"> <br> 
<img width="584" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/050987e8-daeb-407f-94d6-bc56743ffced"> <br>


## Sorting and filtering
### Sorting and filtering
 You've learned about both internal and external data. Now I'll show you how to focus on only the data that's relevant to the problem you're trying to solve. <br>

This is useful if you're working with a very large complex spreadsheet, which data analysts encounter all the time. Having lots of data can make it difficult to quickly find and analyze the information you need. <br>
No two analytics projects are the same. Often data analysts process, view, and use data very differently, even if it comes from the exact same source.

 Here's an example. Check out this spreadsheet that shows a company's sales reps and where they work. <br>
template: [Sales Rep Cities, States, and Parts](https://docs.google.com/spreadsheets/d/1RUVIQXNUoAzfxvnts7ja-pjxXUEwGY6J0BvFmiWK3rA/edit?resourcekey=0-T3uWtXIzi3SN1AB2Rf981Q) <br>

<img width="344" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/95f3290f-6dd1-43d0-ada8-82185ccc7013"> <br>
Different data analysts might want different information from the spreadsheet, and that's where sorting and filtering comes in. Sorting and filtering the data in a spreadsheet helps us customize the way data is presented. They can also organize data so analysts can zoom in on the pieces that matter. Think of it like a magnifying glass for our data. 

<img width="389" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0a0f8cbc-7550-4e43-aea4-90795cff7db4"> <br> 
 Let's begin with sorting. Sorting involves arranging data into a meaningful order to make it easier to understand, analyze, and visualize. <br>
<img width="262" alt="image" src="https://github.com/Forestreee/Data- Analytics/assets/127470270/37dacc04-4299-4ae9-9abe-4a133d63e5c6"> <br>
 Data can be sorted in ascending or descending order, and alphabetically or numerically. <br> 
Sorting can be done across all of a spreadsheet or just in a single column or table. You can also sort by multiple variables. For instance, if our data set contains both city and state fields, we can sort first by city and then by state.

<img width="335" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3ac839a0-c736-480d-87d4-66d53f0f20af"> <br>
<img width="316" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3ac21614-fc57-4af1-8e75-192cf47c19c0"> <br> 
<img width="344" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d453d834-dffc-4b9e-8b0a-7a995c511a09"> <br>
Anytime you're sorting data, it's always a good idea to freeze the header row first. To do this, we'll highlight the row. Then from the view menu, choose freeze and one row. This locks the row in place. Now when we scroll down the sheet, the header row stays visible so we know the category of each column.

Looks good to me. Now let's sort the entire spreadsheet. We'll sort by city first. To do this, select the city column,
<img width="323" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/69082eb6-afac-4cea-9893-eeb4fe2c1ebd"> <br> 
<img width="350" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/64ec62a9-0e81-40aa-9b4d-0e8e2275ff89"> <br> 
This will sort all the columns from A to Z by row, with the selected column being the primary sort criteria. The cities are now sorted alphabetically, and they're still grouped with the corresponding states, sales reps, and auto parts. <br>
<img width="317" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/342f95c2-5cbf-4cad-95e5-4831106898c4"> <br>
The details across each row are automatically kept together when sorting a particular section, as you can see here.

Multiple criteria sorting is another very useful data analysis tool. For instance, let's say we want to see a list of sales reps by the cities and states in which they work. First, we select the entire data set, <br>
<img width="476" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ce843a70-05ef-4a49-9b07-5dbe42ac6e07"> <br>
> _The menu option has slightly changed. Select **Data** and **Sort range**, and then choose **Advanced range sorting options** to view the dialog box shown._ <br>

<img width="263" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3dbfc541-8285-42dd-b0fb-ffedf1a7196f"> <br>
then choose data and sort range. In the dialog box, make sure that "Data has header row" is highlighted. That way row A, city, states, sales rep, and auto parts won't be part of the sort. 
Then in the sort by drop-down menu, select state and the sort order A to Z. <br>
<img width="393" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6d2d7b36-2cfa-4f4b-ba6c-ad546538ad5e"> <br> 
Now add another sort column. In the "then by" drop-down, select city and the sort order A to Z. Finally, select Sort.

Now we can search the data to easily find a sales rep who works in a particular state and city. Sorting is useful when you want to look at everything in a spreadsheet in alphabetical or numerical order. <ㅠㄱ>
 But sometimes data analysts want to isolate a particular piece of information. To do this, they use a filter. <br>
<img width="450" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/af5481c5-b698-4776-8ddf-079543cb790c"> <br>
 Filtering means showing only the data that meets a specific criteria while hiding the rest. A filter simplifies a spreadsheet by only showing us the information we need.

<img width="340" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6badfe1b-b81b-49f3-9ec1-9e1352a4be73"> <br>
For example, we could add a filter to see only the sales reps who worked with a particular product. <br>
<img width="322" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/abd6b513-cadb-455e-b0bc-67bcf560af29"> <br>
 To do this, we first select Data and Create a filter. Choose the column with the data we need. In this case, Auto Parts. Filter buttons will appear in the corner of each column header. To filter our spreadsheet by auto part, click the button in the Auto Parts header. <br>
<img width="292" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3e255358-e7bd-4427-8b2a-fc7761833690"> <br>
 In this example, let's say we want to only see sales reps who worked with rims. Remove the check marks from the categories we don't want to see, which is everything except for rims. Then select okay. <br>
<img width="414" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ddada164-5b77-4896-a9cf-48d1c8e84a99"> <br>
The filter temporarily hides anything that doesn't meet the condition. <br>
<img width="368" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/123679a1-dd38-4d36-949f-c50fdf556c4c"> <br>
<img width="268" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e2fdeae3-f9fd-4db1-bb7a-b8ea5098e049"> <br>
 But note that, even though they aren't visible, they're still there. When it's time to view the entire area spreadsheet again, simply turn off the filter.

Sorting and filtering are very important tools in the data analyst's toolbox. In the next video, you'll discover even more ways to narrow in on the exact information you need for any data analysis project.


### Clean data in spreadsheets with sorting and filtering
<img width="703" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/406eff72-1df2-4979-9512-329547926f02"> <br>
**What you will need** <br> 
To get started, access the spreadsheet that contains the data. [spreadsheet](https://docs.google.com/spreadsheets/d/1RUVIQXNUoAzfxvnts7ja-pjxXUEwGY6J0BvFmiWK3rA/edit?usp=sharing&resourcekey=0-T3uWtXIzi3SN1AB2Rf981Q).


**Clean your data** <br>
<img width="719" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1369d62-f01c-443b-b95b-9b36b2c48744"> <br>
<img width="707" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/da434a46-b6f9-4882-bd8d-f9562eb89b42">


**Removing incorrect data** <br> 
<img width="712" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f30d9865-8d2f-4b10-b5d5-e897a2121b81"> <br>
<img width="712" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/75291244-c4e8-4559-8e55-64f6627864ad">


**Filling in missing data** <br>
<img width="706" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/097cf709-216d-4cc9-b125-57fa30bcc26f"> <br>
<img width="710" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4db85a11-0ad3-4240-93b8-689d649b416a">


**Converting data** <br>
<img width="710" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/35ac7e49-b93f-499c-8b50-52e8c1fee4f0"> <br>
<img width="700" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4cb49fab-a157-4eab-9f4f-308c11da0f02"> <br>

<img width="655" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1543786e-f4fd-4f59-995c-04f8910042c0"> <br>
<img width="707" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ee90d36c-bd5f-4b42-a0af-8cc2e70b8667">


### Considering databases and spreadsheets for sorting and filtering
<img width="709" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c0b16db1-139a-4ae9-8d8b-5daae8c14191"> <br>
<img width="692" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7e6e5182-45ca-4b2e-a377-3c597a964c5a"> <br> 
<img width="692" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/72d5fb71-cf4f-45dc-bd76-3412c415ed9f"> <br> 


### Practice Quiz: sorting and filtering
<img width="591" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c5437462-239b-4ec7-8ef0-7425ace4f444"> <br>
<img width="597" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4c2bf5b3-53a3-4a8a-8918-6ab0f6979ed7"> <br> 
<img width="582" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/01c2ffaf-ff77-48fe-804f-6444fcd1baa7"> <br> 
<img width="575" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8c82f16e-6c5d-4e28-b33a-1180302ddfae"> <br>


## Working with large datasets in SQL
### Setting up BigQuery, including sandbox and billing options
Throughout this course, you've seen how BigQuery can be used to view and analyze data from tons of sources. Now we're going to explore the different account tiers that BigQuery offers, so you know how to choose the right one for your needs, and how you can access them. <br>


Throughout this course, you've seen how BigQuery can be used to view and analyze data from tons of sources. Now we're going to explore the different account tiers that BigQuery offers, so you know how to choose the right one for your needs, and how you can access them. <br>
BigQuery is offered to you at no charge. There are paid options available, but we won't need them for the activities in this course. Instead, we're going to talk about two account types: sandbox, and free trial. <br>
<img width="104" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/01a72c68-16e4-4787-af0f-68137941ff50"> <br>

<img width="331" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/659eb9d3-c8d7-4654-b8d8-31d0e7d2bee3"> <br>
A Sandbox account is available at no charge and anyone with a Google account can log in and use it. There are a couple of limitations to this account type.
> For example, you get a maximum of 12 projects at a time. This means that if you want to make a 13th project, you'll have to delete one of your original 12. <br>
 It also doesn't allow you to insert new records to a database or update the field values of existing records. <br>
These Data Manipulation Language or DML operations aren't supported in the sandbox. However, you won't need to do this in course activities. <br>
<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/78389179-a001-4ee3-a617-4b722d1eeb1d"> <br>
 You can read more about the limitations of a sandbox account in the BigQuery documentation. This is the account type we'll use for most of our activities. It's simple to set up. So, later, we'll walk through the steps required to create an account.

<img width="89" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/671db390-ef9d-4677-afd4-75c2b6904d22"> <br>
Before that though, we should talk about the other way to use BigQuery without charges. The Google Cloud free trial. The free trial gives you access to more of what BigQuery has to offer with fewer overall limitations.

<img width="297" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3f564f1b-107e-40b1-8acc-30cc4766a3e0"> <br>
The free trial offers $300 in credit for use in Google Cloud during the first 90 days. You won't get anywhere near that spending limit if you just use the BigQuery console to practice SQL queries. After you spend the $300 credit or after 90 days, your free trial will expire and you will need to personally select to upgrade to a paid account to keep working in Google Cloud. Your method of payment will not be automatically charged after your free trial ends. The free trial does require that you set up a payment option with Google Cloud. But unless you choose to opt-in for an account upgrade, it won't charge you. <br>
 However, it does require you to enter a payment type. So, we understand if you don't feel comfortable with this option. This is one reason the BigQuery sandbox account exists, so you don't have to enter any payment information. With either type of account, you can upgrade to a paid account at anytime and retain all of your existing projects.  If you set up a free trial account but choose not to upgrade to a paid account when your trial period ends, you can set up a free sandbox account at that time. <br>
However, projects from your trial won't transfer to your sandbox. It would be like starting from scratch. Just something to keep in mind.

<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a5a51aac-c1b8-4dda-ad3a-4d046ef83b10"> <br> 
Now we're going to set up your sandbox account, which you can change into a free trial or upgrade to a paid account if you choose. First, we'll go to the BigQuery sandbox documentation page. Then go to the upper right corner and log in to whichever Google account you want to use for the BigQuery sandbox account. 

<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/aefa77b1-1088-4499-a15a-ad3ccc5db4b1"> <br>
Then we'll select the "Go to BigQuery" button on the documentation page. This gives us a drop-down to select a country and to read the terms of service agreement. 

<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bab8efa5-b63a-4090-bb18-47fdf589beac"> <br>
This will bring us to the SQL workspace, which we'll be using an upcoming activities. Choose "Create Project" and name the project and give it an ID. <br>
<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e43f66bb-c5aa-434d-a6b0-766495b6329b"> <br> 
<img width="479" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f2d69a34-9f21-4e3a-974a-82d584e520cc"> <br> 
Choose "Create," and then "Done." <br>
<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/39802152-b47f-4ba9-b1af-9d539f7f137a"> <br>
There we have it. In the next session, we'll explore what each part of the SQL workspace does and how we'll use it in future activities. See you there. 


### Using BigQuery
[BigQuery](https://cloud.google.com/bigquery/docs) is a data warehouse on Google Cloud that data analysts can use to query, filter large datasets, aggregate results, and perform complex operations. 

An upcoming activity is performed in BigQuery. This reading provides instructions to create your own BigQuery account, select public datasets, and upload CSV files. At the end of this reading, you can confirm your access to the BigQuery console before you move on to the activity,

Note: Additional getting started resources for a few other SQL database platforms are also provided at the end of this reading if you choose to work with them instead of BigQuery.


**Types of BigQuery accounts** <br>
There are two different types of accounts: sandbox and free trial. A sandbox account allows you to practice queries and explore public datasets for free, but has additional [restrictions](https://cloud.google.com/bigquery/docs/sandbox#limits) on top of the 
[standard quotas and limits](https://cloud.google.com/bigquery/quotas). If you prefer to use BigQuery with the standard limits, you can set up a free trial account instead. More details: <br>
- A free sandbox account doesn’t ask for a method of payment. It does, however, limit you to 12 projects. It also doesn't allow you to insert new records to a database or update the field values of existing records. These data manipulation language (DML) operations aren't supported in the sandbox.
- A free trial account requires a method of payment to establish a billable account, but offers full functionality during the trial period. <br> 
With either type of account, you can upgrade to a paid account at any time and retain all of your existing projects. If you set up a free trial account but choose not to upgrade to a paid account when your trial period ends, you can still set up a free sandbox account at that time. However, projects from your trial account won't transfer to your sandbox account. It would be like starting from scratch again.


**Set up a free sandbox account for use in this program**
- Follow these [step-by-step instructions](https://cursive.io/shared/2da0e63f3-9de7-476f-997b-93fff70d7cb6) or watch the video, [Setting up BigQuery, including sandbox and billing options](https://www.coursera.org/learn/data-preparation/lecture/YCkys/setting-up-bigquery-including-sandbox-and-billing-options).
- For more detailed information about using the sandbox, start with the documentation, [Using the BigQuery sandbox](https://cloud.google.com/bigquery/docs/sandbox?hl=en_US). 
- After you set up your account, you will see the project name you created for the account in the banner and SANDBOX at the top of your BigQuery console. 
<img width="677" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ad356a6b-97c3-4764-a5b2-4be7380f17cc">


**Set up a free trial account instead (if you prefer)** <br>
If you prefer not to have the sandbox limitations in BigQuery, you can set up a free trial account for use in this program. <br>
- Follow these [step-by-step instructions](https://cursive.io/shared/2e98bf922-42d6-48c2-998f-6057389d0ccb) or watch the video, [Setting up BigQuery, including sandbox and billing options](https://www.coursera.org/learn/data-preparation/lecture/YCkys/setting-up-bigquery-including-sandbox-and-billing-options). The free trial offers $300 in credit over the next 90 days. You won’t get anywhere near that spending limit if you just use the BigQuery console to practice SQL queries. After you spend the $300 credit (or after 90 days) your free trial will expire and you will need to personally select to upgrade to a paid account to keep using Google Cloud Platform services, including BigQuery. **Your method of payment will never be automatically charged after your free trial ends.** If you select to upgrade your account, you will begin to be billed for charges. 
- After you set up your account, you will see My First Project in the banner and the status of your account above the banner – your credit balance and the number of days remaining in your trial period.
<img width="681" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/06079cac-8be6-47e2-95ad-31f98c2adebe">


**How to get to the BigQuery console** <br>
In your browser, go to [console.cloud.google.com/bigquery](https://console.cloud.google.com/bigquery).

Note: Going to [console.cloud.google.com](https://console.cloud.google.com/)
 in your browser takes you to the main dashboard for the Google Cloud Platform. To navigate to BigQuery from the dashboard, do the following: <br>
- Click the Navigation menu icon (Hamburger icon) in the banner.
- Scroll down to the BIG DATA section.
- Click BigQuery and select SQL workspace. <br>
Watch the [How to use BigQuery](https://www.coursera.org/learn/data-preparation/lecture/YWn81/how-to-use-bigquery) video for an introduction to each part of the BigQuery SQL workspace.


**(Optional) Explore a BigQuery public dataset** <br>
You will be exploring a public dataset in an upcoming activity, so you can perform these steps later if you prefer. <br>
- Refer to these [step-by-step instructions](https://cursive.io/shared/242bde9a6-5415-4ce0-bbae-7e875d14d927).


**(Optional) Upload a CSV file to BigQuery** <br>
These steps are provided so you can work with a dataset on your own at this time. You will upload CSV files to BigQuery later in the program. <br>
- Refer to these [step-by-step instructions](https://scribehow.com/shared/Uploading_a_CSV_file_to_BigQuery__3qDWEO9rS6iORNQN_rBFSw). 


**Getting started with other databases (if not using BigQuery)** <br>
It is easier to follow along with the course activities if you use BigQuery, but if you are connecting to and practicing SQL queries on other database platforms instead of BigQuery, here are similar getting started resources: <br> 
- [Getting started with MySQL](https://dev.mysql.com/doc/mysql-getting-started/en/): This is a guide to setting up and using MySQL. 
- [Getting started with Microsoft SQL Server](https://docs.microsoft.com/en-us/sql/relational-databases/tutorial-getting-started-with-the-database-engine?view=sql-server-ver15): This is a tutorial to get started using SQL Server.
- [Getting started with PostgreSQL](https://www.postgresql.org/docs/10/tutorial-start.html): This is a tutorial to get started using PostgreSQL.
- [Getting started with SQLite](https://www.sqlite.org/quickstart.html): This is a quick start guide for using SQLite.


### How to use BigQuery
We're going to learn about each part of the BigQuery SQL workspace so you can use it during this course and throughout your career as a data analyst. It's an extremely valuable and widely popular tool, so understanding how it works is super helpful.  Feel free to follow along on your screen as we explore BigQuery. You may notice that my screen appears a little different than yours, since BigQuery is constantly updating its interface. Don't worry if this happens as minor differences won't stop you from understanding the basics. 

<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ab6b9cbf-5e2f-4cc0-b10d-7f9e34e4686d"> <br> 
To begin, go to the BigQuery landing page, then login to the account you created earlier. <br> 
<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/43e66b79-5934-43c5-a06b-71135e09e2bd"> <br> 
To begin, go to the BigQuery landing page, then login to the account you created earlier. <br>

<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/51939c43-5ec5-44c5-b53f-5b58ddfd2fc4"> <br>
 To navigate to the SQL workspace, select the menu on the left side of the screen and scroll down to the Big Data header. Then hover over the BigQuery label and click ''SQL workspace'' from the drop-down. Now that we're in the SQL workspace, we're going to search for public datasets, select a dataset through the Data Explorer, run a query, and upload our own data for querying. <br> 

Follow these steps to find and pin the **bigquery-public-data**. <br> 
> _1. Navigate to the **Explorer** menu in BigQuery._ <br>
_2. Type the word **public** in the search box and enter._ <br>
_3  Click "Broaden search to all projects"_ <br>
_4. Find the **bigquery-public-data** and pin it._ <br>

<img width="483" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5e500681-0d66-4c53-854e-909a63e9b535"> <br> 
First, we'll search for a public dataset to use. To select a public dataset, navigate to the Explorer menu on the left side of the screen. Click the "Add Data" button in the upper right of the menu. Then in the drop-down menu, select "Explore public datasets." This will open the marketplace and show you available public datasets.

> _The NOAA Lighting Strike dataset is no longer available to all users. You will not need this specific dataset for future activities or quizzes. However, the same process for finding and using a public dataset still applies._

<img width="409" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6ef0d02f-5a72-43f8-874d-9c3d0b0c1c3d"> <br>
> Double-check that you have pinned public datasets to your Explorer pane, if it isn't listed, search by name for it.

Let's go to the search marketplace bar and search for noaa_lightning, a dataset we'll use in an upcoming activity. Click on the ''Cloud-to-Ground Lightning Strikes'' dataset. This will give us a description and preview of the dataset which captures observations about lightning activity and weather patterns in the United States. 

<img width="479" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4b70d7d6-1bc1-4509-8699-634f87114232"> <br> 
<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c8896699-412b-4410-90af-508d1f98c1f0"> <br>
Click "View dataset." This will bring you back to the SQL workspace and create a tab for the dataset. 

<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/201a92a9-d795-4ddc-969a-7d36375d495e"> <br>
We can then move back to the Editor tab we have opened, or click "Compose new query" to begin writing with SQL. On the left, notice that the BigQuery public data drop-down list is in the Explorer menu. 

![image](https://github.com/Forestreee/Data-Analytics/assets/127470270/631648a7-a3c1-4706-b1a5-08e35884646a)

<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ce3f7b07-c96d-4222-9815-d3f54a8f1b86"> <br> 
<img width="474" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/079394d4-6663-441d-8487-3d8a129c569a"> <br> 
<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/62e596f0-6b5c-4b21-a9da-153beafec28f"> <br>
We can click the arrow to expand the BigQuery data list and pick out a new dataset. Let's select the first dataset in the drop-down list, austin_311. When we do, it expands to show the table within the dataset. We can open the dataset for a preview. The Schema tab contains the names of each column in the dataset. The Details tab contains additional metadata, such as the creation date of the dataset. The Preview tab contains the first rows from the dataset. 

<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/641b34a2-dfcc-4019-b73c-a1c7884e3433"> <br> 
<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/44a38205-0ac0-4278-87aa-69bc0745e899"> <br> 
On this page, we can click "Query" to automatically create a new editor window with the template for a query already populated. From here, put an asterisk after Select, where our cursor pops up, then run the query. Congratulations, you ran a SQL query in BigQuery. The query you ran returned rows from the dataset which populate in a window beneath the editor interface. Results from any query you run will also display here. Now let's say you have the results of a survey that you want to upload to BigQuery and analyze using SQL.

<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/99f8ef63-8451-439b-b40c-5fb6e3b4ded9"> <br>
<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/797b6fb4-9261-4165-81a6-1aeb5784c843"> <br> 
To add your own data to BigQuery, choose the ID of the project you want to add to. Select the three vertical dots icon to open options for the project then choose "Create dataset." Name the dataset something that will help you identify it later, such as upload_test_dataset. Then click "Create dataset." 

<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/17edf66c-87c4-440e-8fa4-d72dfdfcf1ee"> <br>
Next, go to the Explorer menu and choose the three vertical dots next to the dataset under the Projects drop-down.
> <img width="689" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f57c1a78-7809-4d40-b61e-5e60b3cd7399">

<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d06fbcad-ab7a-4d1c-b1f5-aae98f6ee52e"> <br>
<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c0221a91-6a72-451f-a66c-7e3341d1c2b7"> <br>
<img width="457" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/50038de0-f83e-4d60-971f-72cccb37c5c8"> <br>
<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/82eff3eb-4b37-4cd4-95e6-1bfc3de9df6e"> <br>
 Now we'll select the icon for create table, which opens a pop-up window. Under Source and create table from, select "Upload" or whichever method you prefer to upload your data. Here, we can upload any data file, such as a CSV file. Let's give our table a helpful name such as test_table. Make sure that the schema is set to auto detect and select "Create table." 

There's more to come with BigQuery. Feel free to re-watch this video anytime and keep practicing. See you soon.


### Hands-on Guided Project: Select a New City Using BigQuery


### Practice Quiz: Introduction to BigQuery


### In-depth guide: SQL best practices


### Applying SQL


### Test your knowledge on using SQL with large datasets



