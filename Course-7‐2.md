# Google Data Analytics Professional
# [Data Analysis with R Programming]

# WEEK2 - [Programming using RStudio](https://www.coursera.org/learn/data-analysis-r/home/module/2)
Using R can help you complete your analysis efficiently and effectively. In this part of the course, you’ll explore the fundamental concepts associated with R. You’ll learn about functions and variables for calculations and other programming. In addition, you'll discover R packages, which are collections of R functions, code and sample data that you’ll use in RStudio.
## Learning Objectives
* Describe the contents and components of the tidyverse package for R
* Describe the concept of packages in R programming language
* Describe the use of operators to complete calculations in the R programming language
* Describe the fundamental concepts associated with programming in R including functions, variables, data types, pipes, and vectors
* Install and load the tidyverse package
* Use the browseVignettes("packagename") function to read through vignettes of a loaded package
* Locate resources for help using R

# Understand basic Programming concepts
## Programming using RStudio
Hi and welcome back. We've given you a big-picture overview of R and RStudio. Now we'll turn our focus to the actual programming and coding you'll do using RStudio. I went pretty far in my career not knowing programming before it became clear, I needed to learn it. Getting to know R was such a valuable learning experience. It took some time, and I reached out to more-experienced R users with lots of questions. Eventually, it all came together for me. Being open to learning new skills is such an important part of your career. Now I'm able to help you learn some new skills too. 

<img width="597" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a029ceda-4778-483f-aa40-4e05289aaa4e"> <br>
I'll start by sharing the fundamentals of programming using R in RStudio.

<img width="601" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/47710b01-f302-4f62-9ef4-1570a52f4958"> <br>
<img width="650" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/aeaee7b6-b99d-4f7e-8d09-0df93fc10a70"> <br>
 Earlier, we explained how R is like the engine of a car and RStudio is like the accelerator, steering wheel, and dashboard all in one. Getting to know fundamentals will help you keep your R car running smoothly. 

<img width="368" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b101a04b-e061-427f-a7bc-34fe278a8e7f"> <br>
These fundamentals are both alike and different from the other analysis platforms you've come to know well: spreadsheets and SQL. Then we'll move on to coding in RStudio. We'll discuss the syntax for performing calculations and the standards and naming conventions for all code. 

<img width="565" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f060c067-a1ef-4d3a-ab71-94e8ea482c80"> <br>
We'll also explore the R tool known as a pipe, which you'll use to make a sequence of code easier to work with and read. 

<img width="319" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ead25a9d-453b-466c-a5ce-e2354d045169"> <br>
Then we'll check out R packages. While these packages won't be delivered to your door, they are delivered by the R community. These packages contain reusable functions and more, and are usually built by users for users like yourself. 

<img width="271" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/235bb555-123b-46f6-bcf7-6d41c160b659"> <br>
We'll get to know a collection of packages called the Tidyverse. You'll learn how to install the Tidyverse so you can start using it in RStudio. We'll also work with some of the more popular Tidyverse packages like ggplot2 for visualization. You'll be able to carry over what you've learned about RStudio to the next part of the program, where you'll start working with data. 

<img width="187" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/32316339-fe36-4ce7-a9ed-cff003edc01d"> <br>
As we explained earlier, for this program, we'll use the in-browser version of RStudio: RStudio Cloud. But RStudio is also available to be downloaded. So let's get going. See you soon.



## Programming fundamentals 
Hey there. Anytime you're learning a new skill from cooking to driving to dancing, you should always start with the fundamentals. Programming with R is no different.

<img width="423" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3d8dd420-c0a8-4a1b-8c2e-4578db5525b1"> <br>
 To build this foundation, you'll get familiar with the basic concepts of R, including functions, comments, variables, data types, vectors, and pipes. Some of these terms might sound familiar. For example, we've come across functions in spreadsheets and SQL. 

<img width="607" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/722ae675-444f-4457-b57f-ab84362cd1fd"> <br>
As a quick refresher, functions are a body of reusable code used to perform specific tasks in R. Functions begin with function names like print or paste, and are usually followed by one or more arguments in parentheses. 

<img width="639" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1a2e040f-4f76-4cb9-863f-9875a45adab6"> <br>
An argument is information that a function in R needs in order to run. Here's a simple function in action. Feel free to join in and try it yourself in RStudio using your cloud account. Check out the reading for more details on how to get started.

<img width="663" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d74cd493-ecde-4e49-b8c5-71a3af579ea5"> <br>
You can pause the video anytime you need to. We'll open RStudio Cloud to get started. 

<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7fd246c6-d80c-48f2-a358-5f0257429d69"> <br>
We'll start our function in the console with the function name print. This function name will return whatever we include in the values in parentheses. We'll type an open parenthesis followed by a quotation mark. Both the close parenthesis and end quote automatically pop up because RStudio recognizes this syntax. Now we just have to add the text string. We'll type Coding in R. Then we'll press enter. Success! The code returns the words "Coding in R." 


<img width="664" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5d62d0c3-51be-4be3-8b6c-9e6e6a0d9f32"> <br>
If you want to find out more about the print function or any function, all you have to do is type a question mark, the function name, and a set of parentheses. <br>
<img width="667" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/212a98eb-6823-4298-9968-7d615e1170d0"> <br>
This returns a page in the Help window, which helps you learn more about the functions you're working with. 

<img width="661" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0f79e987-dc19-49cb-a18f-a383ff8e6c1f"> <br>
Keep in mind that functions are case-sensitive, so typing Print with a Capital P brings back an error message.

Functions are great, but it can be pretty time-consuming to type out lots of values. To save time, we can use variables to represent the values. This lets us call out the values any time we need to with just the variable. Earlier, we learned about variables in SQL. <br>
<img width="616" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3845e7aa-5cde-46ec-8743-530c99e84bed"> <br>
 A variable is a representation of a value in R that can be stored for use later during programming. Variables can also be called objects. 

