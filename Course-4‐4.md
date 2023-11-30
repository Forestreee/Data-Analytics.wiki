# Google Data Analytics Professional
# [Process Data from Dirty to Clean](https://www.coursera.org/learn/process-data/home/module/1)

# WEEK4 - Verify and report on your cleaning results
Cleaning your data is an essential step in the data analysis process. Verifying and reporting your cleaning is a way to show that your data is ready for the next step. In this part of the course, you'll find out the processes involved with verifying and reporting data cleaning as well as their benefits.
## Learning Objectives
* Describe the process involved in verifying the results of cleaning data
* Describe what is involved in manually cleaning data
* Discuss the elements and importance of data-cleaning reports
* Describe the benefits of documenting the data-cleaning process

## Manually cleaning data
### Verifying and reporting results
Hi there, great to have you back. You've been learning a lot about the importance of clean data and explored some tools and strategies to help you throughout the cleaning process. In these videos, we'll be covering the next step in the process: verifying and reporting on the integrity of your clean data. 

<img width="350" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/669ba8f4-75e0-48c2-92a2-4ab13aba7b0a"> <br>
Verification is a process to confirm that a data cleaning effort was well-executed and the resulting data is accurate and reliable. <br>
It involves rechecking your clean dataset, doing some manual clean ups if needed, and taking a moment to sit back and really think about the original purpose of the project. That way, you can be confident that the data you collected is credible and appropriate for your purposes. <br>
Making sure your data is properly verified is so important because it allows you to double-check that the work you did to clean up your data was thorough and accurate. For example, you might have referenced an incorrect cellphone number or accidentally keyed in a typo. Verification lets you catch mistakes before you begin analysis. Without it, any insights you gain from analysis can't be trusted for decision-making. You might even risk misrepresenting populations or damaging the outcome of a product that you're actually trying to improve. 

I remember working on a project where I thought the data I had was sparkling clean because I'd use all the right tools and processes, but when I went through the steps to verify the data's integrity, I discovered a semicolon that I had forgotten to remove. Sounds like a really tiny error, I know, but if I hadn't caught the semicolon during verification and removed it, it would have led to some big changes in my results. That, of course, could have led to different business decisions. There's an example of why verification is so crucial. 

But that's not all. The other big part of the verification process is reporting on your efforts. Open communication is a lifeline for any data analytics project. Reports are a super effective way to show your team that you're being 100 percent transparent about your data cleaning. Reporting is also a great opportunity to show stakeholders that you're accountable, build trust with your team, and make sure you're all on the same page of important project details. 

Coming up, you'll learn different strategies for reporting, like creating data-cleaning reports, documenting your cleaning process, and using something called the changelog. <br>
<img width="355" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9e8b3289-fd51-444d-909a-c43230015287"> <br>
A changelog is a file containing a chronologically ordered list of modifications made to a project. It's usually organized by version and includes the date followed by a list of added, improved, and removed features. <br> Changelogs are very useful for keeping track of how a dataset evolved over the course of a project. They're also another great way to communicate and report on data to others. <br>

Along the way, you'll also see some examples of how verification and reporting can help you avoid repeating mistakes and save you and your team time. Ready to get started? Let's go!


### Cleaning and your data expectations
Here, we'll discuss how to begin the process of verifying your data-cleaning efforts. 

Verification is a critical part of any analysis project. Without it, you have no way of knowing that your insights can be relied on for data-driven decision-making. Think of verification as a stamp of approval.

<img width="353" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/03898509-ddd5-47e8-aa79-b0a372096827"> <br>
To refresh your memory, verification is a process to confirm that a data-cleaning effort was well-executed and the resulting data is accurate and reliable. It also involves manually cleaning data to compare your expectations with what's actually present. The first step in the verification process is going back to your original unclean data set and comparing it to what you have now. 

Review the dirty data and try to identify any common problems. <br>
<img width="400" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/08e07332-d51e-42dd-9bff-4de1aa3489b5"> <br>
For example, maybe you had a lot of nulls. In that case, you check your clean data to ensure no nulls are present. To do that, you could search through the data manually or use tools like conditional formatting or filters.

<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/93e57246-6ba2-4d84-b96e-00653d3ed718"> <br>
<img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8056f227-8cb8-4010-b5fe-b73e68ee792e"> <br>
Or maybe there was a common misspelling like someone keying in the name of a product incorrectly over and over again. In that case, you'd run a FIND in your clean data to make sure no instances of the misspelled word occur. <br>


