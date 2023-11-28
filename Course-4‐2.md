# Google Data Analytics Professional
# [Process Data from Dirty to Clean](https://www.coursera.org/learn/process-data/home/module/1)

# WEEK2 - Sparkling-clean data
Every data analyst wants clean data to work with when performing an analysis. In this part of the course, you’ll learn the difference between clean and dirty data. You’ll also explore data-cleaning techniques using spreadsheets and other tools.
## Learning Objectives
* Differentiate between clean and dirty data
* Explain the characteristics of dirty data
* Describe data cleaning techniques with reference to identifying errors, redundancy, compatibility and continuous monitoring
* Identify common pitfalls when cleaning data
* Demonstrate an understanding of the use of spreadsheets to clean data

## Data cleaning is a must
### Clean it up!
 Can you guess what inaccurate or bad data costs businesses every year? Thousands of dollars? Millions? Billions? <br>
<img width="185" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/feb7a4a5-9b11-436e-ab0b-49fbde888c43"> <br>
 Well, according to IBM, the yearly cost of poor-quality data is $3.1 trillion in the US alone. That's a lot of zeros.

Now, can you guess the number one cause of poor-quality data?
<img width="343" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0fbe1907-8b2c-4457-b263-e20e51ff53b9"> <br>
 It's not a new system implementation or a computer technical glitch. The most common factor is actually human error. 

 <img width="421" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c49e3e31-e4fd-4342-8a69-160653018b8d"> <br>
  Here's a spreadsheet from a law office. It shows customers, the legal services they bought, the service order number, how much they paid, and the payment method. 

Dirty data can be the result of someone typing in a piece of data incorrectly; <br>
<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8aa1d6c0-75cb-40f7-a4eb-6bce60f37227"> <br>
<img width="426" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3fa51880-0ef5-4133-ae80-01c01595fd54"> <br>
<img width="429" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/138960dc-c931-4f13-b33d-cf042bee34e0"> <br>
> inconsistent formatting; blank fields; or the same piece of data being entered more than once, which creates duplicates.

<img width="364" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a5849fdc-c0d4-46eb-8442-f274c59c5d8a"> <br>
> Dirty data is data that's incomplete, incorrect, or irrelevant to the problem you're trying to solve.

 When you work with dirty data, you can't be sure that your results are correct. In fact, you can pretty much bet they won't be. Earlier, you learned that data integrity is critical to reliable data analytics results, and clean data helps you achieve data integrity. <br>
<img width="395" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7f6bc8d7-e7bf-4dac-847f-2acfaa667e5d"> <br>
> Clean data is data that's complete, correct, and relevant to the problem you're trying to solve. When you work with clean data, you'll find that your projects go much more smoothly.

 I remember the first time I witnessed firsthand how important clean data really is. I had just started using SQL, and I thought it worked like magic. I could have the computer sum up millions of numbers, saving me tons of time and effort. But I quickly discovered that only works when the data is clean. If there was even one accidental letter in a column that should only have numbers, the computer wouldn't know what to do. So, it would throw an error, and suddenly, I'm stuck. And there's no way I could add up millions of numbers by myself. So, I had to clean out that data to make it work. The good news is that there are plenty of effective processes and tools to help you do that. 

 Coming up, you'll gain the skills and knowledge you need to make sure the data you work with is always clean. Along the way, we'll dig deeper into the difference between clean and dirty data, and why clean data is so important. We'll also talk about different ways to clean your data and common problems to look for during the process.

Ready to start? Let's do it.


### Why data cleaning is important
 Clean data is incredibly important for effective analysis. If a piece of data is entered into a spreadsheet or database incorrectly, or if it's repeated, or if a field is left blank, or if data formats are inconsistent, the result is dirty data. Small mistakes can lead to big consequences in the long run. 

 I'll be completely honest with you, data cleaning is like brushing your teeth. It's something you should do and do properly because otherwise, it can cause serious problems. For teeth, that might be cavities or gum disease. For data, that might be costing your company money, or an angry boss. But here's the good news. If you keep brushing twice a day, every day, it becomes a habit. Soon, you don't even have to think about it. It's the same with data. Trust me, it will make you look great when you take the time to clean up that dirty data.

<img width="358" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b1d4cb3c-0022-4020-86de-aa3508bc16df"> <br>
 As a quick refresher, dirty data is incomplete, incorrect, or irrelevant to the problem you're trying to solve. It can't be used in a meaningful way, which makes analysis very difficult, if not impossible. 

<img width="338" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/59a0d504-6ca0-49cf-bce1-589edce98707"> <br>
 On the other hand, clean data is complete, correct, and relevant to the problem you're trying to solve. This allows you to understand and analyze information and identify important patterns, connect related information, and draw useful conclusions. Then you can apply what you learn to make effective decisions. 

 In some cases, you won't have to do a lot of work to clean data. For example, when you use internal data that's been verified and cared for by your company's data engineers and data warehouse team, it's more likely to be clean. <br>