As a data analyst, you'll find variables are very useful when programming. For example, if you want to filter a dataset, just assign a variable to the function you used to filter the data. That way, all you have to do is use that variable to filter the data later. 

When naming a variable in R, you can use a short phrase. <br>
<img width="601" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/34ab3dd1-4352-4ab0-bbad-c5b324baeca0"> <br>
 A variable name should start with a letter and can also contain numbers and underscores. So the variable 5penguin wouldn't work well because it starts with a number. Also just like functions, variable names are case-sensitive. Using all lower case letters is good practice whenever possible. 

Now, before we get to coding a variable, let's add a comment. Comments are helpful when you want to describe or explain what's going on in your code. Use them as much as possible so that you and everyone can understand the reasoning behind it. Comments should be used to make an R script more readable. A comment shouldn't be treated as code, so we'll put a # in front of it. Then we'll add our comment. Here's an example of a variable.

Now let's go ahead with our example. It makes sense to use a variable name to connect to what the variable is representing. So we'll type the variable name first_variable. <br>
<img width="665" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7aca1f42-81df-471f-b3cd-863d987b7343"> <br>
Then after the variable name, we'll type a < sign, followed by a -.  <br>
This is the assignment operator. It assigns the value to the variable. It looks like an arrow, which makes sense, since it's pointing from the value to the variable. There are other assignment operators that work too, but it's always good to stick with just one type in your code. 

<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2da52843-6ac7-4bb8-9d0e-43d5588cbd2d"> <br>
Next, we'll add the value that our variable will represent. We'll use the text, "This is my variable." <br>
<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/30393bc0-0540-430a-9207-d57fc9985b6d"> <br>
If we type the variable and hit Run, it will return the value that the variable represents. This is a very basic way of using a variable. You'll learn more ways of using variables in your code soon.

> Question: <br>
<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cd897036-4b34-4c4a-81db-c3a823037fc9"> <br>
<img width="605" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/702aad0e-aa2d-44b0-ba71-50f103700cc7">


 For now, let's assign a variable to a different data type, numeric. We'll name this second_variable, and type our assignment operator. <br>
<img width="665" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/80cc41cb-3990-437b-bd06-1b774e141616"> <br>
We'll give it the numeric value 12.5. <br>
<img width="664" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c0a626d7-d3fb-4cd7-a052-9e6d3d5b22ba"> <br>
The Environment pane in the upper- right part of our work space now shows both of our variables and their values. 

 There are other data types in R like logical, date, and date time. R has a few options for dealing with these data types. We'll explore them later. <br>
<img width="159" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/863d2d1b-f8f7-4a54-b4ae-5a3a9bbf2cf6"> <br>
With functions, comments, variables, and data types, you've got a good foundation for working with R. We'll revisit these throughout this program, and show you how they're used in different ways during analysis. 

<img width="171" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9d50ba7c-b912-4484-b737-b599c8efbcea"> <br>
Let's finish up with two more fundamental concepts, vectors and pipes. <br>
<img width="608" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0d5c6b3c-56b1-4f2d-b303-6fc903f30d93"> <br>
Simply put, a vector is a group of data elements of the same type stored in a sequence in R. You can make a vector using the combined function.  <br>
<img width="149" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b751b9bb-2ac5-436a-a37a-e431fd5f2ce5"> <br>
In R this function is just the letter c followed by the values you want in your vector inside parentheses. 

<img width="662" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/befef565-5750-4ccc-913b-7ab6acb77ffe"> <br>
All right, let's create a vector. Imagine this vector is for a measurement data that we need to analyze. We'll start our code with the variable vec_1 to assign to the vector. Then we'll type c and the open parenthesis. Then we'll type our list of numbers separated by commas. We'll then close our parentheses and press enter.

<img width="663" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4b62141b-adcb-4c32-b3f9-383bf9fffd05"> <br>
This time when we type our variable and press enter, it returns our vector. We can use this vector anywhere in our analysis with only its variable name vec_1. The values in the vector will automatically be applied to our analysis.

 That brings us to the last of our fundamentals, pipes.  <br>
<img width="592" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7376f5c3-39c2-479b-b8e0-d4aff8979689"> <br>
A pipe is a tool in R for expressing a sequence of multiple operations. A pipe is represented by a % sign, followed by a > sign, and another % sign. It's used to apply the output of one function into another function. Pipes can make your code easier to read and understand. 

<img width="294" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f52efcc5-9f73-4c8a-ab3e-189698a1ffcc"> <br>
For example, this pipe filters and sorts the data. Later, we'll learn how each part of the pipe works. 

<img width="177" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/75cd717e-0f8e-41ed-9f9d-1e1ed164820b"> <br>
So there they are, the super six fundamentals: functions, comments, variables, data types, vectors, and pipes. They all work together as a foundation for using R. It's a lot to take in, so feel free to watch any of these videos again if you need a refresher. When you're ready, there's so much more to know about R and RStudio. So let's get to it.



## Vectors and lists in R (Reading)




































## Dates and times in R (Reading)
































## Other common data structures (Reading)













































## Test your knowledge on programming concepts (Practice Quiz)

































# Explore coding in R 
## Operators and calculations
Hi again. We've shown you how your work as a data analyst can be done in different ways using different tools. That's true in this program, and it'll be just as true when you start your job. Operations and calculations are two concepts we've checked out before. Coming up, we'll go back to them and learn how to use operators in R for a range of tasks, including calculation. An operator is one of the key components of a calculation.

