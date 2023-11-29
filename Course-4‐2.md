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


**Possible Causes**



**Potential Harm to Businesses**



** Outdated data** <br>



**Incomplete data** <br>



**Incorrect/inaccurate data** <br>



**Inconsistent data** <br>



**Business impact of dirty data** <br>
For further reading on the business impact of dirty data, enter the term “dirty data” into your preferred browser’s search bar to bring up numerous articles on the topic. Here are a few impacts cited for certain industries from a previous search: <br> 
- Banking: Inaccuracies cost companies between 15% and 25% of revenue ([source](https://sloanreview.mit.edu/article/seizing-opportunity-in-data-quality/)). 
- Digital commerce: Up to 25% of B2B database contacts contain inaccuracies ([source](https://www.demandgen.com/dirty-data-what-is-it-costing-you/)).
- Marketing and sales: 99% of companies are actively tackling data quality in some way ([source](https://www.dqglobal.com/blog/why-bad-data-is-wasting-your-marketing-efforts/)). 
- Healthcare: Duplicate records can be 10% and even up to 20% of a hospital’s electronic health records ([source](https://searchhealthit.techtarget.com/feature/Hospitals-battle-duplicate-medical-records-with-technology)).


### Recognize and remedy dirty data
 Hey, there. Here, we'll focus on common issues associated with dirty data. These includes spelling and other texts errors, inconsistent labels, formats and field lane, missing data and duplicates. <br>
 This will help you recognize problems quicker and give you the information you need to fix them when you encounter something similar during your own analysis. This is incredibly important in data analytics. 

 Let's go back to our law office spreadsheet. As a quick refresher, we'll start by checking out the different types of dirty data it shows. <br>
> <img width="424" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/19030ee1-e909-421b-9bed-b743959cb92e"> <br>
 Sometimes, someone might key in a piece of data incorrectly. <br> 
<img width="424" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/95ef0e40-9b8b-4bb3-b921-3881946c7c4b"> <br>
 Other times, they might not keep data formats consistent. <br>
<img width="426" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2a2c5e72-f6c1-4406-8df4-d0acb07aea08"> <br>
 It's also common to leave a field blank. That's also called a null, which we learned about earlier. <br>
<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba43cf13-c69d-46d5-b44f-2e76842703d1"> <br>
  If someone adds the same piece of data more than once, that creates a duplicate.

Let's break that down. Then we'll learn about a few other types of dirty data and strategies for cleaning it. Misspellings, spelling variations, mixed-up letters, inconsistent punctuation, and typos in general, happen when someone types in a piece of data incorrectly. <br>
 As a data analyst, you'll also deal with different currencies. For example, one dataset could be in US dollars and another in euros, and you don't want to get them mixed up. We want to find these types of errors and fix them like this. <br>
> <img width="424" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fa2c1436-337f-4a18-8caf-47d1e2809f92"> <br>
 You'll learn more about this soon. 

Clean data depends largely on the data integrity rules that an organization follows, such as spelling and punctuation guidelines. <br>
> <img width="58" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eadfdff7-5223-4e9b-be96-cbffb62b7f06"> <br>
 For example, a beverage company might ask everyone working in its database to enter data about volume in fluid ounces instead of cups. It's great when an organization has rules like this in place. <br>

It really helps minimize the amount of data cleaning required, but it can't eliminate it completely. Like we discussed earlier, there's always the possibility of human error. <br>

> <img width="429" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0e4f6638-315e-417b-8f80-abba65514dea"> <br>
 The next type of dirty data our spreadsheet shows is inconsistent formatting. In this example, something that should be formatted as currency is shown as a percentage. <br>
<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7ada10ff-c2f2-4c0f-8b54-fd0eed3d0fb7"> <br>
 Until this error is fixed, like this, the law office will have no idea how much money this customer paid for its services. We'll learn about different ways to solve this and many other problems soon. <br>

> <img width="423" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1a366677-e92f-4184-82df-8d50a6e26226"> <br>
 We discussed nulls previously, but as a reminder, nulls are empty fields. This kind of dirty data requires a little more work than just fixing a spelling error or changing a format. <br>
<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d7ce97da-c4f3-4a8d-8beb-14263b595e0f"> <br>
 In this example, the data analysts would need to research which customer had a consultation on July 4th, 2020. Then when they find the correct information, they'd have to add it to the spreadsheet.

> <img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7da4100e-d031-4c74-b163-93780d9039ef"> <br>
 Another common type of dirty data is duplicated. Maybe two different people added this appointment on August 13th, not realizing that someone else had already done it or maybe the person entering the data hit copy and paste by accident. <br>
<img width="426" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9b4fd1b4-b53e-4f23-99b0-4326d46674f7"> <br>
 Whatever the reason, it's the data analyst's job to identify this error and correct it by deleting one of the duplicates.


Now, let's continue on to some other types of dirty data. The first has to do with labeling. <br>
> <img width="334" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6ff91df2-d6ee-434e-bbdb-3c868cb50e2e"> <br>
 To understand labeling, imagine trying to get a computer to correctly identify panda bears among images of all different kinds of animals. You need to show the computer thousands of images of panda bears. They're all labeled as panda bears. <br>
<img width="318" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7408c3c6-8b9f-40f9-b891-6509f29c66a0"> <br>
 Any incorrectly labeled picture, like the one here that's just bear, will cause a problem. 


The next type of dirty data is having an inconsistent field length. You learned earlier that a field is a single piece of information from a row or column of a spreadsheet. <br>
<img width="339" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f2268a80-db1e-40d6-972e-4922438a1e5b"> <br>
 Field length is a tool for determining how many characters can be keyed into a field. <br>
Assigning a certain length to the fields in your spreadsheet is a great way to avoid errors. For instance, if you have a column for someone's birth year, you know the field length is four because all years are four digits long. Some spreadsheet applications have a simple way to specify field lengths and make sure users can only enter a certain number of characters into a field. <br>
> <img width="367" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e09ab3f1-8139-4cbd-b73c-a153cd5a8bdd"> <br>
This is part of data validation. Data validation is a tool for checking the accuracy and quality of data before adding or importing it. Data validation is a form of data cleansing, which you'll learn more about soon. <br>
<img width="483" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/51898137-b9b9-4ce9-b449-40dd57aa175d"> <br>
 But first, you'll get familiar with more techniques for cleaning data. This is a very important part of the data analyst job. I look forward to sharing these data-cleaning strategies with you.


### Data integrity/Clean and Dirty
**Principles of data integrity** <br>
<img width="392" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba1ed661-3d95-45fe-bf33-3ddb286401a6"> <br>
<img width="513" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/560d8456-b5e2-433c-b934-dee93214d918"> <br>
<img width="519" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/84522ae5-5c29-4678-a180-ffbdcccab01a"> <br>
<img width="418" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f5728864-1d8b-4de4-8a31-c17c9b035f0d"> <br>
<img width="416" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/190eb057-5c29-4367-9944-a3a902ed8051">


### Practice Quiz: clean versus dirty data
<img width="650" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/53d1f5ad-4f22-4dc4-a30f-499618b85500"> <br>
<img width="660" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/99c1e999-3a7b-464c-82b8-8752710dc70b">


## Begin cleaning data
### Data-cleaning tools and techniques
 Hi. Now that you're familiar with some of the most common types of dirty data, it's time to clean them up. As you've learned, clean data is essential to data integrity and reliable solutions and decisions. The good news is that spreadsheets have all kinds of tools you can use to get your data ready for analysis. <br>
 The techniques for data cleaning will be different depending on the specific data set you're working with. So we won't cover everything you might run into, but this will give you a great starting point for fixing the types of dirty data analysts find most often. Think of everything that's coming up as a teaser trailer of data cleaning tools. I'm going to give you a basic overview of some common tools and techniques, and then we'll practice them again later on. 

 Here, we'll discuss how to remove unwanted data, clean up text to remove extra spaces and blanks, fix typos, and make formatting consistent. <br>
<img width="113" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/26aa9a28-8cd1-4edf-96e6-3b5c4619734d"> <br>
 However, before removing unwanted data, it's always a good practice to make a copy of the data set. That way, if you remove something that you end up needing in the future, you can easily access it and put it back in the data set. Once that's done, then you can move on to getting rid of the duplicates or data that isn't relevant to the problem you're trying to solve. <br>
 Typically, duplicates appear when you're combining data sets from more than one source or using data from multiple departments within the same business. <br>
<img width="424" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c1c73a86-d2a2-4181-ad5e-e6f1221369a8"> <br>
 You've already learned a bit about duplicates, but let's practice removing them once more now using this spreadsheet, which lists members of a professional logistics association. Duplicates can be a big problem for data analysts. So it's really important that you can find and remove them before any analysis starts.  <br>
> Here's an example of what I'm talking about. <br>
<img width="425" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5fa2b35a-60d8-48f2-bc51-2c78aacf6821"> <br>
Let's say this association has duplicates of one person's $500 membership in its database. <br>
When the data is summarized, the analyst would think there was $1,000 being paid by this member and would make decisions based on that incorrect data. But in reality, this member only paid $500. <br>
<img width="406" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a5a3fa6b-ed0f-4f39-a8b9-019a96f39523"> <br>
These problems can be fixed manually, but most spreadsheet applications also offer lots of tools to help you find and remove duplicates.

> Now, irrelevant data, which is data that doesn't fit the specific problem that you're trying to solve, also needs to be removed. <br>
<img width="428" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e982d4b2-3ee0-4417-ba59-db07581d44af"> <br>
Going back to our association membership list example, let's say a data analyst was working on a project that focused only on current members. They wouldn't want to include information on people who are no longer members, <br>
<img width="424" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/30ae2c4e-1726-4010-ad12-9c458b0d1aaa"> <br>
or who never joined in the first place.

Removing irrelevant data takes a little more time and effort because you have to figure out the difference between the data you need and the data you don't. But believe me, making those decisions will save you a ton of effort down the road.


<img width="142" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a3eeca5f-b5b2-4f32-a18d-b40560614a21"> <br>
The next step is removing extra spaces and blanks. Extra spaces can cause unexpected results when you sort, filter, or search through your data. And because these characters are easy to miss, they can lead to unexpected and confusing results.  <br>
> <img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9024181c-a09e-4dd8-a44b-a13ec41e0f63"> <br>
For example, if there's an extra space in a member ID number, <br>
<img width="406" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e8590c41-00cf-48ec-a90a-cb9e54a8e400"> <br>
when you sort the column from lowest to highest, this row will be out of place. <br>
<img width="398" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5359f278-8312-417c-be5b-cefea0d4f5c3"> <br>
To remove these unwanted spaces or blank cells, you can delete them yourself. Or again, you can rely on your spreadsheets, which offer lots of great functions for removing spaces or blanks automatically. 


<img width="254" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2c7abce8-bc85-4e42-8bcf-58e62a47bd74"> <br>
The next data cleaning step involves fixing misspellings, inconsistent capitalization, incorrect punctuation, and other typos. These types of errors can lead to some big problems. <br>
> Let's say you have a database of emails that you use to keep in touch with your customers. If some emails have misspellings, a period in the wrong place, or any other kind of typo, not only do you run the risk of sending an email to the wrong people, you also run the risk of spamming random people. <br>
<img width="424" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/021417ab-2774-41b3-a1b7-894ad4706f95"> <br>
Think about our association membership example again. <br>
<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/beb6f4ef-eb32-425b-aaf1-049509265055"> <br>
<img width="422" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a8ef4bca-0361-4a2d-9a91-777d8ec29f4d"> <br>
 Misspelling might cause the data analyst to miscount the number of professional members if they sorted this membership type and then counted the number of rows. <br>
<img width="426" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/16ac7253-6c2e-470b-91a4-fcaffe01796f"> <br>
 Like the other problems you've come across, you can also fix these problems manually. Or you can use spreadsheet tools, such as spellcheck, autocorrect, and conditional formatting to make your life easier. There are also easy ways to convert text to lowercase, uppercase, or proper case, which is one of the things we'll check out again later. 

<img width="89" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cdbe25d1-5de9-47eb-9b86-8e663fe685bb"> <br>
 All right, we're getting there. The next step is removing formatting. This is particularly important when you get data from lots of different sources. <br>
<img width="388" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/517747a5-c87b-4513-b85c-159a420c9aed"> <br>
Every database has its own formatting, which can cause the data to seem inconsistent. Creating a clean and consistent visual appearance for your spreadsheets will help make it a valuable tool for you and your team when making key decisions. Most spreadsheet applications also have a "clear formats" tool, which is a great time saver. 

 Cleaning data is an essential step in increasing the quality of your data. Now you know lots of different ways to do that. In the next video, you'll take that knowledge even further and learn how to clean up data that's come from more than one source. 


### Cleaning data from multiple sources
Welcome back. So far you've learned a lot about dirty data and how to clean up the most common errors in a dataset. Now we're going to take that a step further and talk about cleaning up multiple datasets. 

Cleaning data that comes from two or more sources is very common for data analysts, but it does come with some interesting challenges. <br>
> <img width="378" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/82135934-e432-414c-9d0e-c03db5ce68a3"> <br>
 A good example is a merger, which is an agreement that unites two organizations into a single new one. <br>
>> In the logistics field, there's been lots of big changes recently, mostly because of the e-commerce boom. With so many people shopping online, it makes sense that the companies responsible for delivering those products to their homes are in the middle of a big shake-up. When big things happen in an industry, it's common for two organizations to team up and become stronger through a merger. 

> You can review the spreadsheet data along with the instructor as she makes important points about merging data from different organizations. To use the spreadsheet templates, click the links below <br>
- [International Logistics Association Memberships - Data to Merge](https://docs.google.com/spreadsheets/d/1Nu2iInYIg779zYvId2v2dkJnLlN6S2sIJviSLAqA-cc/template/preview#gid=1764281342) 
- [Global Logistics Association - Data to Merge](https://docs.google.com/spreadsheets/d/16tkN0wpaSC3PlxQTGnOGyHWZy9Ui0C2NOIWxBY_gAv8/template/preview#gid=1764281342) 

>> Let's talk about how that will affect our logistics association. 
<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/60fbbaef-d9c1-4a90-95b3-f3a84fe39bba"> <br>
<img width="424" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f9676c3c-1459-4b57-a385-455947c31043"> <br>
 As a quick reminder, this spreadsheet lists association member ID numbers, first and last names, addresses, how much each member pays in dues, when the membership expires, and the membership types. 

>> <img width="425" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/26005f70-b149-41d5-bfbc-4d986a792afe"> <br>
 Now, let's think about what would happen if the International Logistics Association decided to get together with the Global Logistics Association in order to help their members handle the incredible demands of e-commerce. 

>> First, all the data from each organization would need to be combined using data merging. <br>
<img width="372" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/782b4466-80b8-49f4-80cd-8aa3faea16c6"> <br>
Data merging is the process of combining two or more datasets into a single dataset. This presents a unique challenge because when two totally different datasets are combined, the information is almost guaranteed to be inconsistent and misaligned. <br>
<img width="542" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1df27886-69d3-421c-b287-09d1a2dcb7a4"> <br>
For example, the Global Logistics Association's spreadsheet has a separate column for a person's suite, apartment, or unit number, <br>
<img width="542" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e9cfd371-5083-4f51-8afd-6f302447c416"> <br>
but the International Logistics Association combines that information with their street address. This needs to be corrected to make the number of address columns consistent.

>> <img width="541" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/aeab0e7f-c63c-442e-8248-c98d710a6c83"> <br>
 Next, check out how the Global Logistics Association uses people's email addresses as their member ID, <br>
<img width="543" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e03a0cb8-bb02-4b1d-8fa0-2954069e0423"> <br>
while the International Logistics Association uses numbers. 

>> This is a big problem because people in a certain industry, such as logistics, typically join multiple professional associations. There's a very good chance that these datasets include membership information on the exact same person, just in different ways. It's super important to remove those duplicates. Also, the Global Logistics Association has many more member types than the other organization. <br>
<img width="501" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e053fa7e-e0a1-4b2a-ad7b-95e061fcb0df"> <br>
On top of that, it uses a term, "Young Professional"  <br>
<img width="503" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0f38097d-6618-4612-8f40-6363c8b8e428"> <br>
instead of "Student Associate." <br>
But both describe members who are still in school or just starting their careers. If you were merging these two datasets, you'd need to work with your team to fix the fact that the two associations describe memberships very differently. 

Now you understand why the merging of organizations also requires the merging of data, and that can be tricky. But there's lots of other reasons why data analysts merge datasets. <br>
> <img width="489" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5c736225-75d6-40c7-a27c-0fc680c25db2"> <br>
For example, in one of my past jobs, I merged a lot of data from multiple sources to get insights about our customers' purchases. The kinds of insights I gained helped me identify customer buying patterns. When merging datasets, I always begin by asking myself some key questions to help me avoid redundancy and to confirm that the datasets are compatible. 

<img width="324" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/33091229-5b86-4511-9040-24994e0594dd"> <br>
In data analytics, compatibility describes how well two or more datasets are able to work together. <br>
> <img width="423" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fb310346-827e-42da-885a-1fef465ce82c">

>> <img width="406" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1eb74a18-8b69-47b2-b0ce-ff5fa3ff3843"> <br>
The first question I would ask is, do I have all the data I need? To gather customer purchase insights, I wanted to make sure I had data on customers, their purchases, and where they shopped. 

>> Next I would ask, does the data I need exist within these datasets? As you learned earlier in this program, this involves considering the entire dataset analytically. Looking through the data before I start using it lets me get a feel for what it's all about, what the schema looks like, if it's relevant to my customer purchase insights, and if it's clean data. That brings me to the next question. 

>> Do the datasets need to be cleaned, or are they ready for me to use? 

>> Because I'm working with more than one source, I will also ask myself, are the datasets cleaned to the same standard? <br>
For example, what fields are regularly repeated? How are missing values handled? How recently was the data updated? Finding the answers to these questions and understanding if I need to fix any problems at the start of a project is a very important step in data merging. 

In both of the examples we explored here, data analysts could use either spreadsheet tools or SQL queries to clean up, merge, and prepare the datasets for analysis. Depending on the tool you decide to use, the cleanup process can be simple or very complex. <br>
 Soon, you'll learn how to make the best choice for your situation. As a final note, programming languages like R are also very useful for cleaning data. You'll learn more about how to use R and other concepts we covered soon.


### Common data-cleaning pitfalls
<img width="655" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8be11279-1f5c-499e-9cc4-934cead67a1e"> <br>

**Common mistakes to avoid**

- **Not checking for spelling errors**: Misspellings can be as simple as typing or input errors. Most of the time the wrong spelling or common grammatical errors can be detected, but it gets harder with things like names or addresses. For example, if you are working with a spreadsheet table of customer data, you might come across a customer named “John” whose name has been input incorrectly as “Jon” in some places. The spreadsheet’s spellcheck probably won’t flag this, so if you don’t double-check for spelling errors and catch this, your analysis will have mistakes in it. 

- **Forgetting to document errors**: Documenting your errors can be a big time saver, as it helps you avoid those errors in the future by showing you how you resolved them. For example, you might find an error in a formula in your spreadsheet. You discover that some of the dates in one of your columns haven’t been formatted correctly. If you make a note of this fix, you can reference it the next time your formula is broken, and get a head start on troubleshooting. Documenting your errors also helps you keep track of changes in your work, so that you can backtrack if a fix didn’t work. 

- **Not checking for misfielded values**: A misfielded value happens when the values are entered into the wrong field. These values might still be formatted correctly, which makes them harder to catch if you aren’t careful. For example, you might have a dataset with columns for cities and countries. These are the same type of data, so they are easy to mix up. But if you were trying to find all of the instances of Spain in the country column, and Spain had mistakenly been entered into the city column, you would miss key data points. Making sure your data has been entered correctly is key to accurate, complete analysis. 

- **Overlooking missing values**: Missing values in your dataset can create errors and give you inaccurate conclusions. For example, if you were trying to get the total number of sales from the last three months, but a week of transactions were missing, your calculations would be inaccurate.  As a best practice, try to keep your data as clean as possible by maintaining completeness and consistency.

- **Only looking at a subset of the data**: It is important to think about all of the relevant data when you are cleaning. This helps make sure you understand the whole story the data is telling, and that you are paying attention to all possible errors. For example, if you are working with data about bird migration patterns from different sources, but you only clean one source, you might not realize that some of the data is being repeated. This will cause problems in your analysis later on. If you want to avoid common errors like duplicates, each field of your data requires equal attention.

- **Losing track of business objectives**: When you are cleaning data, you might make new and interesting discoveries about your dataset-- but you don’t want those discoveries to distract you from the task at hand. For example, if you were working with weather data to find the average number of rainy days in your city, you might notice some interesting patterns about snowfall, too. That is really interesting, but it isn’t related to the question you are trying to answer right now. Being curious is great! But try not to let it distract you from the task at hand.  

- **Not fixing the source of the error**: Fixing the error itself is important. But if that error is actually part of a bigger problem, you need to find the source of the issue. Otherwise, you will have to keep fixing that same error over and over again. For example, imagine you have a team spreadsheet that tracks everyone’s progress. The table keeps breaking because different people are entering different values. You can keep fixing all of these problems one by one, or you can set up your table to streamline data entry so everyone is on the same page. Addressing the source of the errors in your data will save you a lot of time in the long run. 

- **Not analyzing the system prior to data cleaning**: If we want to clean our data and avoid future errors, we need to understand the root cause of your dirty data. Imagine you are an auto mechanic. You would find the cause of the problem before you started fixing the car, right? The same goes for data. First, you figure out where the errors come from. Maybe it is from a data entry error, not setting up a spell check, lack of formats, or from duplicates. Then, once you understand where bad data comes from, you can control it and keep your data clean.

- **Not backing up your data prior to data cleaning**: It is always good to be proactive and create your data backup before you start your data clean-up. If your program crashes, or if your changes cause a problem in your dataset, you can always go back to the saved version and restore it. The simple procedure of backing up your data can save you hours of work-- and most importantly, a headache. 

- **Not accounting for data cleaning in your deadlines/process**: All good things take time, and that includes data cleaning. It is important to keep that in mind when going through your process and looking at your deadlines. When you set aside time for data cleaning, it helps you get a more accurate estimate for ETAs for stakeholders, and can help you know when to request an adjusted ETA. 

**Key takeaways** <br>
Data cleaning is essential for accurate analysis and decision-making. Common mistakes to avoid when cleaning data include spelling errors, misfielded values, missing values, only looking at a subset of the data, losing track of business objectives, not fixing the source of the error, not analyzing the system prior to data cleaning, not backing up your data prior to data cleaning, and not accounting for data cleaning in your deadlines/process. By avoiding these mistakes, you can ensure that your data is clean and accurate, leading to better outcomes for your business.

**Additional resources** <br>
Refer to these "top ten" lists for data cleaning in Microsoft Excel and Google Sheets to help you avoid the most common mistakes:
- [Top ten ways to clean your data](https://support.microsoft.com/en-us/office/top-ten-ways-to-clean-your-data-2844b620-677c-47a7-ac3e-c2e157d1db19): Review an orderly guide to data cleaning in Microsoft Excel.
- [10 Google Workspace tips to clean up data](https://support.google.com/a/users/answer/9604139?hl=en#zippy=): Learn best practices for data cleaning in Google Sheets.


### Hands-On Activity: Cleaning data with spreadsheets
<img width="640" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/041230e2-494e-4cd7-a586-a1ea77899d79">

Link to data spreadsheet: [Cleaning with spreadsheets](https://docs.google.com/spreadsheets/d/1PkAbgXC7C1g2dKzCCpaHBcAyPw-s1z7iUxIEJ0cCYWQ/template/preview)

[my practice template](https://docs.google.com/spreadsheets/d/1iufHSKgAl15_V0DYGqnemFFMavX5LrbsOdfCb4RfznA/edit#gid=0)

<img width="389" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e327c0a2-6ec8-4da8-8602-75d84884c5a1">

<img width="387" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e9fdebf7-21dc-41b1-85f8-6b7f71511b76">

<img width="393" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/26cb7a5b-c317-4689-9f21-d5840eed40f3">

<img width="392" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/143f2b17-7b22-440b-867b-61f90b02afb3">

<img width="407" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/91059b37-bdd0-44af-9d77-5ff9729fac9c">

<img width="394" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f175ae53-690c-47f6-9a3a-ea6e344c2190">

<img width="398" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/50524086-7db9-49f9-849a-2d1a348fde42">

<img width="397" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/024bd84b-5c9e-42fa-a248-042c330c185e">

<img width="390" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/75b773d1-dc2b-410a-b5fe-ae301fb6907d">

<img width="391" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7d15da2e-4d24-447e-86d3-9f2d4778b05c">

<img width="393" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1bbac0c5-ce72-4420-b4bb-a2a8a3389eb2">

<img width="671" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/879eb41a-2b1d-4661-a3f2-9e6546216889">


### Practice Quiz: data-cleaning techniques
<img width="651" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9e722c2f-dd44-410e-a2d4-ccafc5a981ee">


## Cleaning data in spreadsheets
### Data-cleaning features in spreadsheets
 Hi again. As you learned earlier, there's a lot of different ways to clean up data. I've shown you some examples of how you can clean data manually, such as searching for and fixing misspellings or removing empty spaces and duplicates. We also learned that lots of spreadsheet applications have tools that help simplify and speed up the data cleaning process. <br>
 There's a lot of great efficiency tools that data analysts use all the time, such as conditional formatting, removing duplicates, formatting dates, fixing text strings and substrings, and splitting text into columns. 

 We'll explore those in more detail now. The first is something called conditional formatting. <br>
<img width="362" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d7a229d3-036d-485d-9d7f-2e364a5153be"> <br>
Conditional formatting is a spreadsheet tool that changes how cells appear when values meet specific conditions. Likewise, it can let you know when a cell does not meet the conditions you've set. Visual cues like this are very useful for data analysts, especially when we're working on a large spreadsheet with lots of data. Making certain data points stand out makes the information easier to understand and analyze. 

For cleaning data, knowing when the data doesn't follow the condition is very helpful. 

> Would you like to follow along with the instructor? To use the template for the spreadsheet, click the link below <br>
[International Logistics Association Memberships - Data for Cleaning](https://docs.google.com/spreadsheets/d/1jmxXS6ZJEMtaoli5__qApb9LE_nXkU2ysf5c8N1tiQA/template/preview?usp=sharing)

> <img width="998" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/23fe034d-89f8-4ac2-909d-41366fa603e0"> <br>
<img width="999" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e58c2dd3-b7de-46ad-af6d-0ea968d36376"> <br>
<img width="1008" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dc92451f-c804-4261-aaf9-ecc8e3f34e55">


Let's return to the logistics association spreadsheet to check out conditional formatting in action. We'll use conditional formatting to highlight blank cells. That way, we know where there's missing information so we can add it to the spreadsheet. <br>
<img width="450" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c780dd03-d519-4cb9-afd1-aae4177ab8c4"> <br> 
 To do this, we'll start by selecting the range we want to search. For this example, we're not focused on address 3 and address 5. The fields will include all the columns in our spreadsheets, except for F and H. 

<img width="440" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/706b1c51-fd26-416f-8134-5041c225379c"> <br>
Next, we'll go to Format and choose Conditional formatting.

![image](https://github.com/Forestreee/Data-Analytics/assets/127470270/2ef98dd4-68c7-4be0-9ee9-eff6a62cf87e) <br>
<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/91a24c91-ccfe-4dd4-9048-8e984d24bcf2"> <br>
<img width="411" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/61f87f40-8bd0-4b4b-a435-9e64154fb6d8"> <br>
 Great. Our range is automatically indicated in the field. The format rule will be to format cells if the cell is empty. Finally, we'll choose the formatting style. I'm going to pick a shade of bright pink, so my blanks really stand out. 

> _You can select more than one range, A:E, G:G, and I:L by clicking "Add Another Range" to produce the same result in the video._

> <img width="512" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e5139669-bc58-4fc8-a52c-2162e25d2dc4">

<img width="444" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fb28ce41-d29c-4a9e-a7c1-4068c30a54d0"> <br>
 Then click "Done," and the blank cells are instantly highlighted.


The next spreadsheet tool removes duplicates. <br>
<img width="366" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/70e1d867-e5fc-441b-bf1c-b71ed4ddd41b"> <br>
As you've learned before, it's always smart to make a copy of the data set before removing anything. Let's do that now. 

> _The instructor will right-click the bottom tab for the sheet and select Duplicate._

Great, now we can continue. You might remember that our example spreadsheet has one association member listed twice. <br>
<img width="392" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/85c204e4-8ee4-4d3c-8765-a29979a09fb7"> <br>
To fix that, go to Data and select "Remove duplicates." 

> <img width="384" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ca9c4f7f-5bc0-4c3a-a91d-4b2101aad926"> <br>
"Remove duplicates" is a tool that automatically searches for and eliminates duplicate entries from a spreadsheet. 

<img width="393" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/59c90b06-4739-463f-ada5-2a5712c33552"> <br>
Choose "Data has header row" because our spreadsheet has a row at the very top that describes the contents of each column. Next, select "All" because we want to inspect our entire spreadsheet. Finally, "Remove duplicates." <br>
You'll notice the duplicate row was found and immediately removed. 


Another useful spreadsheet tool enables you to make formats consistent. 
<img width="344" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c134afc0-a26b-46d6-9fdd-44fec7ad6993"> <br>
 For example, some of the dates in this spreadsheet are in a standard date format. <br>
 This could be confusing if you wanted to analyze when association members joined, how often they renewed their memberships, or how long they've been with the association. <br>
<img width="391" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3183f7c7-90d0-4420-8a8b-a05da96b23b3"> <br>
To make all of our dates consistent, first select column J, then go to "Format," select "Number," then "Date." <br>
<img width="397" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/29490162-9f67-4ad4-9caa-8bbb2f00abe5"> <br>
Now all of our dates have a consistent format. 

Before we go over the next tool, I want to explain what a text string is. 
<img width="339" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5e75e9fa-5ec2-463a-808d-ba856df9b6af"> <br>
In data analytics, a text string is a group of characters within a cell, most often composed of letters. An important characteristic of a text string is its length, which is the number of characters in it. You'll learn more about that soon. For now, it's also useful to know that a substring is a smaller subset of a text string. 

<img width="378" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cc55389b-50c1-45ae-b5cd-8ad61b9dea20"> <br>
 Now let's talk about Split. Split is a tool that divides a text string around the specified character and puts each fragment into a new and separate cell. Split is helpful when you have more than one piece of data in a cell and you want to separate them out. <br>
 This might be a person's first and last name listed together, or it could be a cell that contains someone's city, state, country, and zip code, but you actually want each of those in its own column. 

Let's say this association wanted to analyze all of the different professional certifications its members have earned. To do this, you want each certification separated out into its own column. <br>
<img width="321" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/86d80eda-fdb9-45f3-ba26-2f1b7fb51bdf"> <br>
Right now, the certifications are separated by a comma.  <br>
<img width="257" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fef36290-6586-4c50-b65e-fe71261f93b1"> <br>
That's the specified text separating each item, also called the delimiter. 

<img width="394" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e4172c1b-437e-43ff-a9ab-fef32a7231c5"> <br>
Let's get them separated. Highlight the column, then select "Data," and "Split text to columns." <br>
<img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e1c9d53f-26b3-4cb8-875e-848086b9a594"> <br>
This spreadsheet application automatically knew that the comma was a delimiter and separated each certification. <br>
<img width="383" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8e8b3742-4f93-4327-a6fd-a8d8c3cb7c94"> <br>
But sometimes you might need to specify what the delimiter should be. You can do that here.

 Splitting text to columns is also helpful for fixing instances of numbers stored as text. Sometimes values in your spreadsheet will seem like numbers, but they're formatted as text. This can happen when copying and pasting from one place to another or if the formatting is wrong. 

> To continue following along with the instructor, click the link to the spreadsheet template below <br> 
[Cosmetics Inc. - Data for Cleaning](https://docs.google.com/spreadsheets/d/12U9Y4IVAGwml7XWBBgC4j9l0cCjqIZlqJc9vu3jr6Ig/template/preview?resourcekey=0-ds9iuh8tsuB7PwGd2dHMDA#gid=0)

<img width="397" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8c791068-60eb-4525-b561-51f7ddf20545"> <br>
<img width="278" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8ec5d7e9-4f4b-4b36-a217-cf9f2c47207d"> <br>
<img width="350" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d8b280f8-7db9-4bde-b5c6-78c8eb13fdc6"> <br>
For this example, let's check out our new spreadsheet from a cosmetics maker. If a data analyst wanted to determine total profits, they could add up everything in column F. <br>
<img width="330" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9a4da74a-59be-4163-bb0e-8c9de3880a79"> <br>
But there's a problem; one of the cells has an error. <br>
<img width="284" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9458ed9f-3c99-4074-911c-f4e8de8b7227"> <br>
   If you check into it, you learn that the "707" in this cell is text and can't be changed into a number. When the spreadsheet tries to multiply the cost of the product by the number of units sold, it's unable to make the calculation. But if we select the orders column and choose "Split text to columns," <br>
<img width="269" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9c7aef1c-8251-4558-9a28-b0ccd47bf815"> <br>
the error is resolved because now it can be treated as a number. 

Coming up, you'll learn about a tool that does just the opposite. 
<img width="345" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/47d31e12-855a-408d-ac9e-cabb7cb4b8bc"> <br>
CONCATENATE is a function that joins multiple text strings into a single string.

 Spreadsheets are a very important part of data analytics. They save data analysts time and effort and help us eliminate errors each and every day. <br>
 Here, you've learned about some of the most common tools that we use. But there's a lot more to come. Next, we'll learn even more about data cleaning with spreadsheet tools. Bye for now!

> <img width="381" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/06023af6-2cc1-48ef-ab65-c7dc694ce1d8">


### Optimize the data-cleaning process
Welcome back. You've learned about some very useful data-cleaning tools that are built right into spreadsheet applications. Now we'll explore how functions can optimize your efforts to ensure data integrity. 

<img width="397" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bc6521bc-130f-4ff7-8d10-3bd02a1ce74b"> <br>
As a reminder, a function is a set of instructions that performs a specific calculation using the data in a spreadsheet.  <br>
<img width="415" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b7dd1cb7-f4fe-44e4-85aa-b40e5b8a19ba"> <br>
The first function we'll discuss is called COUNTIF. COUNTIF is a function that returns the number of cells that match a specified value. Basically, it counts the number of times a value appears in a range of cells. 

Let's go back to our professional association spreadsheet.  <br>
> Would you like to follow along with the instructor using the same spreadsheet? To use the spreadsheet template, click the link below <br> 
_This is the same spreadsheet used in another video. You don't need to copy the template or download the spreadsheet again unless you want a fresh copy of the file._ <br> 
[International Logistics Association Memberships - Data for Cleaning](https://docs.google.com/spreadsheets/d/1th1mvhFtcg7hW_pDfWv1GaOxFCoIQLOyH7l3ab_W8a4/template/preview)

<img width="473" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8b5bc979-249d-4e1d-94ae-452d463acd42"> <br>
In this example, we want to make sure the association membership prices are listed accurately. We'll use COUNTIF to check for some common problems, like negative numbers or a value that's much less or much greater than expected. 

<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fed00d52-1bce-435e-88d0-d6307b5e965a"> <br>
To start, let's find the least expensive membership: $100 for student associates. That'll be the lowest number that exists in this column. If any cell has a value that's less than 100, COUNTIF will alert us. 

<img width="479" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a3eee9d9-e263-4563-a6b6-9fc3bf253646"> <br>
We'll add a few more rows at the bottom of our spreadsheet, then beneath column H, type "member dues less than $100." 

Next, type the function in the cell next to it. Every function has a certain syntax that needs to be followed for it to work. <br>
<img width="450" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c6866436-4ad0-4bd1-970c-ac66a5d4beaf"> <br>
Syntax is a predetermined structure that includes all required information and its proper placement. 

<img width="178" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a669f56d-cb75-48c7-93fc-7923c117c0fe"> <br>
The syntax of a COUNTIF function should be like this: Equals COUNTIF, open parenthesis, range, comma, the specified value in quotation marks, and a closed parenthesis. It will show up like this.

<img width="482" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/861d4aa9-c8af-4325-9b2f-6820287ce4ba"> <br>
Where I2 through I72 is the range, and the value is less than 100. This tells the function to go through column I and return a count of all cells that contain a number less than 100. <br>
<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7563c6ce-7c3a-4a57-b05b-99056bc21ed9"> <br>
Turns out there is one! <br>
<img width="477" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c07f4e2c-904f-4550-9d4e-ba990f960f19"> <br>
Scrolling through our data, we find that one piece of data was mistakenly keyed in as a negative number. <br>
<img width="475" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9564bce8-3601-41e0-b0e7-c809ea912c58"> <br>
Let's fix that now. 

<img width="476" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6697c940-8342-413b-8bc5-8483b1696101"> <br>
Now we'll use COUNTIF to search for any values that are more than we would expect. The most expensive membership type is $500 for corporate members. Type the function in the cell. <br>
<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ce573b1c-9146-4069-9d33-a98848a5ce48"> <br>
This time it will appear like this: I2 through I72 is still the range, but the value is greater than 500. <br>
<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dcf23a56-293f-46e0-a12e-2c91dc144a11"> <br>
There's one here too. Check it out. <br>
<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6bd9af07-1300-4e77-acf6-3c8833720233"> <br>
This entry has an extra zero. It should be $100.

<img width="434" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b084b450-8f30-4783-8771-c4ae90118706"> <br>
 The next function we'll discuss is called LEN. LEN is a function that tells you the length of the text string by counting the number of characters it contains. 
 
This is useful when cleaning data if you have a certain piece of information in your spreadsheet that you know must contain a certain length. <br>
<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8b5d4088-5f6e-45cf-a294-dcd7c022f760"> <br>
For example, this association uses six-digit member identification codes. <br>
 If we'd just imported this data and wanted to be sure our codes are all the correct number of digits, we'd use LEN. <br>
<img width="97" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6d955c72-1479-41a5-b94f-a20d5a4a6436"> <br>
The syntax of LEN is equals LEN, open parenthesis, the range, and the close parenthesis.  <br>
<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dcf91fa1-bcc1-42a6-9e71-2e2f84155bd3"> <br>
We'll insert a new column after Member ID. <br>
<img width="243" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6b5eca42-5687-4243-abcc-5ff54b29112e"> <br>
Then type an equals sign and LEN. Add an open parenthesis. The range is the first Member ID number in A2. Finish the function by closing the parenthesis. <br>
<img width="222" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/08e7acaf-6e7e-4803-a2c3-0c36a10543b6"> <br>
It tells us that there are six characters in cell A2. <br>
<img width="272" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0c8b3676-86b2-484f-9768-3cd55d47ad26"> <br>
Let's continue the function through the entire column(double-click) and find out if any results are not six. 

But instead of manually going through our spreadsheet to search for these instances, we'll use conditional formatting. <br>
<img width="434" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2136c7ed-9fa5-40f6-8cee-7c568391e6f3"> <br>
We talked about conditional formatting earlier. It's a spreadsheet tool that changes how cells appear when values meet specific conditions. <br>
Let's practice that now. <br>
<img width="318" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b65294b1-2958-48d9-88e8-6569fd0a6135"> <br>
Select all of column B except for the header. Then go to Format and choose Conditional formatting. <br>
<img width="339" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f52c1a59-d13a-4f60-b20c-3431632c152d"> <br>
The format rule is to format cells if not equal to six. Click "Done." <br>
<img width="332" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/32c52e8a-88f8-4654-8a28-e62902ca0723"> <br>
The cell with the seven inside is highlighted.


Now we're going to talk about LEFT and RIGHT. <br>
<img width="461" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3dd37c3f-0d62-43ab-951c-4b238b18798d"> <br>
LEFT is a function that gives you a set number of characters from the left side of a text string. <br>
<img width="458" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/64efe9e2-9c9d-4fa4-b8b3-e8b484739498"> <br>
RIGHT is a function that gives you a set number of characters from the right side of a text string. <br>
<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5380c9aa-a886-45ad-878a-f178c0d13349"> <br>
As a quick reminder, a text string is a group of characters within a cell, commonly composed of letters, numbers, or both. 

To see these functions in action, let's go back to the spreadsheet from the cosmetics maker from earlier. <br>
Would you like to follow along with the instructor using the same spreadsheet? To use the spreadsheet template, click the link below <br>
[Cosmetics Inc. - Data for Optimizing](https://docs.google.com/spreadsheets/d/1oUxci6UTdZ_F8iEz6cDNb425fSrtcfkOFfpEPX-ofwU/template/preview) 

<img width="409" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bfc6f90c-1b16-4ad8-91e4-d07d676b4f01"> <br>
This spreadsheet contains product codes. <br>
<img width="225" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1916ad8-f017-493a-bfe6-6facbacbf879"> <br>
Each has a five-digit numeric code and then a four-character text identifier.

But let's say we only want to work with one side or the other. You can use LEFT or RIGHT to give you the specific set of characters or numbers you need. We'll practice cleaning up our data using the LEFT function first. <br>
<img width="209" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2f845b2f-3c5c-4e92-af5a-4f35e1777945"> <br> 
The syntax of LEFT is equals LEFT, open parenthesis, the range, a comma, and the number of characters from the left side of the text string we want. Then, we finish it with a closed parenthesis. 

Here, our project requires just the five-digit numeric codes. In a separate column, <br>
<img width="474" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4cbeef1b-2bc7-4448-b198-78d75a1f7e89"> <br>
type equals LEFT, open parenthesis, then the range. Our range is A2. <br>
<img width="283" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/89b2dead-8aab-4975-85b9-4560433196eb"> <br>
Then, add a comma, and then number 5 for our five-digit product code. Finally, finish the function with a closed parenthesis. <br>
<img width="446" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9215fc9d-ecfd-4a4d-b71a-26ecd953648c"> <br>
Our function should show up like this. Press "Enter." And now, we have a substring, which is the number part of the product code only. <br>
<img width="444" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0e616797-2ad2-4b53-b7bc-c5bf334c1c91"> <br>
Click and drag this function through the entire column to separate out the rest of the product codes by number only. 

<img width="475" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/45424dde-6887-4580-b5f5-f9ae51461f7e"> <br>
 Now, let's say our project only needs the four-character text identifier. 
 For that, we'll use the RIGHT function, and the next column will begin the function. <br>
<img width="215" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/699ffb83-1a9c-40a5-a957-884a88194b79"> <br>
The syntax is equals RIGHT, open parenthesis, the range, a comma and the number of characters we want. Then, we finish with a closed parenthesis. 

Let's key that in now. Equals right, open parenthesis, and the range is still A2. Add a comma. <br>
<img width="360" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e1bf94da-46bc-410b-b865-77b7774056a5"> <br>
In this time, we'll tell it that we want the first four characters from the right. <br>
<img width="313" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c6db3579-1002-408b-8bb7-d5bfbae89330"> <br>
Close up the parenthesis and press "Enter." <br>
<img width="343" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/36c6ce28-f22f-477f-8514-36214d106e43"> <br>
Then, drag the function throughout the entire column. <br>
<img width="131" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1fefd53f-b2a3-4a56-83e2-0f4e10a8fe72"> <br>
Now, we can analyze the product in our spreadsheet based on either substring. The five-digit numeric code or the four-character text identifier. So Hopefully, that makes it clear how you can use LEFT and RIGHT to extract substrings from the left and right sides of a string. 


Now, let's learn how you can extract something in between. Here's where we'll use something called MID. <br>
<img width="400" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/72b1e49b-efec-4a5a-bd69-25b4e39c0d2f"> <br>
MID is a function that gives you a segment from the middle of a text string. 

> <img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/da740d21-8d8e-4655-ad8d-6124fdb110bb"> <br>
This cosmetics company lists all of its clients using a client code. It's composed of the first three letters of the city where the client is located, its state abbreviation, and then a three-digit identifier. But let's say a data analyst needs to work with just the states in the middle. <br>
<img width="211" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e5005a69-de68-48d4-93b7-d3debf46cf59"> <br>
The syntax for MID is equals MID, open parenthesis, the range, then a comma. When using MID, you always need to supply a reference point. In other words, you need to set where the function should start. After that, place another comma, and how many middle characters you want. In this case, our range is D2. 

> Let's start the function in a new column. <br>
<img width="218" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b3193978-c4bd-4f19-a5f2-58fba4731f2d"> <br>
Type equals MID, open parenthesis, D2. Then the first three characters represent a city name, so that means the starting point is the fourth. Add a comma and four. <br>We also need to tell the function how many middle characters we want. Add one more comma, and two, because the state abbreviations are two characters long. <br>
<img width="234" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d2b396e1-ea87-48ac-95ce-10e4e17c395d"> <br>
 Press "Enter" and bam, we just get the state abbreviation.  <br>
<img width="231" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/98e2e272-ff54-4e83-a923-0d36ce484f72"> <br>
Continue the MID function through the rest of the column.

>> <img width="833" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/672a9716-d687-473f-9f09-2760bf5c3b10"> 


 We've learned about a few functions that help separate out specific text strings. But what if we want to combine them instead?  <br>
<img width="366" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c7bdd9cc-bb0e-457a-9557-d03688feeef4"> <br>
For that, we'll use CONCATENATE, which is a function that joins together two or more text strings.  <br>
<img width="205" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e35aef06-1f44-4f91-bb73-224615703d6e"> <br>
The syntax as equals CONCATENATE, then an open parenthesis inside indicates each text string you want to join, separated by commas. Then finish the function with a closed parenthesis. 

Just for practice, let's say we needed to rejoin the left and right text strings back into complete product codes. <br>
<img width="217" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/509021ef-846f-41ea-8c76-888f07435e15"> <br>
 In a new column, let's begin our function. <br>
<img width="218" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/854b2331-19f0-49a6-94ea-6528ba0c3f35"> <br>
Type equals CONCATENATE, then an open parenthesis. The first text string we want to join is in H2. Then add a comma. The second part is in I2. Add a closed parenthesis and press "Enter".  <br>
<img width="349" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/85fac68a-a310-4528-97ae-570ce7349013"> <br>
Drag it down through the entire column, and just like that, all of our product codes are back together.

<img width="393" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/afbaf1ea-641b-468d-b46a-2140fff6cb75"> <br>
The last function we'll learn about here is TRIM. TRIM is a function that removes leading, trailing, and repeated spaces in data.  <br>

> Sometimes when you import data, your cells have extra spaces, which can get in the way of your analysis. <br>
<img width="453" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6e207031-75a6-4d5b-8f13-077371dc5b9f"> <br>
For example, if this cosmetics maker wanted to look up a specific client name, it won't show up in the search if it has extra spaces. You can use TRIM to fix that problem. <br>
<img width="95" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7fe2ab56-e973-46cf-b3ba-31e8bef3a547"> <br>
The syntax for TRIM is equals TRIM, open parenthesis, your range, and closed parenthesis.  <br>
<img width="223" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d9013cf8-2f6a-4578-8e84-fb2652cb3036"> <br>
In a separate column, type equals TRIM and an open parenthesis. <br>
<img width="215" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/83700ed0-9aad-45f7-914e-c225ce17c724"> <br>
The range is C2, as you want to check out the client names. Close the parenthesis and press "Enter". <br>
<img width="289" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dbf5652b-2165-46c5-8e2c-9dffc6fc0ad1"> <br>
Finally, continue the function down the column. <br>
<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/238ba7c0-8631-4939-8231-9d7d100e7a60"> <br>
TRIM fixed the extra spaces.

Now we know some very useful functions that can make your data cleaning even more successful. This was a lot of information. As always, feel free to go back and review the video and then practice on your own. We'll continue building on these tools soon, and you'll also have a chance to practice. Pretty soon, these data-cleaning steps will become second nature, like brushing your teeth.


### Workflow automation
<img width="531" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9bb57486-a4b6-478a-a1b4-658a1b9bb7db">

**What can be automated?** <br>
<img width="550" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cea555fc-5a71-4246-996d-686f190ed8e0"> <br>
> hashtags: Communicating with your team and stakeholders, Presenting your findings, Preparing and cleaning data, Data exploration, Modeling the data

**More about automating data cleaning** <br>
One of the most important ways you can streamline your data cleaning is to clean data where it lives. This will benefit your whole team, and it also means you don’t have to repeat the process over and over. For example, you could create a programming script that counted the number of words in each spreadsheet file stored in a specific folder. Using tools that can be used where your data is stored means that you don’t have to repeat your cleaning steps, saving you and your team time and energy. 

**More resources** <br>
There are a lot of tools out there that can help automate your processes, and those tools are improving all the time. Here are a few articles or blogs you can check out if you want to learn more about workflow automation and the different tools out there for you to use: <br>
- Towards Data Science’s [Automating Scientific Data Analysis](https://towardsdatascience.com/automating-scientific-data-analysis-part-1-c9979cd0817e)
- MIT News’ [Automating Big-Data Analysis](https://news.mit.edu/2016/automating-big-data-analysis-1021)
- TechnologyAdvice’s [10 of the Best Options for Workflow Automation Software ](https://technologyadvice.com/blog/information-technology/top-10-workflow-automation-software/) <br>
As a data analyst, automation can save you a lot of time and energy, and free you up to focus more on other parts of your project. The more analysis you do, the more ways you will find to make your processes simpler and more streamlined.


### Different data perspectives
Hi, let's get into it. Motivational speaker Wayne Dyer once said, "If you change the way you look at things, the things you look at change." This is so true in data analytics. No two analytics projects are ever exactly the same. So it only makes sense that different projects require us to focus on different information differently.

Here, we'll explore different methods that data analysts use to look at data differently and how that leads to more efficient and effective data cleaning.

Some of these methods include sorting and filtering, pivot tables, a function called VLOOKUP, and plotting to find outliers.

Let's start with sorting and filtering. As you learned earlier, sorting and filtering data helps data analysts customize and organize the information the way they need for a particular project. But these tools are also very useful for data cleaning.

<img width="434" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8376ae85-6447-4fc0-bf55-6ca35f36de18"> <br>
You might remember that sorting involves arranging data into a meaningful order to make it easier to understand, analyze, and visualize. <br>
For data cleaning, you can use sorting to put things in alphabetical or numerical order, so you can easily find a piece of data. Sorting can also bring duplicate entries closer together for faster identification.

<img width="379" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5fc367d0-e4ca-4833-9999-7be9c326fb64"> <br>
Filters, on the other hand, are very useful in data cleaning when you want to find a particular piece of information. <br>
You learned earlier that filtering means showing only the data that meets a specific criteria while hiding the rest. This lets you view only the information you need. <br>
When cleaning data, you might use a filter to only find values above a certain number, or just even or odd values. Again, this helps you find what you need quickly and separates out the information you want from the rest. <br>
That way you can be more efficient when cleaning your data.


Another way to change the way you view data is by using pivot tables. <br>
<img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d2cbb995-c100-4cd0-91df-2cfb2bea87be"> <br>
You've learned that a pivot table is a data summarization tool that is used in data processing. <br>
Pivot tables sort, reorganize, group, count, total, or average data stored in the database. In data cleaning, pivot tables are used to give you a quick, clutter-free view of your data. You can choose to look at the specific parts of the data set that you need to get a visual in the form of a pivot table.

Let's create one now using our cosmetic makers spreadsheet again.

> _To follow along with the instructor using the same spreadsheet, click the link below_ <br>
[Cosmetics, Inc. Data for Pivot Table and VLOOKUP](https://docs.google.com/spreadsheets/d/1J8wiEi7R9Jt3kNOjV1Bp-w1Zw1GvIbXgd78EeoXT9Mg/template/preview)

> _The menu option has slightly changed. To insert a pivot table select Insert and Pivot Table._ <br>
<img width="472" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/981f7875-0001-49c6-88a2-754bd151054d"> <br>
To start, select the data we want to use. Here, we'll choose the entire spreadsheet. Select "Data" and then "Pivot table." <br>
<img width="472" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e3db6dad-da46-4144-b715-a4ade658f35c"> <br>
Choose "New sheet" and "Create." <br>
<img width="475" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e10d7def-f766-4232-a793-00d0f4023731">

Let's say we're working on a project that requires us to look at only the most profitable products. Items that earn the cosmetics maker at least $10,000 in orders. <br>
<img width="192" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cd91f3a7-0a43-4dfe-880f-dfe3934e206f"> <br>
So the row we'll include is "Total" for total profits. <br>
<img width="477" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1cc1e1d2-1426-4ecb-9815-8b5e57c8d48f"> <br>
We'll sort in descending order to put the most profitable items at the top. And we'll show totals. <br>
<img width="477" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0e8cc4ad-102a-4d6f-85d8-b0d7ec2912cc">  <br>
Next, we'll add another row for products so that we know what those numbers are about. <br>
<img width="264" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a3b8d84e-5238-48e4-9d49-090ee72d9b25"> <br>
We can clearly determine that the most profitable products have the product codes 15143 E-X-F-O and 32729 M-A-S-C. We can ignore the rest for this particular project because they fall below $10,000 in orders.

Now, we might be able to use context clues to assume we're talking about exfoliants and mascaras. But we don't know which ones, or if that assumption is even correct. So we need to confirm what the product codes correspond to. And this brings us to the next tool. It's called VLOOKUP. <br>
<img width="249" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f52ba8e7-458b-4294-8554-ca075ff816ea">  <br>
VLOOKUP stands for vertical lookup.  <br>
<img width="407" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2f809270-70d1-4ccc-8c6c-a1319a65c445"> <br>
It's a function that searches for a certain value in a column to return a corresponding piece of information. <br>
When data analysts look up information for a project, it's rare for all of the data they need to be in the same place. Usually, you'll have to search across multiple sheets or even different databases. <br>
<img width="202" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/95c83d75-956a-4fa7-8383-0c1df893754f"> <br>
The syntax of the VLOOKUP is equals VLOOKUP, open parenthesis, then the data you want to look up. Next is a comma and where you want to look for that data. <br>
 In our example, this will be the name of a spreadsheet followed by an exclamation point. The exclamation point indicates that we're referencing a cell in a different sheet from the one we're currently working in. Again, that's very common in data analytics. <br>
 Okay, next is the range in the place where you're looking for data, indicated using the first and last cell separated by a colon. After one more comma is the column in the range containing the value to return. <br>
 Next, another comma and the word "false," which means that an exact match is what we're looking for. <br>
 Finally, complete your function by closing the parentheses. To put it simply, VLOOKUP searches for the value in the first argument in the leftmost column of the specified location. Then the value of the third argument tells VLOOKUP to return the value in the same row from the specified column. The "false" tells VLOOKUP that we want an exact match. <br>
 Soon you'll learn the difference between exact and approximate matches. But for now, just know that V lookup takes the value in one cell and searches for a match in another place.

Let's begin. We'll type equals VLOOKUP. Then add the data we are looking for, which is the product data(A2).  <br>
<img width="218" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c828cd6e-21bb-4218-afc3-3b88157e1c65"> <br>
The dollar sign makes sure that the corresponding part of the reference remains unchanged. You can lock just the column, just the row, or both at the same time. <br>
<img width="474" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9ec6ef25-1751-4ccc-b29e-759b9295eb23"> <br>
<img width="180" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/28333b6a-2c2a-48aa-b88d-fd1d5d3b266c"> <br>
Next, we'll tell it to look at Sheet 2, in both columns <br>
<img width="169" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b97c7f1c-2ab6-4598-993a-4954166bc157"> <br>
<img width="165" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4b563ba3-5186-49bd-a09e-55dcdbed15b9"> <br>
We added 2 to represent the second column. The last term, "false," says we wanted an exact match.  <br>
<img width="407" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b683cd8c-1864-43fa-8631-00545ffabd2e"> <br>
With this information, we can now analyze the data for only the most profitable products. <br>
Going back to the two most profitable products, we can search for 15143 E-X-F-O And 32729 M-A-S-C.  <br>
<img width="435" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/97270a52-29dd-46ab-a867-ea55a7d0f023"> <br>
<img width="469" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/de768dd6-7715-4d44-88cf-b75ccbf1a316"> <br>
Go to Edit and then Find. Type in the product codes and search for them.
<img width="473" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e586437f-e16e-4a6d-b015-4645b44d6c35"> <br>
Now we can learn which products we'll be using for this particular project.

The final tool we'll talk about is something called plotting. When you plot data, you put it in a graph chart, table, or other visual to help you quickly find what it looks like.

Plotting is very useful when trying to identify any skewed data or outliers. <br>
For example, if we want to make sure the price of each product is correct, we could create a chart. This would give us a visual aid that helps us quickly figure out if anything looks like an error. <br>
<img width="448" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5956b97d-4953-4a01-b20f-e0607aacce46"> <br>
So let's select the column with our prices. <br>
<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ae6664b4-7182-410f-8222-49f58ebedb08"> <br>
Then we'll go to Insert and choose Chart. <br>
<img width="461" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1beb1372-3157-4049-9534-6bd8cf64cb98"> <br>
Pick a column chart as the type. <br>
<img width="477" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/87ecff0c-709f-4c06-a9c3-3170634599ac"> <br>
One of these prices looks extremely low.

>> _When scrolling through the chart editor, it would be beneficial to hover over the data bar to get a better understanding of the data surrounding the outlier. After doing this, you will receive the data pop-up showing that the smallest data bar has a financial value at **$0.73**. <br>_
_You may now use this information to help locate the outlier in the Price column, which can be identified as the **Greenest Mascara product**._

<img width="475" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/47747efd-8433-490e-945b-5cc2c77caed7"> <br>
If we look into it, we discover that this item has a decimal point in the wrong place. <br>
<img width="458" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/735bc5a2-181a-48ab-863d-31487295897d"> <br>
It should be $7.30, not 73 cents.

That would have a big impact on our total profits. So it's a good thing we caught that during data cleaning. Looking at data in new and creative ways helps data analysts identify all kinds of dirty data. 

Coming up, you'll continue practicing these new concepts so you can get more comfortable with them. You'll also learn additional strategies for ensuring your data is clean, and we'll provide you with effective insights. Great work so far.


### Even more data-cleaning techniques
Hello. So far you've learned about a lot of different tools and functions that analysts use to clean up data for analysis. Now we'll take a step back and talk about some of the really big-picture aspects of clean data. <br>

Knowing how to fix specific problems, either manually with spreadsheet tools, or with functions, is extremely valuable. <br>
<img width="177" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/13ff7ca5-9ea7-45b0-acfe-84c04e6d87cc"> <br>
<img width="176" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e3e985da-1be8-4f35-88ac-5a372462b45f"> <br>
But it's also important to think about how your data has moved between systems and how it's evolved along its journey to your data analysis project. <br>
<img width="265" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/629384c7-a885-4960-b193-dca6bb2d1036"> <br>
To do this, data analysts use something called data mapping.  <br>
<img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a7af1f4f-3045-412e-af2f-fa071ce15c52"> <br>
Data mapping is the process of matching fields from one database to another. This is very important to the success of data migration, data integration, and lots of other data management activities. As you learned earlier, different systems store data in different ways. <br>
<img width="198" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/108f5d52-eb33-4021-afa0-8805b0c593c3"> <br>
 For example, the state field in one spreadsheet might show Maryland spelled out. 
<img width="126" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/767ed56a-f0be-4f14-8645-68e16f784fbb"> <br>
But another spreadsheet might store it as MD.

Data mapping helps us note these kinds of differences so we know when data is moved and combined it will be compatible. <br>
<img width="375" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/68e97ef8-a6b9-46c5-a248-e6adf123a1f0"> <br>
As a quick reminder, compatibility describes how well two or more data sets are able to work together. <br>
So the first step to data mapping is identifying what data needs to be moved. This includes the tables and the fields within them. We also need to define the desired format for the data once it reaches its destination. 

To figure out how this works let's go back to the merger between our two logistics associations.

>> Would you like to follow along with the instructor using the same spreadsheets? To use the spreadsheet templates, click the links below <br>
NOTE: The Logistics Association Merger sheet is the final merged result in this video. You can examine it to spot-check the merged data. You will not need to merge it yourself. <br>
- [International Logistics Association Memberships](https://docs.google.com/spreadsheets/d/1ST8zMU2NCVgWCfwOge-8iWJguZ-NwW8C8s5p3kfC2K0/template/preview)
- [Global Logistics Association - Data for CONCATENATE](https://docs.google.com/spreadsheets/d/186Yx3S-ejZr1cJunsal2tUV9J1abixhBUDjXbUtQT7I/template/preview)
- [Logistics Association Merger](https://docs.google.com/spreadsheets/d/1rWFRcunKBh2t6zy5zxOxcBrDyokyJZL9OJnZ5XH5tFw/template/preview)

<img width="449" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/56a7652a-3fe5-421b-b5ff-69118847776b"> <br>
Starting with the first data field, we'll identify that we need to move both sets of member IDs. <br>
<img width="443" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6c0a7330-03b8-42de-b155-3ab780d156db"> <br>
To define the desired format, we'll choose whether to use numbers like this spreadsheet, <br>
<img width="440" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/144ea8cd-91d8-4e16-be7a-eaa0639377b6"> <br>
or email addresses like the other spreadsheet.

 Next comes mapping the data. Depending on the schema and number of primary and foreign keys in a data source, data mapping can be simple or very complex. <br>
<img width="423" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/71bebe68-e0e9-46db-9b13-a89b3fb0220d"> <br>
As a reminder, a schema is a way of describing how something is organized. 
<img width="440" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a615dbe8-4463-4c0c-8f40-e9ad4f9f6471"> <br>
<img width="382" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c8c68f57-598d-493b-9765-cc32305440d0"> <br>
A primary key references a column in which each value is unique and a foreign key is a field within a table that is a primary key in another table. 

For more challenging projects there are all kinds of data mapping software programs you can use. These data mapping tools will analyze field by field how to move data from one place to another then they automatically clean, match, inspect, and validate the data. They also create consistent naming conventions, ensuring compatibility when the data is transferred from one source to another. <br>
When selecting a software program to map your data, you want to be sure that it supports the file types you're working with, such as Excel, SQL, Tableau, and others. <br>
Later on, you'll learn more about selecting the right tool for a particular task. For now, let's practice mapping data manually. 

First, we need to determine the content of each section to make sure the data ends up in the right place. <br>
<img width="450" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9436175f-179f-4611-b808-b17f7a6ea03d"> <br>
<img width="464" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0dd8526c-db11-4f9c-aab8-37f5bd14bfe8"> <br>
For example, the data on when memberships expire would be consolidated into a single column. <br>
This step makes sure that each piece of information ends up in the most appropriate place in the merged data source. <br>
<img width="454" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/37327407-da93-4ec4-bf52-5cbbaa66935b"> <br>
Now, you might remember that some of the data was inconsistent between the two organizations, like the fact that one uses a separate column for suite apartment or unit number <br>
<img width="475" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d14a9b62-bed3-4273-9cab-b44a5b069f9d"> <br>
 but the other doesn't. <br>
This brings us to the next step, transforming the data into a consistent format. This is a great time to use concatenate. <br>
<img width="370" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bf3ec02f-2cde-4173-804c-19fa3591ed30"> <br>
As you learned before, concatenate is a function that joins together two or more text strings, which is what we did earlier with our cosmetics company example. <br>
<img width="426" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/569e391d-23b8-4c2c-9af4-6f69ec7b782a"> <br>
So we'll insert a new column 

>> Pro Tip: Use CONCATENATE to help you format the data as it is merged. <br>
Coming up, if you enter =**CONCATENATE(D2, E2)** as demonstrated by the instructor, the results will appear like this: **25 Dyas RdSte. 101** <br>
You could manually clean the data later to add a space between Rd and Ste., but why not let CONCATENATE do the work for you? <br>
Because CONCATENATE merges strings, you can enter an additional string to insert a space between Rd and Ste. <br>
Enter =CONCATENATE(D2, " ", E2) instead and you will have an address that is formatted like this: 25 Dyas Rd Ste. 101 <br>
Much better!

<img width="474" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/db98d6de-d238-428a-96f3-562714bf756e"> <br>
and then type equals concatenate, then the two text strings we want to make one. Drag that through the entire column. <br>
<img width="477" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/365864bb-fdca-424a-a83e-d2d217875665"> <br>
Now we have the consistency in the new merged association lists of member addresses.

<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d54fd09f-440b-4de0-bef9-cdfc4fafcee8"> <br>
Now that everything's compatible, it's time to transfer the data to its destination. There's a lot of different ways to move data from one place to another, including querying, import wizards, and even simple drag and drop. Here's our merged spreadsheet.

>> <img width="874" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/29a4891c-112b-48b6-8c87-eedc8e358297"> <br>
<img width="879" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3b40c80b-6170-4523-9138-97eef4511a57">

<img width="478" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/53c9a0a7-b863-41ae-a86b-9a027e475aa7"> <br>
It looks good, but we still want to make sure everything was transferred properly. We'll go into the testing phase of data mapping. For this, you inspect a sample piece of data to confirm that it's clean and properly formatted. It's also a smart practice to do spot checks on things such as the number of nulls. 

<img width="251" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7d10c9eb-4513-4f12-8186-04d5326cb7ee"> <br>
For the test, you can use a lot of the data-cleaning tools we discussed previously, such as data validation, conditional formatting, COUNTIF, sorting, and filtering. Finally, once you've determined that the data is clean and compatible, you can start using it for analysis. 

Data mapping is so important because even one mistake when merging data can ripple throughout an organization, causing the same error to appear again and again. This leads to poor results. On the other hand, data mapping can save the day by giving you a clear road map you can follow to make sure your data arrives safely at its destination. That's why you learn how to do it.


### Hands-On Activity: Clean data with spreadsheet functions
<img width="544" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7d9409bc-0c52-47ca-a2cb-99c185ce6960">

> [spreadsheet(sf_boba_tea_shop_location_info)](https://docs.google.com/spreadsheets/d/1cgPRKDW--Eck62WswwnL2-dI0sgk-EVJ6pdKEAEai2Q/edit#gid=1684461879)

<img width="525" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/56ff227f-3c11-4b46-8678-7be2950e0b1c">

<img width="519" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/705d63f3-d88d-436d-952b-b9751941fc5f">

<img width="517" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4d7f9bb7-6c75-4c2b-96dc-655539dc7a0e">

<img width="518" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/37cf86f0-7611-467e-a3cd-8cb09006c434">

<img width="520" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/91722ec7-ef0b-431b-8522-1ab396658dcf">

<img width="511" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/975fe649-5b87-4b99-8a03-3b4f64b064bb">

<img width="525" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4d4c57b6-1ab3-4c10-adc3-9ca4329c11ac">

<img width="528" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6d02dcbd-7470-4ae8-816d-1f5116cc6715">


### Learning Log: Develop your approach to cleaning data

template: [Develop your approach to data cleaning](https://docs.google.com/document/d/18XxBG9CDoSjY4VY1OunNrarUdC8eGXLob76V2c9IpT8/template/preview)

<img width="480" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5926764f-d74a-4774-91ec-3fb08d6e59e8">

<img width="494" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4614d20b-54bb-4da3-b57c-6d54215a786e">


### Practice Quiz: cleaning data in spreadsheets
<img width="524" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/53b1acd8-e777-453a-ae3a-643a43158212">


## Module 2 challenge
<img width="525" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/963a7b9c-f16d-43fb-bf73-b6c92a6af552">

<img width="530" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a4019d50-1301-4acb-8c78-72e74b2bc0fd">

<img width="526" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/91961db9-aec3-4f6a-8c5e-e1b73dacb299">


***


[Course 4 Module 2 Glossary](https://docs.google.com/document/d/1bdwobtiQ4NJGkaMghHPlj4z6V-knT6B-o6GGI4xsiDM/template/preview)

