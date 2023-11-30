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









### Test your knowledge on manual data cleaning














## Documenting results and the cleaning process
### Capturing cleaning changes









### Embrace changelogs













### Self-Reflection: Creating a changelog










### Why documentation is important











### Feedback and cleaning










### Advanced functions for speedy data-cleaning










### Test your knowledge on documenting the cleaning process












## Module 4 challenge
















***



[Course 4 Module 4 Glossary]()