<img width="553" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c3822950-b061-42b7-b072-09d565764c0a">
When we first talked about operators, we defined them as a symbol that names the type of operation or calculation to be performed in a formula. The same is true when we use operators in our code. So let's check out some of these operators in R. Imagine we've got our hands on some e-commerce sales data that we need to analyze. We'll learn how to use operators to complete calculations on the sales data and for some other tasks too. Throughout our analysis, we'll use variables that we'll store so that we can reference them whenever we need to. We'll use assignment operators, which we worked with earlier, to do this. 
<img width="556" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5511e076-0802-4a6d-b102-954499b4ae9a">
Assignment operators are used to assign values to variables and vectors.

If we've got a bunch of sales figures that we want to include in a vector, we can use an assignment operator to assign them to a variable. 
<img width="594" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3f709614-72eb-45a6-ad2b-380c3b05f6d1">
Here's an example. Now, whenever we want to use these sales figures, we just type the variable we assigned. 
<img width="449" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/368a9379-b7f7-44fd-9a7b-571a47a47501">
Next, let's check out arithmetic operators. These operators are used to complete math calculations, and they might seem familiar. Plus signs do addition on variables, and minus signs do subtraction. We use an asterisk to perform multiplication, and a slash performs division. There are other arithmetic operators too, but these are enough to get you started.

<br>

Let's try a calculation for our sales data in R Studio. Feel free to follow along on your own. As we go through these steps, we'll complete our work in a script to make sure our calculations are saved. As an analyst developing code in R, you'll spend most of your time in scripts. When you save a script, you'll have a complete record of your work. 
<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8a5b5196-6cad-49f5-b963-7687318a0e3e">
You'll use the console mostly to show the results of your programming. Also, even though we're not doing a deep analysis here, it's still a good idea to save our work for easy access later if we need it.

<img width="664" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/69ab38f8-8fcd-4eac-93f7-2bf9a259fd4e">
First, let's add a comment. After the hashtag, we'll type our first calculation. We'll start by assigning sales figures from the first two quarters of the year to variables. Before we complete our first calculation, we'll assign it to a new variable, mid-year_sales. Then we'll add our quarterly figures using the plus sign as our addition operator. 

<img width="665" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9a4bec0b-cdef-43e9-9a49-e0a4ea965569">
Let's run it and get the total of our sales data. When we run code in a script, the return shows up in the console. This total is now assigned to the mid-year_sales variable. 
<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/00b93d7e-54ec-4dfd-a917-c8abcc9346de">
We can check this by typing in mid-year_sales into the console and hitting enter.

> <img width="917" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d7321b4e-0b17-4299-8037-23b359b23205">

> <img width="912" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/911425fa-072d-40fa-82f3-ded2502353bb">

You may notice the calculations in R work in a similar way to calculations in spreadsheets and SQL. It's helpful to make connections across the tools that you're working with.

 Let's do one more calculation using our total sales from the first two quarters, represented by mid-year_sales. 
<img width="667" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/47194b6d-1247-41a5-850c-14c5545e0496">
<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d32ca057-8dd6-43e5-9aaa-127d39403088">
 We'll multiply it by 2 to get a general idea of total sales for the year. We'll use an asterisk as our arithmetic operator. You'll find there are other ways to perform these types of calculations, but these are great examples of how the operators work, both for calculations and other operations.

For now, let's save our script so that we can use these same variables again if we need to do more work in our sales data. 
<img width="665" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9759d3e6-797d-49d6-b5f0-4d331a310edc">
<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/60d2714d-8a0e-490d-83ac-fc360bca8103">

Just like in other formats, we simply click "Save As," then type a file name, and our file extension is automatically applied. We'll close our script. 
<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bd026ad5-d32a-42ec-8e3c-2cec575255d1">
<img width="667" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/65cb68d5-93a6-45d9-b5f2-3588bc12d0d2">
When we're ready for more sales data analysis, we can open it again using the file menu.

 There are other categories of operators that you'll learn about later, but knowing how assignment and arithmetic operators help you program calculations is a good place to start. We're definitely moving forward in R & R Studio. Let's keep it rolling by learning more about pipes. Another great tool in R. See you soon.



## Logical operators and conditional statements (Reading)





























## Guide: Keeping your code readable (Reading)

















## Hands-On Activity: R sandbox (Practice Quiz)



























