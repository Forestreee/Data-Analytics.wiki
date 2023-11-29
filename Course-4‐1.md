# Google Data Analytics Professional
# [Process Data from Dirty to Clean](https://www.coursera.org/learn/process-data/home/module/1)

# WEEK1 - The importance of integrity
As you start thinking about how to prepare your data for exploration, this part of the course will highlight why data integrity is so essential to successful decision-making. You’ll learn about how data is generated and the techniques analysts use to decide what data to collect for analysis. And you'll discover structured and unstructured data, data types, and data formats.
## Learning Objectives
* Describe statistical measures associated with data integrity including statistical power, hypothesis testing, and margin of error
* Describe strategies that can be used to address insufficient data
* Discuss the importance of sample size with reference to sample bias and random samples
* Describe the relationship between data and related business objectives
* Define data integrity with reference to types and risks
* Discuss the importance of pre-cleaning activities

## Focus on integrity
### Introduction to focus on integrity
Hi! Good to see you! My name is Sally, and I'm here to teach you all about processing data. I'm a measurement and analytical lead at Google. My job is to help advertising agencies and companies measure success and analyze their data, so I get to meet with lots of different people to show them how data analysis helps with their advertising. Speaking of analysis, you did great earlier learning how to gather and organize data for analysis. It's definitely an important step in the data analysis process, so well done!

Now let's talk about how to make sure that your organized data is complete and accurate. Clean data is the key to making sure your data has integrity before you analyze it. We'll show you how to make sure your data is clean and tidy. Cleaning and processing data is one part of the overall data analysis process. As a quick reminder, that process is Ask, Prepare, Process, Analyze, Share, and Act.
  
<img width="111" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/34824d8e-e6a0-4a84-99e0-88f5b78b0caa"> <br>
Which means it's time for us to explore the Process phase, and I'm here to guide you the whole way. <br>

 I'm very familiar with where you are right now. I'd never heard of data analytics until I went through a program similar to this one. Once I started making progress, I realized how much I enjoyed data analytics and the doors it could open. And now I'm excited to help you open those same doors! One thing I realized as I worked for different companies, is that clean data is important in every industry.
> For example, I learned early in my career to be on the lookout for duplicate data, a common problem that analysts come across when cleaning. I used to work for a company that had different types of subscriptions. In our data set, each user would have a new row for each subscription type they bought, which meant users would show up more than once in my data. 
 So if I had counted the number of users in a table without accounting for duplicates like this, I would have counted some users twice instead of once. As a result, my analysis would have been wrong, which would have led to problems in my reports and for the stakeholders relying on my analysis. Imagine if I told the CEO that we had twice as many customers as we actually did!? That's why clean data is so important.

 So the first step in processing data is learning about data integrity. You will find out what data integrity is and why it is important to maintain it throughout the data analysis process. Sometimes you might not even have the data that you need, so you'll have to create it yourself. <br> <img width="151" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1ffae9bb-0aaf-4f19-8b13-3527fa415016"> <br>
 This will help you learn how sample size and random sampling can save you time and effort. <br> 
<img width="112" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c3dc3630-87b3-416b-af51-51c807806f74"> <br>
 Testing data is another important step to take when processing data. We'll share some guidance on how to test data before your analysis officially begins. <br>
 <img width="104" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2edadc17-41be-461a-a754-8c1209293de1"> <br>
 Just like you'd clean your clothes and your dishes in everyday life, analysts clean their data all the time, too. The importance of clean data will definitely be a focus here. <br> 
 <img width="125" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/908dcf89-a9d6-4a8a-aa49-773bee4761f4"> <br>
  You'll learn data cleaning techniques for all scenarios, along with some pitfalls to watch out for as you clean. <br>
 <img width="134" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fda5da34-98e5-4ca5-b2d1-9c18cf84e8e8"> <br> 
 You'll explore data cleaning in both spreadsheets and databases, building on what you've already learned about spreadsheets. <br> 
 We'll talk more about SQL and how you can use it to clean data and do other useful things, too. When analysts clean their data, they do a lot more than a spot check to make sure it was done correctly. <br> 
 <img width="144" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c9f30ea5-cc52-4731-8670-3cd3bc281563"> <br>
 You'll learn ways to verify and report your cleaning results.  This includes documenting your cleaning process, which has lots of benefits that we'll explore.  It's important to remember that processing data is just one of the tasks you'll complete as a data analyst.

  Actually, your skills with cleaning data might just end up being something you highlight on your resume when you start job hunting. Speaking of resumes, you'll be able to start thinking about how to build your own from the perspective of a data analyst. Once you're done here, you'll have a strong appreciation for clean data and how important it is in the data analysis process. So let's get started!


### Course syllabus
**Course content** <br> 
 Course 4 – Process Data from Dirty to Clean 

1. **Ensuring data integrity**. Data integrity is necessary to ensure a successful analysis. In this part of the course, you will explore methods and steps that analysts take to check data for integrity. This includes knowing what to do when you have an insufficient amount of data. You will also learn about sample size, avoiding sample bias, and using random samples. All of these measures also help to ensure a successful data analysis.

2. **Understanding clean data**. Every data analyst wants clean data to work with when performing an analysis. In this part of the course, you will learn the difference between clean and dirty data. You will practice data cleaning techniques in spreadsheets and other tools.

3. **Cleaning data using SQL**. Knowing a variety of ways to clean data can make an analyst’s job much easier. In this part of the course, you will use SQL to clean data from databases. You will explore how SQL queries and functions can be used to clean and transform your data before an analysis.

4. **Verifying and reporting cleaning results**. Cleaning data is an important step in the data analysis process. In this part of the course, you will verify that data is clean and report data cleaning results. With verified clean data, you will be ready for the next step in the data analysis process.

5. **(Optional) Adding data to your resume**. Creating an effective resume will help you in your data analytics career. In this part of the course, you will learn all about the job application process. Your focus will be on building a resume that highlights your strengths and relevant experience. 

6. **Completing the Course Challenge**. At the end of this course, you will be able to apply what you have learned in the Course Challenge. The Course Challenge will ask you questions about the key concepts and then will give you an opportunity to put them into practice as you go through prepared scenarios.


## Data integrity and analytics objectives
### Why data integrity is important
 Welcome back. We're going to discuss data integrity and some risks you might run into as a data analyst.
 
<img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bd93a64d-8e8b-42f7-a89d-2ed61d4244be"> <br>
 A strong analysis depends on the integrity of the data. If the data you're using is compromised in any way, your analysis won't be as strong as it should be. 

