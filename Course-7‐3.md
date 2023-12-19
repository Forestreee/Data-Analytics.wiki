# Google Data Analytics Professional
# [Data Analysis with R Programming]

# WEEK3 - [Working with data in R](https://www.coursera.org/learn/data-analysis-r/home/module/3)
The R programming language was designed to work with data at all stages of the data analysis process. In this part of the course, you’ll examine how R can help you structure, organize, and clean your data using functions and other processes. You’ll learn about data frames and how to work with them in R. You’ll also revisit the issue of data bias and how R can help.
## Learning Objectives
* Discuss how R functions may be used to address issues of bias and relationship between data variables
* Describe R functions that may be used to clean and organize data
* Describe functions used to work with data frames including read_csv(), data(), and datapasta()
* Discuss the difference between tibbles and tribbles
* Compare and contrast data cleaning with different tools
* Create and work with data in R

# Explore data and R
## Data in R
Hey, it's great to have you back. Now that we've been introduced to R and programmed with it, let's learn about even more ways you can use R during our analysis process. We'll start by learning more about data frames and how to use them, and then explore how to work with our data in different ways using tidyverse packages. After that, we'll cover how to check for bias in R. R's community has really helped me grow as a data analyst, especially when it comes to processes like data cleaning. R helps me clean more efficiently and I can turn to a community of folks to learn how they have cleaned similar data. Sharing knowledge of R and being able to code review has improved my work a ton. I'm so excited to show you new ways to work with R and get more out of your data. Earlier, I mentioned that learning R was going to be fun. Here's where we get to take what we've learned so far and put it in action. When you're ready, you can get started in the next video. See you soon.



## R data frames
Hey, welcome back. Before we can start cleaning and organizing our data or even check it for bias, we need to get our data into a usable format. This is where data frames come in. You might remember we talked a little bit about data frames before. 

In this video, we'll learn more about what data frames are and how you can use them. 

Let's get started. 

First, let's talk about what a data frame is. <br>
<img width="276" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/aad9c63b-299a-43b8-a6c5-855212ecd3c0"> <br>
A data frame is a collection of columns. It's a lot like a spreadsheet or a SQL table. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5765f77c-3715-45a6-b564-296a433d4dfd"> <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/240774e8-93e2-4697-8de5-fcaec8208b81"> <br>
Here's an example of a data frame in R. It's a lot like other tables we've worked with throughout this program. There's column names and rows and cells with data. The columns contain one variable, and the rows have a set of values that match each column. We use data frames for a lot of the same reasons as tables too. They help summarize data and put it into a format that's easy to read and use. There's some things to know about data frames before working with them. We'll learn more about data frames throughout this program, but this is a great starting point. First, columns should be named. Using empty column names can create problems with your results later on. <br>
> Let's think back to our example. <br>
<img width="530" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f98b1c61-0690-4c7e-93ad-ad6cf0f9a9d2"> <br>
>> Each of the columns are named based on the variable they represent. There's carat, cut, color, clarity, depth. All of these columns represent data about the diamonds. 

>> Next, it's important to know that the data stored in your data frame can be many different types, like numeric, factor, or character. Often data frames contain dates, time stamps and logical vectors. 

>> Finally, each column should contain the same number of data items, even if some of those data items are missing. Data frames are foundational.

<br>

Now let's talk about tibbles. <br>
<img width="202" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d3eb178-cb93-43b8-a142-8e5b7a78ea93"> <br>
In the tidyverse, tibbles are like streamlined data frames. They make working with data easier, but they're a little different from standard data frames.  <br>
> <img width="407" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/651a735f-ee59-4611-a754-a937b1565b96"> <br>
>> First, tibbles never change the data types of the inputs. They won't change your strings to factors or anything else. You can make more changes to base data frames, but tibbles are easier to use. This saves time because you won't have to do as much cleaning or changing data types in tibbles. 

>> Tibbles also never change the names of your variables, 

>> and they never create row names.

>> Finally, tibbles make printing in R easier. They won't accidentally overload your console because they're automatically set to pull up only the first 10 rows and as many columns as fit on screen. Super useful when you're working with large sets of data. Data frames and tibbles are the building blocks for analysis in R so having set standards for how they're built and dealt with is pretty important. If we all have the same understanding of what a data frame is, we can communicate more effectively. It's like we're all speaking the same language. It's also just a lot more practical. We need to be able to do things like define columns and review code easily in R. These characteristics make it easier to share your data and reproduce your analysis.