## Queries and programming (Discussion Prompt)
Now that you have written queries using SQL and used code to program in R, you may have noticed some similarities between the two. Submit a response of two or more paragraphs (100-150 words total) discussing any similarities you may have come across. Then, visit the 
[discussion forum](https://www.coursera.org/learn/data-analysis-r/discussions)
 to review what others have written, and respond to at least two posts with your own thoughts.



## Basic Concepts of R (Ungraded Plugin)








## Test your knowledge on coding in R (Practice Quiz)










# Learning about R packages
## The gift that keeps on giving
Hello there. I have to say, getting a package delivered to you is one of life's simple pleasures. It doesn't matter if it's a surprise package or something you ordered yourself; it's exciting to open your package to discover what's inside. No wonder those unboxing videos on YouTube are so popular. 

<img width="352" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9c8bc5fb-598e-410b-aa03-5b0b847674b9">  <br>
R has a different kind of package that R users can open. These packages are units of reproducible code, and they make it easier to keep track of code. They're created by members of the R community to keep track of the R functions that they write and reuse. These community members might then make the packages available to other users. It's one of the great things about being part of this community. 

<img width="402" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/96481352-407a-4bc6-abe2-0ae31340d9cd">  <br>
Packages in R include reusable R functions and documentation about the function, including how to use them. They also contain sample data sets and tests for checking your code to make sure it does what you want it to do.


<img width="106" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8d5f0755-3d41-48a1-b5e6-dfa098135793">  <br>
By default, R includes a set of packages called "base R" that are available to use in our studio when you start your first programming session. There are also recommended packages that are loaded but not installed. Before using functions from one of these packages, you'd have to load it with the library command, like Library("foo"), for example. 

Let's find out which packages we already have in our studio.   <br>
<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5d028459-a987-48c8-8111-d21212bf7197">  <br>
We'll work in our console instead of a script for now because we're practicing and don't need to save this code for later. 

<img width="600" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6042bdad-8ffc-4799-b177-0537e8ec06a6">  <br>
<img width="533" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/28ba9170-30b9-47fd-b4b7-ee2fba6089fe">  <br>
To check out our packages, we'll just run the command installed.packages, and there's our list.  

Let's focus on the "Package" and "Priority" columns. 

<img width="537" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/589d4350-497b-4f14-9126-d7fe4edf53f2">  <br>
The "Package" column gives the name of the package, like "cluster" or "graphics."   <br>
<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a435bcd6-6685-4934-8ed4-ca8fbd92c6be">  <br>
The "Priority" column tells us what's needed to use functions from the package.   <br>
<img width="633" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/73a7ac93-9b33-48f9-9bf7-1570ced46cff">  <br>
If you come across the word "base" in a "Priority" column and the package is already installed and loaded, you can use all of the functions of that package as soon as you open RStudio.  <br>
<img width="641" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f68a17ee-3e7f-4bb8-b1c8-2f3718b094ac">  <br>
 If you find the word "recommended," then the package is installed but not loaded.

<img width="665" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/789f6afa-49f3-47df-8816-1c319fb0421b">  <br>
<img width="667" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4e454fb7-2ec3-4d6d-ad2a-6ba5257ca073">  <br>
You'll also notice a list of packages in the bottom right part of our workspace. This list includes a brief description of each package. 

<img width="658" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1840c2e1-ee7b-4204-b2b8-d69b49c1557e">  <br>
To load "class" and other uninstalled packages, we'll need to use the library function, followed by the name of the package.  <br>
<img width="665" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fc6ce55b-aef0-4435-a7d4-b9f605cb6078">  <br>
Now the "class" package has a check next to it, so it's been successfully loaded for use.  <br>
<img width="586" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/67788edb-da81-4dc5-b041-589863614b69">  <br>
<img width="664" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4c209b5b-c4f7-4113-9f4d-ec200d374b5c">  <br>
If you want to learn even more about your loaded packages, you can click on their names in the "Packages" tab. This opens the "Help" tab and shows topics related to the package you selected.

 You can also use the help function in your programming to call up the "Help" tab. All the pre-installed packages give you tons of useful functions. There's even more packages that'll further expand your programming abilities. 

You can find thousands of R packages just by doing an online search. One of the most commonly used sources of packages is CRAN.  <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/212298c6-ea0c-4674-b8c7-391ec672ceaa">  <br>
CRAN stands for Comprehensive R Archive Network. It's an online archive with R packages' source code, manuals, and documentation. When you start working with R, you'll be able to do your own searches to find packages in CRAN or elsewhere. It's almost always easier to just search with your favorite search engine, though. Packages are a pretty big part of R; they give you most of what you need to complete your programming throughout the data analysis process. Who knows, you might even turn your own code into packages for others to use. 

Up next, we'll keep unpacking R packages. See you soon.

> Question: <br>
<img width="903" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/035efaba-6a15-45c6-ad60-f2b3e5e4bdb2">


## Available R packages (Reading)



















## Welcome to the tidyverse
Welcome back. As we discussed earlier, packages are a big part of what makes R so great. <br>

<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c863ece3-86ba-4fdb-a298-5113d52862ad"> <br>
Packages offer a helpful combination of code, reusable R functions, descriptive documentation, tests for checking operability, and sample data sets. And for lots of data analysts, at the top of the list of useful packages is tidyverse. <br>

<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3f051cf9-992b-439e-bd2e-74b45f16144c"> <br>
 Tidyverse is actually a collection of packages in R with a common design philosophy for data manipulation, exploration, and visualization. <br>

 Using tidyverse can help you work your way through pretty much the entire data analysis process. The packages in tidyverse work together naturally. I started learning about tidyverse when I was working on a survey project. It felt like I was stepping into a more advanced zone of R. I understood the basics, but now I was finding out how the tidyverse improves on the basics. That's when I got even more excited about working in R. I realized that the more I put into learning about the tidyverse, the more I get out of it. On top of that, the community support for tidyverse is strong too. It's one of the reasons why tidyverse is considered a key part of programming for most R users. The principles associated with tidyverse, which you'll learn both here and at your job, have been widely adopted by the R community. You'll find lots of tutorials and examples related to the tidyverse online that show you these principles and how they're applied to data analytics. <br>

Okay, let's install the tidyverse. You can follow along on your own, using your RStudio cloud account. Check out the reading for more details. Earlier, you learned how to find Base R packages using the function install packages. <br>

To install packages like the tidyverse that aren't in Base R, we'll use the install packages function. <br>
<img width="101" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0490f9ae-c641-4e1b-8516-016f76e25208"> <br>
As we discussed earlier, this function calls the tidyverse and other packages from CRAN. Let's talk about why CRAN was created. Since packages not in Base R are mostly made by R users, people need a reliable way to check and validate submitted code. CRAN makes sure any R content open to the public meets the required quality standards. So, if it's sourced through CRAN, you can feel good that the package is authentic and valid. <br>

<img width="110" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a8044146-22e7-4d99-90a0-f1d1f02d4a65"> <br>
Another major source of packages and other R content is GitHub. <br>

Now, we'll get back to installing the tidyverse. <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3042d1d5-2b58-41b4-b99d-8c342c5d255e"> <br>
We'll first type install.packages. Then, between the parentheses, we'll type tidyverse in quotes. The quotes aren't always necessary, but best practice is to use quotes to make sure that we are accurate. <br>
<img width="666" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/724e6a62-8d17-479d-96cc-783fe502d0e4">  <br>
<img width="665" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/66ffac5e-b368-46bc-b68b-9d25ad9b05dc"> <br>
 We'll press Enter and wait for RStudio to install tidyverse. <br>

<img width="636" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/773aa49b-ce6c-481e-b009-6aa85c289c3f"> <br>
When we click on our packages tab, we come across a lot of new packages on the list. That's tidyverse. You might have noticed that none of the packages are checked off. We need to load them first before we can use them. But that's a mighty long list. <br>
<img width="630" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7596f8dc-aa64-4e45-b34f-02699fc8f3c8"> <br>
So, let's just load the package named tidyverse for now, using the library function. <br>
<img width="665" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c3ecd7ea-e9fd-4275-bb14-917ea665bdee"> <br>
The return shows that not only was tidyverse loaded, but eight other packages were too. It also shows a list of conflicts. <br>
<img width="593" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/822e070d-d38f-4a5c-a5ea-3b566f29c4e0"> <br>
 Conflicts happen when packages have functions with the same names as other functions. <br>
Basically, the last package loaded is the one whose functions will be used, so we'll stick with the tidyverse functions. But it's important to note that these messages only appear once. <br>
So, as you get more used to R, you'll be able to figure out if you want to use certain functions over others. <br>
<img width="456" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d144d5e-2ac1-45c5-9a79-74a8f651ff8a"> <br>
The loaded packages are ggplot2, tibble, tidyr, readr, purrr, dplyr, stringr, and forcats. <br>
These packages are the core of the tidyverse because you'll use them in almost every analysis. All of them work together to make your data analysis smooth and efficient. <br>

<img width="483" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/237f45bb-17c0-43a7-9198-e47022d38b9f"> <br>
 With these packages, tidyverse helps you do everything from importing and transforming data to exploring and visualizing it. We'll check out this core of packages soon, and we'll use them even more as we continue working in RStudio. If you're working on your own in R, you can check out some of the other packages too.  <br>
<img width="232" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1e137d43-a86b-4812-863e-2a48962115c0"> <br>
The packages available in tidyverse change a lot, but you can always check for updates by running tidyverse_update() in your console. You can then update the packages in a couple of ways. <br>
<img width="616" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cc81d4ff-5cd7-4f8d-9cd9-e06f2a532a74"> <br>
If you use the update packages function, it'll update all of your packages. That might take a while. <br> 
<img width="600" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/53233afe-f53d-4db1-8ed5-c7fead200f7b"> <br>
So, if you just want to update one package, you can use the install packages function again with the package name as your argument in parentheses. You should update packages regularly to make sure you've got the latest version in your code. <br>

<img width="605" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/956dffd4-480c-491f-96ee-1f77c40c3890"> <br>
Conflict notifications are just one type of message that can show up in the console.  <br>
<img width="624" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1e9e32e1-713a-4dca-b20b-332345a5a4ef"> <br>
You might find warnings and error messages as well. A quick search using the help tab will usually tell you what the message means and what, if anything, you'll need to do to address it. <br>

Coming up, we'll keep moving through the tidyverse. You'll find out more about why tidyverse is such an integral part of R. See you.

> Question: <br>
<img width="859" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/68a257d5-b0d8-43bc-ab19-d870358bb0f3"> <br>
>> Tidyverse is a collection of packages in R with a common design philosophy. The tidyverse packages are especially useful for data manipulation, exploration, and visualization.



## Hands-On Activity: Installing and loading tidyverse (Practice Quiz)






















## Test your knowledge on R packages (Reading)

















# Explore the tidyverse
## More on the tidyverse
Great, you're back. Have you ever taken a tour of a famous landmark or an unfamiliar city? It can be pretty exciting. You get to learn all about the features of the landmark or city. Eventually, you get to know them pretty well, and you can share what you learned with others. Well we're here to take a different kind of tour: a tour of the tidyverse. For this tour, we won't be traveling anywhere special, but we will help you learn about the exciting tidyverse features. And once you know them a little better, you can most definitely share what you learned with others. 

<img width="360" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/41a6b38c-cb07-4eca-93fc-fa137fa51f53"> <br>
For this tour we'll focus on the core packages of tidyverse we discussed earlier: ggplot2, tidyr, readr, dplyr, tibble, purrr, stringr and forcats. We also learned how to install and load them in RStudio. Once they're loaded, you won't need to do anything else with their actual packages. They'll do their thing as you program. So what is their thing? 

<img width="503" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/80580db2-9338-4a34-9ee4-cf1b8ac67b96"> <br>
Well, it depends, but there's four packages that are an essential part of the workflow for data analysts: ggplot2, dplyr, tidyr and readr. You'll most likely use these more often than the others.
 
> <img width="133" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ab203155-f7fa-4a5d-a0dd-f795d72ceb7d"> <br>
Ggplot2 is used for data visualization, specifically plots. <br>
>> <img width="549" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/503a7022-fca2-48ed-b276-6e7380fb4f90"> <br>
With ggplot2, you can create a variety of data viz by applying different visual properties to the data variables. 
>>> <img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/34e51a13-fda5-4679-aeeb-1b51d09c68eb"> <br>
<img width="625" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b18412f1-2b6b-446a-9126-1ca476c89f05"> <br>
 Here's an example of ggplot2 in action. You'll have your own chance to use ggplot2 later. 

> <img width="588" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/efc165c1-f43a-4e83-bfcd-72cf4d66f98b"> <br>
 Tidyr is a package used for data cleaning to make tidy data. We covered tidy or clean data earlier, but as a quick reminder, it's data where every part of a data table or data frame is the right type in the right place. <br>
>> <img width="119" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d638ce89-94d7-435c-bb2d-a05903c69f38"> <br>
Tidyr works with wide and long data to make sure this happens. 

> <img width="285" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2a8bcad2-ce96-4434-aebe-1c882a08028a"> <br>
Next, we have readr, which is used for importing data. The most common function from readr is read_csv. This will import a CSV file into R. A CSV file contains data separated by commas in a table format. <br>
>> <img width="112" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/44fbedb5-de5e-4f35-a042-4fe433c549d1"> <br>
To accurately read a dataset with readr, you combine the function with a column specification. The column specification describes how each column should be converted to the most appropriate data type. It's good to keep in mind this isn't usually necessary because readr will figure it out for you automatically. We'll come across readr functions as we continue to explore R. 

> <img width="564" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9fa2ad14-68b3-4559-ae79-655bb5b3156a"> <br>
 Now on to dplyr. Dplyr offers a consistent set of functions that help you complete some common data manipulation tasks. For example, the select function picks variables based on their names, and the filter function finds cases where certain conditions are true. <br>
>> <img width="102" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/125dc194-63be-415c-bc31-6bd0815c61c1"> <br>
And, yes, dplyr is another package we'll get to later. There's plenty to look forward to, so that's the fab four of the tidyverse. They'll all make your programming in R more straightforward and efficient. 

<img width="430" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ce822365-12f9-468e-8bc0-e5835b39dd08"> <br>
The other four packages are definitely useful, too, but you might not use them as often. <br>
> <img width="102" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b7dd6a29-6688-4bde-8479-41026951f311"> <br>
Tibble works with data frames. 

> <img width="104" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bebeb97e-1c95-4175-842d-898364e995b4"> <br>
Purrr works with functions and vectors helping make your code easier to write and more expressive. 

> <img width="110" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/001d7ad1-7b1e-458e-ad08-5a644b996d7a"> <br>
Stringr includes functions that make it easier to work with strings.

> <img width="115" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7916bd54-9901-462f-b774-b1427ee9b8da"> <br>
Forcats provides tools that solve common problems with factors. 

<img width="559" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/af71a373-58a4-429d-9d14-52d12221d829"> <br>
As a quick reminder, factors store categorical data in R where the data values are limited and usually based on a finite group like country or year. Using the tidyverse and its packages will help you fine-tune your analysis. 

> <img width="566" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e05bbe32-d2e0-4295-a777-9ceea841a3fb"> <br>
>> And besides tidyverse, you also learned the fundamentals of R from variables to vectors and more.

>> You explored the different operators in R and saw how they can help you complete calculations. 

>> You had the chance to check out pipes and how they can make your programming more efficient. 

>> And you unpacked packages to find out how they're a big part of what you can do in R.

We've covered a lot of ground in just a few videos, so this might be a good time for you to do a little review. You can rewatch videos and revisit any other resources that can help you get an even better grasp of all the terms, concepts and processes that are part of R. Looking ahead, you'll start working with data in R including a more thorough exploration of how tidyverse impacts your process. You'll see tibble, readr and other tidyverse packages in action. And you'll find out how to clean and organize your data in R. All this and more coming up. I'll see you soon.

> Question: <br> 
<img width="872" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9784d199-4af9-402b-92d0-0f772ce5f3c6"> <br>
>> The ggplot2 package is used for data visualization, specifically plots. You can use ggplot2 to create a lot of different visualizations by applying different properties to the data variables.

> Question2: <br>
<img width="587" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7bb07bbe-ad98-4bc7-a769-14e2d8d4392a"> <br>
>> The read_csv() function is a part of the readr package. It imports a .CSV file for use in R.



## Working with pipes
Hi again. Earlier, we introduced something called pipes. A pipe is a tool in R that helps make your code more efficient and easier to read and understand. In this video, we'll explore pipes in more detail. 

<img width="552" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a1e5445e-fb82-4ccc-89ac-753ef0418df2"> <br>
As a quick reminder, pipes express a sequence of multiple operations. In other words, it takes the output of one statement and makes it the input of the next statement. So, instead of typing out functions contained inside other actions, you could use the pipe operator to do the same work. In programming, we describe this as nested. <br>
<img width="559" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7529fa45-bacd-468a-b9e9-d6bc0ce0a17d"> <br>
Nested describes code that performs a particular function and is contained within code that performs a broader function. 

You can think of a pipe as a way to code the phrase and then say. <br>
 You've got sales data, and you need to find the mean or average. <br>
<img width="483" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f326fde5-5a24-443d-af25-9ccb61dbe0aa"> <br>
You can create a pipe by calling up the data, then grouping the data, and then summarizing the group data using a mean function. 

Let's check out an example. First, we'll open our studio. <br>
<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/09571152-9bb6-421b-924c-284df53d1ec7">  <br>
<img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0ab450f8-caa0-49a8-a289-e790524a3ad4"> <br>
Then we'll start a new script so we can save our work. We'll save it as "Tooth Growth Exploration." We'll use the Tooth Growth data set, which is already installed in R. This data set contains data about the effect of vitamin C on the growth of teeth in guinea pigs. It's a well-known data set that'll help us learn about how pipes work. 

<img width="630" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9ea6e07b-cddc-4fbd-98b2-20eb3c1bb240"> <br>
To load any data set already installed, we use the data function. We then add the name of the data set, "ToothGrowth." Now that the data is loaded, we can check it out with the view function. Notice that View begins with the capital V. It's a good reminder that functions and variables case-sensitive in R. 

> <img width="875" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/648af7ca-6a0d-4403-800b-861bd450e6e1"> <br>
<img width="911" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/431aa6db-34aa-422a-96fa-5a6708727a28">


In a script, we use the Run button to run our code. <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ef39fc37-6e21-4381-b8f0-4935a8a2e39c"> <br>
<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/13f4c95d-459d-4bcd-9324-9232c74ad98b"> <br>
 The return usually shows up in the console, but with view, a new tab appears in the script showing the contents of the data set.

<br>

**Now, let's say we need to filter and sort this data to organize it for analysis.** Without pipes, we could do this either by nesting commands (we'll look more into data frames soon). Let's start by filtering the data set. <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2e13f240-5cf3-4d11-8f6f-4a951fa5fbfd"> <br>
<img width="630" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/edc799dd-8bf8-4b70-aa77-a0b2723dd980"> <br>
Note that we'll want to first install and load the correct filter function, which comes as part of a package. Installing a package may take a few moments. <br>
<img width="630" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/aee003f2-8abf-49f8-ae59-7db8b298d250"> <br>
This function comes as part of the dplyr package. 

