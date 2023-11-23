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


### Using metadata as an analyst


### Metadata management


### Megan: Fun with metadata


### Practice Quiz: metadata


## Accessing different data
### Working with more data sources


### From external source to a spreadsheet


### Importing data from spreadsheets and databases


### Exploring public datasets


### Practice Quiz: accessing data sources


## Sorting and filtering
### Sorting and filtering


### Clean data in spreadsheets with sorting and filtering


### Considering databases and spreadsheets for sorting and filtering


### Practice Quiz: sorting and filtering


## Working with large datasets in SQL
### Setting up BigQuery, including sandbox and billing options



### Using BigQuery


### How to use BigQuery


### Hands-on Guided Project: Select a New City Using BigQuery


### Practice Quiz: Introduction to BigQuery


### In-depth guide: SQL best practices


### Applying SQL


### Test your knowledge on using SQL with large datasets