Consistent data structures like data frames make it easier to operate on an entire dataset. Tidy data refers to the principles that make data structures meaningful and easy to understand. <br>
<img width="477" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b6e693cc-fa2f-46bc-a61c-11346fb6940e"> <br>
It's a way of standardizing the organization of data within R. <br>
> These standards are pretty straightforward. <br>
<img width="373" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f6542d38-c64e-4642-824f-0ca6a759a4ce"> <br>
>>  Variables are organized into columns. 

>> Observations are organized into rows 

>> and each value must have its own cell. 

Now that you know a little more about data frames, let's start using them. 

Coming up, I'll teach you how to create data frames, add data to them and expand them. Bye for now.

> Question: <br>
<img width="572" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/be9762a3-5144-4760-93a6-d20a585b42f3"> <br>
>> A data frame is a collection of columns. It is similar to a table in spreadsheets or SQL. 

> Question2: <br>
<img width="768" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/96295771-6955-4afa-9c80-2513d4583fd7">
>> Standards of tidy data: Variables are organized into columns, observations are organized into rows, and each value must have its own cell.



## Working with data frames
Hey there. Earlier, we learned about data frames and their key characteristics. Now we'll actually start working with them. As a data analyst a lot of your work will depend on data frames. If you don't create a data frame, your ability to work with your data will be limited. Think about spreadsheets. That basic structure of columns and rows carries over to R. Data frames are basically the data analyst's default way to interact with data. That's why knowing how to create and work with data frames is so important. So let's check out an example. Here we'll use R's built-in data frames. One of the great things about R and R packages is that there's a lot of interesting, easy-to- access datasets built in. These datasets that you practice some of the tools we've been learning.

<img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3645ff78-b355-4b34-a48f-4690665abc7c"> <br> 
Let's open RStudio and get started.

<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/221ac703-94c8-44f3-9139-b28a19793313"> <br> 
We'll use a preloaded dataset with information about diamonds. This data set is part of the ggplot2 package in the tidyverse. So make sure you first load ggplot2. We'll learn how to load our own datasets later too. But diamonds is a good dataset to practice with.

<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0db853a3-aa14-479d-abfc-dcc51e5cff2c"> <br> 
We can load this data now by using data open and closed parentheses. You might notice that when we start to type diamonds, RStudio gives us the option to select it from its drop-down menu. That's because this dataset already exists in our library. Okay, now let's add this data frame to our data viewer.

<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1d6e8c46-220f-4a24-99d6-0ca7d680ca96"> <br> 
There's ten columns and 100 rows in this data frame, but we might not want to see all of it. <br> 
>> **Correction**: if you look closely at the bottom of the diamonds data set, you will see there are actually 53,940 entries (or observation rows) in total and not 100. <br> 
In order to get a much shorter and simpler overview of the data observations, we will use the **head()** function introduced next.

<img width="86" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/512ca1db-69b0-45aa-b88a-be64a126def0"> <br> 
We can use the head function to give us just the first six rows. <br> 
<img width="625" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d90897e0-2068-4f99-b394-6559434def7a"> <br> 
This is a nice preview of the entire dataset. Accidentally printing the full data frame to the console can be annoying and can take a long time to compute. You can avoid printing the full data frame by using functions like head to get a quick preview. 

<img width="136" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9c3dab96-8a00-444a-b46e-ef2f3add6ca2"> <br> 
We can also get the structure of the data frame using functions like str() and colnames(). These are just two functions you can use to check out your data. 

<img width="122" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/68998fc5-9b53-4761-905c-ca6a6cbc5029"> <br> 
We'll explore other functions like glimpse later on. 

> <img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bbf9f497-44b3-4e7e-a68a-e76b8df8f7ca"> <br> 
For example, we could use the structure function to highlight the structure of this data frame. This gives us some high-level info like the column names and the type of data contained in those columns. 

> <img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/49524155-550e-4102-984a-f9a98c5941d7"> <br> 
But if we just want to know the column names we can use colnames instead. Here we have carat, cut, color, clarity, depth, all of the columns included in this data set. 

<img width="116" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/07e99ec5-7f05-4d32-a662-3b52d0780eb2"> <br> 
We can also use the mutate function to make changes to our data frame. <br> 
>> The mutate function is part of the dplyr package which is in the tidyverse. <br> 
<img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/230c6df1-68b0-4cbf-b367-9a50abdea8c0"> <br> 
So you'll need to load the tidyverse library before you test out mutate. 