<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a77f82fb-c8aa-40f5-a2e0-59b0ddbe4878"> <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/abcdc924-3177-4350-a4c2-a1cc049e02bf"> <br>
We'll assign a name to the new data set and then apply the filter function.  <br>
<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4a71da52-cc20-4cc6-9d8c-b73911b9c10c"> <br>
 This filters the data so that we only see rows where the dose of vitamin C is exactly 0.5. <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5730ce3b-cfb2-4b4e-a9f2-965d6830f13c"> <br>
This includes both types of vitamin C used in the study: orange juice or OJ in our data set, or  OJ and ascorbic acid or VC.

<br>

** Next, we'll sort it with the arrange function.** <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/98e855fc-3afb-410e-931e-81f8b7ad2470"> <br>
 We'll include the name of the filtered data set followed by the column name we want to sort by — in this case, "len" stands for "length of tooth". <br>
<img width="630" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cee01960-8d2e-4a24-8e21-15cad2ab2e48"> <br>
When we run this, the return appears in the console. The data is arranged in ascending order by length. The return only shows rows where the dose amount is 0.5, so the data has been filtered and sorted based on our code. <br>

<br>

**Let's try another way to get the same return. **
<img width="529" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9af7076d-f37e-48f6-b8a6-2bfdcbcc30e5"> We'll use a nested function, which is a function that is completely contained within another function. <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d13205d-ed20-422d-ada6-80e00b2033bf"> <br>
Here's the nested function for filtering and sorting this data set. Notice that the filter function from our previous code is the nested function. With nested functions, we read from the inside out. The code filters the data first, then it arranges or sorts it. Now, let's run this. <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5b439c32-7b4d-48f0-adcd-3a4ca7a1592c"> <br>
We tweaked the code, but we get the same result.

