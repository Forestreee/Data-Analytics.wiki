# Google Data Analytics Professional
# [Analyze Data to Answer Questions](https://www.coursera.org/learn/analyze-data/home/module/1)

# WEEK1 - Organizing data to begin analysis
Organizing data makes the data easier to use in your analysis. In this part of the course, you’ll learn the importance of organizing your data through sorting and filtering. You’ll explore these processes in both spreadsheets and SQL as you continue to prepare your data for analysis.
## Learning Objectives
* Describe what is involved in the data analysis process with reference to goals and key tasks
* Discuss the importance of organizing data before analysis with references to sorts and filters
* Describe sorting as it relates to data in a spreadsheet or database with reference to functionality and benefits
* Demonstrate an understanding of the steps involved in sorting and filtering data through the use of SQL queries


## Let's get organized
### Introduction to getting organized
Hey there, future data analysts! You've made a lot of progress so far. It's not an easy journey, but you're doing great. Before you started this program, something inside of you convinced you to get your Google Data Analytics Certificate. You had an idea, did some research, and made the time to get started. Then you made the decision to commit to your goal. Now look where you are! That is something to be proud of. 

Early on, we jumped right into the world of data analytics and saw how data played a part in your everyday life. <br>
<img width="402" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/54767092-61b3-4ee8-bc98-62ee3d509986"> <br>
You learned how to navigate spreadsheets and why structured thinking was key to solving problems. <br>
<img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e0cffff3-93ab-486c-84bb-56825f42eca4"> <br>
You also explored the best ways to collect and store your data. From there, you gained an understanding of clean data and data integrity. You've identified how to ask the right questions and learned to clean data. 

Now we'll take your skills to the next level. Next up, you'll learn how to come up with clear and objective answers to any data question you encounter. Earlier, we learned about the data analysis process. As a quick reminder, the phases of that process are Ask, Prepare, Process, Analyze, Share, and Act. 

<img width="105" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/529902e6-d76e-438b-9701-eb1c326718dc">
We'll explore the Analyze phase more here, focusing on how to organize and format the data you have so that you can do all sorts of calculations. Knowing how to analyze the data you've collected and cleaned is essential to your work as an analyst. 

Before we get started, I'd like to introduce myself. My name is Ayanna, and I'm excited to be your instructor for this course. I'm a global insights manager at Google, and I've also taught at the Google Analytics Academy, which is a training resource for Google analysts. In my job, I help advertisers determine the value of investing in Google products. When you search for something online, you'll often see an ad on the page. That's an investment an advertiser has made. 

I use data analysis to show advertisers the value they could gain from investing in those ads. That's what I love about being a data analyst: figuring out how to create value anytime I enter a situation. The best way to know if you're creating value is if you have evidence. For me, that evidence is data. Now that you know a little bit about my love for data, let's talk about what you'll learn here. 

You'll start by covering best practices for organizing your data and the different ways you can sort through that data using spreadsheets and SQL. We'll also spend time learning three important ways to work with data that will boost your analytical skills. Then we'll talk about saving time. You'll discover tips and tricks that can help you analyze data more efficiently. Last but not least, we'll work together to identify techniques to help you be as fair and unbiased as possible. Well, that's all you need to know for now. 

Coming up, we'll break down the basics of data analysis and bring you one step closer to a future in data.


### Course syllabus
**Course content** <br>
Course 5 – Analyze Data to Answer Questions

1. **Organizing data to begin analysis**. Organizing data makes the data easier to use in an analysis. In this part of the course, you will learn the importance of organizing your data with sorting and filtering. You will explore organizing data in both spreadsheets and with SQL queries and temporary tables.

2. **Formatting and adjusting your data**. As you move closer to analyzing your data, you will want to have the data formatted and ready to go. In this part of the course, you will learn all about converting and formatting data, including how to use SQL queries to combine data. You will also discover the value of feedback and support from your colleagues and how it can lead to new insights that you can apply to your work.

3. **Aggregating data for analysis**. During an analysis, you might need to combine data to gain insights and complete business objectives. In this part of the course, you will explore the functions, procedures, and syntax to combine, or aggregate data. You will learn how to combine data within multiple cells in spreadsheets, and within multiple database tables using SQL queries. 

4. **Performing data calculations**. Calculations are one of the more common tasks that data analysts perform during an analysis. In this part of the course, you will explore formulas, functions, and pivot tables in spreadsheets and SQL queries. All of these are used in data calculations. You will also learn about the benefits of using SQL to manage temporary database tables. 

5. **Completing the Course Challenge**. At the end of this course, you will be able to put everything you have learned into perspective with the Course Challenge. The Course Challenge will ask you questions about the main concepts and then give you an opportunity to apply what you have learned in three scenarios.


### Learning Log: Process and organize your data
<img width="566" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6e59e6a7-79ba-4ebc-b585-c1fcce67d3f2">