<img width="415" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eb697f68-844e-482e-a406-7df8a537aa0b"> <br>
 Data integrity is the accuracy, completeness, consistency, and trustworthiness of data throughout its lifecycle. That might sound like a lot of qualities for the data to live up to. But trust me, it's worth it to check for them all before proceeding with your analysis.  Otherwise, your analysis could be wrong. Not because you did something wrong, but because the data you were working with was wrong to begin with.  

 When data integrity is low, it can cause anything from the loss of a single pixel in an image to an incorrect medical decision.  In some cases, one missing piece can make all of your data useless. Data integrity can be compromised in lots of different ways. <br>  
 <img width="116" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f5c54d73-d50d-45cb-bfd3-ec86d8024d68"> <br>
 There's a chance data can be compromised every time it's replicated, transferred, or manipulated in any way.

<img width="419" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e981bc19-2190-492c-90c4-9a7e157e1bd2"> <br>
 Data replication is the process of storing data in multiple locations. If you're replicating data at different times in different places, there's a chance your data will be out of sync. This data lacks integrity because different people might not be using the same data for their findings, which can cause inconsistencies.

<img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/708421de-9a5f-4411-a15b-fbcc88f352d6"> <br>
  There's also the issue of data transfer, which is the process of copying data from a storage device to memory, or from one computer to another. If your data transfer is interrupted, you might end up with an incomplete data set, which might not be useful for your needs. 

<img width="400" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fcf2f5f5-92b6-4987-a162-2d16af391b4d"> <br>
 The data manipulation process involves changing the data to make it more organized and easier to read. Data manipulation is meant to make the data analysis process more efficient, but an error during the process can compromise the efficiency.

<img width="378" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/513a1f25-d9cd-4e98-af9a-e64005ce024e"> <br>
  Finally, data can also be compromised through human error, viruses, malware, hacking, and system failures, which can all lead to even more headaches. I'll stop there. That's enough potentially bad news to digest. 

<img width="468" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c23c6f2c-386f-4b2a-a08f-f81cf0e6573e"> <br>
  Let's move on to some potentially good news. In a lot of companies, the data warehouse or data engineering team takes care of ensuring data integrity. 

 Coming up, we'll learn about checking data integrity as a data analyst. But rest assured, someone else will usually have your back too. After you've found out what data you're working with, it's important to double-check that your data is complete and valid before analysis. <br>
 This will help ensure that your analysis and eventual conclusions are accurate. Checking data integrity is a vital step in processing your data to get it ready for analysis, whether you or someone else at your company is doing it. Coming up, you'll learn even more about data integrity. See you soon!


### More about data integrity and compliance

<img width="492" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/897a38ca-8eca-43e4-b2da-23be1e7040ee">

<img width="488" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ddfa2cd7-0827-4c80-b3c5-10b41322f5ef">

<img width="496" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eb49933a-6ad4-4c0f-ab53-2130a8dea740">

**Reference: Data constraints and examples** <br>
hashtags# data type, data range, mandatory, unique, regular expression(regex) patterns, cross-field validation, primary-key, set-membership, foreign-key, accuracy, completeness, consistency 


| Constraint Type        | Definition                                                                                        | Examples                                                                                           |
|------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Data Type              | Values must be of a certain type: date, number, percentage, Boolean, etc.                          | If the data type is a date, a single number like 30 would fail the constraint and be invalid      |
| Data Range             | Values must fall between predefined maximum and minimum values                                    | If the data range is 10-20, a value of 30 would fail the constraint and be invalid                |
| Mandatory              | Values can’t be left blank or empty                                                               | If age is mandatory, that value must be filled in                                                    |
| Unique                 | Values can’t have a duplicate                                                                    | Two people can’t have the same mobile phone number within the same service area                    |
| Regex Patterns         | Values must match a prescribed pattern                                                           | A phone number must match ###-###-#### (no other characters allowed)                               |
| Cross-Field Validation | Certain conditions for multiple fields must be satisfied                                         | Values are percentages and values from multiple fields must add up to 100%                          |
| Primary Key            | (Databases only) Value must be unique per column                                                 | A database table can’t have two rows with the same primary key value                                 |
| Set-Membership         | (Databases only) Values for a column must come from a set of discrete values                       | Value for a column must be set to Yes, No, or Not Applicable                                         |
| Foreign Key            | (Databases only) Values for a column must be unique values coming from a column in another table | In a U.S. taxpayer database, the State column must be a valid state or territory from a States table |
| Accuracy               | The degree to which the data conforms to the actual entity being measured or described             | If values for zip codes are validated by street location, the accuracy of the data goes up           |
| Completeness           | The degree to which the data contains all desired components or measures                          | If data for personal profiles require hair and eye color, and both are collected, the data is complete |
| Consistency            | The degree to which the data is repeatable from different points of entry or collection           | If a customer has the same address in the sales and repair databases, the data is consistent          |


### Balancing objectives with data integrity
It's good to remember to check for data integrity.
<img width="342" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/860fdc48-fecc-494d-a8b2-439ccfc25640"> <br>
 It's also important to check that the data you use aligns with the business objective. <br>
 This adds another layer to the maintenance of data integrity because the data you're using might have limitations that you'll need to deal with. The process of matching data to business objectives can actually be pretty straightforward.

<img width="336" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/136cf405-47c5-4193-bbe7-7ece4b904fbb"> <br>
 Here's a quick example. Let's say you're an analyst for a business that produces and sells auto parts.

<img width="342" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8bb9c7d9-f975-402e-a325-df42467f0722"> <br>
 If you need to address a question about the revenue generated by the sale of a certain part, then you'd pull up the revenue table from the data set.

<img width="334" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/af032be5-a4f6-41bd-bc61-ade8cd536759"> <br>
 If the question is about customer reviews, then you'd pull up the reviews table to analyze the average ratings.

But before digging into any analysis, you need to consider a few limitations that might affect it. If the data hasn't been cleaned properly, then you won't be able to use it yet. You would need to wait until a thorough cleaning has been done. 

<img width="122" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/083ecbda-7d41-4bce-9f8e-d2b623c1501e"> <br>
 Now, let's say you're trying to find how much an average customer spends. You notice the same customer's data showing up in more than one row. 
  To fix this, you might need to change the format of the data, or you might need to change the way you calculate the average. Otherwise, it will seem like the data is for two different people, and you'll be stuck with misleading calculations.

<img width="134" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/27a76841-6a90-4999-8842-ac07d529c23e"> <br>
 You might also realize there's not enough data to complete an accurate analysis. Maybe you only have a couple of months' worth of sales data. There's a slim chance you could wait for more data, but it's more likely that you'll have to change your process or find alternate sources of data while still meeting your objective.

<img width="386" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/90f1ca16-5b36-4c64-a768-8a5020ef7902"> <br>
 I like to think of a data set like a picture. Take this picture. What are we looking at? Unless you're an expert traveler or know the area, it may be hard to pick out from just these two images.