> <img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1aa68bb9-4e62-4d95-b62e-9a7c4e778e5f"> <br> 
Let's add a new column first. All we have to do is input mutate and then tell R we want to add a new column to the diamonds data frame. We'll first call mutate followed by the name of the data frame we want to change. Then we'll add a column and the name of the new column we want to create. Then we want to calculate this new column. In this case, to make it easier to read the carat column we'll multiply it by 100 to create a new column carat_2.

> <img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e3767fef-965e-4387-93ae-731624bffaf2"> <br> 
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a1c6da04-aa41-41a7-b678-358fe6414e47"> <br> 
 And when we run this, presto, our data frame has a new column. 

> <img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e2ce488b-a70c-4bdf-9e0e-8e8f6f66dd47"> <br> 
You won't lose any columns when you create the new one. The rest of the data frame will still be the same. 

Data frames are usually the starting point for analyzing data in R. So it's important to understand the characteristics of data frames and how to create them. Great job, and I'll see you next time.

> Question: <br>
<img width="883" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c5149d6e-0f20-4d57-8bae-469ac2ad46f8"> <br> 
>> The head() function provides a preview of the first six rows of a data frame. This is useful if you want to quickly check out the data, but don’t want to print the entire data frame. 



## Hands-On Activity: Create your own data frame (Practice Quiz)























## More about tibbles (Reading)

































## Data-import basics (Reading)





















## Hands-On Activity: Importing and working with data (Reading)





























## Data in R versus SQL (Discussion Prompt)

















## Test your knowledge on R data frames (Practice Quiz)













# Cleaning data
## Cleaning up with the basics
Hi again. Now that we've got a little more experience with the data frames, we can start doing some interesting things like clean, standardize, manipulate, and visualize data. We'll go through some common tasks that you'll perform as a data analyst. But we're just scratching the surface of what you might want to do in R. We'll start with the basics and learn how to clean up our columns. There will be a reading with a handy list you can refer to afterwards too. 

<img width="101" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/92cc5757-c945-45c7-b954-b44696f558ae"> <br>
Let's install the Here, Skimr and Janitor packages now. We'll go ahead and open our console. 

First, we'll add the Here package. <br>
<img width="625" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eadd9d99-2f95-43d3-a36a-97fe0e8e89c8"> <br>
This package makes referencing files easier. To install it, we'll just write install.packages. Then in the parentheses, we'll put Here and RStudio will install it. After we install it, we'll also need to load it using library. 

 Next, we'll install Skimr and Janitor. <br>
As a quick reminder, these packages simplify data cleaning tasks. They're both really useful and do slightly different things. <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fab2726b-af7c-417d-9d30-a298100e0256"> <br>
 The Skimr package makes summarizing data really easy and let's you skim through it more quickly. We'll install it now.

The Janitor package has functions for cleaning data. <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/82278003-0ac3-4884-b889-64ab65ad2a3d"> <br>
After it's done installing, we'll still need to load it. 

<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ade8a82d-10f1-4dd3-89ab-08917a6cc206"> <br>
Finally, we want to make sure the dplyr package is loaded since we are going to be using some of its features. There, now we've got all the packages we need for basic data cleaning.

 Now, let's load some data in. 

Later, when you're practicing with your own data, you can use read to grab a file. 
<img width="136" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3e5df2ed-7afc-45ff-af59-cdc8b6d0cb9b"> <br>
For example, if you had a CSV you wanted to load, you could write, read underscore CSV, and input the file name in the parentheses. This is where the Here package comes in handy. Be sure to install and load the Here package before trying to save CSV files. 

<br>

For now, we'll load a really fun package to practice with, the palmer penguin package.
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d7ceb65a-9c93-4fe6-9f65-d334aa6d3c83"> <br>
This is a dataset we've used before, but just as a quick reminder, the palmer penguin data has lots of information about three penguin species in the Palmer Archipelago, including size measurements, clutch sizes, and blood isotope ratios. Who doesn't love penguins? 

<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f23fb841-86fa-4a5a-9568-1287ff15fe86"> <br>
First, we'll install the package. We'll type install.packages and input palmerpenguins. Then remember to load it by using the library function. 

Now that we've got this data loaded into our library, we can try some cleaning functions on our columns. <br> 
<img width="212" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4d995388-2b9a-4480-9035-b0ddf1cfa89e"> <br>
There's a few different functions that we can use to get summaries of our data frame. Skim without charts, glimpse, head, and select. 

> The skim without charts function gives us a pretty comprehensive summary of a dataset. Let's try it out. 
<img width="595" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/66871106-a4b7-41eb-b652-df8e9df9161c"> <br>
<img width="622" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0440c524-7b63-4c91-9a97-ba1d9ab62962"> <br>
When we run this, we get a lot of info back. First, it gives us a summary with the name of the dataset and the number of rows and columns. It also gives us the column types and a summary of the different data types contained in the data frame.