<br>

**Now we'll use a pipe.** <br>
<img width="103" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3dd5c3a8-8fbe-4a74-a737-d6fa2948fcff"> <br>
As a quick reminder, the operator used to call out a pipe is a percentage sign followed by a greater than sign and another percentage.  <br>
<img width="583" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ca786c6c-b1fc-4610-8e76-e78f90e2b73b"> <br>
You can also use keyboard shortcuts to insert pipe operators (Control + Shift + M for PCs and Chromebooks, and Command + Shift + M for Macs).  <br>
<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/11277fab-3f98-48cf-b87f-584d27eb1b3b"> <br>
 We'll start this pipe by assigning it to a variable. Then we'll type the name of the data set we're pulling data from, "ToothGrowth." We'll use our keyboard shortcut to add the pipe operator after that. 

<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/070a55f0-7074-4c26-9454-651aadf8268b"> <br>
Now we can press Enter to go to the next line. Our studio automatically indents the next line, recognizing that it's part of the pipe. Next, we'll filter the data. We don't have to call out the data set inside parentheses like we did in the earlier example because we started our pipe with it. The pipe automatically applies the data set to each step.

<img width="632" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/aec96e45-bd77-489f-a08f-8143048da16c"> <br>
<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c4224cc4-63ee-455b-9de1-136ab59e7372"> <br>
All right, let's finish up our cpipe on a new line with the arrange function and sort the data. Since this is our last line of code, we don't need a pipe operator. Finally, click run and presto, we get the same return as our other methods. 

