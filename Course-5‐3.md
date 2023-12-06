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
> [VLOOKUP Practice Worksheet](https://docs.google.com/spreadsheets/d/1Js6kRVYy6Nx6VENibaX9dmNOAP_7CXWuOqUjUz9cBtA/template/preview)

<img width="604" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/38bc0226-539a-41b1-a697-69e490459379"> <br>
<img width="606" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/94e49381-8602-4484-a588-61899c496424">

<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b237209a-275a-4221-8f43-901d7caab3e4"> <br> 
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1d9cece-8a35-4986-822b-2aeb270190b4">
<img width="613" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eaeda891-32a4-4a32-a515-0757b9bc1655">
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7919726d-76d1-4763-bfb8-77f1ab669b00">
<img width="614" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ad9880ff-5847-4265-8414-ac8f44e0c603">

<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/570342b3-f666-48e8-9f78-ad0e874f41e2"> <br>
> [documentation for how to manually create a Pivot Table in Excel](https://support.microsoft.com/en-us/office/create-a-pivottable-to-analyze-worksheet-data-a9a84538-bfe9-40a9-a8e9-f99134456576).
<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/09affef0-187f-4926-86d6-7b4f7de2653d">
<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4fe8db0f-d58d-41b3-93d9-fa823d772d48">
<img width="605" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8f9b270c-9570-4842-9e25-96230c10198a">
<img width="615" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/346700d4-7ef7-4497-b045-8c261eb036f0">









### Practice Quiz: VLOOKUP












## Use JOINS to aggregate data in SQL
### Optional: Upload the employee dataset to BigQuery













### Understanding JOINS















### Secret identities: The importance of aliases
















### Using JOINS effectively











### Hands-On Activity: Queries for JOINS











### Optional: Upload the warehouse dataset to BigQuery











### COUNT and COUNT DISTINCT












### Test your knowledge on using JOINS to aggregate data















## Work with subqueries
### Queries within queries












### Using subqueries to aggregate data










### SQL functions and subqueries: A functional friendship











### Subqueries














### Justin: Where data analysis takes you














### Practice Quiz: working with subqueries









## Module 3 challenge









***


[ Course 5 Module 3 Glossary ]()