> Or we could use Glimpse to get a really quick idea of what's in this dataset. <br>
<img width="625" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d05289e2-e4c2-445a-933f-c7fd2d501dbe"> <br>
When we run this command, it'll show us a summary of the data. There's 344 rows and eight columns. We have species, island, measurements for bills, which are basically beaks and flippers, the penguins' body mass in grams, the sex, and finally, the year the data was recorded. 

> We can also use Head to get a preview of the column names and the first few rows of this data set. 
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cb27c18d-b876-44f5-9ee0-3e80655a1696"> <br>
 Having the column names summarized like this will make it easier to clean them up. We can use select to specify certain columns or to exclude columns we don't need right now. 

> Let's say we only need to check the species column. We can input penguins, then a pipe to indicate we'll add another command, and our select. <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7cd68f8e-2ab6-4a61-bae3-0b145b3ed339"> <br>
We'll jump back into an R script because it will be easier to see. <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7905bd77-c3e6-4096-9446-73beee467981"> <br>
Now we have just the species column, <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/20e2096d-0e63-4390-85d9-5104bfb9f202"> <br>
or maybe we want everything except the species column. We'll put minus species instead of species, 
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4b83193a-b907-4c16-98ef-384fc11e5015"> <br>
and now we have every column but species. 

The select statement is useful for pulling just a subset of variables from a large dataset. This lets you focus on specific groups of variables. There's a lot of other select functions that build on this that we'll cover later on.

<br>

Now that we know our column names, we've got a better idea of what we might want to change. <br>
> <img width="117" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c9e71548-3a9f-48ac-8519-5d16f6f19f5f"> <br>
The rename function makes it easy to change column names. <br>
<img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/051d3441-bc10-4e00-839c-e0f9f146e966"> <br>
Starting with the penguin data, we'll type rename and change the name of our island column to island underscore new. <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b5fcf8f5-d77f-47f6-ad89-1a613d3e1dc1"> <br>
Now, looking at our column names, we can see the column name has changed. 

<br>

> Or let's say we want to change our columns so that they're spelled and formatted correctly. In spreadsheet programs, as long as our column names are meaningful, they're fine. But since we have to type the column names over and over in R, we need them to be consistent. <br>
<img width="171" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/50656600-4d0c-4136-8000-cd1ea8507db0"> <br>
Similar to the rename function, the rename_with() function can change column names to be more consistent. 
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9a853086-14b8-4de6-918b-8d5dbf3d1d88"> <br>
For example, maybe we want all of our column names to be in uppercase. We can use the rename_with() function to do that. <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0b37d5d8-d371-40a9-a38b-db900434a4d8"> <br>
This will automatically make our column names uppercase. <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8c04fdcd-919c-480c-bb0e-c6025c4185fd"> <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c4439300-9631-4363-98a6-b7a93ffbe544"> <br>
But since variable names are usually lowercase, we'll use the "To lower" option to change it back.

<br>

> <img width="176" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9953fd0a-296d-4cd4-9777-d57e3fb4b877"> <br>
The clean names function in the Janitor package will automatically make sure that the column names are unique and consistent. <br>
<img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/666f7700-42bb-4aff-a60c-64e13956b596"> <br>
Let's try the clean names function on our penguins data. <br>
<img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8ec0b20e-a00b-4252-b4b3-7fdceb4a9abe"> <br>
This ensures that there's only characters, numbers, and underscores in the names.

 Now you know some functions for cleaning columns in your datasets. 

Try practicing them on your own with the palmer penguins data. Once you're comfortable with these functions, we'll learn even more about data cleaning in R. See you soon.


> Question: <br>
<img width="911" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5c8f48f5-77c9-49c1-bd05-a745bb87c24e"> <br>
>> The skim_without_charts() and glimpse() functions both return a summary of the data frame, including the number of columns and rows. glimpse() 

> Question2: <br>
<img width="635" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9df297a1-15be-4277-b10d-786acab59105">
>> The rename_with() function can be used to reformat column names to be upper or lower case.



## File-naming conventions (Reading)














## More on R operators (Reading)
















## Organize your data
Hey, great to have you back. We've learned how to create data frames and perform some basic cleaning functions. Now it's time to start getting organized in R. Coming up I'll teach you some functions that will help you organize and filter your data. These functions look a little different in R than in the other tools we've used so far. But the reason we use them is still the same. If we don't organize our data we can't turn information into knowledge. Organizing our data and comparing different metrics from that data helps us find new insights. In other words it makes our data useful. 