Another key part of verification involves taking a big-picture view of your project. This is an opportunity to confirm you're actually focusing on the business problem that you need to solve and the overall project goals and to make sure that your data is actually capable of solving that problem and achieving those goals. <br>

It's important to take the time to reset and focus on the big picture because projects can sometimes evolve or transform over time without us even realizing it. Maybe an e-commerce company decides to survey 1000 customers to get information that would be used to improve a product. But as responses begin coming in, the analysts notice a lot of comments about how unhappy customers are with the e-commerce website platform altogether. So the analysts start to focus on that. While the customer buying experience is of course important for any e-commerce business, it wasn't the original objective of the project. The analysts in this case need to take a moment to pause, refocus, and get back to solving the original problem. <br>

<br>

Taking a big-picture view of your project involves doing three things. 
<img width="351" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4eaeb0f4-4006-4831-8b6c-8e490066a020"> <br>
> First, consider the business problem you're trying to solve with the data. <br>
If you've lost sight of the problem, you have no way of knowing what data belongs in your analysis. Taking a problem-first approach to analytics is essential at all stages of any project. You need to be certain that your data will actually make it possible to solve your business problem. <br>

> Second, you need to consider the goal of the project. <br>
It's not enough just to know that your company wants to analyze customer feedback about a product. What you really need to know is that the goal of getting this feedback is to make improvements to that product. On top of that, you also need to know whether the data you've collected and cleaned will actually help your company achieve that goal. 

> And third, you need to consider whether your data is capable of solving the problem and meeting the project objectives. <br>
That means thinking about where the data came from and testing your data collection and cleaning processes. Sometimes data analysts can be too familiar with their own data, which makes it easier to miss something or make assumptions. Asking a teammate to review your data from a fresh perspective and getting feedback from others is very valuable in this stage.

This is also the time to notice if anything sticks out to you as suspicious or potentially problematic in your data. <br>
<img width="222" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/37a29942-68ad-447e-9f59-d10b39f9fe2a"> <br>
Again, step back, take a big-picture view, and ask yourself, do the numbers make sense? <br>


Let's go back to our e-commerce company example. Imagine an analyst is reviewing the cleaned up data from the customer satisfaction survey. The survey was originally sent to 1,000 customers, but what if the analyst discovers that there is more than a thousand responses in the data? This could mean that one customer figured out a way to take the survey more than once. Or it could also mean that something went wrong in the data cleaning process, and a field was duplicated. Either way, this is a signal that it's time to go back to the data-cleaning process and correct the problem.

Verifying your data ensures that the insights you gain from analysis can be trusted. It's an essential part of data-cleaning that helps companies avoid big mistakes. This is another place where data analysts can save the day. 

Coming up, we'll go through the next steps in the data-cleaning process. See you there.


### The final step in data cleaning
Hey there. In this video, we'll continue building on the verification process. 

As a quick reminder, the goal is to ensure that our data-cleaning work was done properly and the results can be counted on. You want your data to be verified so you know it's 100 percent ready to go. It's like car companies running tons of tests to make sure a car is safe before it hits the road. 

You learned that the first step in verification is returning to your original, unclean dataset and comparing it to what you have now. This is an opportunity to search for common problems. After that, you clean up the problems manually. For example, by eliminating extra spaces or removing an unwanted quotation mark. But there are also some great tools for fixing common errors automatically, such as TRIM and remove duplicates. 

<img width="297" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/676dada6-bc42-479b-8846-ac6af77908f8"> <br>
Earlier, you learned that TRIM is a function that removes leading, trailing, and repeated spaces and data. 

<img width="348" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/373b9ab2-b922-4708-9f63-914ac6c17f1f"> <br>
Remove duplicates is a tool that automatically searches for and eliminates duplicate entries from a spreadsheet. 

<img width="282" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bd557fbc-be36-409c-a2a3-bc8bd7515398"> <br>
Now sometimes you had an error that shows up repeatedly, and it can't be resolved with a quick manual edit or a tool that fixes the problem automatically. In these cases, it's helpful to create a pivot table. <br>
A pivot table is a data summarization tool that is used in data processing. Pivot tables sort, reorganize, group, count, total or average data stored in a database. <br>