[Process and organize your data](https://docs.google.com/document/d/1m19-XUyNzb-AzeV_Yh121vOpWTUTTiAf94RHNDQQmzo/template/preview)

**Reflection** <br>
Based on what you know, write 3-5 sentences (60-100 words) to answer the following questions: <br> 

- What’s one organizational system you already use in real life? How can you apply that logic to data organization?
- What do you think is involved in the process of organizing data?
- What do you want to better understand about organizing data? 

When you’ve finished your entry in the learning log template, make sure to save the document so your response is somewhere accessible. This will help you continue applying data analysis to your everyday life. You will also be able to track your progress and growth as a data analyst.


### Meet and greet
- What do you think will be the easiest and most difficult parts of analyzing data? 
- What are you most excited to learn how to do?
- How has what you’ve learned so far prepared you for learning about analyzing data?


### Refresher: Your data analytics certificate roadmap



## Data analysis basics
### The analysis process
Welcome back. It's great to see you again. <br>
<img width="107" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/450a7ca1-fc12-46cb-9a4e-60d9cde51da0"> <br>
So let's talk about analysis. We've learned how to ask the right questions, prepare data for exploration, and then process that data to make sure it's squeaky clean. 

Now it's time for the heart of the process: the actual analysis! Finally, right? But what is analysis? <br>
<img width="388" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/acb00b2a-25e3-4d2b-b0d7-9626e17b7a5d"> <br>
Basically, analysis is the process used to make sense of the data collected. It means taking the right steps to proceed and think about your data in different ways. 

<img width="411" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/92c3279a-7ed3-4e0b-b49e-ca9e8bb09e9f"> <br>
The goal of analysis is to identify trends and relationships within the data so that you can accurately answer the question you're asking. 


<img width="300" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/37ccf7b6-fa9b-4c3c-b9c2-55cabb20a221"> <br>
To do this, you should stick to the 4 phases of analysis: organize data, format and adjust data, get input from others, and transform data by observing relationships between data points and making calculations. 

Let's apply the 4 phases of analysis to a real-world scenario. Imagine you want to buy a gift for your friend Zara's wedding. The problem is you're not sure what to get her. Fortunately, you have a ton of data from her wedding website. But instead of reading all the data on her website and scrolling through a photo album of her and her partner, you go straight to the online registry, a wish list of gifts they'd enjoy. 

<img width="303" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/012f4176-faf4-474a-9920-5f4947372c23"> <br>
The registry is like a dataset that you can analyze to make a decision. Now that you're checking out organized data in the registry, you want to make sure that the list of data, or gifts in this case, is formatted in a way that's easy to reference. 

<img width="304" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/07bd7bb4-d226-429b-97c3-ad366bc05758"> <br>
Formatting data streamlines things and saves you time. Scrolling through hundreds of gifts can be time-consuming. Instead, you can adjust the data in a way that makes it easy to digest by filtering and sorting your data. You have a budget you want to stick to, so you sort the gift prices from low to high. You then filter prices to include gifts that are within your budget of $60. You're working with a newly formatted list of data. 

<img width="302" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b06fc2bf-8e9a-4a6f-b2b0-b36c9ded1c18"> <br>
At this point, it's good to remember that input from other people can also be really helpful when analyzing information and making decisions. You can check the list of gifts to figure out if anyone else has already bought any of the items. You realize a few of the items in the list have been purchased, and this informs your decision. When analyzing data, gaining input from others is important because it gives you a viewpoint you might not understand or have access to. <br>
On top of gaining input from other people, it's also important to seek out others' perspectives early. That way, if they predict any obstacles or challenges, you'll know beforehand. The people you'll look to for input don't have to be experts to be helpful. Sometimes all you need is for someone who's familiar with a topic or data you're considering. <br>
<img width="404" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cc783fe8-06a7-4a45-822f-6b3b5a6ddff3"> <br>
In our example, that would be Zara's wedding guests who are purchasing gifts from the same online registry. They probably aren't wedding gift experts, but their collaborative effort to mark off the item they purchase can help you figure out what not to buy, which will prevent Zara from getting the same gift twice. In the end, getting input is valuable to your analysis. 

<img width="304" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1fd9b8e8-a7eb-4a79-86cb-76f7296ce519"> <br>
This brings us to the last step of the analysis: transforming data. Transforming data means identifying relationships and patterns between the data, and making calculations based on the data you have. <br>
Going back to our example, you were able to find a gift that you knew Zara would like, and one that fits your budget. You were also able to choose a gift that wasn't already purchased by someone else. By finding the relationship between these data points, you chose, purchased, and sent a gift that would answer the problem you wanted to solve. The beauty of the analysis process is that you probably already analyze situations in your everyday life. 

Whether you're analyzing data in your personal life or in your career, these four tasks can help you make better decisions. The more you do it, the more comfortable you'll feel with the process. I hope this gives you a better understanding of the basics of analysis. As we move forward, we'll check out how to locate data for analysis, both in a spreadsheet and using SQL. When you're ready, you can go ahead. See you soon!


<img width="382" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/565e9b0d-88b0-43f7-a39a-6c5575141d2f">


### Ayanna: Sticking with it
I think one of the coolest things about working with data at Google is that we have one of the world's, most valuable datasets. <br>
<img width="393" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4dd79e44-a1bc-4fa0-9f5c-918d263830ba"> <br>
People refer to Google data as really a lens into human curiosity. <br>
We often look at Google as really a proxy for what's happening in the world. And so for many of our advertisers, they really, really value the data and the insights that we're able to give them from Google because they believe it's a proxy or a reflection of what's happening in their business or within their industry. And so I think the value of the data that we're able to work with at Google really keeps me interested and excited about the work that I do. 

So I came to Google about three years ago after spending a few years in consulting. And so I was really interested in switching into a role that was really focused on sales and marketing. But at the same time, I still wanted to be able to leverage the analytical skill set that I had gained prior. This role was a great complement to the skillsets that I already had and the interest that I had in moving into the sales and marketing function. 

I think one important thing for all students to realize is that no one learns this material overnight. Many of your colleagues you may look at as experts, but most likely they've been able to gain that level of expertise through their years within the field. 

<img width="404" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2ab961e8-e013-49fd-b4b1-d73c1f7a8cbe"> <br>
I think one of the biggest attributes that students should keep in mind is that the most important thing that they need to have throughout this learning journey is grit. Grit to understand that it may be a struggle, it may be a challenge, but if you put in the work, you put in the time, these concepts will eventually click, and you'll be well on your way to becoming a data analyst. Hi, my name is Ayanna and I'm a global insights manager here at Google.



### Practice Quiz: Understanding data analysis
<img width="601" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/80593df3-d00e-4c06-b297-1cfa88cdcd18">



## Organize data for analysis
### Keeping data organized with sorting and filters
Hi again. Let's jump back in. <br>
<img width="109" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/67d0006f-a005-4bf2-80ba-c644fcdb8a50"> <br>
Right now we're in the Analyze phase of the data analysis process. And even though each phase is unique, data analysts make decisions about organization throughout all of them.

That's what we're talking about here: organization. It's super important that you keep your data organized throughout your analysis. How your data is classified and structured will impact your findings, whether you're working in a spreadsheet or a database. And once you know how your data is organized, you'll be able to capture or collect the information you need. 

Most of the data you'll use in your analysis will be organized in tables. <br>
<img width="468" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d7d47e19-b019-4ccf-af3b-f37512540997"> <br>
Tables help you organize similar kinds of data into categories and subject areas that you can focus on as you analyze. 


<img width="557" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/93be7244-44bd-4cb0-80d9-5bd5d7ba725f"> <br>
For example, this basic database has tables for car dealerships, product details, and repair parts. Each table then has several fields of data, like branch owner and the cost of repair parts. You can use these tables and fields to help you decide how to move forward with your analysis. 

<img width="490" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5cea4984-a71e-47f8-88ae-eee26b183dc9"> <br>
The structure of this database can help you decide which data you need to pull to meet your objectives. For example, the total number of a particular brand of car sold, or a repair part for a specific make and model of a car at a certain branch.

Tables allow you to make decisions about data types. They help you to figure out what variables you need and the data type those variables should have. So if you have a database where you need to convert a data type during your analysis, you can do that by using the CAST command in SQL or any other method that you learn on the job or from your own research. <br>
> <img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bb7d65d4-4508-4932-a95c-03433c3c62a4"> <br>
Like this example where we converted a purchase price column to be a FLOAT instead of a STRING so that it was in a numerical form we could use for calculations. 

> <img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2517b611-165f-4ae9-ab84-a2c1893d09b4"> <br>
If you're performing your analysis in a spreadsheet, you want to make sure that the columns and rows are effectively organized. You can even hide columns that you won't need for analysis or that show duplicate information. 

 Once you have the data organized and formatted, you'll be ready to sort and filter it to find the data you need. We'll cover sorting and filtering soon. But for now, just know that both filters and sorts are affected by the type of data we're working with. The bottom line is that it's important to have your data in the right format. So always be prepared to adjust, no matter how far into your analysis you are. That's all for now. Coming up, we'll show you what filters are all about. Bye!
​

<img width="576" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/af3dc0f5-d763-4964-93af-237c202c2e1c">

<img width="607" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/79db3171-61c8-42b1-92e7-a35b65a701b9">



### Keeping data organized with sorting and filters
<img width="656" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8d6847f9-0b15-4ca7-b064-a079a5ae8d9b"> <br>
> hashtags: sorting, filtering, outliers 

<img width="664" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7117bc1c-e05f-478c-ab47-43e5b72b3266">

<img width="668" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/854cbd54-8f8d-4799-bf22-7521770a7fe5"> <br>
> Sorting in a pivot table



### Optional: Upload the movie dataset to BigQuery










### More on sorting and filtering












### Practice Quiz: organizing data














## Sort data in spreadsheets
### Sort data in spreadsheets















### The SORT function






















### Sorting and filtering in Sheets and Excel











### Emma: Journey to a meaningful career













### Practice Quiz: sorting in spreadsheets


















## Sort data using SQL
### Sorting queries in SQL











### Optional Refresher: Using BigQuery

















### Hands-On Activity: SQL sorting queries












### Hands-On Activity: Analyze weather data in BigQuery















### Practice Quiz: sorting in SQL














## Module 1 challenge














***


[Course 5 Module 1 Glossary]()