<img width="142" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5803fd60-1dbe-42f7-bfd5-bebb22a56537"> <br>
To help us do this, we'll use the arrange, group by and filter functions. Let's start by sorting our data. 

We'll keep working with the palmer penguins data from earlier. In case you don't remember, refer to the link below. <br>
> If you haven't already installed the palmerpenguins package in RStudio, refer to the 
[palmerpenguins package installation instructions](https://allisonhorst.github.io/palmerpenguins/).

<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/88c17a9a-250a-4590-bcf3-750f0430c0aa"> <br>
 We'll also need to load the right packages. All the packages we'll need are part of the core tidyverse. So let's load the core tidyverse now.  <br>
<img width="626" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8f85f816-29e3-41fc-b269-94eb87e6429d"> <br>
We can use the arrange function to choose which variable we want to sort by, for example let's say we want to sort our penguin data by bill length. We'll type in a range and our column name. And when we execute this command it will return a tibble with data sorted by bill lengths. It's currently in ascending order. <br>
<img width="629" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b4c5566f-8604-47b1-a2ec-45a0cb76b384"> <br>
If we want to sort it in descending order we just add a minus sign before the column name. And now, the longest penguin bill is first. <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d0559369-8907-4b79-a7e6-019ff76fe491"> <br>
Now it's important to remember this data is just in our console, to save this as a data frame will start by naming it. Then we'll input the function we used to arrange the previous version of the penguins data. <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5d825983-31ac-4758-b914-a2db53b9445b"> <br>
When we execute this it'll save a new data frame and we can use view penguins2 to add it to our data. This lets you save cleaned data without losing information from the original dataset.

<br>

> You can also sort by data using the group by function. Group by is usually combined with other functions. 
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4eb4aecd-b46b-45c2-9e4b-90e719c65ff2"> <br>
>> For example, we might want to group by a certain column and then perform an operation on those groups. With our penguin data, we can group by island and then use the summarize function to get the mean bill length. We checked out the summarize function when we introduced piping. Basically the summarize function lets us get high-level information about our penguin data. So let's build our group by statement first.

>> We're not interested in NA values so we can leave those out using the drop underscore NA argument. This addresses any missing values in our dataset. It's important to be careful when using drop_na. It's useful doing a group-level summary statistic like this but it will remove rows from the data. 

>> Now let's use summarize. We'll title the summary column mean bill length millimeters. And then we'll build the mean statement.

>> And when we run this we get a data frame with the three islands and the mean bill length of the penguins living there. 

>> <img width="625" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ed58d53f-f1e3-4435-9a8a-a72eb0c1a283"> <br>
We can get other summaries too, for example, if we want to know the maximum bill length, we can write a similar function and replace mean with max. And now we know that the penguin with the longest bill lived on Biscoe island. 

>> Both group by and summarize can perform multiple tasks. For example, we could group by island and species and then summarize to calculate both the mean and max.  <br>
<img width="627" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4e22df8c-9b48-4037-8215-cf6cf05738b9"> <br>
To do that, we can write a similar command. We'll put species and island in our group by and drop any missing values. And then we can add a summarize statement with a max and mean calculation. And when we run this, we have both groupings and the max and mean. Thanks to piping we can combine all of these cleaning and transforming tasks into one code chunk.

>> <br>
```
data %>%
  group_by(category_column) %>%
  summarize(mean_value = mean(numeric_column), max_value = max(numeric_column))
```
>> <br>

<br>

 Finally we can filter results using the filter function. Let's say we only want data on Adelie penguins. We'll start with the dataset we're using and then add the filter. <br>
<img width="628" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e04cbc99-5c47-4cc7-868d-b02d755d50a4"> <br>
You might notice that we're using two equal signs here; that's on purpose. The double equal sign means exactly equal to in R. And now we have a data frame that only contains data on Adelie penguins. This lets us narrow down our analysis if we need to.

<br>

 Being able to clean and organized data is a key step in the data analysis process and knowing the right tool for the job is an important skill for a data analyst. R makes wrangling data easier and gives you a lot of functionality across the different stages of the data analysis process. Now that we've cleaned our data, we can get ready to transform it. 

Coming up, we'll learn how to use the separate, unite and mutate functions and how to use them to transform our data in R. See you next time.





















# Take a closer look at the data
































# Module 3 challenge 


























***



[ Course 7 Module 3 Glossary ]()