<br>

We'll practice that now using the spreadsheet from a party supply store. 

> Would you like to follow along with the instructor using the same spreadsheet? To use the spreadsheet template, click the link below <br> 
[Jeff's Party Planet - Data for Cleaning](https://docs.google.com/spreadsheets/d/1RaDdSEp2V6D09FE6LOFkiJGv9CMT83GIV_U9YnY2rvI/template/preview?resourcekey=0-IU2-k90CX0mrt0ebwrvwDw#gid=0)

<img width="523" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ee4b44f1-2c33-41ce-b138-ac3e3e27bfab"> <br>
Let's say this company was interested in learning which of its four suppliers is most cost-effective. 

<img width="522" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f08505c7-8ac3-4fe7-bce6-3fc48afbbcc9"> <br>
So an analyst pulled this data on the products the business sells, how many were purchased, which supplier provides them, the cost of the products, and the ultimate revenue. The data has been cleaned. 

<img width="524" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/120cbc49-ddc3-4903-8884-02dd6e617d35"> <br>
But during verification, we noticed that one of the suppliers' names was keyed in incorrectly. <br>
We could just correct the word as "plus," but this might not solve the problem because we don't know if this was a one-time occurrence or if the problem's repeated throughout the spreadsheet. <br>

There are two ways to answer that question. The first is using Find and replace.  <br>
<img width="430" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8fa6de2c-df8a-4066-b873-19a4e154000f"> <br>
Find and replace is a tool that looks for a specified search term in a spreadsheet and allows you to replace it with something else.  <br>
<img width="572" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9ddcdaa5-0a23-4e42-a8b9-a293f11fb01d">  <br>
We'll choose Edit. Then Find and replace.  <br>
<img width="571" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/42896927-c3e5-44e7-9c97-768e0196615b"> <br>
We're trying to find P-L-O-S, the misspelling of "plus" in the supplier's name. In some cases, you might not want to replace the data. You just want to find something. No problem. Just type the search term, leave the rest of the options as default and click "Done." <br>
<img width="615" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f7e8796e-6f36-432a-a71b-1198315e6da0"> <br>
But right now we do want to replace it with P-L-U-S. We'll type that in here. Then click "Replace all" and "Done." <br>
<img width="564" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fe87946a-ee81-4e7f-b590-b348fa2d293f"> <br>
There we go. Our misspelling has been corrected. That was of course the goal. <br>

<br>

But for now let's undo our Find and replace so we can practice another way to determine if errors are repeated throughout a dataset, like with the pivot table. We'll begin by selecting the data we want to use. Choose column C. 

<img width="616" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8fe97e4d-86b8-4cb0-894a-ee671650ca3f"> <br>
<img width="618" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9a601dc1-8315-4c51-939e-9bc89bfcba37"> <br>
Select "Data." Then "Pivot Table." <br>
<img width="613" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9cdda916-18ca-4339-9239-cd4cb7d4aa79"> <br>
Choose "New Sheet" and "Create."

> The menu option has slightly changed. To insert a pivot table select Insert and Pivot Table.

We know this company has four suppliers. <br>
<img width="614" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d6638127-646f-43a9-8552-ecc0084511cb"> <br>
If we count the suppliers and the number doesn't equal four, we know there's a problem. <br>
<img width="413" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ea2765ed-4083-41e4-8d79-f6663dc666ff"> <br>
So first, add a row for suppliers. <br>
<img width="368" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/43fa1160-acc2-41e9-889c-dd560a5b7b3f"> <br>
Next, we'll add a value for our suppliers and summarize by COUNTA. <br>

<br>

<img width="553" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f8b72525-66e2-4282-8262-889c2d6f65d9"> <br>
COUNTA counts the total number of values within a specified range. <br>
Here we're counting the number of times a supplier's name appears in column C. 

<img width="383" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2174a95c-9eac-4cfd-806f-992bdcfbf067"> <br>
Note that there's also function called COUNT, which only counts the numerical values within a specified range. 

<img width="431" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ffb6adf8-0469-4bc8-9c67-7b2a5d99dd2d"> <br>
If we use it here, the result would be zero. Not what we have in mind. But in other special applications, COUNT would give us the information we want for our current example. 

> As you continue learning more about formulas and functions, you'll discover more interesting options. If you want to keep learning, search online for spreadsheet formulas and functions. There's a lot of great information out there. 

<img width="235" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/083d570e-361d-42a6-b9f3-fa18e484a3a3"> <br>
Our pivot table has counted the number of misspellings, and it clearly shows that the error occurs just once. Otherwise, our four suppliers are accurately accounted for in our data. 

<img width="286" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/412d818d-f56c-4337-91e9-f1509c972a78"> <br>
Now we can correct the spelling, and we verify that the rest of the supplier data is clean. 

This is also useful practice when querying a database. If you're working in SQL, you can address misspellings using a CASE statement. <br>
<img width="531" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bdb35341-d888-456f-83b4-befc3d31510f"> <br>
The CASE statement goes through one or more conditions and returns a value as soon as a condition is met. 

> _Note: This section of the video does not use the Jeff's Party Planet dataset you downloaded earlier. The example that the instructor uses is not from a public dataset and is just intended to demonstrate how a CASE statement works._

Let's discuss how this works in real life using our customer_name table. <br>
<img width="508" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7bcbf97a-3470-46cc-a084-77a0ad631d49"> <br>
Check out how our customer, Tony Magnolia, shows up as Tony and Tnoy. Tony's name was misspelled. Let's say we want a list of our customer IDs and the customer's first names so we can write personalized notes thanking each customer for their purchase. We don't want Tony's note to be addressed incorrectly to "Tnoy." Here's where we can use: the CASE statement. <br>

> We'll start our query with the basic SQL structure. SELECT, FROM, and WHERE. <br>
We know that data comes from the customer_name table in the customer_data dataset, so we can add customer underscore data dot customer underscore name after FROM. <br>
Next, we tell SQL what data to pull in the SELECT clause. We want customer_id and first_name. We can go ahead and add customer underscore ID after SELECT. <br>
But for our customer's first names, we know that Tony was misspelled, so we'll correct that using CASE. We'll add CASE and then WHEN and type first underscore name equal "Tnoy." <br>
Next we'll use the THEN command and type "Tony," followed by the ELSE command. Here we will type first underscore name, followed by End AS and then we'll type cleaned_name. <br>
Finally, we're not filtering our data, so we can eliminate the WHERE clause. As I mentioned, a CASE statement can cover multiple cases. If we wanted to search for a few more misspelled names, our statement would look similar to the original, with some additional names like this.

<img width="508" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4b7a52f3-79d1-48ab-a947-41d1036f70f7"> <br>
As I mentioned, a CASE statement can cover multiple cases. If we wanted to search for a few more misspelled names, our statement would look similar to the original, with some additional names like this. As I mentioned, a CASE statement can cover multiple cases. If we wanted to search for a few more misspelled names, our statement would look similar to the original, with some additional names like this. There you go.

 Now that you've learned how you can use spreadsheets and SQL to fix errors automatically, we'll explore how to keep track of our changes next.


### Data-cleaning verification: A checklist
<img width="606" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bd5ed7db-41c8-4c42-9ead-76b8d60605e6">

**Correct the most common problems** <br>
<img width="613" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/342cdaa6-d678-4c43-a738-c93863202763">

**Review the goal of your project** <br>
<img width="616" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ccba79c6-9a67-40bf-ad57-313d9e8ae48f">


### Test your knowledge on manual data cleaning
<img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/59530fc1-3e19-47c0-8861-eaa91a7e0aa2">

<img width="577" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8684494c-8fac-411d-8da3-ce9e88fa3bd0">


## Documenting results and the cleaning process
### Capturing cleaning changes
Hi again. Now that you've learned how to make your data squeaky clean, it's time to address all the dirt you've left behind. When you clean your data, all the incorrect or outdated information is gone, leaving you with the highest-quality content. But all those changes you made to the data are valuable too. In this video, we'll discuss why keeping track of changes is important to every data project and how to document all your cleaning changes to make sure everyone stays informed. 

<img width="416" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f3d5ce6b-4700-4fb2-b618-b4a2d3a22ad3"> <br>
This involves documentation which is the process of tracking changes, additions, deletions, and errors involved in your data cleaning effort. 

<img width="518" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/63c4d05c-fec8-464d-ab8f-fb7dee2f95c0"> <br>
You can think of it like a crime TV show. Crime evidence is found at the scene and passed on to the forensics team. They analyze every inch of the scene and document every step, so they can tell a story with the evidence. <br>
<img width="523" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7debc851-d3c0-4355-bb2a-ce8ac577250c"> <br>
A lot of times, the forensic scientist is called to court to testify about that evidence, and they have a detailed report to refer to. The same thing applies to data cleaning. <br>
> Data errors are the crime, data cleaning is gathering evidence, and documentation is detailing exactly what happened for peer review or court. 

<br>

Having a record of how a data set evolved does three very important things. <br>
<img width="253" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9967cfde-db49-4580-acf8-f7f59cfae8d6"> <br>

> First, it lets us recover data-cleaning errors. <br>
Instead of scratching our heads, trying to remember what we might have done three months ago, we have a cheat sheet to rely on if we come across the same errors again later. It's also a good idea to create a clean table rather than overriding your existing table. This way, you still have the original data in case you need to redo the cleaning. 

> Second, documentation gives you a way to inform other users of changes you've made. If you ever go on vacation or get promoted, the analyst who takes over for you will have a reference sheet to check in with. 

> Third, documentation helps you to determine the quality of the data to be used in analysis. <br>
The first two benefits assume the errors aren't fixable. But if they are, a record gives the data engineer more information to refer to. It's also a great warning for ourselves that the data set is full of errors and should be avoided in the future. If the errors were time-consuming to fix, it might be better to check out alternative data sets that we can use instead.

> <img width="667" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/065f5e21-5f6b-4b62-8a34-ac49aff13e36">

<br>

<img width="405" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ef1b8fae-ae3f-48c1-95ef-347b47cfa8e5"> <br>
 Data analysts usually use a changelog to access this information. As a reminder, a changelog is a file containing a chronologically ordered list of modifications made to a project. You can use and view a changelog in spreadsheets and SQL to achieve similar results. 

<img width="360" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3fcfcdcd-1bf5-4ba0-b06a-1ed05c7185be"> <br>
Let's start with the spreadsheet. We can use Sheet's version history, which provides a real-time tracker of all the changes and who made them from individual cells to the entire worksheet. <br>
<img width="377" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ffc489de-01d8-4851-b9d7-909afcc677df"> <br>
To find this feature, click the File tab, and then select Version history. <br>
<img width="267" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/97cb87e5-d207-400b-9115-66466b378555"> <br>
<img width="291" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/762df1e0-accd-4e56-9c5a-2ac696d6e59c"> <br>
In the right panel, choose an earlier version. <br>
<img width="287" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8ff12e4a-d097-453c-a7e1-72b754dc81e5"> <br>
We can find who edited the file and the changes they made in the column next to their name.
<img width="378" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2774b187-8152-4044-9817-ad72c7f0d9cf"> <br>
To return to the current version, go to the top left and click "Back." 
<img width="313" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/74a7ceb0-4040-4146-bf39-97d6a757c44a"> <br>
If you want to check out changes in a specific cell, we can right-click and select Show Edit History.
<img width="319" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d4d53587-2236-4b51-bcbc-cdefcdbc700e"> <br>
That's it. <br>
Also, if you want others to be able to browse a sheet's version history, you'll need to assign permission.

Now let's switch gears and talk about SQL. The way you create and view a changelog with SQL depends on the software program you're using. Some companies even have their own separate software that keeps track of changelogs and important SQL queries. This gets pretty advanced. But essentially, all you have to do is specify exactly what you did and why when you commit a query to the repository as a new and improved query. This lets(allows) the company to revert back to a previous version if something you've done crashes the system, which has happened to me before. 

Another option is to just add comments as you go while you're cleaning data in SQL. This will help you construct your changelog after the fact. 

<br>

<img width="523" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d9e8663c-fbc6-4696-96ba-cad6bc61907f"> <br>
For now, we'll check out query history, which tracks all the queries you've run. <br>
<img width="521" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40563c12-1089-49e4-bbf0-3ce144e10c58"> <br>
You can click on any of them to revert back to a previous version of your query or to bring up an older version to find what you've changed. Here's what we've got. I'm in the Query history tab. Listed on the bottom right are all the queries that run by date and time. <br>
<img width="523" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c96aafaf-c7b7-4fd6-863b-b9711a803b07"> <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/34d0e9a5-a5ab-4e16-bbd7-a03090c1e89a"> <br>
You can click on this icon to the right of each individual query to bring it up to the Query editor. 

Changelogs like these are a great way to keep yourself on track. It also lets your team get real-time updates when they want them. But there's another way to keep the communication flowing, and that's reporting. 

Stick around, and you'll learn some easy ways to share your documentation and maybe impress your stakeholders in the process. See you in the next video.


### Embrace changelogs
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1bed3273-a593-4be0-ae1b-b506453b7912">

**Automated version control takes you most of the way** <br>
<img width="630" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1702349-cd75-4c21-8b7f-7448e924644b">


**Changelogs take you down the last mile** <br>
<img width="614" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e620f4db-d745-4cd9-bbb0-ad6fd520ba5e">


**What also happens IRL (in real life)** <br>
<img width="621" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a7e0492e-0ff9-47cc-b7dc-d3eb753ce73b">


### Self-Reflection: Creating a changelog
<img width="644" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a0430c05-0154-45c0-97da-05ef8b2f30ea">

<img width="637" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ceda926f-d3f9-4984-815a-2a6ce14b7e2a">

<img width="641" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9f315a61-04ae-4725-aea3-f6b0ad4fc86d">
> [Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

>> # Changelog
>> This file contains the notable changes to the project

>> Version 1.0.0 (02-23-2019) 
-- ##) New <br>
    - Added column classifiers (Date, Time, PerUnitCost, TotalCost, etc. ) <br>
    - Added Column “AveCost” to track average item cost <br>
>> ##) Changes <br>
    -- Changed date format to MM-DD-YYYY <br>
    -- Removal of whitespace (cosmetic) <br>
>> ##) Fixes <br>
    -- Fixed misalignment in Column "TotalCost" where some rows did not match with correct dates <br>
    -- Fixed SUM to run over entire column instead of partial


**What to record in a changelog** <br>
<img width="638" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8c6236ee-0e96-46a1-acd6-ac52fa3fe069">


**Reflection** <br>
<img width="634" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/020fafc2-dd9a-42e2-b23d-105d875b219d">


### Why documentation is important
Great, you're back. Let's set the stage. The crime is dirty data. We've gathered the evidence. It's been cleaned, verified, and cleaned again. 

Now it's time to present our evidence. We'll retrace the steps and present our case to our peers. As we discussed earlier, data cleaning, verifying, and reporting is a lot like crime drama. Now it's our day in court. Just like a forensic scientist testifies on the stand about the evidence, data analysts are counted on to present their findings after a data cleaning effort. 

Earlier, we learned how to document and track every step of the data-cleaning process, which means we have solid information to pull from. As a quick refresher, documentation is the process of tracking changes, additions, deletions, and errors involved in a data cleaning effort, changelogs are good example of this. Since it's staged chronologically, it provides a real-time account of every modification.

Documenting will be a huge time saver for you as a future data analyst. It's basically a cheatsheet you can refer to if you're working with the similar data set or need to address similar errors. While your team can view changelogs directly, stakeholders can't and have to rely on your report to know what you did. <br>


Lets check out how we might document our data cleaning process using example we worked with earlier. <br>
<img width="563" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/77ff75c9-287d-4671-a558-8f83507f914a"> <br>
In that example, we found that this association had two instances of the same membership for $500 in its database. <br>
<img width="568" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c671d1e7-ca1b-4f4d-8b0f-38dfb070843e"> <br>
We decided to fix this manually by deleting the duplicate info.

<br>

There're plenty of ways we could go about documenting what we did. One common way is to just create a doc listing out the steps we took and the impact they had. <br>
<img width="568" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/db7fbead-c88f-4a7d-8a13-9bf21b8901e8"> <br>
For example, first on your list would be that you remove the duplicate instance, which decreased the number of rows from 33 to 32, and lowered the membership total by $500.

If we were working with SQL, we could include a comment in the statement describing the reason for a change without affecting the execution of the statement. That's something a bit more advanced, which we'll talk about later. <br>
Regardless of how we capture and share our changelogs, we're setting ourselves up for success by being 100 percent transparent about our data cleaning. This keeps everyone on the same page and shows project stakeholders that we are accountable for effective processes. In other words, this helps build our credibility as witnesses who can be trusted to present all the evidence accurately during testimony. For dirty data, it's an open and shut case.


### Feedback and cleaning
Welcome back. By now it's safe to say that verifying, documenting and reporting are valuable steps in the data-cleaning process. You have proof to give stakeholders that your data is accurate and reliable. And the effort to attain it was well-executed and documented. The next step is getting feedback about the evidence and using it for good, which we'll cover in this video.

Clean data is important to the task at hand. But the data-cleaning process itself can reveal insights that are helpful to a business. The feedback we get when we report on our cleaning can transform data collection processes, and ultimately business development. 

<img width="297" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/24c9fbe4-4665-4061-8e3b-cb0a58f8e519"> <br>
For example, one of the biggest challenges of working with data is dealing with errors. Some of the most common errors involve human mistakes like mistyping or misspelling, flawed processes like poor design of a survey form, and system issues where older systems integrate data incorrectly. Whatever the reason, data-cleaning can shine a light on the nature and severity of error-generating processes.

With consistent documentation and reporting, we can uncover error patterns in data collection and entry procedures and use the feedback we get to make sure common errors aren't repeated. Maybe we need to reprogram the way the data is collected or change specific questions on the survey form.

In more extreme cases, the feedback we get can even send us back to the drawing board to rethink expectations and possibly update quality control procedures. For example, sometimes it's useful to schedule a meeting with a data engineer or data owner to make sure the data is brought in properly and doesn't require constant cleaning.

Once errors have been identified and addressed, stakeholders have data they can trust for decision-making. And by reducing errors and inefficiencies in data collection, the company just might discover big increases to its bottom line. 

Congratulations! You now have the foundation you need to successfully verify a report on your cleaning results. Stay tuned to keep building on your new skills.


### Advanced functions for speedy data-cleaning
<img width="630" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/664b3e07-9d26-4983-b0dd-179e0cf3ad00">


****Keeping data clean and in sync with a source**** <br>
The [IMPORTRANGE](https://support.google.com/docs/answer/3093340?hl=en) function in Google Sheets and the [Paste Link](https://professor-excel.com/how-to-paste-cell-links/) feature (a Paste Special option in Microsoft Excel) both allow you to insert data from one sheet to another. Using these on a large amount of data is more efficient than manual copying and pasting. They also reduce the chance of errors being introduced by copying and pasting the wrong data. They are also helpful for data cleaning because you can “cherry pick” the data you want to analyze and leave behind the data that isn’t relevant to your project. Basically, it is like canceling noise from your data so you can focus on what is most important to solve your problem. This functionality is also useful for day-to-day data monitoring; with it, you can build a tracking spreadsheet to share the relevant data with others. The data is synced with the data source so when the data is updated in the source file, the tracked data is also refreshed. 

In Google Sheets, you can use the IMPORTRANGE function. It enables you to specify a range of cells in the other spreadsheet to duplicate in the spreadsheet you are working in. You must allow access to the spreadsheet containing the data the first time you import the data.

_The URL shown below is for syntax purposes only. Don't enter it in your own spreadsheet. Replace it with a URL to a spreadsheet you have created so you can control access to it by clicking the Allow access button._

<img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7dab143a-993f-4695-8f93-04a124c9fee4">

Refer to the [Google support page for IMPORTRANGE](https://support.google.com/docs/answer/3093340?hl=en#) for the sample usage and syntax

<br> 

**Example of using IMPORTRANGE** <br>
An analyst monitoring a fundraiser needs to track and ensure that matching funds are distributed. They use **IMPORTRANGE** to pull all the matching transactions into a spreadsheet containing all of the individual donations. This enables them to determine which donations eligible for matching funds still need to be processed. Because the total number of matching transactions increases daily, they simply need to change the range used by the function to import the most up-to-date data. 

On Tuesday, they use the following to import the donor names and matched amounts:

=IMPORTRANGE(“https://docs.google.com/spreadsheets/d/abcd123abcd123", "sheet1!A1:C10”, “Matched Funds!A1:B4001”)

On Wednesday, another 500 transactions were processed. They increase the range used by 500 to easily include the latest transactions when importing the data to the individual donor spreadsheet:

=IMPORTRANGE(“https://docs.google.com/spreadsheets/d/abcd123abcd123”, “Matched Funds!A1:B4501”)

_Note: The above examples are for illustrative purposes only. Don't copy and paste them into your spreadsheet. To try it out yourself, you will need to substitute your own URL (and sheet name if you have multiple tabs) along with the range of cells in the spreadsheet that you have populated with data._ 


<br> 


****Pulling data from other data sources**** <br>
The [**QUERY**](https://support.google.com/docs/answer/3093343?hl=en) function is also useful when you want to pull data from another spreadsheet. The **QUERY** function's SQL-like ability can extract specific data within a spreadsheet. For a large amount of data, using the QUERY function is faster than filtering data manually. This is especially true when repeated filtering is required. For example, you could generate a list of all customers who bought your company’s products in a particular month using manual filtering. But if you also want to figure out customer growth month over month, you have to copy the filtered data to a new spreadsheet, filter the data for sales during the following month, and then copy those results for the analysis. With the QUERY function, you can get all the data for both months without a need to change your original dataset or copy results.

The **QUERY** function syntax is similar to **IMPORTRANGE**. You enter the sheet by name and the range of data that you want to query from, and then use the SQL **SELECT** command to select the specific columns. You can also add specific criteria after the **SELECT** statement by including a **WHERE** statement. But remember, all of the SQL code you use has to be placed between the quotes!

Google Sheets run the Google Visualization API Query Language across the data. Excel spreadsheets use a query wizard to guide you through the steps to connect to a data source and select the tables. In either case, you are able to be sure that the data imported is verified and clean based on the criteria in the query.

<br>

**Examples of using QUERY** <br>

Check out the [Google support page for the QUERY function](https://support.google.com/docs/answer/3093343?hl=en) with sample usage, syntax, and examples you can download in a Google sheet.

Link to make a copy of the sheet: [QUERY examples](https://docs.google.com/spreadsheets/d/1815H5TCe91LLT6tD6FmxMHmeJAAkr4o5Q6rNpV6xiFk/copy)

**The solution** <br>
Analysts can use SQL to pull a specific dataset into a spreadsheet. They can then use the **QUERY** function to create multiple tabs (views) of that dataset. For example, one tab could contain all the sales data for a particular month and another tab could contain all the sales data from a specific region. This solution illustrates how SQL and spreadsheets are used well together.


<br>


**Filtering data to get what you want** <br>
The [FILTER](https://support.google.com/docs/answer/3093197?hl=en) function is fully internal to a spreadsheet and doesn’t require the use of a query language. The FILTER function lets you view only the rows (or columns) in the source data that meet your specified conditions. It makes it possible to pre-filter data before you analyze it.

The **FILTER** function might run faster than the **QUERY** function. But keep in mind, the **QUERY** function can be combined with other functions for more complex calculations. For example, the **QUERY** function can be used with other functions like **SUM** and **COUNT** to summarize data, but the **FILTER** function can't. 

<br>

**Example of using FILTER** <br>
Check out the [Google support page for the FILTER function](https://support.google.com/docs/answer/3093197?hl=en) with sample usage, syntax, and examples you can download in a Google sheet.

Link to make a copy of the sheet: [FILTER examples](https://docs.google.com/spreadsheets/d/1caULJLQvQuzBnCN7rO9utg0xSKrYms7wM0Ph7A2JXY4/copy)


### Test your knowledge on documenting the cleaning process
<img width="539" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ea2947dc-4a60-48d8-90ef-b90a0cffe4c2">

<img width="545" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2ecbb7cf-35b5-41e4-be3b-a00367869ae2">


## Module 4 challenge
<img width="567" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8af31160-b97f-4e37-9685-075d4108c7a9">

<img width="574" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7a7d9009-1918-4f44-b63d-56d894b3808c">

<img width="751" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5385d6e9-d278-44c2-8461-740b82840647">

<img width="403" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/11597932-6df1-4efe-a005-178cfbeaf631">

<img width="571" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6cb9d5e0-7ea5-44ae-8068-ac31a06c16df">

<img width="577" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/afda3c9b-d0e1-4fc9-b70a-1af3d25c5aa3">

<img width="570" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f66dd35a-bbed-4dac-8a8c-c7407864ef73">

<img width="576" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fd499517-5f56-4207-82af-ca0264b62f64">

<img width="571" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0dca94c2-bf67-4b3c-8650-a0b8c17d6026">


***


[Course 4 Module 4 Glossary](https://docs.google.com/document/d/1WicDnBSCvoxP-hu3ZyM8tH6XRupW7HAeIiA2Vpfbycs/template/preview)