<img width="426" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a7fb3f4b-fff7-4329-b6e5-2875a6a6885a"> <br>
 Visually, it's very clear when we aren't seeing the whole picture. When you get the complete picture, you realize... you're in London!
 
 With incomplete data, it's hard to see the whole picture to get a real sense of what is going on. We sometimes trust data because if it comes to us in rows and columns, it seems like everything we need is there if we just query it. But that's just not true. I remember a time when I found out I didn't have enough data and had to find a solution. <br>
 I was working for an online retail company and was asked to figure out how to shorten customer purchase to delivery time. Faster delivery times usually lead to happier customers. When I checked the data set, I found very limited tracking information. We were missing some pretty key details. So the data engineers and I created new processes to track additional information, like the number of stops in a journey. Using this data, we reduced the time it took from purchase to delivery and saw an improvement in customer satisfaction. That felt pretty great! <br>
 Learning how to deal with data issues while staying focused on your objective will help set you up for success in your career as a data analyst. And your path to success continues. Next step, you'll learn more about aligning data to objectives. Keep it up!


### Well-aligned objectives and data
<img width="489" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5de057b3-48e2-49d2-badd-9fe2dcaa078e">

<img width="507" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dd8e2afd-9f5d-4052-91b8-8ae4b0943c8f">

<img width="501" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dcb85543-8c3a-46d8-a6a3-33d69bb24123">