> <img width="367" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/786fc10e-a919-4a33-96ef-5258889b16cf"> <br>
  Let's talk about some people you'll work with as a data analyst. Data engineers transform data into a useful format for analysis and give it a reliable infrastructure. This means they develop, maintain, and test databases, data processors and related systems. 

> <img width="381" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/95eb718a-9547-4d24-95ea-405e7fc81136"> <br>
 Data warehousing specialists develop processes and procedures to effectively store and organize data. They make sure that data is available, secure, and backed up to prevent loss. 

<img width="417" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/deabe9cd-1ee0-4dac-a9d8-185f32c11c70"> <br>
 When you become a data analyst, you can learn a lot by working with the person who maintains your databases to learn about their systems. <br>
 If data passes through the hands of a data engineer or a data warehousing specialist first, you know you're off to a good start on your project. 

 There's a lot of great career opportunities as a data engineer or a data warehousing specialist. If this kind of work sounds interesting to you, maybe your career path will involve helping organizations save lots of time, effort, and money by making sure their data is sparkling clean. <br>
 But even if you go in a different direction with your data analytics career and have the advantage of working with data engineers and warehousing specialists, you're still likely to have to clean your own data. <br>
  It's important to remember: _no dataset is perfect_. It's always a good idea to examine and clean data before beginning analysis.

>> <img width="394" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/18fd9e2d-c0a5-4766-bc0f-37399eeec5b2"> <br>
 Here's an example. Let's say you're working on a project where you need to figure out how many people use your company's software program. You have a spreadsheet that was created internally and verified by a data engineer and a data warehousing specialist. Check out the column labeled "Username." It might seem logical that you can just scroll down and count the rows to figure out how many users you have. <br>
<img width="400" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/278831ad-89c3-438a-9eef-ff74a23415ca"> <br>
 But that won't work because one person sometimes has more than one username. Maybe they registered from different email addresses, or maybe they have a work and personal account. In situations like this, you would need to clean the data by eliminating any rows that are duplicates. <br>
<img width="387" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2e7b9c39-2340-41a3-a109-f7cf6d2d4730"> <br>
 Once you've done that, there won't be any more duplicate entries. Then your spreadsheet is ready to be put to work. 

 So far we've discussed working with internal data. But data cleaning becomes even more important when working with external data, especially if it comes from multiple sources. 

>> <img width="477" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ce50651d-1d26-4c77-9a5a-d77247385b09"> <br>
 Let's say the software company from our example surveyed its customers to learn how satisfied they are with its software product. <br>
<img width="479" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7601bf63-3d07-41af-b5ee-0b3d00c2e190"> <br>
 <img width="428" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/717ff159-96e9-4390-ac69-423051c9e4b3"> <br>
 But when you review the survey data, you find that you have several nulls.

<img width="458" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c5e2c413-9131-4432-bf0b-cd1e71ac3ebe"> <br>
 A null is an indication that a value does not exist in a data set. Note that it's not the same as a zero. In the case of a survey, a null would mean the customers skipped that question. A zero would mean they provided zero as their response. 

 To do your analysis, you would first need to clean this data. Step one would be to decide what to do with those nulls. **You could either filter them out and communicate that you now have a smaller sample size, or you can keep them in and learn from the fact that the customers did not provide responses.** <br>
 There are lots of reasons why this could have happened. Maybe your survey questions weren't written as well as they could be. Maybe they were confusing or biased, something we learned about earlier. We've touched on the basics of cleaning internal and external data, but there's lots more to come.

 Soon, we'll learn about the common errors to be aware of to ensure your data is complete, correct, and relevant. See you soon!


### Angie: Why I love cleaning data
 I am Angie. I'm a program manager of engineering at Google. I truly believe that cleaning Data is the heart and soul of data. It's how you get to know your data: its quirks, its flaws, its mysteries. I love a good mystery. I remember one time I found somebody had purchased, I think it was one million dollars worth of chicken sandwiches in one transaction. This mystery drove me nuts. I had all these questions. Could this have really happened? Or maybe it was a really big birthday party? How did they make a million dollars worth of chicken sandwiches? I was cleaning my data and trying to figure out where did it go wrong. We ended up finding out that we'd been squaring and multiplying all of our transactions for a very specific case. It took us about three days to figure this out. <br>
<img width="371" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1159805-7f69-4ba0-a518-176df93c2de8"> <br>
I will never forget the moment when it was like, aha! We got to the bottom of it. The result is our data was cleaned, and we had this great dataset that we could use for analysis. But what I loved was just the mystery of it and getting to know all these weird intricacies about my dataset. It felt like a superpower almost, like I was a detective, and I had gone in there and I had really solved something. I love cleaning data!


