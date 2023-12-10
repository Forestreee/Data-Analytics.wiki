# Google Data Analytics Professional
# [Analyze Data to Answer Questions](https://www.coursera.org/learn/analyze-data/home/module/1)

# WEEK3 - Aggregating data for analysis
As part of your analysis, you’ll often have to combine data in order to gain insights and complete business objectives. In this part of the course, you’ll explore the functions, procedures, and syntax involved in combining, or aggregating, data. You’ll learn how to do this from multiple cells in spreadsheets and from multiple database tables using SQL queries.
## Learning Objectives
* Demonstrate an understanding of functions and procedures that may be used to combine data from multiple cells in a spreadsheets
* Demonstrate an understanding of functions and syntax to create SQL queries for combining data from multiple database tables
* Use VLOOKUP to query data, trim data, convert text data to numeric data, and create a summary table from a queried information


## VLOOKUP for data aggregation
### Aggregate data for analysis
Welcome back! In the next few videos, we'll explore something called data aggregation. 

<img width="398" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6e1804f0-0be7-4a45-95f1-4c4d175750a1"> <br>
Aggregation means collecting or gathering many separate pieces into a whole. 
For example, the Milky Way galaxy is an aggregation of stars, dust, and gases. 

<img width="460" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40864e92-e252-4994-82b8-af82c4022ca3"> <br>
So data aggregation is the process of gathering data from multiple sources in order to combine it into a single summarized collection. In data analytics, a summarized collection, or summary, describes identifying the data you need and gathering it all together in one place. 

<img width="331" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b81f927e-1ca7-4ce8-a373-09e1550f3815"> <br>
For example, let's say you have a cabinet full of different puzzles. One day, a shelf breaks, and all the boxes topple over, scattering the puzzle pieces everywhere. 

<img width="235" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3e5748e6-3d9a-4c2a-85f1-1c2298db0a92"> <br>
<img width="385" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a7045902-2360-410c-9cca-18e0fafdd925"> <br>
<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9cf79d78-9de0-40ab-9f41-136f46b4c18d"> <br>
To get each puzzle organized again, you need to identify the pieces that correspond to each particular puzzle, gather them together and put them back into their correct boxes. Only then can you work with these pieces and create a complete picture. 


<img width="339" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c683c5fb-9ebf-48f5-be4d-f3413f583de2"> <br>
So in data, the puzzle pieces represent the data that lives in different, separate datasets. Getting them organized is the aggregation process. Then the piles of pieces that complete a single puzzle become your summary. And finally, putting those pieces back together is like analyzing them to gain important insights. 

<img width="145" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c56a4531-492b-4321-9546-1e8d16343404"> <br>
Data aggregation helps data analyst identify trends, make comparisons and gain insights that wouldn't be possible if each of the data elements were analyzed on its own. 

<img width="464" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b62f867d-2626-417a-bca0-8ea6b9fd4d5e"> <br>
For instance, data on high school graduations for individual students can be aggregated into a single graduation rate for an entire class. Data can also be aggregated over a given time period to provide statistics, such as averages, minimums, maximums, and sums. 

> For example, that same yearly graduation rate data can be aggregated once again into a summary that shows us graduation rates for districts, states, and countries. 

> Here's another example. Let's say you had data on real estate sales in a particular neighborhood for each of the past 10 years. If you aggregated all of that data, you'd be able to discover the average price of a home in that area and how values have increased or decreased over time.

<img width="418" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2317b0d1-d56a-4944-9258-5b2c64bd49a8"> <br>
Functions are a big help in making data aggregation possible. You'll learn how to use some of the most common ones to create your summaries soon. 

<img width="94" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a6156e88-a7b7-44fc-b78c-bc3afeb6ead4"> <br>
In addition, we'll talk about aggregating data using something called a subquery. You've seen SQL in action, and you understand that a query is a request for information from a database. 

<img width="264" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b08ce5be-37bb-455d-af33-9b0d76064bb4"> <br>
So a subquery, also called an inner or nested query, is a query within another query. 

After the next several videos, you'll know how to aggregate data and understand the tools you'll be using along the way. Let's get started!



### Preparing for VLOOKUP
Hi, again. In this video, we'll prep our data for VLOOKUP, a data aggregation tool. 

<img width="457" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/66ca145d-4b28-4d7f-9247-b6157b6534b5"> <br>
As you learned before, data aggregation is the process of gathering data from multiple sources in order to combine it into a single summarized collection. Data aggregation can give you all kinds of information about the data you are looking at. <br>
> For example, in marketing, you can aggregate data from an ad campaign to see how it performed over time and for particular customers. Travel companies use data aggregation to figure out how much their competitors charge for a certain flight, hotel room, or rental car type. Then, they can make sure they price their own products as competitively as possible. 

One thing these businesses all have in common is that they can use VLOOKUP to help them achieve these goals. <br>
<img width="418" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ff218d84-31d0-4ae2-bd5e-5e8f5ef13dc1"> <br>
As a reminder, VLOOKUP stands for vertical lookup. Basically, it's a function that searches for a certain value in a column to return a corresponding piece of information. 

<img width="600" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c3e809a1-187b-4e81-a66a-dc4fdecd0208"> <br>
<img width="583" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0a18143a-8161-4996-9073-bb4948048b8a"> <br>
Earlier, we used VLOOKUP to take the value in one cell and search for a match in another. 

<img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9e80ec87-a00b-46be-99a5-16dd0433e9f7"> <br>
We were able to match a product code made up of numbers and letters that lived in one spreadsheet to the actual name of the product that lived in another. 

But before any of that can happen, we need to make sure our data is properly prepared. As you've heard many times, clean data is much more likely to give you accurate results. 

Let's start with the first common data-cleaning task: different data types. <br>
For example, a dataset might have dates formatted as numbers, or numbers represented as text strings instead of numeric values. When data is not in a consistent format or a format that the spreadsheet application recognizes, VLOOKUP won't know what to do with that data, and it will return an error. 

<img width="581" alt="image" src="https://github.com/Forestreee/Data- Analytics/assets/127470270/e1c83a4b-5be1-40d9-9c1f-e402223a974f"> <br>
<img width="579" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40a0a608-97b4-4e8b-86fc-c7b972544f86"> <br>
Earlier, you learned how to convert numbers to dates using the Format tool. 

Now, let's focus on converting text to numeric values. 