<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/162030c1-7579-41cc-8566-e258a79b2716"> <br>
<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c0d32c2b-e0d3-4da2-9fda-3174fadefa74"> <br>
Our pipe is set up to call the data set, filter the data set, and then sort the data set.  <br>
<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/abb84dbf-87b3-4f94-8919-f9cac4f1fba4"> <br>
All three methods work, but you can see how pipes help make your programming more efficient and less cluttered. This means fewer chances for mistakes and better readability for anyone looking at your code. And because of the structure of a pipe, we can easily add to or change the code without having to start over. 

<br>

So, let's do that. Building on our example, let's say we also wanted to compute the average tooth length for each of the two supplements used in the study: orange juice (OJ) and ascorbic acid (VC). <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d0a9474-8005-419e-94e5-e78f3833ef2e"> <br>
We'll replace the arrange function with the group_by function. This will group our results by the two supplements, so we type them in the parentheses and add a pipe (or adding a pipe this time because we have another line of code to add). <br>
<img width="630" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dbd880cd-199d-4e6e-a997-2cd167698985"> <br>
So, we group by and then we summarize our argument, which comes after the function.  <br>
<img width="630" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6892b205-e79c-4807-8a88-53c72f199f38"> <br>
Summarize looks pretty complex, but it basically tells R what to do with missing values and to make sure the data is grouped the right way when we add the summarize function.  <br>
<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/275ff1b4-9e9d-49b3-85f7-a0d1953cdb5d"> <br>
Now we'll run our new pipe and get the average length of tooth when the dose is equal to 0.5 for each of our supplements.  <br>
<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b2850730-64fe-4bdb-964a-d1ac669b3171"> <br>
 Nice! 