### What is dirty data? 
Earlier, we discussed that dirty data is data that is incomplete, incorrect, or irrelevant to the problem you are trying to solve.  This reading summarizes: <br>
- Types of dirty data you may encounter
- What may have caused the data to become dirty
- How dirty data is harmful to businesses

<img width="520" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/37dcdfd6-f3c8-449e-aefa-4e2e594ec759">

<img width="493" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/574f6e47-56c3-4452-b34e-d6a168f20e7f">

**Duplicate data** <br>
| Description                                                 |
|-------------------------------------------------------------|
| Any data record that shows up more than once                 |

**Possible Causes**

| Manual data entry                          |
|--------------------------------------------|
| Batch data imports                          |
| Data migration                              |

**Potential Harm to Businesses**

| Skewed metrics or analyses                                |
|-----------------------------------------------------------|
| Inflated or inaccurate counts or predictions               |
| Confusion during data retrieval                            |

<br> Outdated data** <br>
**Description**

| Any data that is old that should be replaced with newer and more accurate information |

**Possible Causes**

| People changing roles or companies      |
|----------------------------------------|
| Software and systems becoming obsolete |

**Potential Harm to Businesses**

| Inaccurate insights, decision-making, and analytics |

**Incomplete data** <br>
**Description**

| Any data that is missing important fields |

**Possible Causes**

| Improper data collection          |
|-----------------------------------|
| Incorrect data entry              |

**Potential Harm to Businesses**

| Decreased productivity                      |
|--------------------------------------------|
| Inaccurate insights                          |
| Inability to complete essential services    |

**Incorrect/inaccurate data** <br>
**Description**

| Any data that is complete but inaccurate |

**Possible Causes**

| Human error inserted during data input  |
|----------------------------------------|
| Fake information                       |
| Mock data                              |

**Potential Harm to Businesses**

| Inaccurate insights or decision-making based on bad information |
|-----------------------------------------------------------------|
| Revenue loss due to decisions made on unreliable data           |

**Inconsistent data** <br>
**Description**

| Any data that uses different formats to represent the same thing |

**Possible Causes**

| Data stored incorrectly                   |
|-------------------------------------------|
| Errors inserted during data transfer      |

**Potential Harm to Businesses**

| Contradictory data points leading to confusion                            |
|-------------------------------------------------------------------------|
| Inability to classify or segment customers due to inconsistent data formats |


**Business impact of dirty data** <br>
For further reading on the business impact of dirty data, enter the term “dirty data” into your preferred browser’s search bar to bring up numerous articles on the topic. Here are a few impacts cited for certain industries from a previous search: <br> 
- Banking: Inaccuracies cost companies between 15% and 25% of revenue ([source](https://sloanreview.mit.edu/article/seizing-opportunity-in-data-quality/)). 
- Digital commerce: Up to 25% of B2B database contacts contain inaccuracies ([source](https://www.demandgen.com/dirty-data-what-is-it-costing-you/)).
- Marketing and sales: 99% of companies are actively tackling data quality in some way ([source](https://www.dqglobal.com/blog/why-bad-data-is-wasting-your-marketing-efforts/)). 
- Healthcare: Duplicate records can be 10% and even up to 20% of a hospital’s electronic health records ([source](https://searchhealthit.techtarget.com/feature/Hospitals-battle-duplicate-medical-records-with-technology)).


### Recognize and remedy dirty data
 Hey, there. Here, we'll focus on common issues associated with dirty data. These includes spelling and other texts errors, inconsistent labels, formats and field lane, missing data and duplicates. 
 This will help you recognize problems quicker and give you the information you need to fix them when you encounter something similar during your own analysis. This is incredibly important in data analytics. 

 Let's go back to our law office spreadsheet. As a quick refresher, we'll start by checking out the different types of dirty data it shows. 
> <img width="424" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/19030ee1-e909-421b-9bed-b743959cb92e">
 Sometimes, someone might key in a piece of data incorrectly. 
<img width="424" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/95ef0e40-9b8b-4bb3-b921-3881946c7c4b">
 Other times, they might not keep data formats consistent.
<img width="426" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2a2c5e72-f6c1-4406-8df4-d0acb07aea08">
 It's also common to leave a field blank.












### Data integrity/Clean and Dirty












### Practice Quiz: clean versus dirty data

















## Begin cleaning data
### Data-cleaning tools and techniques










### Cleaning data from multiple sources














### Common data-cleaning pitfalls










### Hands-On Activity: Cleaning data with spreadsheets








### Practice Quiz: data-cleaning techniques











## Cleaning data in spreadsheets
### Data-cleaning features in spreadsheets










### Optimize the data-cleaning process










### Workflow automation











### Different data perspectives












### Even more data-cleaning techniques









### Hands-On Activity: Clean data with spreadsheet functions










### Learning Log: Develop your approach to cleaning data









### Practice Quiz: cleaning data in spreadsheets









## Module 2 challenge









[Course 4 Module 2 Glossary]()

***