>> _Would you like to follow along with the instructor using the same spreadsheet? To use the spreadsheet template, click the link below_ <br>
[Converting numerical and text values](https://docs.google.com/spreadsheets/d/1EGwjKtU3594CPiOfHYIgYbPcEf1r-33MDVblUdDtglE/template/preview?resourcekey=0-VqjIc9-RS8nN7pkK0NVKLQ#gid=0)

<img width="588" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/93dad4c8-006b-4d34-b261-7d67e6dbb3f4"> <br>
To do this, you could use the Format menu to select a type of number, but you could also use the VALUE function. 

<img width="461" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/930913ad-22b6-4061-9221-29992ae8d93a"> <br>
VALUE is a function that converts a text string that represents a number to a numerical value. 

<img width="337" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/334de247-53f5-4b80-a2b3-0a41e3ecf6fc"> <br>
<img width="341" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/86696557-b7b7-4589-831e-4901293f1fb4"> <br>

Here's an example. In this spreadsheet, the numbers in column A are currently text strings. We can confirm this by running a simple SUM function. The syntax is equals SUM, open parenthesis, and then the items you want to add together. Here, it's A2 to A4. The colon says we're including everything between these two references. Now you can add a closed parenthesis and press Enter, or you can click and drag on the cells you want inside the parentheses to save a little bit of time. The result is zero. That's because the function doesn't work on text strings. 

<img width="342" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6e0464ef-ab1f-468e-86e4-23ccc409ae5b"> <br>
<img width="347" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ca42853d-591c-4e63-a2df-2d1f8d0b5423"> <br>
 But if we apply the VALUE function, it automatically converts that text to a numeric value. To do that, we'll type equals VALUE, then an open parenthesis. Inside, we reference the cell whose value we want to convert, in this case A2. Now if we close the parentheses and press Enter, you'll notice that the 1, 2, 3 is numeric. <br>
<img width="344" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cb4b0b08-6064-4304-a598-29958c57878b"> <br>
<img width="347" alt="image" src="https://github.com/Forestreee/Data- Analytics/assets/127470270/81233db4-9fde-4874-85d6-23ed2091d5a6"> <br>
If we drag it down the column, the 4, 5, 6 and 7, 8, 9 also become numeric. Now we can test it by running another SUM function. We'll type equals SUM and an open parenthesis, then B2, colon, and B4. B2, B3, and B4 are included in the sum. Close the parentheses and press Enter. Now it shows that the total is 1,368. 

<br>

<img width="151" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e4a34ba0-504e-4674-837c-9408fb0790a8"> <br>
The next common error comes from having extra spaces in your spreadsheet. As you've learned, when data is copied from one source to another, sometimes a few leading or trailing spaces tag along. These can cause problems when using VLOOKUP. <br>
<img width="378" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d9ab6c13-0482-484b-8e67-32a9535b93b5"> <br>
We want to make sure to use TRIM during the data- cleaning process. 
<img width="208" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a54d4751-01a8-43dd-b1a6-50ebe33dfc20"> <br>
<img width="327" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4fe7c18d-41dc-44f3-80b3-d12c6bccaf92"> <br>
TRIM automatically deletes any extra spaces added to the cell. 

<br>

<img width="126" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7f905d4f-7a7d-4942-a9ef-1215c7ddb816"> <br>
Another typical mistake in VLOOKUP, which you can easily catch during data cleaning, are duplicates. If there are duplicate rows in the search, it will return only the first match it finds. 

<img width="576" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a9aee42c-47fb-4097-a2d9-fd987d730302"> <br>
As you learned before, Remove duplicates is a tool that automatically searches for and eliminates duplicate entries from a spreadsheet. 

<img width="574" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/169cc12c-d7b8-4b1a-8b2f-33dcd1a1699f"> <br>
<img width="603" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c712ed50-f403-4976-b243-de5997b0b9f7"> <br>
<img width="578" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f8cc5bc6-abbf-48a7-9705-69c9e05b8afe"> <br>
Using Remove duplicates, as you saw in a video a little while ago, is a great way to get rid of duplicates and help make sure you find the right record during the lookup.

 It's always good to remember that clean data is the foundation that everything else is built on. VLOOKUP can be a very useful data-cleaning tool. 

In the next video, we'll keep exploring more ways you can use VLOOKUP. See you there.

<img width="725" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b0901593-dda2-412b-9ae1-a93217a859ea">



### VLOOKUP in action
Hi and welcome back. In a previous video, we talked about VLOOKUP for data cleaning. We also discussed the importance of preparing our spreadsheet before putting VLOOKUP to use. Now we're going to experience it in action. 

<img width="423" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/54be0255-5979-4f26-a498-2851130f1fbd"> <br>
As a quick reminder, VLOOKUP is a spreadsheet function that vertically searches for a certain value in a column to return a corresponding piece of information. 

<img width="308" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/349fad4e-6cd8-47be-94d2-a7342f658306"> <br>
Let's start with VLOOKUP syntax. This example, 103 is a value to search for. <br>
<img width="307" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a830e916-bc87-416b-b0df-6b95b12c42a4"> <br>
A2:B26 is the range that will be searched. <br>
<img width="302" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fed0a82b-9e72-400c-b58c-83f5d1f026fc"> <br>
As you may remember, VLOOKUP will not recognize column names such as A, B, or C. We use a number to indicate the column. <br>
<img width="306" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/761502ac-81c2-4055-9418-d0b678711eea"> <br>
Lastly, FALSE tells VLOOKUP to find an exact match. If this said true, the function will return only a close match, which might not be what we want. 

<br>

Now let's put VLOOKUP to use. One of the most common things data analysts do with VLOOKUP is populating data in one spreadsheet from another. Here's an example. Let's say we're working with data that exists in two different spreadsheets, but we need information from both in order to answer our business question. VLOOKUP can connect two sheets together on a matching column to populate one single sheet. 

>> _Would you like to follow along with the instructor using the same spreadsheet? To use the template for the spreadsheet, click the links below and select "Use Template." The template has two tabs for the worksheets, Employee Hours and Employee Rates._ <br>
[VLOOKUP in Action Example](https://docs.google.com/spreadsheets/d/1f39uwSgf7N-bgc5GMAtaSefUPw0EIaAB4eKau7t0SXU/template/preview?resourcekey=0-fTi9xv6oG-88MRHHfVkHGQ)

<img width="242" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/49b25a2c-506a-4eb4-8b62-e877828d73ea"> <br>
Check it out. In this spreadsheet, we have employee ID numbers and their rates of pay. 

<img width="227" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/009ea05b-2330-4121-a618-d258e2fee203"> <br>
In this spreadsheet we have the same employee ID numbers and how many hours each person worked. 


<img width="479" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4f86101f-07e6-44e5-93b8-d1fadbcab2e6"> <br>
We can use VLOOKUP to search for the rate of pay from the employee rates spreadsheet and add it to the employee hours spreadsheet. The formula is equals VLOOKUP open parentheses, then A2, which is the first employee ID number and the employee hours spreadsheet. Next, we add a comma, the name of the spreadsheet we want to search in, employee rates. **Be sure to put single quotation marks around the spreadsheet name and add an exclamation point after it. This is the way to reference the other spreadsheet.** Next, we add the range, which is A2 through B5. As you saw in a previous video, we can also choose to add dollar signs to lock the range with absolute cell references. This prevents them from changing when copying the formula to other cells. Add another comma, then a two. The two indicates that we want to search for a match in the second column, column B for rate of pay. Finally, one more comma and we add false to look up an exact match. 

<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d5fc7383-5f30-4a16-ad5b-5ecec8a78cad"> <br>
<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bc6319f8-c146-4cbb-a988-893de61ed6bf"> <br>
<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4dbb1080-079c-4a06-a186-0e2b093feb8f"> <br>
Drag the formula down the column and now we can use a simple multiplication formula to calculate each person's paycheck by multiplying hours worked by our newly created pay rate column. Great work. 

In an upcoming reading, you'll learn even more about VLOOKUP and access some helpful VLOOKUP reminders and resources. VLOOKUP is one of the more complicated functions, so keep practicing.

<img width="535" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b4677fa7-e162-4dfd-a097-c76f9e19ea05">



### Identifying common VLOOKUP errors
When people start out in data analytics, they often think that those of us who've been in the field for a while know everything. But trust me, we're all still figuring things out. And a lot of the time that means troubleshooting. Troubleshooting has to do with asking the right questions, and that's what we'll focus on in this video. We'll learn how you can use troubleshooting to solve all kinds of problems.

<img width="451" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fb13d631-2a7a-4317-a695-f89a2b472963"> <br>
 To do this, we'll need to talk about some of the limitations of VLOOKUP and then practice fixing some of the most common problems that data analysts face. 

Some of the troubleshooting questions I like to ask myself:  <br>
<img width="440" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/56093932-9b2c-4583-ab58-ab7d104a8dc6"> <br>
> How should I prioritize these issues? Trying to solve lots of problems all at once can feel overwhelming. I find it helps when you take things one at a time. 

> Next I ask, In a single sentence, what's the issue I'm facing? This helps to clarify what's really going on, so I don't get bogged down with extra details. <br>
After all, if you don't have a clear objective before looking at the data, you can find just about anything. It's always best to start with your own clear understanding of the situation. Then let the data tell you if you're on the right track or not. 

> The next question I ask myself is, What resources can help me solve the problem? The internet is one of the best resources out there. <br>
If you have a question, chances are thousands of others run into exactly the same thing. So a quick search can be really helpful. And it's good to remember that people are resources, too. Don't be afraid to ask questions. Not only is it a great way to learn, it can also help you build strong relationships with your colleagues. 

> And a final important question I think about: How can I stop this problem from happening in the future? <br>
If a new procedure or guideline can stop the same issue from popping up again, that's a great time-saver.


<img width="408" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5934b95c-f2df-4d00-bf45-64b53fd64120"> <br>
 All right. Let's start by noting that VLOOKUP only returns the first match it finds, even if there are lots of possible matches. 

<img width="372" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/90d1756a-8bab-451b-becd-4192dd45e66d"> <br>
Something else to keep in mind is that VLOOKUP can only return a value from the data to the right. It can't look left. Good news. There's a simple solution.  <br>
<img width="421" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1875596a-0e76-40ad-8d46-283832aa3be9"> <br>
<img width="418" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/215982b2-68b7-482c-aca1-40d89a45d101"> <br>
<img width="426" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/80db851c-c325-4eec-af63-cacb90e75dca"> <br>
Data analysts usually get around the problem by copying and pasting a column to the left of the data they want to look at. This way, the lookup value is in the leftmost column and the data they want is to the right of it.

<img width="405" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e50b82ca-0bf8-48f4-922c-5e7c300a3a34"> <br>
<img width="319" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1b346e1a-2e23-4d6a-b254-c5b18a1dfa68"> <br>
Here's another problem I see a lot. Let's say the first few rows of a VLOOKUP have returned the correct result. But when you drive the function down the column, problems start popping up.

This is probably because the table array part of the function hasn't been locked or made absolute.
<img width="375" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4bc52c0c-5b7e-4913-95e5-cc982469b113"> <br>
An absolute reference is a reference that is locked so that rows and columns won't change when copied.

<img width="436" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/77c2260b-83b5-4a26-bf3c-5bf456079f81"> <br>
<img width="378" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3d9ff8c2-9dad-44ba-90ad-fae6471fea2d"> <br>
 You can fix this issue by wrapping the table array in dollar signs. As you learned a while back, the dollar sign controls how the reference will be updated. They make sure that the corresponding part of the reference doesn't change. Something else that can throw off your VLOOKUP results are version control issues. In other words, a function worked perfectly at first, but then something in the spreadsheet it was referencing changed. For example, maybe a user inserted a column. 

<img width="221" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a5cdf219-1fd7-48ed-9c6e-1018b44be806"> <br>
<img width="192" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b760d719-7af2-4b8d-ab13-5f5501617e48"> <br>
<img width="307" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/63a4b176-1b7d-4078-8bd0-0243aabd61b8"> <br>
So now the columns in your function no longer direct VLOOKUP to the right place. When something like this happens, it'll return an incorrect value. 

<img width="437" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7b74e662-c2d5-4be4-aa9c-74ca808fee22"> <br>
There are a few actions data analysts can take to ensure this doesn't happen. First, lock the spreadsheet. This stops other people from making changes. To do this in Sheets, select Data, then Protected sheets and ranges. In other spreadsheet applications, there are other tools that do the same thing. 

<img width="256" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/74b158fe-8bcd-4b19-ae1c-2951e1a50482"> <br>
<img width="215" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/83ec49c2-bab8-4459-9726-5dc59c9ea751"> <br>
Next, choose what you want to protect. In this case, we want to protect the entire sheet. Then you can set permissions to either show a warning or restrict who can edit. Choose only you, then Done.


But keep in mind, there will be times when other people need to work in the spreadsheet, so locking them out might make you pretty unpopular with your coworkers. 

<img width="440" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f854b94f-9558-4736-a4fb-9e4cda4407d3"> <br>
When that's the case, you can use MATCH, which is a function used to locate the position of a specific lookup value and can help you with version control. We won't get into that right now, but just know that it's an option in case you ever need it. 

<img width="197" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7b4c32d9-a45d-4877-96e5-e4d4622bb354"> <br>
The final problem we'll talk about has to do with exact and approximate matching. When using VLOOKUP, you're likely to get different results, depending on whether you enter the word TRUE or FALSE within your function. 

<img width="391" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/81b87ca6-2c30-49e3-b121-588774fa4ef1"> <br>
<img width="420" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ef472b39-e01c-4567-b425-23b4d8e9b4ae"> <br>
TRUE tells VLOOKUP to look for approximate matches, and FALSE tells VLOOKUP to look for exact matches. 

<img width="320" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a715acb5-df59-4491-ae78-0b9285630dc1"> <br>
So if a function looks like this, it's telling VLOOKUP to find the closest match to the text or number we're looking for. 

It's important to know that VLOOKUP starts at the top of a specified range and searches downward vertically in each cell to find the right value. It stops searching when it finds any value that's greater than or equal to the lookup value. 

<img width="334" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f5f5fecc-f304-449c-bd3e-810573e0d2d3"> <br>
That's why data analysts typically use FALSE, like this. That way VLOOKUP only returns the exact match to what you've entered in the lookup value. 

VLOOKUP is one of the most popular lookup and reference functions in spreadsheets. It's also one of the trickiest. 

Coming up, you'll learn about more of these common challenges. Everything you learn will help you run into fewer problems when you start using VLOOKUP as a future data analyst.


<img width="907" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a9183a87-7279-4a7f-ba93-5ef310ce9ab3"> <br>
<img width="527" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b9e65280-9b64-436d-bab3-b0bdbf54d72b">



### VLOOKUP core concepts
<img width="650" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7c06b26c-0347-4fbe-b273-1d3ab5c2c649">

**When do you need to use VLOOKUP?**
Two common reasons to use VLOOKUP are: <br>
- Populating data in a spreadsheet 
- Merging data from one spreadsheet with data in another  

<br>

**VLOOKUP syntax** <br>
<img width="653" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cb73edce-0d14-428e-b116-8e4e345914b8">

**search_key** <br> 
-The value to search for. 
- For example, 42, "Cats", or I24.

**range** <br>
- The range to consider for the search. 
- The first column in the range is searched to locate data matching the value specified by search_key.

**index** <br> 
- The column index of the value to be returned, where the first column in range is numbered 1. 
- If index is not between 1 and the number of columns in range, #VALUE! is returned.

**is_sorted** <br> 
- Indicates whether the column to be searched (the first column of the specified range) is sorted. TRUE by default.
- It’s recommended to set is_sorted to FALSE. If set to FALSE, an exact match is returned. If there are multiple matching values, the content of the cell corresponding to the first value found is returned, and #N/A is returned if no such value is found.
- If is_sorted is TRUE or omitted, the nearest match (less than or equal to the search key) is returned. If all values in the search column are greater than the search key, #N/A is returned.

<br>

**What if you get #N/A?** <br>
<img width="651" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/50c09f0e-5558-4f98-97dd-e31443a83d14">

**value** <br>
- This is a required value.
- The function checks if the cell value matches the value; such as #N/A.

**value_if_na** <br>
- This is a required value.
- The function returns this value if the cell value matches the value in the first argument; it returns this value when the cell value is #N/A.

**Helpful VLOOKUP reminders** <br>
- TRUE means an approximate match, FALSE means an exact match on the search key. If the data used for the search key is sorted, TRUE can be used.

- You want the column that matches the search key in a VLOOKUP formula to be on the left side of the data. VLOOKUP only looks at data to the right after a match is found. In other words, the index for VLOOKUP indicates columns to the right only. This may require you to move columns around before you use VLOOKUP.

- After you have populated data with the VLOOKUP formula, you may copy and paste the data as values only to remove the formulas so you can manipulate the data again. 


**VLOOKUP resources for Microsoft Excel** <br>
VLOOKUP may slightly differ in Microsoft Excel, but the overall concepts can still be generally applied. Refer to the following resources if you are working with Excel.

- [How to use VLOOKUP in Excel](https://support.microsoft.com/en-us/office/vlookup-function-0bbc8083-26fe-4963-8ab8-93a18ad188a1): This tutorial includes a video to help you get a general understanding of how the VLOOKUP function works in Excel, as well as practical examples to look through.

- [VLOOKUP in Excel tutorial](https://www.youtube.com/watch?v=d3BYVQ6xIE4): Follow along in this video lesson and learn how to write a VLOOKUP formula in Excel and master time-saving useful tips and tricks.

- [23 things you should know about VLOOKUP in Excel](https://exceljet.net/things-you-should-know-about-vlookup): Explore this list of 23 VLOOKUP facts as well as challenges you might run into, and start to learn how to master them.

- [How to use Excel's VLOOKUP function](https://edu.gcfglobal.org/en/excel-tips/how-to-use-excels-vlookup-function/1/): This article shares a specific example around how to apply VLOOKUP in your searches.

- [VLOOKUP in Excel vs Google Sheets](https://infoinspired.com/sheets-vs-excel-formula/vlookup-formula-in-excel-and-google-sheets/): This guide offers a VLOOKUP comparison of Excel and Google Sheets.



### Hands-On Activity: Using VLOOKUP
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5e9decf4-9831-46b7-860a-be28334cad2e"> <br>
> [VLOOKUP Practice Worksheet](https://docs.google.com/spreadsheets/d/1Js6kRVYy6Nx6VENibaX9dmNOAP_7CXWuOqUjUz9cBtA/template/preview) <br>
>> [my practice](https://docs.google.com/spreadsheets/d/1SLmqUalBe27P-1VfwMRCg6itkirk3BPclL3qkzk1DCQ/edit#gid=0)

<img width="604" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/38bc0226-539a-41b1-a697-69e490459379"> <br>
<img width="606" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/94e49381-8602-4484-a588-61899c496424">

<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b237209a-275a-4221-8f43-901d7caab3e4"> <br> 
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1d9cece-8a35-4986-822b-2aeb270190b4"> <br>
<img width="613" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eaeda891-32a4-4a32-a515-0757b9bc1655"> <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7919726d-76d1-4763-bfb8-77f1ab669b00"> <br>
<img width="614" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ad9880ff-5847-4265-8414-ac8f44e0c603">

<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/570342b3-f666-48e8-9f78-ad0e874f41e2"> <br>
> [documentation for how to manually create a Pivot Table in Excel](https://support.microsoft.com/en-us/office/create-a-pivottable-to-analyze-worksheet-data-a9a84538-bfe9-40a9-a8e9-f99134456576).
<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/09affef0-187f-4926-86d6-7b4f7de2653d"> <br>
<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4fe8db0f-d58d-41b3-93d9-fa823d772d48"> <br>
<img width="605" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8f9b270c-9570-4842-9e25-96230c10198a">  <br>
<img width="615" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/346700d4-7ef7-4497-b045-8c261eb036f0">

<img width="569" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c384b85b-d098-48a1-9640-2f4d9bf2a70a"> <br>
<img width="591" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3e051b48-bf07-43d9-8c69-677656abd0dd">



### Practice Quiz: VLOOKUP
<img width="590" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8ead06ab-7f0d-4047-98cc-137821a44420"> <br>
<img width="591" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6e53bb50-64d2-431d-abd3-62074998c112"> <br>
<img width="594" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7437c33f-6f95-4c21-8d62-0c4918fac762">



## Use JOINS to aggregate data in SQL
### Optional: Upload the employee dataset to BigQuery













### Understanding JOINS
Hey, welcome back. So far we've checked out a few different pools you can use to aggregate data within spreadsheets. 

<img width="439" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/17296c54-5522-4bc5-988b-c5e0776cdd0e"> <br>
In this video, we'll cover how to use JOIN in SQL to aggregate data and databases. First, I'll tell you a little bit about what a JOIN actually is, and then we'll explore some of the most common JOINs in action. Let's get started. 

<img width="508" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/313836ac-e9f7-4b62-8352-025bb54edd7e"> <br> 
JOIN is a SQL clause that's used to combine rows from two or more tables based on a related column. Basically, you can think of a JOIN as a SQL version of vlookup, which we just covered. 


<img width="233" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/023685ac-6a9c-419a-b8cd-c12046ac8a22"> <br>
There are four common JOINs data analysts use, inner, left, right and outer. 

<img width="413" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/97948848-d58c-4db5-930b-ad9283cea118"> <br>
Here's a handy visualization of what each JOIN actually does. We'll use these to help us understand these functions. JOINs help you combine matching or related columns from different tables. 

When we learned about relational databases we refer to these values as primary and foreign keys. 
<img width="582" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/629900de-44fa-452d-a371-9703485f546a"> <br>
<img width="502" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/201ded75-0562-4b77-bbbb-f2a964c1a23b"> <br>
Primary keys reference columns in which each value is unique to that table, but that table can have multiple foreign keys, which are primary keys in other tables. For example, in a table about employees, the employee ID is the primary key and the office ID is a foreign key. JOINs use these keys to identify relationships and corresponding values. 

<img width="599" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3c413b8b-1636-449f-a851-a5f42227fe0a"> <br>
An INNER JOIN is a function that returns records with matching values in both tables. 

<img width="404" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f3ceb6d0-dc09-46ed-b900-27733b922496"> <br>
<img width="409" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7d1fdd50-5ebf-4b6b-971c-73f5146e15a0"> <br>
If we think about our tables as a Circles of the Venn diagram, then an inner join would return the records that exist for the tables are overlapping. For the records to appear and the results table, they'll have to be key values in both tables. The records were only merged if there are matches in both tables. When we input JOIN into SQL, it usually defaults to INNER JOIN, so a lot of analysts will use JOIN as shorthand, instead of typing the whole query. 


<img width="569" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e562a063-527e-4ac0-bbda-4751b4db4217"> <br>
A LEFT JOIN is a function that will return all the records from the left table and only the matching records from the right table.  <br>
Here's how you can figure out which table is left or right. In English and SQL, we read from left to right. 

<img width="507" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b03ab98f-81d7-4278-a158-ddf8835129d3"> <br>
The table mentioned first is left, and the table mentioned second is right. You can also think of left as a table name to the left of the JOIN statement, and right as a table name to the right of the JOIN statement. 

<img width="406" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e9b8447f-d206-4a43-9bac-bbbacc87d16a"> <br>
In this diagram, you'll notice that the entire left tables are colored in, and that's the overlap with the right table which shows us that the left table and the records it shares with the right table are being selected. Each row in the left table appears in the results, even if there are no matches in the right table. 

<img width="583" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5db2c4b9-2201-41a0-bb11-b3256e88edab"> <br>
RIGHT JOIN does the opposite it'll return all records from the right table and only the matching records from the left. 

<img width="382" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/544e0e67-3e90-4001-9708-029b49eb747b"> <br>
You can get the same results if you flip the order of the tables and use a LEFT JOIN. 

<img width="405" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d18281c0-5785-4e95-b9d6-64ca2db9d486"> <br>
For example, SELECT * FROM tableA LEFT JOIN tableB is the same as SELECT * FROM tableB RIGHT JOIN table A. 


<img width="549" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2cce7fcd-15f2-4a69-8dd8-2849389cd185"> <br>
Finally, there's outer joints outer join combines RIGHT and LEFT JOIN to return all matching records in both table. 

<img width="381" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9abcc3ac-30d6-4b94-8957-918f8f1770c5"> <br>
This means it will return all records in both tables. If there are records in one table without a match, it'll create a record with no values for the other table.

<img width="386" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/026a17e6-2bb6-4164-8d0b-5bb7009734c3"> <br>
Using JOINs can make working with multiple data sources a lot easier and it can make relationships between tables more clear.


>> <img width="915" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/22d6de85-4f35-4802-af6a-af6d9119432f">


Here's an example. Let's say we're working with employee data across multiple departments. We have an employee's table and a department table which both have some columns like Department ID. We can use different JOIN clauses to help us pull different data from our tables and aggregate it. Maybe we want to get a list of employees with their department name, excluding any employee without a Department ID. 

Because the department ID record is used in both tables, we can use an INNER JOIN to return a list with only those employees. As a quick reminder, analyst will sometimes just input JOIN for an INNER JOIN. But for this example, we'll write it out. 



To build this query, we'll start with SELECT and AS to tell SQL how we want the column's title. Then we'll use FROM to tell it where we're getting this data. 

<img width="492" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c827899e-250e-43ca-9c83-30fe35d79f22">

In this case, the employees table. And then, we'll input INNER JOIN and the other table we're using, which is departments. We can specify which column and each table will contain the matching JOIN key by writing on employees.department_id = departments.department_id. 

>> ![image](https://github.com/Forestreee/Data-Analytics/assets/127470270/145aa1ac-2100-43db-a338-f775e9e622b4)

<img width="388" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9c2b917b-3dc7-4649-846f-a5ab279abdf1"> <br>
Now, let's run it. And there. Now we've got a list of employee names and department IDs for the employees that have those IDs. But we could use LEFT or RIGHT JOIN to return a list of all employee names and their departments when available. 

Let's try both really quickly. This will start similar to the last word. 

<img width="276" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e54004f2-f400-4e37-a28f-c7ab4090d584"> <br>
<img width="290" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/285cb0ee-704c-4bb3-b56f-84fc9d40ff48"> <br>
We'll put in SELECT * AS and FROM again, but this time we'll say LEFT JOIN and use on like we did with the last query. 

<img width="291" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0b3639af-7df7-47a4-89fa-06f7de29a9be"> <br>
When we execute the query, we get back this new list with the employee names and departments. 
<img width="453" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/80e73133-5739-4473-bc9c-7a9fca6cd7ed"> <br>
But you'll notice there's no values. These are places for the right table which is departments in this case didn't have corresponding values. 


<img width="352" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ca95d957-0e97-4933-8541-52e873c8aadf"> <br>
Let's try right join just to test it out. This query will be almost the same, only difference is that we'll use the RIGHT JOIN clause to return all the rows from the right table whether they have matching values in the table to the left of the JOIN statement or not.  <br>
<img width="419" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2db974fa-e9e0-4bc9-9f1f-60504ed29913">  <br>
In this case, the right table is departments. 



Now, let's try out one last JOIN, OUTER. OUTER JOIN will fetch all of the employee names and departments. 
<img width="349" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/944db212-c82e-43b4-b122-2aa4e13e9655"> <br>
Again, this query will start a lot like the other ones we've done. We'll use SELECT * AS and FROM to choose what data we want and how. We'll grab this from the employees table.  <br>
<img width="325" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e8a783fb-9c54-40f1-84d9-760174c4874e"> <br>
And put full OUTER JOIN with the departments table to get all of the records from both. We'll also use on again here. 

<img width="496" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/76251814-2065-45bf-b285-0fde6526653e"> <br>
Now we can run this. And we'll get all the employee names and departments from these tables. There will be nulls in the department_name column and the employee_name column and role columns because we've joined columns that don't have matching values. 

<img width="365" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7eb68dbe-092c-42c6-aabb-c6577e833b69"> <br>
And there, now you know how JOINs work. JOINs are super useful when you need to work with data from multiple related tables. They give you a lot of flexibility with how you combine and view that data, and if you ever have trouble remembering what inner, right, left or, outer join do, just think back to our Venn diagram. We'll keep learning about aggregating data and SQL next time. See you soon!


<img width="917" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fc3b0dbd-0708-425a-9fc7-769f820fcf23"> 



### Secret identities: The importance of aliases
In this reading, you will learn about using aliasing to simplify your SQL queries. Aliases are used in SQL queries to create temporary names for a column or table. Aliases make referencing tables and columns in your SQL queries much simpler when you have table or column names that are too long or complex to make use of in queries. Imagine a table name like special_projects_customer_negotiation_mileages. That would be difficult to retype every time you use that table. With an alias, you can create a meaningful nickname that you can use for your analysis. In this case “special_projects_customer_negotiation_mileages” can be aliased to simply “mileage.” Instead of having to write out the long table name, you can use a meaningful nickname that you decide. 

**Basic syntax for aliasing** <br>
<img width="623" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/296fbc64-1ed0-4ba0-9575-ece333ce3184">

**Alternate syntax for aliases** <br>
<img width="625" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/66cb83be-32ec-4a03-bc1d-420d7d187019">


**Aliasing in action** <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fa19fa69-0809-45cf-aef6-3c890e4b2ba2">


**For more information** <br>
If you are interested in learning more about aliasing, here are some resources to help you get started: 
- [SQL Aliases](https://www.w3schools.com/sql/sql_alias.asp)
: This tutorial on aliasing is a really useful resource to have when you start practicing writing queries and aliasing tables on your own. It also demonstrates how aliasing works with real tables. 

- [SQL Alias](https://www.sqltutorial.org/sql-alias/)
: This detailed introduction to aliasing includes multiple examples. This is another great resource to reference if you need more examples. 

- [Using Column Aliasing](https://documentation.sas.com/?cdcId=pgmsascdc&cdcVersion=9.4_3.5&docsetId=sqlproc&docsetTarget=p0aymxwsvbt5wcn1lncugwjtf758.htm&locale=en): This is a guide that focuses on column aliasing specifically. Generally, you will be aliasing entire tables, but if you find yourself needing to alias just a column, this is a great resource to have



### Using JOINS effectively
In this reading, you will review how JOINs are used and will be introduced to some resources that you can use to learn more about them. A JOIN combines tables by using a primary or foreign key to align the information coming from both tables in the combination process. JOINs use these keys to identify relationships and corresponding values across tables. 

If you need a refresher on primary and foreign keys, refer to the [glossary](https://www.coursera.org/learn/analyze-data/supplement/0p8b6/glossary-terms-and-definitions)
 for this course, or go back to [Databases in data analytics](https://www.coursera.org/learn/data-preparation/supplement/uXqEX/databases-in-data-analytics).

<img width="638" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/03e8d4a2-755e-4c47-a82e-70cffb4af3c5">

**Type of JOINs** <br>
<img width="631" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1c317b29-0f34-42bd-936e-2b426988b421">

**INNER JOIN** <br>
<img width="640" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a6259313-9892-47ce-b537-02c3f4542318">


**LEFT JOIN** <br>
<img width="644" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1d51e00-30ef-4aa3-8f62-dab23851564c">


**RIGHT JOIN** <br>
<img width="644" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6a4c6486-c62a-4d1a-967d-c2742d6570d9">


**FULL OUTER JOIN** <br>
<img width="637" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8580f1a9-90f0-4837-a2e5-5aab546a65de">


**For more information** <br>
JOINs are going to be useful for working with relational databases and SQL—and you will have plenty of opportunities to practice them on your own. Here are a few other resources that can give you more information about JOINs and how to use them: 

- [SQL JOINs](https://www.w3schools.com/sql/sql_join.asp): This is a good basic explanation of JOINs with examples. If you need a quick reminder of what the different JOINs do, this is a great resource to bookmark and come back to later.  

- [Database JOINs - Introduction to JOIN Types and Concepts](https://www.essentialsql.com/introduction-database-joins/): This is a really thorough introduction to JOINs. Not only does this article explain what JOINs are and how to use them, but it also explains the various scenarios in more detail of when and why you would use the different JOINs. This is a great resource if you are interested in learning more about the logic behind JOINing.

- [SQL JOIN Types Explained in Visuals](https://dataschool.com/how-to-teach-people-sql/sql-join-types-explained-visually/): This resource has a visual representation of the different JOINs. This is a really useful way to think about JOINs if you are a visual learner, and it can be a really useful way to remember the different JOINs. 

- [SQL JOINs: Bringing Data Together One Join at a Time](https://towardsdatascience.com/sql-join-8212e3eb9fde): Not only does this resource have a detailed explanation of JOINs with examples, but it also provides example data that you can use to follow along with their step-by-step guide. This is a useful way to practice JOINs with some real data. 

- [SQL JOIN:](https://www.dofactory.com/sql/join) This is another resource that provides a clear explanation of JOINs and uses examples to demonstrate how they work. The examples also combine JOINs with aliasing. This is a great opportunity to see how JOINs can be combined with other SQL concepts that you have been learning about in this course.



### Hands-On Activity: Queries for JOINS











### Optional: Upload the warehouse dataset to BigQuery











### COUNT and COUNT DISTINCT
Hi, it's great to have you back. By now we've discovered that spreadsheets and SQL have a lot of tools in common. Earlier in this program, we learned about COUNT in spreadsheets. Now it's time to look at similar tools in SQL: COUNT and COUNT DISTINCT. In this video, we'll talk about when you'd use these queries and check out an example. Let's get started. 

<img width="503" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2327ca9b-714f-4caa-a956-0e2dd24367e4"> <br>
COUNT can be used to count the total number of numerical values within a specific range in spreadsheets. 

<img width="438" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/09727e40-76ee-488f-8ed7-47f7a81585fb"> <br>
COUNT in SQL does the same thing. COUNT is a query that returns the number of rows in a specified range, 


<img width="462" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/19a5d8c5-2c37-4e3d-931f-73b3e95b9b60"> <br>
but COUNT DISTINCT is a little different. COUNT DISTINCT is a query that only returns the distinct values in that range. Basically, this means COUNT DISTINCT doesn't count repeating values. 

<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2cf29b1f-6a8d-4abb-bdce-8586ca61e68b"> <br>
As a data analyst, you'll use COUNT and COUNT DISTINCT anytime you want to answer questions about how many. <br>
> Like how many customers did this? Or how many transactions were there this month? Or how many dates are in this dataset? <br>
And you'll use them throughout the data analysis process at different stages. 

For example, you might need them while you're cleaning data to check how many rows are left in your dataset. <br>
Or you might use COUNT and COUNT DISTINCT during the actual analysis to answer a "how many" question. 

You'll run into these kinds of questions a lot. So COUNT and COUNT DISTINCT are really useful to know. <br>
But let's check out an example to see COUNT and COUNT DISTINCT in action. <br>
For this example, we're working with a company that manufactures socks.  <br>
We have two tables: Warehouse and Orders. Let's take a quick look at these tables before we start querying. First, we'll check out the Warehouse table.

<img width="544" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f7cbbd5a-759f-49a2-9065-32ff7e27b2f7"> <br>
<img width="174" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7ed48a45-8f5f-42b2-91cf-998e3326a90d"> <br>
You can see the columns here: warehouse ID, warehouse alias, the maximum capacity, the total number of employees, and the state the warehouse is located in. 

<img width="156" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2ea461d7-e5de-4029-97de-7b54245f06a5"> <br>
<img width="372" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a129da15-e197-4b76-b8ef-235625fa4ee6"> <br>
We'll pull up the top 100 rows of the Orders table next. We can use LIMIT here to limit the number of rows returned. This is useful if you're working with large datasets, especially if you just want to explore a small sample of that dataset.


 From this query, we're actually going to start with a FROM statement so that we can alias our tables. <br>
<img width="567" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d4434db-9629-474a-b3ba-dc6657f034e9"> <br>
Aliasing is when you temporarily name a table or column in your query to make it easier to read and write. Because these names are temporary, they only last for the given query.  <br>
We can use our FROM statement to write in what our tables' aliases are going to be to save us some time in other parts of the query. 

<img width="229" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/300bf7d4-ab30-4a7c-aa34-f631913d5914"> <br>
So we'll start with FROM and use aliasing to name the Warehouse Orders table, just "orders."

>> <img width="570" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/75107032-8d92-4039-9015-73416b730288"> <br>
FROM  warehouse_orders.Orders AS orders 

<img width="315" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/08f653ac-62db-4c57-84b9-810d975c377f"> <br>
 Let's say we need both the warehouse details and the order details because we want to report on the distribution of orders by state. We're going to JOIN these two tables together since we want data from both of them and alias our warehouse table in the process. <br>
<img width="547" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1fd869eb-a6cf-4231-8a5e-ae7812e6daa2"> <br>
In this case, we're using JOIN as shorthand for INNER JOIN because we want corresponding data from both tables.

<img width="220" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/faa1ce8d-00da-46cb-8117-da9bfa1884db">  <br>
<img width="547" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1fd869eb-a6cf-4231-8a5e-ae7812e6daa2">  <br>
And now that we have the aliases in place, let's build out the SELECT statement that comes before FROM.

<img width="570" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/683c4b0b-2d63-4921-9873-4304dfc18adc">  <br>
Let's run that. And there. Now we have data from both tables joined together, and we know how to create these handy aliases. 

<br>

Now, we want to count how many states are in our ordered data. To do that, we'll use COUNT and COUNT DISTINCT now.  <br>
We can try a simple COUNT query first. We'll JOIN the Orders and Warehouse tables in our FROM statement. <br> 
<img width="607" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e3de9fc4-f657-439c-aa00-f5b737b75964"> <br>
And in this case we'll start with SELECT and COUNT the number of states. Let's run this query and see what we get. <br>
<img width="278" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dc1f7801-0d51-4c08-b6b4-e9ce5d20bd40"> <br>
Wait, that's not quite right. This query returned over 9,000 states because we counted every single row that included a state. 

But we actually want to count the distinct states. Let's try this again with COUNT DISTINCT. This query is going to look similar to the last one, but we'll use DISTINCT to cut out the repeated instances we got the last time.  <br>
<img width="508" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ed7f5937-802a-4770-a649-8d29389764a1"> <br>
We'll use the query we just built, but replace COUNT with COUNT DISTINCT in our SELECT statement.  <br>
<img width="259" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6fe6fdb2-f795-4710-abba-48ab80acc1f5"> <br>
Let's try this query. That's more like it. According to these results, we have three distinct states in our Orders data. 



Let's check out what happens when we group by the state column in the warehouse table, which we'll call warehouse dot state. We'll use JOIN and GROUP BY in our FROM statement. Let's start there again. Then GROUP BY warehouse state. <br>
<img width="517" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/83b61195-b1e5-42b1-9fb0-872cc873bb5e">  <br>
<img width="495" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/75bb82c5-cd60-434f-8871-a635bc3e3b95">  <br>
Now let's build out our SELECT statement on top of that. We're still going to use COUNT DISTINCT. 
<img width="266" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7d0fff9c-ce26-4364-9856-88b9b923508e">  <br>
Let's run it. Now we have three rows, one of each state represented in the Orders data. And our COUNT DISTINCT on the number of orders sums up the count we ran earlier: 9,999. 

You'll find yourself using COUNT and COUNT DISTINCT during every stage of the data analysis process. Understanding what these queries are and how they are different is key. Great job, and I'll see you again soon!

<img width="686" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bbfa91fc-96df-4750-9f24-3ba987fd9fe2">



### Test your knowledge on using JOINS to aggregate data
<img width="555" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f8decddb-8044-4deb-afca-80c9cf4eb74a">



## Work with subqueries
### Queries within queries
Hey, it's great to have you back. In this video I'll introduce you to another SQL query: subqueries. 

<img width="464" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c84ab86c-9836-4bd3-b54e-d2ad0bac1b65"> <br>
A subquery is a SQL query that is nested inside of a larger query. Have you ever seen one of those nesting doll toys?  <br> 
<img width="510" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/300ac32a-148f-4557-9bae-97453273ade4"> <br>
They're also known as matryoshka Russian nesting dolls. Subqueries are a lot like nesting dolls.  <br>
<img width="369" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/77534f1a-98df-43fb-b500-48df9b0b331d">  <br>
<img width="510" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/300ac32a-148f-4557-9bae-97453273ade4">  <br>
No, really. Your larger query can have a subquery in it and then that subquery could have a subquery, and then that subquery can have another subquery.  <br>

But when you stack them all together, they make one query. With subqueries you can combine different pieces of logic together. Because the logic of your outer query relies on the inner query, you can get more done with a single query. This means all of the logic is in one place, which makes it more efficient and easier to read. 

<img width="131" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1b70b1e2-bb5d-413b-8f81-fac9ee545054">  <br>
<img width="131" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d9eb528c-d753-4e95-90e8-274c35a43310">  <br>
The statement containing the subquery can also be called the outer query or the outer select. 

<img width="124" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b94732f7-95e6-484a-8651-c11a451fb02d">  <br>
<img width="123" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e6233e88-9631-4733-bc2f-3a3ad2c35303">  <br>
This makes the subquery the inner query or inner select. 

The inner query executes first so that the results can be passed on to the outer query to use. Subqueries can get a little confusing because there's so many layers. But if you keep in mind that the innermost query executes first, it'll be easier to order your subqueries when you want them to execute. <br>
Subqueries can also be nested inside all sorts of other queries. Usually you'll find subqueries nested in FROM or WHERE clauses. Let's try out some common subqueries. 

<br>

We'll start with a subquery in a SELECT statement using the bike-sharing data from an earlier example. 

>> If you would like to follow along with the instructor and don't know how to access the bike sharing dataset, refer to the reading [Optional: Prepare to use the bike sharing dataset in BigQuery](https://www.coursera.org/learn/analyze-data/supplement/vYBY0/optional-prepare-to-use-the-bike-sharing-dataset-in-bigquery) for more information. <br>
<br>
Note: Instead of citibike_trips, which you focused on in the above reading, this video uses citibike_stations. When you write your queries, make sure to write them with citibike_stations instead of citibike_trips.

<img width="395" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f37e0db2-ed2d-4329-bbcb-3e83613d3a2d"> <br>
For the first statement, let's say we want to compare the number of bikes available at a station to the average number of bikes available. We're going to use this query to pull the average number of bikes available. Then we're going to incorporate it as a subquery.

<img width="404" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/71d4035d-7642-402b-b075-cda8dc77b111"> <br>
Now let's build our outer SELECT query. We want to select the station ID and the number of bikes available. 

<img width="392" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d97399a-9a68-4b70-8664-138f656d8917"> <br>
<img width="415" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cd165b90-aa2d-45fd-a42c-67724ad8743d"> <br>
<img width="416" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9e9abe46-c6dc-4c65-bd8f-b91191672445"> <br>
Then we'll put the SELECT query that's pulling the average number of bikes inside that outer query by using parentheses. We'll also build FROM into the subquery before closing it with another parenthesis and completing the outer query. <br>
<img width="598" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2b0d2c23-2848-4055-865a-cacbb4d4290e"> <br>
The end of the outer join query has AS to show what we want to call this column and a final FROM statement to indicate which table we're referring to.

<img width="456" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4ec880e9-7c8c-4e4c-a280-3c8eaab52ee3"> <br>
Now let's run it. And there! We've got a table with both the number of bikes available and the average number of bikes available at different stations. 

<br>

It's really common to see subqueries nested in FROM and WHERE statements. So let's try those next. We could use a FROM statement to calculate the number of rides that have started at each station over time.

<img width="514" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4ec29cf8-91d6-455a-b906-b4ade1cb6a3f"> <br>
 We'll start with our outer query and input SELECT station_id, name, and number_ of_ rides. We'll use AS to tell it how we want the table labeled, and FROM to tell it where we're pulling data from. 

<img width="521" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/30d2b52d-a408-49cd-9c64-f7701a993508"> <br>
But before we finish that query, we'll add a subquery. We'll put our parenthesis here and then SELECT the start_station_id. Then we can tell it to COUNT the number_of _rides FROM the trip data and group it by the start_station_id.

<img width="567" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/54598d30-b439-4b79-9f5f-f57447eed2a0"> <br>
After that, we'll close the subquery with a parenthesis so that we can continue building the outer query.  We'll use AS again and then use INNER JOIN and ON to join it with the station ID data. <br>
Finally we'll tell it to put it in descending order. 

<img width="568" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7b27052d-c19a-430e-951d-c3dc601792cc"> <br>
Let's see what happens when we run that. We now have the number of rides started at each station.

>> <img width="932" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/783e62ad-f561-4c9c-a73c-03ba9ec3a15a"> <br>
```
SELECT
  id,
  name,
  number_of_rides AS number_of_rides_starting_station
FROM
  (
    SELECT
      start_station_id,
      COUNT(*) number_of_rides
    FROM
      bigquery-public-data.london_bicycles.cycle_hire
    GROUP BY
      start_station_id
  )
  AS station_num_trips
  INNER JOIN
  bigquery-public-data.london_bicycles.cycle_stations ON id = start_station_id
  ORDER BY
    number_of_rides DESC
```

<br>

One last example. Let's use a WHERE statement. The bike-sharing company has two kinds of users: <br>
subscribers and one-time customers. Let's say we wanted a list of stations subscribers used.

<img width="366" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dcb0aa4b-3d06-4d26-8bc0-d944e9d98ab1"> <br>
<img width="368" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/54e02045-2b64-4a79-8d3b-78ee8269b034"> <br>
 As always, we start with the outer query. SELECT the station_ id and name FROM the public dataset we're using. This time we'll use a WHERE statement. We'll also use IN so that we can specify multiple values and this WHERE statement. Then we'll put our subquery in the parenthesis. We'll add SELECT, FROM, and WHERE again. But this time we'll tell it that we only want data on specific customers. <br>
<img width="375" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/20479fef-4fe2-41cd-8392-355b18899118"> <br>
It's good to note that you can use comparison operators in subqueries, even multiple row operators like IN, ANY, or ALL. In this case we'll use equals to indicate that we only want the subscriber user data. 

<img width="470" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f379214a-e007-4b77-a069-87cb447abc29"> <br>
Now let's run the query and we've got the station id and names for stations that fit our criteria. 

That's subqueries in action. Subqueries can be challenging. There's a lot of layers to think through and you might find yourself running into errors when you practice. That's totally okay. Having to go through that challenge means you're growing. 

If everything was easy, we wouldn't find new ways to grow. For me it's all about how much work and how much time I need to put in to do it. Give yourself time to practice this new concept. Coming up you'll get a chance to use subqueries to aggregate data or you can move on to the weekly challenge. 

You'll take everything you've learned, using VLOOKUP, different JOINS, and subqueries and apply it to this upcoming assessment. <br>
<img width="309" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3e124dd5-0388-47b8-803c-a13de519f81f"> <br>
<img width="292" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6b12529e-337a-4256-bae4-3a0ca73b9693"> <br>
<img width="236" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ef7690ab-7490-4170-b934-a1061780911e"> <br>
 We've been doing a lot of complex work. If you want to take a moment to review these videos before moving on, feel free. Once you've finished a challenge, I'll see you again for our next big learning adventure. See you soon.

<img width="332" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/24aec6b3-b9d4-48c0-9b7b-eaff9c0b97c6">



### Using subqueries to aggregate data
Hey there! So, we've got some experience nesting subqueries into our SQL statements to perform more complicated queries. 

<img width="170" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6d1f16a5-0760-4b7c-b6fe-e313d18d754a"> <br>
Now, it's time to talk about how to aggregate data with subqueries. Coming up, we'll learn about some new subcore statements and use them to aggregate data. The query we're going to build in this video is pretty advanced; it's going to be a little complicated, but I know you've got what it takes. Let's get started!

<img width="88" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ebb2f0ad-c901-4126-8317-88a31cb6eb81"> <br>
We've used functions like WHERE to filter our data before, but the WHERE function can't be used with aggregate functions. For example, you can use WHERE on a statement and follow it with GROUP BY. However, when you want to use GROUP BY first and then use WHERE on that output, you'll need a different function.

<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0442c1d8-5f3d-47f0-81d1-933685d01b83"> <br>
 This is where HAVING comes in. HAVING basically allows you to add a filter to your query instead of the underlying table when you're working with aggregate functions. That way, it only returns records that meet your specific conditions.

<img width="479" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2ba37a8f-3a8c-4fd3-81cb-3330be1ac8aa"> <br>
Similarly, CASE returns records with your conditions by allowing you to include If/Then statements in your query. So, let's try to aggregate our data with subqueries and test out these new functions.

Let's say we're working with the company that makes socks that we talked about earlier. 

>> _To follow along with the instructor, you will need the Warehouse Orders dataset in BigQuery. If you didn't previously upload the CSV files for this dataset, follow the instructions in the_ [Optional: Upload the warehouse dataset to BigQuery](https://www.coursera.org/learn/analyze-data/supplement/HuXCc/optional-upload-the-warehouse-dataset-to-bigquery) _reading before you continue with this video._

We've been asked to calculate what percentage of the orders are fulfilled by each warehouse. Basically, we're interested in knowing which warehouses are delivering the most orders.

<img width="383" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b4a2eee2-f6f6-4b1f-9b6e-ccb18defe3df"> <br>
<img width="474" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/92e1a975-013f-480b-8ec8-663c31a6a446">

We've seen these tables before, but as a quick refresher, here's the Orders table, you can see the columns here, Order ID(order_id), Customer ID(customer_id), Warehouse ID(warehouse_id), Order Date(order_date), and Ship Date(ship_date).  <br>
<img width="276" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dc403c0d-3022-4e6f-9491-7f16d4353933"> <br>
If we pull up the Warehouse table, we can check out its columns:  <br>
<img width="441" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9227e910-4760-49c5-8ef9-97238db704d4"> <br>
we have the Warehouse ID(warehouse_id), Warehouse Alias(warehouse_alias), Maximum Capacity(maximum capacity), Total Number of Employees(employee_total), and the State(state) where the warehouse is located.

Before we start building the rest of our query, we'll want to alias our table names.  <br>
<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6115e3bb-4c1e-4c1b-bb6c-c6cbbc7e4451"> <br>
As a reminder, aliasing is when you temporarily name a table or column in your query to make it easier to read and write. This example query is a little bit more complicated than the ones we've seen before, so aliasing will help save us some time. <br>

We'll start by aliasing the Warehouse table in our FROM statement. The FROM statement in this query is near the end, but we'll build this first so that we can use the alias everywhere else.  <br>
<img width="299" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d22e22fe-3ed0-4c20-9b9b-7033d8adce18"> <br>
We'll simplify it to just "Warehouse" for the rest of this query.

<img width="236" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b471592b-fde7-4b6a-9ff5-ac8c72525935">  <br>
We know that we're going to join these tables together, so let's add that while we're working on this part of the query anyway. We're using a LEFT JOIN here because we want all the information from our Warehouse data, even if it doesn't show up in the Orders table. Then, we'll alias the Orders table as part of the statement. 

<img width="525" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3fb219c0-b7b0-44be-8ff6-085fa115fc3d">  <br>
Now both of our tables have temporary names we can use, and we've already finished a JOIN statement.  <br> 
<img width="522" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4abc2266-415c-4a57-9950-4a063d60cf43">  <br>
But before we can build the beginning of this query, let's go ahead and add our GROUP BY statement. After this JOIN, we'll GROUP these by the Warehouse ID and Name.

<img width="567" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4f3d762b-4d54-4298-889e-6774d463538e">  <br>
<img width="565" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a9ca27f5-9eae-428b-a3e6-c6297c2f12da">  <br>
Now we'll go back to the beginning of the query. We'll SELECT the Warehouse ID. Then we'll use CONCAT to combine the strings with the Warehouse's State and alias as the Warehouse Name. Then we'll use COUNT to get the number of orders per Warehouse.

<img width="575" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/efba1fcc-8226-423a-93d1-723141ddac7a">

Next, we'll build in a subquery to pull the total number of orders placed across all warehouses. We'll input SELECT again and then write the subquery in parentheses. We'll put an asterisk after COUNT to indicate that we want to include everything from the Orders table. 

<img width="572" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e1ab4ad5-c5af-46ab-ad4a-6af487a2bc03"> <br>
Finally, we'll close out the subquery and use AS to name this column "Total Orders."


<img width="594" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a2a710af-06ff-41c3-b346-0f38cea1a068">

Now that our subquery logic is complete, we can use a CASE statement to create categories for our warehouses based on how many orders they fulfill. We'll represent these as percentages. You should notice COUNT in the statement a few times. We'll start by saying when the number of orders from our Orders table is less than or equal to 0.2, then the table will say "Fulfilled 0 to 20% of orders." 

<img width="594" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e5672ca6-d2a8-46ed-a40f-15d92bcf310f"> <br>
And then, we'll use WHEN again to indicate that when the number of orders is greater than 0.2 and less than or equal to 0.6, it'll say "Fulfilled 21% to 60% of orders." After that, we can use ELSE to have everything that doesn't meet the criteria of our CASE statement say "Fulfilled more than 60% of orders." 
<img width="596" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1a81027-7935-4ef0-ab0a-190d551c72ab"> <br>
<img width="592" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cc38978d-198e-48dc-afb3-6a04306740cb"> <br>

Then we'll use END AS to name this column "Fulfillment Summary."

<br>

That brings us back to the portion of the query we've already written, but we're going to add a HAVING statement at the very end of this query. <br>
<img width="595" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/56629591-aa43-4f04-ab22-a3cb9cc14516">  <br>
Our Warehouse table has warehouses that are currently being built, and we want to filter those out since they aren't fulfilling orders yet. We can use HAVING to only include warehouses that have at least one order. 

Now, before we execute this query, let's take a moment to look at the whole thing.

<img width="583" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/00aa81a4-e6c4-47e7-a7f7-13ccc475e378"> <br>
<img width="594" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cdd44541-7a1b-43a5-aa1f-4c731c4f0063"> <br>
<img width="589" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/84ed0c14-c58e-4870-8c35-f5ed5cfc634b"> <br>
 We have an outer SELECT, a COUNT subquery, a CASE statement, a JOIN, and HAVING all wrapped into one query. We've built a really complex query, so let's run it to see the new table.

<img width="560" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/884da36e-f89e-415e-b239-55762ac3bd53"> <br>
And there! Now we can easily identify what percentage of our company's total orders are being fulfilled by each Warehouse. 

<img width="491" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2f843527-08c5-4ea2-b3b9-17e53552ffe1"> <br>
This Warehouse has met our criteria, and we can see here in the Fulfillment Summary column the percentage categories we outlined in our CASE statement. Obviously, since we included a HAVING statement to specify only warehouses with at least one order, there aren't any warehouses currently under construction in this table.

That really complicated query we wrote created the specific table of data we can use to easily compare how these warehouses are performing. There you go! That's a quick taste of what it's like to work with subqueries and data aggregation. 

<img width="442" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e4194e4d-a958-4e9f-aabc-e1c7c93cdc3a"> <br>
Clauses like HAVING and CASE, paired with subqueries, will help you build more and more complex queries, which lets you do more and more complex things in SQL.



### SQL functions and subqueries: A functional friendship











### Subqueries
<img width="377" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba2b40d4-e378-420d-b24e-9edd3943d178"> 


<img width="567" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4cda5d05-ce12-4e75-a6e6-1f6e57670966"> <br>
- Subqueries are usually nested in the SELECT, FROM, and/or WHERE clauses. Subqueries can’t be nested in SET queries. <br>
- You can nest subqueries within SELECT, FROM, and/or WHERE clauses.

<img width="566" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f515f30e-f770-4533-8484-9cbd5703d5c2"> <br> 
- Comparison operators such as >, <, or = help you compare data in subqueries. You can also use multiple row operators including IN, ANY, or ALL. 
- You can use comparison operators such as greater than, less than, or equal to within subqueries.

<img width="568" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c11e1922-cdfc-48c6-88ba-2a0217522c4e"> <br>
- A subquery is called an inner query or inner select because it’s nested in a statement called an outer query or outer select.
- The statement containing a subquery is an outer query or outer select. Subqueries are nested within these statements, called inner queries or inner select.


<img width="565" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8c803122-4c84-46c9-ab01-90d13e547061"> <br>
- The innermost query executes first. Its parent query executes last so it can use the results returned by inner queries. 
- The innermost query executes first and the parent query executes last.


<img width="564" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/17a8e32b-9195-4094-b755-2eedb9a52e38"> <br>
- Parentheses are used to mark the beginning and end of a subquery.
- Parentheses are used to mark both the beginning and end of a subquery to make sure it returns the requested information.


<img width="564" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/150121d3-54e1-4fe2-9582-dbec46affe51"> <br> 
- For a subquery to compare multiple columns, those columns must be selected in the main query.
- Only one column in the SELECT clause of a subquery may be selected. To compare multiple columns, select them in the main query.


<img width="566" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/854fbfed-418c-4a69-9336-58fa4cc6a9e5"> <br>
- A SET command can’t have a nested subquery because it is used with UPDATE to adjust specific columns and values in a table.
- A subquery can’t be nested in a SET command because it is used with UPDATE to adjust specific columns and values in a table. 


<img width="566" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e07629d2-18a1-4379-931f-2d75e2780236"> <br> 
- Subqueries that return more than one row rely on multiple value operators such as the IN command.
- To return more than one row, subqueries must contain multiple value operators such as the IN command.


<img width="436" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d09cae95-8a88-4b0e-801d-7d4c66274aa9">



### Justin: Where data analysis takes you
Hi, I'm Justin. I work here at Google in the Google Cloud space. I lead a small team of data analysts who answer business problems for our executive team. The first thing I would tell you about my journey to analytics was, it was not direct. I came to Google three years ago and I have been doing data analytics and I've really been enjoying that role. It's tied together this through line of excitement about data and answering questions that have an impact. 

<img width="494" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/186dfd89-db64-4399-9ffd-ec7092a493b4"> <br>
Your career path is not always straightforward. Maybe data analytics won't be my final destination. But what I would say is just keep changing little by little, figure out what's exciting about your role right now, in my case, it was, I loved avoiding politics and coalition-building and really just bringing better facts and better insights to really motivate decisions. 

So figure out what you like about your current role, your current job, and then, figure out what different role could you take that would build on that, but maybe get you more of what you like. Be curious. The number one skill is really just asking why and then going and trying to answer that question. It will lead you down along whether it's Wikipedia to understand this model there is someone usually saying, "Why did they use that model?" You go and look up that model and sort of follow that thread. Or there's so many great resources for different languages, if you want to understand SQL. There's so many great tools, but I guess the number one thing is just sort of follow your curiosity. 

When I'm reviewing resumes, the first thing obviously I'm looking for is those core skills, the ability to analyze data, demonstrate it, experience with some of the tooling we use. But I'm also looking for real passion in answering questions. Example is where someone's really dug in and tried to understand the why and they just kept asking, "Why is this happening, why is this happening?" and really dig in.




### Practice Quiz: working with subqueries









## Module 3 challenge









***


[ Course 5 Module 3 Glossary ]()