<br>

Now, there are a couple of things to remember when using pipes. <br>
> <img width="603" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/10974a77-d3ff-4b27-950a-910f4bce048a"> <br>
>> First, it's important to add the pipe operator at the end of each line of the pipe operation except the last one. 

>> Another good rule of thumb is to check your code after you've programmed your pipe. Remember, our studio automatically indents lines of code that are part of a pipe. If a line in your code isn't indented, it probably hasn't been added to the pipe. That could lead to an error statement. 

>> Then you can revisit the pipe operation to check for parts of your code to fix. With the other methods we showed you, it'd be more of a challenge to find the messy parts. Another reason to use pipes when you can: pipes or piping and the functions that are part of the piping process are building blocks for putting together analyses in R. 

> Question: <br> 
<img width="879" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/42ade295-4e29-48fa-853d-9c704e6177cf"> <br>
>> A nested function is a function contained within code that performs a broader function. The nested function performs its own specific function within the code.

> Question2: <br>
<img width="810" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/00c55b3d-7c86-4eb4-aaea-67d7e20a36a4"> <br>
>> The pipe operator is %>%. You can use it in R programming to call out a pipe to express a sequence of multiple operations.

In upcoming videos, you'll learn how you can use these building blocks to clean, transform and analyze your data. For now, feel free to take your time reviewing and maybe even practicing with the functions, operations, and other elements in R and R Studio that we've already covered.



## R resources for more help (Reading)
























## Connor: Coding tips 
Hi, I'm Connor and I'm a Marketing Analytics Manager at Google Cloud. I was running into barriers of not being able to do certain analysis because it was too time-consuming with my limited technical knowledge. So I started to teach myself things like SQL to help me access data through the current company's database that I had so that I could manipulate that data to better understand it. I can tell you at first it is an incredibly frustrating thing to move through because it takes a lot of time and effort to do something that seems very simple or something that would be very easy to do in spreadsheets, but may be very difficult to do at first as you're learning how to code. But also one of the most fulfilling things that I've ever done because once you're able to understand something, it opens up an entire new realm. 

<img width="523" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c4ed73d0-5eee-43ac-ac4c-92d628a40645"> <br>
 Learning coding was revolutionary for my job. <br>
I remember when I first started as an analyst, all of the data that I used was in spreadsheets and I had to run analysis and create formulas to manipulate the data, understand the data, and even analyze the data. Now, when we started to get more and more data, the formulas that I would have run would take hours, and I remember at one point I spent a few hours creating a formula and then executed it, and it took over ten hours to run. So I left my computer open and let it run throughout the night, woke up and it was still running. Fast forward, a year later, after I'd learned SQL and Python, I was able to run the same type of analysis in milliseconds. So really understanding what it is that you're trying to do. Coding helps you manipulate and analyze data at a rate that previously or without a coding knowledge would be very difficult to do. 

<img width="504" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2ba7712b-ec49-4c3c-bb31-bf7fac5430e6"> <br>
 An important aspect of any type of script, or when you are coding is to structure it for overall readability. <br>
More often than not, you're going to be working on a team. Now it's important that when you're writing a script, that you understand how it works, but also that somebody else who you work with can also come and understand what it is that you are trying to do within that script. Now, it's very important that it not only works and is efficient, but it is also not too verbose, meaning that it is not overly complex. So an important aspect of readability is if you are looking through your code and you realize that I've written the same thing multiple times, or I'm using the same logic or algorithm multiple times, that is a point in time where you can really consolidate your code and make it a lot more concise, which vastly helps with readability, vastly helps anybody who comes and is trying to read your code, and that includes you two weeks from now. Because I can promise you when you start coding, you will realize that what makes sense to you right now may not make sense to you three weeks from now. 

<img width="501" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/aab9ead2-8faf-4b1e-8e45-7a444b9776e4"> <br>
An important aspect for readability and overall understanding of your code is using comments. Comments are a way to write something out in a standardized language like English, and a way that somebody can understand it, but the computer doesn't pick up as actual code. So for explaining every line that you write or explaining an entire section of your code in a comment allows somebody to walk themselves through your code and read exactly what it is that you are trying to accomplish with the code that you've written. Now without comments, you are leaving it up to the person to really follow your code and understand it themselves, which may not be an easy task for somebody because they may have a different way of coding, the same thing that you are doing. Documenting your work is an important aspect. 

<img width="533" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a7a931ee-9b6f-4798-a3c7-193a0f13529e"> <br>
Documentation will explain in depth exactly what your code is doing, why it was built, what is the purpose for it, and any limitations. 

<img width="481" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e9c3c23d-bf8b-4fee-99f9-f15aa56fcadb"> <br>
The last one is a rather difficult concept to understand as you are first diving into learning a coding language, and that is building it for scalability as well as making it dynamic. <br>
Now when I say building something for scalability, what I mean is, if you are building a specific script of code to solve a task that you're running now, what you want to be sure of and answer is, will this code, or could this code be used in the future for something else? Now if it is, it's important that you make your code available to be scalable. That means that it is efficiently run so that if the size of the data that it is running any manipulations on increases, it doesn't bog down your code too much and that it can handle large data loads as well as small. Another aspect to that is making your code dynamic. What that means is not hard-coding any values within your code that don't change when they need to. So these are just a few of the best practices and as you continue down your path as a data analyst, you'll pick up many, many more. There's always more to learn, there's always more to understand, but this should help you in beginning down your path to understanding coding.







# Module 2 challenge






























***



[ Course 7 Module 2 Glossary ]()