<img width="502" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/92e98cf5-14d3-4c2d-b497-66f099a37570"> <br>
> **Pro tip 1** <br>
In the above process, the analyst could use VLOOKUP to look up the data in Steps 1, 2, and 3 to populate the values in the spreadsheet in Step 4. 
[VLOOKUP](https://support.microsoft.com/en-us/office/vlookup-function-0bbc8083-26fe-4963-8ab8-93a18ad188a1) is a spreadsheet function that searches for a certain value in a column to return a related piece of information. Using VLOOKUP can save a lot of time; without it, you have to look up dates and names manually. <br> 
- Refer to the [VLOOKUP](https://support.google.com/docs/answer/3093318?hl=en)
 page in the Google Help Center for how to use the function in Google Sheets.

> **Pro tip 2** <br>
In Step 4 of the above process, the analyst could use the DATEDIF function to automatically calculate the difference between the dates in column C and column D. The function can calculate the number of days between two dates. <br> 
- Refer to the Microsoft Support 
[DATEDIF](https://support.microsoft.com/en-us/office/datedif-function-25dba1a4-2812-480b-84dd-8b32a451b35c) page for how to use the function in Excel. The [DAYS360](https://support.microsoft.com/en-us/office/days360-function-b9a509fd-49ef-407e-94df-0cbda5718c2a) function does the same thing in  accounting spreadsheets that use a 360-day year (twelve 30-day months). <br> 
- Refer to the [DATEDIF](https://support.google.com/docs/answer/6055612?hl=en)
 page in the Google Help Center for how to use the function in Google Sheets.

<img width="504" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/237d0991-3603-49ec-aad3-a6e14a36339b">

<img width="501" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/18d0efb2-91c8-4235-97f8-9cbdeb3f30a9">


### Practice Quiz: data integrity and analytics objectives
<img width="495" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a8e8d2e1-a601-43d5-a9d6-c0bd63474dd8">

<img width="393" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7a13ca13-42a4-4d63-ac86-0d0757a10b80">

<img width="640" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/677e5224-eb53-4875-ad49-97ea9f123a89">


## Overcoming the challenges of insufficient data
### Dealing with insufficient data
Every analyst has been in a situation where there is insufficient data to help with their business objective. Considering how much data is generated every day, it may be hard to believe, but it's true. <br>
 <img width="378" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c8b4d182-8dc7-4679-b65e-f0902c3102c1"> <br>
 So let's discuss what you can do when you have insufficient data. We'll cover how to set limits for the scope of your analysis and what data you should include.

 At one point, I was a data analyst at a support center. Every day, we received customer questions, which were logged in as support tickets. I was asked to forecast the number of support tickets coming in per month to figure out how many additional people we needed to hire. It was very important that we had sufficient data spanning back at least a couple of years because I had to account for year-to-year and seasonal changes. <br>
  If I just had the current year's data available, I wouldn't have known that a spike in January is common and has to do with people asking for refunds after the holidays. Because I had sufficient data, I was able to suggest we hire more people in January to prepare. <br>
 Challenges are bound to come up, but the good news is that once you know your business objective, you'll be able to recognize whether you have enough data. And if you don't, you'll be able to deal with it before you start your analysis. 

 Now, let's check out some of those limitations you might come across and how you can handle different types of insufficient data. <br>
<img width="278" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a813bae2-8650-4256-a394-12de6ccd7518"> <br>
> Say you're working in the tourism industry, and you need to find out which travel plans are searched most often. If you only use data from one booking site, you're limiting yourself to data from just one source. 

> Other booking sites might show different trends that you would want to consider for your analysis. If a limitation like this impacts your analysis, you can stop and go back to your stakeholders to figure out a plan. <br>
 If your data set keeps updating, that means the data is still incoming and might not be complete. So if there's a brand new tourist attraction that you're analyzing interest and attendance for, there's probably not enough data for you to determine trends. 
>> For example, you might want to wait a month to gather data. Or you can check in with the stakeholders and ask about adjusting the objective. 
>>> For example, you might analyze trends from week to week instead of month to month. You could also base your analysis on trends over the past three months and say, "Here's what attendance at the attraction for month four could look like."

> You might not have enough data to know if this number is too low or too high. But you would tell stakeholders that it's your best estimate based on the data that you currently have. On the other hand, your data could be older and no longer be relevant. Outdated data about customer satisfaction won't include the most recent responses. 

> So you'll be relying on the ratings for hotels or vacation rentals that might no longer be accurate. In this case, your best bet might be to find a new data set to work with. Data that's geographically-limited could also be unreliable.

If your company is global, you wouldn't want to use data limited to travel in just one country. You would want a data set that includes all countries. So that's just a few of the most common limitations you'll come across and some ways you can address them. 

<img width="369" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5ab4d634-6c5d-43f9-84c6-35a8e5e1ba61"> <br> 
 You can identify trends with the available data or wait for more data if time allows; you can talk with stakeholders and adjust your objective; or you can look for a new data set.
 The need to take these steps will depend on your role in your company and possibly the needs of the wider industry. But learning how to deal with insufficient data is always a great way to set yourself up for success. 
 
<img width="512" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/45a2e4d4-a7c8-4645-942d-ea2a3dcaa744">

 Your data analyst powers are growing stronger. And just in time. After you learn more about limitations and solutions, you'll learn about statistical power, another fantastic tool for you to use. See you soon!


### What to do when you find an issue with your data
<img width="488" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f672595c-f945-45f7-91bd-1121e955caa3">

<img width="501" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/75eec65d-8f32-4079-a435-acb63923fd0c">

**Data issue 1: no data** <br>
| **Possible Solutions**                                                                                                                            | **Examples of solutions in real life**                                                                                                                                         |
|-----------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Gather the data on a small scale to perform a preliminary analysis and then request additional time to complete the analysis after you have collected more data. | If you are surveying employees about what they think about a new performance and bonus plan, use a sample for a preliminary analysis. Then, ask for another 3 weeks to collect the data from all employees. |
| If there isn’t time to collect data, perform the analysis using proxy data from other datasets. This is the most common workaround.                | If you are analyzing peak travel times for commuters but don’t have the data for a particular city, use the data from another city with a similar size and demographic. |

**Data issue 2: too little data** <br>
| **Possible Solutions**                                                           | **Examples of solutions in real life**                                                                                                                        |
|-------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Do the analysis using proxy data along with actual data.                      | If you are analyzing trends for owners of golden retrievers, make your dataset larger by including the data from owners of labradors. |
| Adjust your analysis to align with the data you already have.                 | If you are missing data for 18-to 24-year-olds, do the analysis but note the following limitation in your report: this conclusion applies to adults 25 years and older only. |

**Data issue 3: wrong data, including data with errors***
| **Possible Solutions**                                                                                                           | **Examples of solutions in real life**                                                                                                                                                                 |
|-------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| If you have the wrong data because requirements were misunderstood, communicate the requirements again.                     | If you need the data for female voters and received the data for male voters, restate your needs.                                                                          |
| Identify errors in the data and, if possible, correct them at the source by looking for a pattern in the errors.             | If your data is in a spreadsheet and there is a conditional statement or boolean causing calculations to be wrong, change the conditional statement instead of just fixing the calculated values. |
| If you can’t correct data errors yourself, you can ignore the wrong data and go ahead with the analysis if your sample size is still large enough and ignoring the data won’t cause systematic bias. | If your dataset was translated from a different language and some of the translations don’t make sense, ignore the data with bad translation and go ahead with the analysis of the other data. |

* _Important note: sometimes data with errors can be a warning sign that the data isn’t reliable. Use your best judgment._

<img width="511" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/48609762-1599-447e-aca4-f6c110579a95">


### The importance of sample size
 Okay, earlier we talked about having the right kind of data to meet your business objective and the importance of having the right amount of data to make sure your analysis is as accurate as possible. 

 <img width="335" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/109e372a-47bd-441e-a7d0-67ac01adab3f"> <br>
  You might remember that for data analysts, a population is all possible data values in a certain dataset.
 . If you're able to use 100 percent of a population in your analysis, that's great. But sometimes collecting information about an entire population just isn't possible. It's too time-consuming or expensive. <br>
> <img width="301" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d340ffd0-c619-412b-9da9-ca5115922a21"> <br>
  For example, let's say a global organization wants to know more about pet owners who have cats. <br>
<img width="409" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d7a87e8e-2ae2-48c7-a25e-16ed45aa6ed7"> <br>
  You're tasked with finding out which kinds of toys cat owners in Canada prefer. But there's millions of cat owners in Canada, so getting data from all of them would be a huge challenge. 

<img width="344" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a5cfcb8c-08ed-475d-ae4b-87e58dd23614"> <br>
  Fear not! Allow me to introduce you to... sample size! When you use sample size or a sample, you use a part of a population that's representative of the population. <br>
 The goal is to get enough information from a small group within a population to make predictions or conclusions about the whole population. <br>
 The sample size helps ensure the degree to which you can be confident that your conclusions accurately represent the population. 

<img width="426" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fd372b9f-be07-47d4-8dc6-3e06c4ce3aa2"> <br> 
<img width="429" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/397918f3-035d-4140-b2d2-593407b9b393">
 The sample size helps ensure the degree to which you can be confident that your conclusions accurately represent the population. For the data on cat owners, a sample size might contain data about hundreds or thousands of people rather than millions. Using a sample for analysis is more cost-effective and takes less time.
  If done carefully and thoughtfully, you can get the same results using a sample size instead of trying to hunt down every single cat owner to find out their favorite cat toys. 

 There is a potential downside, though. When you only use a small sample of a population, it can lead to uncertainty. You can't really be 100 percent sure that your statistics are a complete and accurate representation of the population.  This leads to sampling bias, which we covered earlier in the program. <br>  
<img width="369" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0b937cbd-4584-4f6e-8072-6e4fa497666c"> <br>  
  Sampling bias is when a sample isn't representative of the population as a whole. This means some members of the population are being overrepresented or underrepresented. <br> 
<img width="418" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/06ebc19c-0029-4bf3-80b8-088f592982f1"> <br>
  For example, if the survey used to collect data from cat owners only included people with smartphones, then cat owners who don't have a smartphone wouldn't be represented in the data. <br>
 
Using random sampling can help address some of those issues with sampling bias. <br>
<img width="358" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3dd25815-91de-4cdc-97c3-9b39e13bd8eb"> <br>
 Random sampling is a way of selecting a sample from a population so that every possible type of the sample has an equal chance of being chosen. <br> 
 <img width="421" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2e10801e-68c4-4e45-b265-598504c9d4b9"> <br>
  Going back to our cat owners again, using a random sample of cat owners means cat owners of every type have an equal chance of being chosen. Cat owners who live in apartments in Ontario would have the same chance of being represented as those who live in houses in Alberta.

 As a data analyst, you'll find that creating sample sizes usually takes place before you even get to the data. But it's still good for you to know that the data you are going to analyze is representative of the population and works with your objective. <br>
 It's also good to know what's coming up in your data journey. In the next session, you'll have an option to become even more comfortable with sample sizes. See you there.

 <img width="502" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f9c7fddf-821b-4a7b-95b9-1c14f9be9a58"> <br>
 <img width="577" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/06181e00-b52c-47e7-809f-1bb467565b09">


### Calculating sample size
<img width="495" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/44c87c36-e037-48fa-997d-8f20cc598a83"> <br>
| **Terminology**           | **Definitions**                                                                                                                  |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| **Population**             | The entire group that you are interested in for your study. For example, if you are surveying people in your company, the population would be all the employees in your company. |
| **Sample**                 | A subset of your population. Just like a food sample, it is called a sample because it is only a taste. So if your company is too large to survey every individual, you can survey a representative sample of your population. |
| **Margin of Error**        | Since a sample is used to represent a population, the sample’s results are expected to differ from what the result would have been if you had surveyed the entire population. This difference is called the margin of error. The smaller the margin of error, the closer the results of the sample are to what the result would have been if you had surveyed the entire population. |
| **Confidence Level**       | How confident you are in the survey results. For example, a 95% confidence level means that if you were to run the same survey 100 times, you would get similar results 95 of those 100 times. Confidence level is targeted before you start your study because it will affect how big your margin of error is at the end of your study. |
| **Confidence Interval**    | The range of possible values that the population’s result would be at the confidence level of the study. This range is the sample result +/- the margin of error. |
| **Statistical Significance**| The determination of whether your result could be due to random chance or not. The greater the significance, the less due to chance. |

<img width="496" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/07cb0d60-be57-423b-abe5-310f7ad8f645"> <br>
Still curious? Without getting too much into the math, check out these articles: <br> 
- [Central Limit Theorem (CLT)](https://www.investopedia.com/terms/c/central_limit_theorem.asp): This article by Investopedia explains the Central Limit Theorem and briefly describes how it can apply to an analysis of a stock index. 
- [Sample Size Formula](https://www.statisticssolutions.com/dissertation-resources/sample-size-calculation-and-sample-size-justification/sample-size-formula/): This article by Statistics Solutions provides a little more detail about why some researchers use 30 as a minimum sample size.

**Sample sizes vary by business problem** <br>
<img width="504" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d69e2b53-b44a-4d32-9c5a-5bb9f45564d7"> <br>
<img width="509" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a6534239-16bf-4d13-889d-b3c078333b31"> <br>
> Refer to the [Determine the Best Sample Size](https://www.coursera.org/learn/process-data/lecture/mSj5A/determine-the-best-sample-size) video for a demonstration of a sample size calculator, or refer to the [Sample Size Calculator](https://www.coursera.org/learn/process-data/supplement/ZqcDw/sample-size-calculator) reading for additional information.


### Self-Reflection: Why pre-cleaning activities are important
<img width="715" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0230244b-47b8-4cee-b795-716f7bacf5b3">
<img width="692" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/83336f63-d032-4d5c-b64c-f304c746b8f0">

**What makes data insufficient** <br>
> One of the objectives of pre-cleaning activities is to address insufficient data. Recall from previous lessons that data can be insufficient for a number of reasons. Insufficient data has one or more of the following problems: <br>
- Comes from only one source
- Continuously updates and is incomplete
- Is outdated
- Is geographically limited

> To deal with insufficient data, you can: <br>
- Identify trends within the available data
- Wait for more data if time allows
- Discuss with stakeholders and adjust your objective
- Search for a new dataset

<img width="703" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/65df2bcb-1b95-4a6e-8939-4f54c015834a">


### Practice Quiz: insufficient data
<img width="696" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b19bdf64-d09e-4e9f-b947-52275ae0cba4"> <br>
<img width="577" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2a3b54ee-207b-4091-9f58-357565ceef8e"> <br>
<img width="677" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b2d16942-5ac5-494a-8fa9-a7d7b88f1378">


## Testing your data
### Using statistical power
 Hey, there. We've all probably dreamed of having a superpower at least once in our lives. I know I have. I'd love to be able to fly. But there's another superpower you might not have heard of: _statistical power_.

<img width="353" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f4b2854d-5de4-4fd0-a5bf-30b3c68e2d14"> <br>
 Statistical power is the probability of getting meaningful results from a test. I'm guessing that's not a superpower any of you have dreamed about. Still, it's a pretty great data superpower. For data analysts, your projects might begin with a test or study. 

<img width="339" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c4ccb253-ed9b-46a4-ac67-b13bc2395501"> <br>
 Hypothesis testing is a way to see if a survey or experiment has meaningful results. Here's an example. 
> <img width="177" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/07082623-304c-407f-aa2a-099ac09dcf9e"> <br> <img width="376" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b9ed8550-5ffd-4e18-b515-b7752a7b0805"> <br>
 Let's say you work for a restaurant chain that's planning a marketing campaign for their new milkshakes. You need to test the ad on a group of customers before turning it into a nationwide ad campaign. In the test, you want to check whether customers like or dislike the campaign. You also want to rule out any factors outside of the ad that might lead them to say they don't like it.

<img width="367" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ce74ea7f-8fc2-4411-a574-7b84c9c29792"> <br>
Using all your customers would be too time-consuming and expensive. So, you'll need to figure out how many customers you'll need to show that the ad is effective. Fifty probably wouldn't be enough. Even if you randomly chose 50 customers, you might end up with customers who don't like milkshakes at all. And if that happens, you won't be able to measure the effectiveness of your ad in getting more milkshake orders since no one in the sample size would order them.

<img width="328" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c9ac3d56-5013-44c6-a794-22673d4dfe5c"> <br>
 That's why you need a larger sample size: so you can make sure you get a good number of all types of people for your test. Usually, the larger the sample size, the greater the chance you'll have statistically significant results with your test. And that's statistical power.

<img width="325" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e36e7222-daf1-4e5d-a996-1fd51fed2c21"> <br>
 In this case, using as many customers as possible will show the actual differences between the groups who like or dislike the ad versus people whose decision wasn't based on the ad at all. <br>
 There are ways to accurately calculate statistical power, but we won't go into them here. You might need to calculate it on your own as a data analyst.

<img width="64" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f599932f-9273-4428-9294-de5c436d562c"> <br>
For now, you should know that statistical power is usually shown as a value out of one. So if your statistical power is 0.6, that's the same thing as saying 60%. 

<img width="324" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b90dd2ee-72eb-4378-826b-4bc01b9a8c34"> <br>
 In the milkshake ad test, if you found a statistical power of 60%, that means there's a 60% chance of you getting a statistically significant result on the ad's effectiveness. <br>
 <img width="355" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3f98b476-8cc1-4cea-8f67-5697e9b94dbe"> <br>
  "Statistically significant" is a term that is used in statistics. If you want to learn more about the technical meaning, you can search online. But in basic terms, if a test is statistically significant, it means the results of the test are real and not an error caused by random chance. **So there's a 60% chance that the results of the milkshake ad test are reliable and real and a 40% chance that the result of the test is wrong.**

<img width="357" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bea3c623-2972-4b3c-9265-bd27a1ab1d84"> <br>
 Usually, you need a statistical power of at least 0.8 or 80% to consider your results statistically significant.

Let's check out one more scenario. We'll stick with milkshakes because, well, because I like milkshakes. Imagine you work for a restaurant chain that wants to launch a brand-new birthday cake flavored milkshake. <br> 
 <img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4a11ec6e-ab24-4aae-b066-ce5617c6fbf1"> <br>
 This milkshake will be more expensive to produce than your other milkshakes. Your company hopes that the buzz around the new flavor will bring in more customers and money to offset this cost. They want to test this out in a few restaurant locations first. So let's figure out how many locations you'd have to use to be confident in your results. <br>
 > First, you'd have to think about what might prevent you from getting statistically significant results. Are there restaurants running any other promotions that might bring in new customers? Do some restaurants have customers that always buy the newest item, no matter what it is? Do some locations have construction that recently started, that would prevent customers from even going to the restaurant? 

<img width="335" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/15f963e7-2216-42f6-860f-3502278b4655"> <br>
 To get a higher statistical power, you'd have to consider all of these factors before you decide how many locations to include in your sample size for your study. <br>
 You want to make sure any effect is most likely due to the new milkshake flavor, not another factor. <br>
 The measurable effects would be an increase in sales or the number of customers at the locations in your sample size. That's it for now. Coming up, we'll explore sample sizes in more detail, so you can get a better idea of how they impact your tests and studies.

In the meantime, you've gotten to know a little bit more about milkshakes and superpowers. And of course, statistical power. Sadly, only statistical power can truly be useful for data analysts. Though putting on my cape and flying to grab a milkshake right now does sound pretty good.
​
<img width="403" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/37bc67dc-7806-4dbd-8be6-277ba68d54e5">

[A Gentle Introduction to Statistical Power and Power Analysis in Python](https://machinelearningmastery.com/statistical-power-and-power-analysis-in-python/) sums it up nicely: <br>
"**Statistical power** can be calculated and reported for a completed experiment to comment on the confidence one might have in the conclusions drawn from the results of the study. It can also be used as a tool to estimate the number of observations or sample size required in order to detect an effect in an experiment." <br> 
**Optional**: If you want a more detailed explanation of statistical power and power analysis, the above link is a tutorial that also lists additional references.


### What to do when there is no data
<img width="502" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1157f791-6c7a-4b01-a08b-36937c56e519">

Proxy data examples <br>
Sometimes the data to support a business objective isn’t readily available. This is when proxy data is useful. Take a look at the following scenarios and where proxy data comes in for each example: <br>
| **Business Scenario** | **How Proxy Data Can Be Used** |
| --- | --- |
| A new car model was just launched a few days ago and the auto dealership can’t wait until the end of the month for sales data to come in. They want sales projections now. | The analyst proxies the number of clicks to the car specifications on the dealership’s website as an estimate of potential sales at the dealership. |
| A brand new plant-based meat product was only recently stocked in grocery stores and the supplier needs to estimate the demand over the next four years. | The analyst proxies the sales data for a turkey substitute made out of tofu that has been on the market for several years to estimate the demand for the new plant-based meat product over the next four years. |
| The Chamber of Commerce wants to know how a tourism campaign is going to impact travel to their city, but the results from the campaign aren’t publicly available yet. | The analyst proxies the historical data for airline bookings to the city one to three months after a similar tourism campaign was run six months earlier to estimate how the current campaign is likely to impact travel to the city, even though the results from the current campaign aren’t publicly available yet. |


**Open (public) datasets** <br>
If you are part of a large organization, you might have access to lots of sources of data. But if you are looking for something specific or a little outside your line of business, you can also make use of open or public datasets. (You can refer to this 
[Medium article](https://medium.com/thinkdata/is-there-a-difference-between-open-data-and-public-data-2b8d5608b2f1) for a brief explanation of the difference between open and public data.)

Here's an example. A nasal version of a vaccine was recently made available. A clinic wants to know what to expect for contraindications, but just started collecting first-party data from its patients. A **contraindication** is a condition that may cause a patient not to take a vaccine due to the harm it would cause them if taken. To estimate the number of possible contraindications, a data analyst proxies an open dataset from a trial of the injection version of the vaccine. The analyst selects a subset of the data with patient profiles most closely matching the makeup of the patients at the clinic. 

There are plenty of ways to share and collaborate on data within a community. Kaggle ([kaggle.com](https://www.kaggle.com/)) which we previously introduced, has datasets in a variety of formats including the most basic type, Comma Separated Values (CSV) files. <br>
 <img width="331" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e94c547d-b694-42a2-b68d-d0d8daa00e81">


**CSV, JSON, SQLite, and BigQuery datasets** <br>
- CSV: Check out this [Credit card customers](https://www.kaggle.com/sakshigoyal7/credit-card-customers) dataset, which has information from 10,000 customers including age, salary, marital status, credit card limit, credit card category, etc. (CC0: Public Domain, Sakshi Goyal). 
- JSON: Check out this JSON dataset for 
[trending YouTube videos](https://www.kaggle.com/datasnaek/youtube-new) (CC0: Public Domain, Mitchell J).
- SQLite: Check out this SQLite dataset for 24 years worth of [U.S. wildfire data](https://www.kaggle.com/rtatman/188-million-us-wildfires)
(CC0: Public Domain, Rachael Tatman).
- BigQuery: Check out this [Google Analytics 360](https://www.kaggle.com/bigquery/google-analytics-sample) sample dataset from the Google Merchandise Store (CC0 Public Domain, Google BigQuery). <br>
Refer to the Kaggle [documentation for datasets](https://www.kaggle.com/docs/datasets) for more information and search for and explore datasets on your own at [kaggle.com/datasets](https://www.kaggle.com/datasets).

As with all other kinds of datasets, be on the lookout for duplicate data and ‘Null’ in open datasets. Null most often means that a data field was unassigned (left empty), but sometimes Null can be interpreted as the value, 0. It is important to understand how Null was used before you start analyzing a dataset with Null data. 


### Determine the best sample size
Great to see you again. Here, we'll go into more detail about sample sizes and data integrity. If you've ever been to a store that hands out samples, you know it's one of life's little pleasures. For me, anyway! Those small samples are also a very smart way for businesses to learn more about their products from customers without having to give everyone a free sample. <br>
 A lot of organizations use sample sizes in a similar way. They take one part of something larger. In this case, a sample of a population. Sometimes they'll perform complex tests on their data to see if it meets their business objectives.  We won't go into all the calculations needed to do this effectively. Instead, we'll focus on a "big picture" look at the process and what it involves. 

<img width="338" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5e11a6f5-d089-4e2e-a1b9-fb98760e5da5"> <br>
 As a quick reminder, sample size is a part of a population that is representative of the population. For businesses, it's a very important tool. It can be both expensive and time-consuming to analyze an entire population of data. Using sample size usually makes the most sense and can still lead to valid and useful findings.

 There are handy calculators online that can help you find sample size. You need to input the confidence level, population size, and margin of error. We've talked about population size before. To build on that, we'll learn about confidence level and margin of error. Knowing about these concepts will help you understand why you need them to calculate the sample size. <br>
 
<img width="373" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e25eb46a-74a0-47f8-80a8-54755b1546c0"> <br>
 The confidence level is the probability that your sample accurately reflects the greater population. You can think of it the same way as confidence in anything else. It's how strongly you feel that you can rely on something or someone. <br>
<img width="352" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6888f388-a722-4ce8-be37-40534ffed3c7"> <br>
 Having a 99 percent confidence level is ideal. But most industries hope for at least a 90 or 95 percent confidence level. <br>
  Industries like pharmaceuticals usually want a confidence level that's as high as possible when they are using a sample size. This makes sense because they're testing medicines and need to be sure they work and are safe for everyone to use. For other studies, organizations might just need to know that the test or survey results have them heading in the right direction. For example, if a paint company is testing out new colors, a lower confidence level is okay. 

<img width="128" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/06d9ac4a-393f-45df-9fb2-4afac8e1c8eb"> <br>
 You also want to consider the margin of error for your study. You'll learn more about this soon, but it basically tells you how close your sample size results are to what your results would be if you use the entire population that your sample size represents. <br>
 Think of it like this. Let's say that the principal of a middle school approaches you with a study about students' candy preferences. They need to know an appropriate sample size, and they need it now. <br>
<img width="153" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/030d4931-33bd-4647-b9c0-2a1590f4f51e"> <br>
 The school has a student population of 500, and they're asking for a confidence level of 95 percent and a margin of error of 5 percent. We've set up a calculator in a spreadsheet, but you can also easily find this type of calculator by searching "sample size calculator" on the internet. <br>
<img width="417" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eea885a3-3b18-45c3-8529-066fd68985af"> <br>
 Just like those calculators, our spreadsheet calculator doesn't show any of the more complex calculations for figuring out sample size. <br>
> To use the sample size calculator spreadsheet, click the link to template: [Sample Size Calculator](https://docs.google.com/spreadsheets/d/1kBTvnpH2qOLJx4XWjUG1v-GF4LPmOhequy_9VRyslJ8/template/preview)


All we need to do is input the numbers for our population, confidence level, and margin of error. <br>
<img width="420" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1a0e408a-0859-49a3-b987-ee33bc80b0dd"> <br>
 And when we type 500 for our population size, 95 for our confidence level percentage, 5 for our margin of error percentage, the result is about 218. That means for this study, an appropriate sample size would be 218. <br>
 If we surveyed 218 students and found that 55 percent of them preferred chocolate, then we could be pretty confident that would be true of all 500 students. 218 is the minimum number of people we need to survey based on our criteria of a 95 percent confidence level and a 5 percent margin of error. <br>
 In case you're wondering, the confidence level and margin of error don't have to add up to 100 percent. They're independent of each other. <br>

<img width="415" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b87461a1-463d-453f-b217-4c67061c6ac9"> <br>
 So let's say we change our margin of error from 5 percent to 3 percent. Then we find that our sample size would need to be larger, about 341 instead of 218, to make the results of the study more representative of the population. 

Feel free to practice with an online calculator. Knowing sample size and how to find it will help you when you work with data. We've got more useful knowledge coming your way, including learning about margin of error. See you soon!

<img width="557" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a5f0389a-bfe9-447d-aac8-69ff94ca1ee9">


### Sample size calculator
<img width="489" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f9d048bd-b137-4134-82ab-75163c178330"> <br>
- **Confidence level**: The probability that your sample size accurately reflects the greater population.
- **Margin of error**: The maximum amount that the sample results are expected to differ from those of the actual population.
- **Population**: This is the total number you hope to pull your sample from.
- **Sample**: A part of a population that is representative of the population.
- **Estimated response rate**: If you are running a survey of individuals, this is the percentage of people you expect will complete your survey out of those who received the survey.

**How to use a sample size calculator** <br>
In order to use a sample size calculator, you need to have the population size, confidence level, and the acceptable margin of error already decided so you can input them into the tool. If this information is ready to go, check out these sample size calculators below: <br> 
- [Sample size calculator by surveymonkey.com](https://www.surveymonkey.com/mp/sample-size-calculator/)
- [Sample size calculator by raosoft.com](http://www.raosoft.com/samplesize.html)

<img width="498" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/94da0ac2-6637-4061-bd7e-a04f0edb109c">


### Practice Quiz: testing your data
<img width="707" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/81244a79-01c1-43ce-8aa2-113e1d439168">


## Consider the margin of error
### Evaluate the reliability of your data
Hey there! Earlier, we touched on the margin of error without explaining it completely. Well, here we're going to right that wrong by explaining the margin of error more. We'll even include an example of how to calculate it.

 As a data analyst, it's important for you to figure out sample size and variables like confidence level and margin of error before running any kind of test or survey. It's the best way to make sure your results are objective, and it gives you a better chance of getting statistically significant results. But if you already know the sample size, like when you're given survey results to analyze, you can calculate the margin of error yourself. Then you'll have a better idea of how much of a difference there is between your sample and your population. 
 
 We'll start at the beginning with a more complete definition. <br>
<img width="385" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e45c2833-66ca-4328-bf2f-19609636bbb7"> <br>
 Margin of error is the maximum that the sample results are expected to differ from those of the actual population. <br>
 Let's think about an example of margin of error. It would be great to survey or test an entire population, but it's usually impossible or impractical to do this. So instead, we take a sample of the larger population. Based on the sample size, the resulting margin of error will tell us how different the results might be compared to the results if we had surveyed the entire population. <br>
 Margin of error helps you understand how reliable the data from your hypothesis testing is. The closer to zero the margin of error, the closer your results from your sample would match results from the overall population.

> For example, let's say you completed a nationwide survey using a sample of the population. You asked people who work five-day workweeks whether they like the idea of a four-day workweek. <br>
 <img width="289" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/75fe43d3-80e4-4472-816f-5dfaa4bb634e"> <br>
 So your survey tells you that 60% prefer a four-day workweek. <br>
<img width="273" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/29818c27-8c93-4bbd-bca7-c04673d9cb94"> <br>
 The margin of error was 10%, which tells us that between 50 and 70% like the idea. So if we were to survey all five-day workers nationwide, between 50 and 70% would agree with our results. Keep in mind that our range is between 50 and 70%. That's because the margin of error is counted in both directions from the survey results of 60%. <br>
>> If you set up a 95% confidence level for your survey, there'll be a 95% chance that the entire population's responses will fall between 50 and 70% saying, yes, they want a four-day workweek. <br>
 Since your margin of error overlaps with that 50% mark, you can't say for sure that the public likes the idea of a four-day workweek. In that case, you'd have to say your survey was inconclusive. <br>
 Now, if you wanted a lower margin of error, say 5%, with a range between 55 and 65%, you could increase the sample size. But if you've already been given the sample size, you can calculate the margin of error yourself. <br>
 Then you can decide yourself how much of a chance your results have of being statistically significant based on your margin of error. In general, the more people you include in your survey, the more likely your sample is representative of the entire population.

Decreasing the confidence level would also have the same effect, but that would also make it less likely that your survey is accurate. <br>
<img width="374" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5dbe4433-b018-4c86-8c33-e9f2ad3385b2"> <br> 
So to calculate margin of error, you need three things: population size, sample size, and confidence level. And just like with sample size, you can find lots of calculators online by searching "margin of error calculator." <br>
> But we'll show you in a spreadsheet, just like we did when we calculated sample size.<br>
 Lets say you're running a study on the effectiveness of a new drug. <br>
<img width="158" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9783d84b-8f29-40cb-8185-41988205b613"> <br>
 You have a sample size of 500 participants whose condition affects 1% of the world's population. That's about 80 million people, which is the population for your study. Since it's a drug study, you need to have a confidence level of 99%. ou also need a low margin of error. 

>> To calculate the margin of error in the same spreadsheet as the instructor, click the link ["Template"](https://docs.google.com/spreadsheets/d/1gdhfyA3_vMnQ1cDaGSCshXd5ezLtVPfLhxc9STGq6B8/template/preview). You can try entering different values to see how the margin of error changes.

> <img width="410" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0a1c6170-0acb-4f96-864e-cf2e08a7e97a"> <br>
 Let's calculate it. We'll put the numbers for population, confidence level, and sample size, in the appropriate spreadsheet cells. And our result is a margin of error of close to 6%, plus or minus. When the drug study is complete, you'd apply the margin of error to your results to determine how reliable your results might be.

 Calculators like this one in the spreadsheet are just one of the many tools you can use to ensure data integrity. And it's also good to remember that checking for data integrity and aligning the data with your objectives will put you in good shape to complete your analysis. 

 Knowing about sample size, statistical power, margin of error, and other topics we've covered will help your analysis run smoothly. That's a lot of new concepts to take in. If you'd like to review them at any time, you can find them all in the glossary, or feel free to rewatch the video! Soon you'll explore the ins and outs of clean data. The data adventure keeps moving! I'm so glad you're moving along with it. You got this!

### All about margin of error

**Margin of error** is the maximum amount that the sample results are expected to differ from those of the actual population. More technically, the margin of error defines a range of values below and above the average result for the sample. The average result for the entire population is expected to be within that range. We can better understand margin of error by using some examples below.

**Margin of error in baseball** <br>
<img width="298" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b21fd078-5c2b-4efb-bc66-6c6097fa24c0"> <br>
Imagine you are playing baseball and that you are up at bat. The crowd is roaring, and you are getting ready to try to hit the ball. The pitcher delivers a fastball traveling about 90-95mph, which takes about 400 milliseconds (ms) to reach the catcher’s glove. You swing and miss the first pitch because your timing was a little off. You wonder if you should have swung slightly earlier or slightly later to hit a home run. That time difference can be considered the margin of error, and it tells us how close or far your timing was from the average home run swing.    

**Margin of error in marketing** <br>
The margin of error is also important in marketing. Let’s use A/B testing as an example. **A/B testing** (or split testing) tests two variations of the same web page to determine which page is more successful in attracting user traffic and generating revenue. User traffic that gets monetized is known as the **conversion rate**. A/B testing allows marketers to test emails, ads, and landing pages to find the data behind what is working and what isn’t working. Marketers use the **confidence interval** (determined by the conversion rate and the margin of error) to understand the results. 

For example, suppose you are conducting an A/B test to compare the effectiveness of two different email subject lines to entice people to open the email. You find that subject line A: “Special offer just for you” resulted in a 5% open rate compared to subject line B: “Don’t miss this opportunity” at 3%. 

Does that mean subject line A is better than subject line B? It depends on your margin of error. If the margin of error was 2%, then subject line A’s actual open rate or confidence interval is somewhere between 3% and 7%. Since the lower end of the interval overlaps with subject line B’s results at 3%, you can’t conclude that there is a statistically significant difference between subject line A and B. Examining the margin of error is important when making conclusions based on your test results. 

**Want to calculate your margin of error?** <br> 
All you need is population size, confidence level, and sample size. In order to better understand this calculator, review these terms: <br> 
- **Confidence level**: A percentage indicating how likely your sample accurately reflects the greater population 
- **Population**: The total number you pull your sample from
- **Sample**: A part of a population that is representative of the population
- **Margin of error**: The maximum amount that the sample results are expected to differ from those of the actual population 

In most cases, a 90% or 95% confidence level is used. But, depending on your industry, you might want to set a stricter confidence level. A 99% confidence level is reasonable in some industries, such as the pharmaceutical industry. 

After you have settled on your population size, sample size, and confidence level, plug the information into a margin of error calculator like the ones below: <br> 
- [Margin of error calculator by Good Calculators (free online calculators)](https://goodcalculators.com/margin-of-error-calculator/)
- [Margin of error calculator by CheckMarket](https://www.checkmarket.com/sample-size-calculator/#sample-size-margin-of-error-calculator)

**Key takeaway** <br>
Margin of error is used to determine how close your sample’s result is to what the result would likely have been if you could have surveyed or tested the entire population. Margin of error helps you understand and interpret survey or test results in real-life.  Calculating the margin of error is particularly helpful when you are given the data to analyze. After using a calculator to calculate the margin of error, you will know how much the sample results might differ from the results of the entire population. 


### Practice Quiz: margin of error
<img width="693" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/886f9508-6b3b-4f6f-9ac9-63e16f06642c">


## Module 1 Challenge

<img width="693" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ed69c5cf-925a-4ff1-95c2-23c957d01085"> <br>
> data transfer, median age

<img width="697" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7a324a2b-4d2a-4e48-a7a4-53024eba9c51"> <br>
> data that keeps updating

<img width="676" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2333856d-36f4-48c3-82b1-309f9fa094c0">


<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/80046151-8dcb-4835-b134-ecc9b10dbc34"> <br>
> all diners

<img width="685" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d0d74f8b-12d6-41d4-8fee-5130c0cfad6d">

<img width="696" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b1875a2c-4278-42a6-8dd1-2893377ab058"> <br>
> data that is geographically limited

<img width="672" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3bd319b0-0d28-4d8c-9dd0-6cd666afa915"> <br>
> margine of error

<img width="517" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/efa599e9-67eb-4e1f-9845-353f14604ad3"> <br>
> data replication

<img width="699" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5a96c738-1772-4527-8a81-e9c3842a6325">

<img width="664" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a105db9e-8543-476b-8e31-1435c2135d73">

<img width="669" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/646b7064-f5b8-4bad-ae28-006730804a50">

<img width="693" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dc070634-2e23-4c0f-9f16-b0218321c20b">

<img width="523" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b046fdee-51b5-45e8-9252-75e774606516">

<img width="540" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8377fce1-542b-439d-8fe0-bcf6e0a1a093">

<img width="540" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba6905ea-0fc7-471a-a5c1-91ecd6b37f5b">

<img width="528" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cf4f34fe-069e-4c0b-a287-791b8af0819c">

<img width="540" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2ef192cb-1599-4b43-9a3e-3b61d1ad632b">

<img width="533" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/395e1f74-ccf9-42c9-9f12-cf1b0354d9db">

<img width="540" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7f310967-4e52-4f2e-b5e2-1bba67a0dccf">

<img width="540" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1b679378-d59c-4a1d-8ed8-0dfb150f52c2">

<img width="519" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f6508b31-38a3-4dc5-8261-1d70cad36d93">

<img width="327" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cd1086ae-028b-4ea9-8704-aac84c639206">


***

[Course 4 Module 1 Glossary](https://docs.google.com/document/d/1iPgiXhYGya72hWKw3eQpf68PV7Ta3Ud317ad-xX_n1E/template/preview)


