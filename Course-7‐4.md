# Google Data Analytics Professional
# [Data Analysis with R Programming]

# WEEK - [More about visualizations, aesthetics, and annotations](https://www.coursera.org/learn/data-analysis-r/home/module/4)
R is a tool well-suited for creating detailed visualizations. In this part of the course, you’ll learn how to use R to generate and troubleshoot visualizations. You’ll also explore the features of R and RStudio that will help you with the aesthetics of your visualizations and for annotating and saving them.
## Learning Objectives
* Identify the aesthetics features available in R with reference to size, shape, color, and plots
* Explain some common problems associated with visualizations in R
* Use of ggplot() to generate basic visualizations
* Describe the options for generating visualizations in R
* Demonstrate an understanding of RStudio functionality for saving visualizations
* Create a plot in ggplot2
* Explain the purpose and basic logic of the ggplot2 package

# Create data visualizations in R
## Visualizations in R
Hi there. Great to see you again. I've really enjoyed introducing you to R. By now, you know your way around R and R studio and you're familiar with some basic programming concepts. You've also learned how to clean and organized data in R. You've taken on the challenge of learning programming and developed new skills for Data Analysis. Great job. Now you'll learn how to use code to visualize your data. Data visualization is one of the most important parts of data analysis. Powerful visuals show stakeholders what your data means in a clear and compelling way and highlighting key insights. Visuals helped bring the story of your data to life and make that story easier to understand. You might remember the sneak peek I gave you of R's data visualization powers.
 
<img width="106" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cda923fb-b682-402a-a5f8-474129dddb7f"> <br>
I created those visuals with ggplot2, one of the core packages of the tidy verse. ggplot2 is R's most popular visualization package and for good reason, it's a powerful and user-friendly, data viz tool.

 Up next, you'll learn how to write and execute all the code we previewed earlier. You'll learn how to use ggplot2 to create a variety of plots, organize and represent different variables in your data set and customize the look and feel of your visuals. Working with ggplot2 can help you get the most out of your data. Your new data viz skills will also make it easier to learn other parts of R. Going forward, you'll be better able to visualize the results of any change you make to your data. Plus you get an immediate result for all your hard work. Which is one of my favorite parts of creating plots in ggplot2, just enter some code, run it, and out comes a cool-looking visual that helps you and others understand your data. Visualization is a key part of a data analyst's workflow. R lets you move back and forth between analysis and visualization quickly and easily. I'm looking forward to showing you what ggplot2 can do. See you soon.



## Visualization basics in R and tidyverse
Hi again, in this video we'll focus on ggplot2. We'll learn about its main features and functions and how it can help you visualize your data. 

First, let's talk about some different visualization packages you can use with R. Base R has its own package and there are other useful packages you can add. They'll help you do almost anything you want with your data from making simple pie charts, to creating more complex visuals like interactive graphs and maps. General-purpose packages like Plotly let you do a wide range of visualization functions. Others like RGL, focus on specific solutions like 3D visuals. 

<img width="147" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cd980042-9b3e-4533-9977-3ae5b52bfcf8"> <br>
Some of the most popular include ggplot2, Plotly, Lattice, RGL, Dygraphs, Leaflet, Highcharter, Patchwork, gganimate and ggridges. Personally, ggplot2 is my favorite for data analysis. It's both powerful and flexible. With a little bit of code, you can create all kinds of different plots. You can use ggplot2 on its own or extend its powers with other packages. Plus it's the most popular visualization package in R. A lot of data analysts prefer to use ggplot2 which is why we're using ggplot2 here.

Ggplot2 was originally created by the statistician and developer Hadley Wickham in 2005. <br>
<img width="265" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/28f23f55-0244-4f48-ae84-b6fc38bc51d2"> <br>
Wickham's inspiration for creating ggplot2 came from the 1999 book The Grammar of Graphics, a scholarly study of data visualization by computer scientist Leland Wilkinson. The first two letters of ggplot2 actually stand for grammar of graphics. And in the same way the grammar of a human language gives us rules to build any kind of sentence, the grammar of graphics gives us rules to build any kind of visual. 

So ggplot2 has some basic building blocks that you can use to create plots. In other words, when you learn the basic steps for creating a plot in ggplot2, you can reuse these steps to create lots of different kinds of plots. Plus, you can add or remove layers of detail to your plot without changing its basic structure or the underlying data. This makes ggplot2 really powerful.

 In the next video, we'll go over these steps one by one. Ggplot2 has lots of other benefits too. <br>
<img width="445" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1b1c2661-87ed-4fe0-88eb-91975e7454e3"> <br>
> You can create all different types of plots including scatter plots, bar charts, line diagrams and tons more. 

>You can change the colors, layout and dimensions of your plots and add text elements like titles, captions and labels. 

> With just a little bit of code you can create high-quality visuals. 

> Plus ggplot2 lets you combine data manipulation and visualization using the pipe operator. 

<br>

Ggplot2 also has tons of functions that cover all your data viz needs. <br>
<img width="445" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4385d307-9dc5-4f60-84c7-fd227e03837b"> <br>
To give you an idea, check out the ggplot2 cheat sheet, which is a popular reference guide. You can find out more about the ggplot2 cheat sheet in an upcoming reading. <br>
<img width="516" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ce815139-2339-4c1a-88cf-01ab2c24919c"> <br>
It's not important to learn all these functions right away or even know what they are. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/edf900c1-abac-49c6-9cf2-26c07bad4628"> <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/959faf41-ebb4-4cfa-ab6a-7db8964eaa48"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/74b6e89e-c943-4ae0-85c0-2878655691e7"> <br>
Over time as you get into more advanced data analysis, you can learn about new functions as you need them. Just know that if you need to find a function for something, ggplot2 probably has it. And like we discussed, even the basic functions of ggplot2 let you do so much. 

<br>

<img width="241" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9bd8bbff-6a47-46e5-b7f2-b16a96c5cd9e"> <br>
We'll focus on some core concepts in ggplot2: aesthetics, geoms, facets, labels and annotations. These might be new concepts to you and that's okay. We'll learn about them together and soon we'll explore each in detail. 

<br>

For now let's get a quick preview. <br>
<img width="465" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7bb98a57-9279-4994-8c21-492d9307d800"> <br>
In ggplot2 an aesthetic is a visual property of an object in your plot. <br>
<img width="526" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3550eaad-9a91-466a-9ab2-e6f4e4deb9b9"> <br>
For example, in a scatter plot aesthetics include things like the size, shape or color of your data points. Think of an aesthetic as a connection or mapping between a visual feature in your plot and a variable in your data. We'll talk more about mapping later on. 

<br>

<img width="558" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b85c6160-3853-4637-8b0d-95be7a9c5115"> <br>
A geom refers to the geometric object used to represent your data. <br>
<img width="510" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5d9f1509-0ac9-40e6-afce-ac94be9b8c4e"> <br>
For example, you can use points to create a scatter plot, <br>
<img width="511" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4bf60e9f-6bb2-4356-8a10-68f1bae5e81e"> <br>
bars to create a bar chart, <br>
<img width="305" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8de7b353-8a18-46ba-896b-4c2ef32d0de6"> <br>
or lines to create a line diagram. You can choose a geom to fit the type of data you have. Points show the relationship between two quantitative variables. Bars show one quantitative variable varies across different categories. 

<br>

Up next, we'll talk about the facet function. <br>
<img width="498" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f3f64828-49f1-44eb-8d59-aa909d8bd69f"> <br>
Facets let you display smaller groups or subsets of your data. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6031d8a0-0707-48bb-be39-d08b337fc01a"> <br>
With facets, you can create separate plots for all the variables in your dataset.

<br>

<img width="432" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/966d99ee-8602-44bf-95bc-824724414f69"> <br>
Finally, the label and annotate functions let you customize your plot. <br>
<img width="607" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e6674b29-eaec-44c3-adbc-d5156173d2fd"> <br>
<img width="468" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5a66319b-4058-408d-8fba-3142a6e1184c"> <br>
You can add text like titles, subtitles and captions to communicate the purpose of your plot or highlight important data. That's all for now. 

Coming up, we'll use code to create our own first plot in ggplot2.

> Question: <br>
<img width="514" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5c8db526-d64b-4f27-b16d-ab07c4f643f9"> <br>
In ggplot2, an aesthetic is a visual property of an object in your plot.



## Hands-On Activity: Visualizing data with ggplot2 (Practice Quiz)





















## Getting started with ggplot() 
Welcome back! In this video, we'll use the Palmer Penguins data to learn how to create a plot in ggplot2. 

Earlier, I used this data to give you a preview of what ggplot2 can do. You might remember that the Penguins data set contains size measurements for three Penguins species that live in the Palmer archipelago in Antarctica.  <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/06451fb8-8ae5-4643-b6f8-ca11070c1fce"> <br>
The data set includes variables such as body mass, flipper length, and Bill length. Now we'll learn how to use code to create those visuals. We'll go through the process of creating a plot step by step. We'll also go over some general tips on how to write code in ggplot2 and check out some useful help resources.

First, let's log in to our studio cloud. As we go along, I encourage you to join in and try out all the code in our studio. Feel free to pause the video anytime you need to. We're assuming you already have the Tidy first packages installed. <br>
<img width="282" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b2596821-6894-4339-91b6-8a0050980339"> <br>
If you don't, refer to an earlier video or run `install.packages("tidyverse")`. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7485da5a-786b-4fd2-8e0d-8fb9748bf219"> <br>
Let's start by loading the ggplot2 package and the Penguins data set. <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9b4362ee-ba58-4c97-b5c9-ae4193194090"> <br>
Let's check out the plot that shows the relationship between body mass and flipper length in the three Penguins species. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a3e8e443-22a1-4f45-a1a0-b97012ff86f1"> <br>
The plot shows a positive relationship between the two variables; in other words, the larger the penguin, the longer the flipper. Now let’s check out the code. <br>
<img width="565" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/de3b8ab5-2af9-481d-b921-de2ad4b0f6bf"> <br>

```R
ggplot(data = penguins) +
  geom_point(aes(x = body_mass, y = flipper_length))
```
The code uses functions from ggplot2 to plot the relationship between body mass and flipper length. As a quick refresher, in R, a function is name followed by a set of parentheses. Lots of functions require special information to do their job. You write this information, called the function's argument, inside the parenthesis. The three functions in the code, are the ggplot function, geom_point function, and the aes function. <br>
<img width="564" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4ac5c17c-510b-4f1e-848d-90bec48031a2"> <br>
Every ggplot2 plot starts with the ggplot function, the argument of the ggplot function tells R what data to use for your plot. So, the first thing to do, is choose the dataframe to work with. You can set up a code like this, inside the parenthesis of the function,  write the word "data," then an equal sign, then penguins. This code initializes or starts the plot. If we were to stop here and run the code, the result would be an empty plot. Let's try it.

<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0b49b978-b525-476f-91da-8bc5a525b380"> <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/82f750c5-3eb7-4458-9fd0-1359d3da368f"> <br>
This is just the first step in creating a plot. 

<img width="559" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a5570aa0-2baf-40b4-b593-0cf14b7bc2f1"> <br>
The next thing you might notice about this code is the plus sign at the end of the first line. You use the plus sign to add layers to your plot. In ggplot2, plots are built through combinations of layers. First, we start with our data, then we add a layer to our plot by choosing a geom to represent our data. The function `geom_point` tells R to use points to represent our data. Keep in mind that the plus sign must be placed at the end of each line to add a layer. Adding a `geom` function is the second step in creating a plot. <br>
<img width="557" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0f87ecff-5c56-428e-8de5-31f6e9a74287"> <br>
As a reminder, a geom is a geometric object used to represent your data—geoms include points, lines, bars, and more. In R code, the function geom_point tells R to use points and create a scatter plot. We'll learn more about geoms later on.

<br>

Next, we need to choose specific variables from our data set and tell R how we want these variables to look in our plot. In ggplot2, the way a variable looks is called its aesthetic. <br>
<img width="471" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ad189b7a-5987-4203-8ed0-feef00d8cd67"> <br>
As a quick reminder, an aesthetic is a visual property of an object in your plot, like its position, color, shape, or size. <br>
<img width="556" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6e4f4590-1584-4d11-9d1d-ee8903d079ae"> <br>
The `mapping = aes` part of the code tells R what aesthetics to use for the plot. You use the `aes` function to define the mapping between your data and your plot. <br>
<img width="516" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/12db1967-d6a0-4d4f-9b46-fd05a7c3f5cc"> <br>
Mapping means matching up a specific variable in your dataset with a specific aesthetic. 

For example, you can a map of variable to the x-axis of your plot, or you can map a variable to the y-axis of your plot. In a scatter plot you can also map a variable to the color, size, and shape of your data points. We'll learn more about aesthetic soon. Mapping aesthetics to variables is the third step in creating a plot.
<img width="562" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e11dbd26-9a1f-4686-a544-28519900c96c"> <br>
In our code we map the variable flipper length to the x-axis and the variable body mass to the y-axis inside the parentheses of the aes function we write the name of the aesthetic then the equal sign then the name of the variable. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/75a4f944-5175-42de-a6c0-e0b2eb07f44c"> <br>
We write the code and R takes care of the rest. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/12026b28-aa9a-40b1-88e6-ce9a07ce5ed2"> <br>
Using the penguins data, R creates a scatter plot, puts the variable body mass on the y-axis and the variable flipper length on the x-axis.

<br>

Our code follows the common sequence for creating plots in ggplot2. Earlier, we talked about the grammar of graphics—a set of steps for making all kinds of different plots. You can also think of the sequence as the basic grammar for making plots in ggplot2. <br>
<img width="549" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7b26e850-f38b-4173-8ed2-05543c6c51a1"> <br>
To create a plot, follow these three steps: start with the `ggplot` function and choose a data set to work with, add a `geom` function to display your data, and map the variables you want to plot in the argument of the `aes` function.

We can also turn our code into a reusable template for creating plots in ggplot2. <br>
<img width="496" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/76c62521-1ad1-4e99-b739-e06a0a98c154"> <br>
To make a plot, replace the bracketed sections in the code with a data set, a `geom` function, or a group of aesthetic mappings. We can make all kinds of different plots using this template. <br>
<img width="562" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/94eddb88-d4d6-4b89-85b3-421767246c39"> <br>
For example, instead of plotting the relationship between body mass and flipper length, we could use two different variables in the Penguins data set. <br>
<img width="556" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4fb4149d-474f-405b-810d-6b9b5083097e"> <br>
Let's try `bill_length` and `bill_depth`. We can put `bill_length` on the x-axis and `bill_depth` on the y-axis. 
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/60626abf-0cc7-43e0-9b34-77f06d3f83fe"> <br>
```R
ggplot(data = penguins) +
  geom_point(aes(x = bill_length, y = bill_depth))
```
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c27bba55-3968-4123-ba99-2a23cfc512c5"> <br>
Let's run the code and check out this new scatter plot.

<br>

As you learn to write code in R or any other programming language, you'll come across problems. It happens to everyone. I've been working in R for years, and I still write code that has errors. A lot of times, these will be minor errors with easy fixes. It helps if you pay attention to the details. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c0448cfd-8c29-4cc9-be33-7f93fbd68fad"> <br>
For example, R is case-sensitive. If you accidentally capitalize the first letter in a certain function, <br>
<img width="614" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d178fbf1-0d54-4136-96e0-ea1750c73fb7"> <br>
it might affect your code.

 Also, make sure every opening parenthesis in your function matches with a closing parenthesis. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5c9da81c-ea4c-41f7-89b5-7c5078f20532"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d43b72d5-bfee-4a6c-ae2e-8b55f5996221"> <br>
 Notice how this code won't run correctly, <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c9e18bf2-fcc0-48cf-ab63-7b0e1b303f15"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/063fb7dd-1b8d-408c-9c93-6276e855e118"> <br>
but this code does.
```R
# Incorrect
geom_point(data = penguins aes(x = bill_length, y = bill_depth

# Correct
geom_point(data = penguins, aes(x = bill_length, y = bill_depth))
```

One common problem when working with ggplot2 is remembering to put the plus sign in the right place when adding a layer to your plot. 

Always put the plus sign at the end of a line of code. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f121eb29-8a24-4d72-9299-177abacf54ad"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/314a6f6b-5d17-46db-8f0d-f1c49c7bf86a"> <br>
It's easy to forget and put it at the beginning of the line,

<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/48a955df-0ead-43dc-8c45-165321d3671e"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bd89bc8e-3d7b-4612-965a-3f182e5fc051"> <br>
 or you might accidentally use a pipe instead of a plus sign. 

We all make mistakes; that's part of the learning process. The good news is we have plenty of tries to get it right. There are also plenty of resources to help you out. To learn more about any R function, just run the code `?function_name`. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/080636a2-731e-48eb-bf78-488d522dd9f6"> <br>
For example, if you want to learn more about the `geom_point` function, type in `?geom_point`. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1b553148-bb0d-4336-92d5-81fc0f8b247a"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b787ca35-799c-43cb-8cd5-6b693da5c3e6"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/045afd82-0aa1-4bdb-adfe-53e16dfd788b">

As a new learner, you might not understand all the concepts in The Help page. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/65cea825-0788-47e6-868e-6dbaff7536ed"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/156f179d-816d-4bb7-b899-500de06ed1b3"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/162258f9-5908-4877-88aa-be2efec9c646"> <br>
At the bottom of the page, you can find specific examples of code that may show you how to solve your problem. 

<img width="522" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8c192748-5708-4c98-9d94-843b12f9f35a"> <br>
If you still can't find what you're looking for, feel free to reach out to the R community online. As we mentioned earlier, there are tons of great online resources for R. Chances are someone else has had the same problem.

That's it for now. Up next, we'll learn more about Aesthetics. See you soon.



## Hands-On Activity: Using ggplot (Practice Quiz)










































## Visualizations in Tableau versus R (Discussion Prompt)














































## Joseph: Career path to people analytics
Hello, my name is Joseph. I'm a people analyst at Google. As a people analyst, my job is to work with executives and HR business partners to use data to make informed people decisions. So my journey to people analytics is a very unique one. 

Coming from an NYC School in New York and going to school in Syracuse for the private school. The tradition was very different in terms of the rigor academically and also the social level that I was competing with. And just being completely honest, I did feel like I didn't belong there.
<img width="454" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/16d50d1a-5353-4d31-afe0-6fc84049d4ff"> <br>
I felt imposter syndrome each and every day. And my first semester. I was struggling with my academics because of the lack of strong foundation that I had. Every time I finished my classes, I was seeking for tutoring opportunities. So I was working three times or four times more than my peers. But in the long run I actually came to a point I was doing much better than my peers. And I was the one actually, teaching them, also tutoring them on their homeworks. 

When I was going to college my freshman year, I wanted to major in computer engineering. But unfortunately, coming from a family of immigrants who did not know what computer engineering was, or even saw someone in our community who has really succeeded in that, they really discouraged me from pursuing this path again, because they don't want to take the risk. Unfortunately, I switched my major from engineering into undecided. Fortunately for me, two years later, I found other black friend of mine who was also an immigrant African, who was majoring in information technology. And just by me learning from his experience and the classes he was taking, it really got me really interested in the field. I took one of introductory classes, and I really succeeded in that. 

Prior to Google, I used to work at a company called Accenture, where I was a consultant doing customer analytics. So towards the end of my second year at the company, I went to a job fair where Google was recruiting there. So I spoke to the recruiter, and she mentioned to me about this new practice called people analytics, which is very similar to what I was doing at Accenture. I just went back home, did my research, and from there I was really interested in this space that I wanted to fully develop my career. So since I started at Google, I just will also honestly say that, it was very challenging in terms of the rigor and the difficulty of the work that we're doing.

 So the first thing that I did was I seek for mentors. I knew I was interested in my career development and also an advocate for myself. So by talking to them and just learning a few lessons from them, as the way to better maneuver through this space, I first gained a lot of courage and also was motivated to even learn beyond the work environment. <br>
<img width="529" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e059c526-8b8c-4b42-8c41-ccf2e2c1a183"> <br>
Second thing is that I want to make sure that I'm constantly learning and also leveraging my peers as a resource. So whenever I do get analysis that I need a second opinion on, I turn to my teammates who will just make sure they give me the encouragement I need or a second opinion for me to better enhance my analysis.

 And I believe the third thing that I always do is that I seek for stretch opportunities, right? So, for example, I know that there's a space that I'm lacking in that I need to develop, I make sure that I ask my manager that, <br>
<img width="531" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e2841935-43e3-420e-938c-8e6b405f5d3c"> <br>
"Hey, I know that I struggle in this space. How can I actually grow this area by giving me more work that will allow me to develop that skill set?" So I would say that's a mix of acknowledging that you see a gap in your personal development and also working towards improving that by leveraging the resources around you. And just working towards that goal to improve yourself each and every single day and also every year as well.



## Test your knowledge on data visualizations in R (Practice Quiz)









# Explore aesthetics in analysis
## Enhancing visualizations in R 
Hello again. In this video, you'll learn how to change the aesthetics of your visuals, which can help you present your data in a more compelling way. With aesthetics, you can highlight key points in your data and communicate more clearly and effectively with your stakeholders. <br>
<img width="464" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4877818a-5011-4b78-b8f4-e3d2110b6a1e"> <br>
Earlier, we learned that an aesthetic is a visual property of an object in your plot. For example, in a scatter plot, aesthetics include the size, shape or color of your data points. <br>
<img width="571" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ece3ced4-4e93-4a40-91bb-f20d9f12cfd1"> <br>
You can display a point in different ways by changing its aesthetics or the way it looks. You can make a point small, triangular or blue or a combination of these. 

<br>

Let's go back to our penguins dataset and review the code for our plot that shows the relationship between body mass and flipper length.  <br>
<img width="559" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/172d5eae-315d-4857-89ed-fd01800ff482"> <br>
As a quick refresher the mapping equals aes part of the code tells R what aesthetics to use for the plot. You use the aes function to define the mapping between your data and your plot. 

Mapping means matching up a specific variable in your dataset with a specific aesthetic. <br>
<img width="568" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d52b02dc-9572-4bd2-86cc-06ba5b2987ae"> <br>
For example, you can map a variable to the x-axis of your plot or you can map a variable to the y-axis of your plot. To map an aesthetic to a variable, set the name of the aesthetic equal to the name of the variable inside the parentheses of the aes function. Our code tells R to map flipper length to the x-axis and body mass to the y-axis.

<br>

 Let's log into RStudio Cloud and run the code.  <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9acd3e19-aa40-4116-9a1c-a4411884bbe5"> <br>
As a quick reminder, let's start by loading the ggplot2 package and the penguins dataset. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c1d9b5ff-3f1e-4ecb-8630-eb1dbd165d24"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d50556fc-3b71-4220-bebe-2ac9cf3ec698"> <br>
R will automatically place the appropriate label on each axis of our scatter plot. <br>
After you map a variable to an aesthetic R takes care of the rest. You can also map data to other aesthetics, like color, size and shape. Right now, our plot's in black and white. It clearly shows the positive relationship between the two variables. As the values on the x-axis increase, the values on the y-axis increase. 
But it's also got some limitations. For example, we can't tell which data points refer to each of the three penguin species. To solve this problem, we can map a new variable to a new aesthetic. 

<br> 

<img width="589" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b7ac099d-9c6e-4efb-9968-1a7ae335ee31"> <br>
Let's add a third variable to our scatter plot by mapping it to a new aesthetic. We'll map the variable species to the aesthetic color by adding some code inside the parentheses of the aes function. <br>
<img width="594" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4dde82cb-8573-4538-99b8-1535560a832b"> <br>
We'll add a comma after the body mass variable and type color equals sign species. Our code tells R to assign a different color to each species of penguin. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/726e7b5c-a0c3-4227-89ed-ae3a1176063a"> <br>
 Let's check it out. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b34eb1f9-76fb-40fa-b3c5-1ff45c1cb499"> <br>
The Gentoo are the largest of the three penguin species. The legend just to the right of the plot shows us that the blue points refer to the Gentoo penguins. Not only does R automatically apply different colors to each data point, it also gives a legend to show us the color-coding. That's what I love about R. Give it just a little bit of code, and it will go the extra mile to help you out. We can also use shape to highlight the different penguin species. 

<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f8ec05bb-2dc1-48a9-86e8-3a1e237d01ea"> <br>
Let's map the variable species to the aesthetic shape. To do this, we can change the code from color equal species to shape equal species. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8456552d-d980-4495-9051-21ba4a08f743"> <br>
Instead of colored points, R assigns different shapes to each species. <br>
Now the legend shows us a circle for the Adelie species, a triangle for the Chinstraps and a square for the Gentoos. You might notice that our plot's in black and white again because we removed the code for color. 

<br>

Let's put some color back into our plot. If we want we can map more than one aesthetic to the same variable. Let's map both color and shape to species. <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/829d8756-d76b-446e-bd94-714f5f198b87"> <br>
 We'll add the code color equals species while keeping the code shape equal species. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/035f2c3b-5587-42fd-8093-f8c3a72dc01b"> <br>
Now our plot shows a different color and a different shape for each species. We can keep going. 

Let's add size as well and map three aesthetics to species. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cfc78455-4d01-483f-bd5f-6aedaf7e32d4"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1fca5004-15db-4838-bc43-484fa962d867"> <br>
 If we add size equal species, each colored shape will also be a different size.

Using more than one aesthetic can also be a way to make your visuals more accessible because it gives your viewers more than one way to make sense of your data. 

<br>

<img width="588" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3f4790eb-5e7a-4135-b3d7-1a33b4118e80"> <br>
We can also map species to the alpha aesthetic, which controls the transparency of the points. Our first plot showed the relationship between body mass and flipper length in black and white. <br>
<img width="591" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/62c5cb23-0a9e-4946-9b81-7f4d8d31157b"> <br>
Then we mapped the variable species to the aesthetic color to show the difference between each of the three penguin species. If we want to keep our graph in black and white, we can map the alpha aesthetic to species. This will make some points more transparent or see-through than others. This gives us another way to represent each penguin species. 

Let's try it. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/42e81703-e960-4ab2-88cb-6ec59e1e0504"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/66a0adfc-f4e5-4322-88c2-130f0f6f8ddd"> <br>
Alpha is a good option when you've got a dense plot with lots of data points.

You can also set the aesthetic apart from a specific variable. Let's say we want to change the color of all the points to purple. Here we don't want to map color to a specific variable like species. We just want every point in our scatter plot to be purple. <br>
<img width="597" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/034d4570-2c82-48e9-b9b7-05a88dbae1ba"> <br>
So we need to set our new piece of code outside of the aes function and use quotation marks for our color value. This is because all the code inside of the aes function tells R how to map aesthetics to variables. For example, mapping the aesthetic color to the variable species.

If we want to change the appearance of our overall plot without regard to specific variables, we write code outside of the aes function. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/15aa738e-6883-4355-af39-8554c65a9f28"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8ea38212-1e18-47fc-8746-f2431f13cb60"> <br>
 Let's write the code and run it. <br>
That's all for now. 

<br>

<img width="334" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/90dbc5bf-8b28-471d-b08a-e077150087f1">
 We just learned about the most common aesthetics for points: x y, color, shape, size and alpha. We also discovered how aesthetics can change the look of our plot and highlight important data. We've covered a lot so far and learned a bunch of new concepts. It takes time to process new information and learn new skills, so feel free to watch any of these videos again if you need a refresher or want to practice in RStudio. 

Coming up, we'll learn more about geoms. See you then.

> Question: <br>
<img width="650" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ed157140-1281-4904-9d0a-65d409085699"> <br>
>> In ggplot2, the shape, color, and size of data points in a plot refers to the concept of aesthetics. 



## Aesthetic attributes (Reading)



































































## Doing more with ggplot 
Great to see you again.

 In this video, we'll learn how to use different geom functions to create different types of plots, such as scatter plots and bar charts. 

There are lots of different geoms available. You can choose a specific geom based on how you want to represent your data and your goals for communicating it. This lets you tell the story of your data in different ways and communicate effectively to different audiences. 

Let's start with two visualizations.  <br>
<img width="584" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3792b262-7400-45a8-b40d-08f1ceb19359">   <br>
 Both visuals contain the same x-variable and the same y-variable. Both use the same data, but each plot uses a different visual object to represent the data. One uses points. The other uses a smooth line. In other words, they use different geoms. 

<img width="573" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a5ebac9d-9427-4fd5-b19a-d85538de81f0">  <br>
In ggplot2, a geom is the geometrical object used to represent your data.  <br>
<img width="268" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7b32185b-d093-4ff4-8e26-1baab2d81484">  <br>
Geoms include points, bars, lines, and more. The geom underscore point function uses points to create scatter plots. The geom underscore bar function uses bars to create bar charts and so on. 

To change the geom in our plot, we need to change the geom function in our code.  <br>
<img width="565" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d5f3383e-449a-458a-a30f-cd5c05bae6c5">  <br>
For example, take the plot that shows the relationship between body mass and flipper length. <br>
<img width="569" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7a0292c3-8ed3-4e14-ad84-bb62eab2d95a">  <br>
The code uses geom underscore point to create a scatter plot. 


Let's log into RStudio Cloud and watch what happens when we change geoms.  <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba071c30-52e7-4238-8815-1380e66af75a">  <br>
 First, let's load the ggplot2 package and the penguins dataset.  <br>
<img width="608" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fe8d6575-994d-497b-9000-c71323e658ce">  <br>
Now, we can put geom underscore smooth in place of geom underscore point.  <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/09b6d167-79a9-4622-9c1f-ed54d81134ad">  <br>
We still have the same data, but now the data's got a different visual appearance. Instead of points, there's a smooth line that fits the data. The geom underscore smooth function's useful for showing general trends in our data. The line clearly shows the positive relationship between body mass and flipper length. The larger the penguin, the longer the flipper. 

<br> 

We can even use two geoms in the same plot.   <br>
Let's say we want to show the relationship between the trend line and the data points more clearly. We can combine the code for geom underscore point and the code for geom underscore smooth by adding a plus symbol after geom underscore smooth.  <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3aeebcbc-ac50-49c6-9a00-6886849e38de">  <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/debc77dd-eed0-46f9-b7b4-d1e1bdfd3d44">  <br>
Let's write the code and run it.

 <br>

<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/76880bb5-1434-460a-b602-4503b06a49db">  <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/26d64cab-16c1-44cd-8d8f-4db53c3b9b58">  <br>
Let's say we want to plot a separate line for each species of penguin. We can add the line type aesthetic to our code and map it to the variable species.  <br>
<img width="608" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/58afad49-30d1-47a3-bbb6-f51c1faf7e88">  <br>
Geom underscore smooth will draw a different line with a different line type for each species of penguin. <br>
The legend shows how each line type matches with each species. The plot clearly shows the trend for each species. 

<br>

Finally, let's check out the geom underscore jitter function. The geom underscore jitter function creates a scatter plot and then adds a small amount of random noise to each point in the plot. Jittering helps us deal with over-plotting, which happens when the data points in a plot overlap with each other. Jittering makes the points easier to find. I'll show you what I mean.  <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9fad5db6-83c2-40a9-96dd-329b2063de58">  <br>
Let's replace geom underscore point with geom underscore jitter.  <br>
<img width="605" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9136528f-ec12-4ec7-9b1d-8ee718787867">  <br>
Now that we've seen what ggplot2 can do with scatter plots, 

<br>

let's explore bar charts.  <br>
<img width="115" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3540db1a-68af-40db-bbab-c8d88bf1a6bc">  <br>
We'll use the diamonds dataset that you're already familiar with. This includes data like the quality, clarity, and cut for over 50,000 diamonds. This dataset comes with the ggplot2 package, so it's already loaded. To make a bar chart, we use the geom underscore bar function. Let's write some code that plots a bar chart of the variable cut in the diamonds dataset.  <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f371627f-0aa7-42e2-85f0-519687662344">  <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8c05fd1f-d397-4d33-8262-a8a9b2f4d66e">  <br>
Cut refers to a diamond's proportions, symmetry, and polish. Notice that we didn't supply a variable for the y-axis. When you use geom underscore bar, R automatically counts how many times each x-value appears in the data, and then shows the counts on the y-axis.  <br>
The default for geom underscore bar is to count rows. But that's only one of the many different applications for bar charts. For example, the x-axis of our plot shows five categories of cut quality: fair, good, very good, premium, and ideal. The y-axis shows the number of diamonds in each category. Over 20,000 diamonds have a value of ideal, which is the most common type of cut. 

<br>

Geom underscore bar uses several aesthetics that you're already familiar with, such as color, size, and alpha. 
<img width="608" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fe135934-cf91-441f-947f-a5cce4ccaaa8">  <br>
Let's add the color aesthetic to our plot and map it to the variable cut. We write the code the same way as we did with scatter plots and add color equals cut after x equals cut. Don't forget to put a comma after x equals cut to add a new aesthetic.  <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/03a94351-f45d-43f0-9b0c-f482eda7a46b">  <br>
The color aesthetic adds color to the outline of each bar. R also supplies a legend to show the color-coding.

 Let's say, we want to highlight the difference between cuts even more clearly to make our plot easier to understand.  <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8c60b0c2-3a31-42e8-81b5-8c1e6e35baea">  <br>
We can use the fill aesthetic to add color to the inside of each bar. In our code, we put fill equals cut in place of color equals cut.  <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/39271407-78b6-4da0-bf52-c085acb55186">  <br>
R automatically chooses the colors and supplies a legend. That looks great. I really enjoy using the fill aesthetic. 

<br>

If we map fill to a new variable, geom underscore bar will display what's called a stacked bar chart.  <br>
 <img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0a327317-a7dc-4d2d-affc-101d4162354c">Let's map fill to clarity instead of cut. v
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bbda0eca-8f9f-46f8-aecd-ee0401a9b3d0">  <br>
Our plot now shows 40 different combinations of cut and clarity. Each combination has its own colored rectangle. The rectangles that have the same cut value are stacked on top of each other in each bar. The plot organizes the complex data. Now we know the difference in volume between cuts and we can figure out the difference in clarity within each cut. 

<br>

This is just the beginning of what you can do with geoms.  <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b8074526-cb96-4d8f-9e4d-7a2647c4a43f">  <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2242a525-d231-4fe5-a12b-b01b75cb795f">  <br>
<img width="648" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/aaabbb0c-22bf-42ad-b2e1-5b222255755f">

Ggplot2 has over 30 geom functions that you can use to make plots, and extension packages give you even more. 
<img width="421" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40b3f0c1-886a-4e55-9e16-660ba9a4e691">  <br>
<img width="310" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/428e1dc7-c3bb-4daa-a74f-5dad18e01432">  <br>
<img width="255" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fd6e1f6d-b1f6-4966-9f45-429943fe9d71">  <br>
<img width="398" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/860efd22-18af-47c9-9c2f-05f500f0260d">  <br>
<img width="409" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/61a5e512-f043-450f-9ab5-a97fe897349b"> <br>
The ggplot2 cheat sheet is a great resource for learning more about geoms. As you move forward and do more advanced data analysis, you'll find plenty of new geoms to work with. Until then, the geoms we just reviewed will keep you busy and let you do a lot with your data. 

Coming up, we'll learn how to use the facet functions to display our data in different ways. Bye for now.

> Question: <br>
<img width="489" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9ff90e33-0f67-4569-a39f-fdebe49b06b2"> <br>
>> You can create a scatterplot with the geom_point() function.



## Smoothing (Reading) 























## Aesthetics and facets
Welcome back. In this video, we'll learn how to use the ggplot2 facet functions to display our data in new ways. 

<img width="467" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/26ae6178-4bb9-4474-a5c3-59f547482737"> <br>
Facet functions let you display smaller groups or subsets of your data. A facet is a side or section of an object, like the sides of a gemstone. Facets show different sides of your data by placing each subset on its own plot. Faceting can help you discover new patterns in your data and focus on relationships between different variables. <br>
 For example, let's say you're looking at sales data for a clothing company. You might want to break down your data by category to show specific trends: children's clothing versus adult clothing, or spring fashions versus fall fashions. Or if you are running an employee engagement survey, you might want to break down your data by tenure and compare senior employees to new employees. 

Ggplot2 has two functions for faceting; <br>
<img width="255" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b3af8f32-ad1f-4ea2-99e1-f180486a0dfb"> <br>
Facet underscore wrap and facet underscore grid. <br>
Let's explore them both. We will start with facet underscore wrap. To facet your plot by a single variable, use facet underscore wrap. <br>
Let's say we wanted to focus on the data for each species of penguin. <br>
<img width="594" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/97fa7c90-870e-40a3-b7c1-5986569e8f53"> <br>
Take our plot that shows the relationship between body mass and flipper length in each penguin species. The facet underscore wrap function lets us create a separate plot for each species. <br>
<img width="600" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8b500625-6fd9-4e4b-9f57-85879e271d9c"> <br>
To add a new layer to our plot, we'll add a plus symbol to our code. Then inside the parentheses of the facet underscore wrap function, type a tilde symbol, followed by the name of the variable.

> <img width="908" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d2046473-56c5-4316-a549-07ebfa2344e4"> <br>
_**Note**: Since the 'tilde' (~) is a new symbol being introduced for the first time, the definition is as follows:_ <br>
_Tilde operator is used to define the relationship between dependent variable and independent variables in a statistical model formula. The variable on the left-hand side of tilde operator is the dependent variable and the variable(s) on the right-hand side of tilde operator is/are called the independent variable(s). So, tilde operator helps to define that dependent variable depends on the independent variable(s) that are on the right-hand side of tilde operator. (retrieved from tutorialspoint.com)_ <br>
>> _In the case of this example, the independent variable at the end of the syntax line would be species, and the dependent variable in this case is facet_wrap. The facet_wrap is actually a function that is being called to separate and distribute the independent data within the plot._

 Let's log into RStudio Cloud and check it out. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/13285c75-7a3a-4f44-bf41-e6453f06158f"> <br>
As a reminder, we'll start by loading the ggplot2 package and the penguins dataset. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/df63023d-0437-489f-842f-b290b71fd920"> <br>
You can find the tilde symbol in the upper-left corner of your keyboard, just below the escape key. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a072d328-6853-4679-8e57-2e4860f9b9b4"> <br>
There. The separate plots show the relationship between body mass and flipper length within each species of penguin. Pretty cool, right? 

Facets help us focus on important parts of our data that we might not notice in a single plot. If your is visual is too busy, for example, if it's got too many variables or levels within variables, faceting can be a good option. 

<br>

Let's try faceting the diamonds dataset. Earlier, we made a bar chart that showed the number of diamonds for each category of cut. Fair, good, very good, premium, and ideal. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/152243ba-4b47-41fe-b219-5ec1e7ab6d41"> <br>
We can use facet underscore wrap on the cut variable to create a separate plot for each category of cut. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7b0b3a17-04d5-4287-9e40-b814280993c6"> <br>
Let's check it out.

To facet your plot with two variables, use the facet underscore grid function. <br>
<img width="592" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cfc4f5e8-ca17-41ef-a6c3-4e88484bf52a"> <br>
Facet underscore grid will split the plot into facets vertically by the values of the first variable and horizontally by the values of the second variable. <br>
For example, we can take our penguins plot and use facet underscore grid with the two variables, sex and species. <br>
<img width="594" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f5436b8e-da47-45b6-b9da-cc5a932d856d"> <br>
In the parentheses following the facet underscore grid function, we write sex, then the tilde symbol, then species. <br>
<img width="608" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40a32d5b-e04d-4826-871e-fbca286474a7"> <br>
 Let's run the code. <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b5aad970-3380-4547-8b2e-15a8141275e3"> <br>
There are nine separate plots, each based on a combination of the three species of penguin and three categories of sex. Facet underscore grid lets you quickly reorganize and display complex data and makes it easier to spot relationships between different groups. 

<br>

If we want, we can focus our plot on only one of the two variables. For example, we can tell R to remove sex from the vertical dimension of the plot and just show species. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2e35f738-ce96-4b54-9e79-aa5343d174d5"> <br>
 Let's check it out. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/682b966c-d0f5-48e9-a3df-165c34e2f878"> <br>
You can easily spot differences in the relationship between flipper length and body mass between the three species. 
<br>

<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2cf26e8e-ac60-48a4-9519-50b6119d7209"> <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/06cac133-eda5-41ac-ba57-a63ba8f751a5"> <br>
In the same way, we can focus our plot on sex instead of species.

<br>

Facets let you reorganize your data to show specific relationships between variables and reveal important patterns and trends in subsets of your data. That's all for now.

 Next up, we'll learn how to customize our plots using labels and annotations. Until next time.

> Question: <br>
<img width="493" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dc03051b-174b-493b-ab2f-1a315f14c039"> <br>
>> Facet functions let you display smaller groups, or subsets, of your data. 



## Hands-On Activity: Aesthetics and visualizations (Practice Quiz)





































## Filtering and plots (Reading)







































## Hands-On Activity: Filters and plots (Practice Quiz)








































































## Elements of ggplot (Ungraded Plugin)




















































































## Test your knowledge on aesthetics in analysis (Practice Quiz)












# Annotate and save visualizations
## Annotation layer 
Hi. Great to have you back. 

<img width="113" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7526e1be-db6f-4842-84f8-c137274139dd"> <br>
Coming up we'll learn how to customize the look and feel of our plots using the label and annotate functions. 

<img width="556" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c2731474-beda-4bfa-b9e5-17f45795954c"> <br>
In everyday language to annotate means to add notes to a document or diagram to explain or comment upon it.
 In ggplot 2 adding annotations to your plot can help explain the plot's purpose or highlight important data. When you present your data visuals to stakeholders, you may not have much time to meet with them. Labels and annotations will point their attention to key things and help them quickly understand your plot. 

<br>

Let's start with the label function. <br>
<img width="130" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/17dc38ce-9090-46c3-af7a-0d4aa957dc27"> <br>
It's super useful for adding informative labels to a plot such as titles, subtitles, and captions. <br>
<img width="595" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/56532763-bb64-4163-a535-2c4b07468243"> <br>
 For example, we can add a title to our plot that shows the relationship between body mass and flipper length for the three penguin species. A title will clearly indicate the purpose of the plot. Let's go over the code. 
<img width="600" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0bedad58-3663-4ca9-ae09-b645fdb44599"> <br>
First, we add a plus sign to add a new layer to our plot. Next in the parentheses, following the label function, we write the word title, then an equal sign than the specific text we want in our title. 

Let's log into RStudio Cloud and check it out. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/967e00cb-8d8e-44aa-b47d-58ccd015afb7"> <br>
First, let's load the ggplot2 package in the penguins dataset. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9f69f2e3-1486-4ac9-a32a-18dc109ef254"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cbcb97d1-bb4b-4d82-af1d-65d4cfbdd6a9"> <br>
Remember, put the plus sign at the end of a line of code. It's easy to  forget. <br>
<img width="608" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f8443bc8-7df9-4145-b29f-33481c5c2f9d"> <br>
R automatically displays the title at the top of the plot.

<br>

We can also add a subtitle to our plot to highlight important information about our data. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ec8dc854-3f09-4210-9fa1-567ebe4d1bac"> <br>
To do this, we enter the code for a subtitle in the same way as a title. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/408e565a-b01e-4fb3-bd2d-e06e8b16db22"> <br>
Remember to add a comma after the title argument before you enter your subtitle. <br>
<img width="607" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/47b11d39-9b56-487a-9bc5-f73ea1efa0d7"> <br>
R automatically displays the subtitle just below the title. 

<br>

We can add a caption to our plot in the same way. Captions let us show the source of our data. The palmer penguins data was collected from 2007 to 2009 by Dr.Kristen Gorman, a member of the Palmer Station Long Term Ecological Research program. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/82584b55-0d66-41eb-87e7-0c23f58ddd7d"> <br>
Let's cite Dr. Gorman in our caption. <br>
<img width="607" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0d62e2de-4196-4eb0-9763-4cbefab77adb"> <br>
R automatically displays the caption at the bottom right of our plot.

Titles, subtitles, and captions are labels that we put outside of the grid of our plot to indicate important information. If we want to put text inside the grid to call out specific data points, we can use the annotate function. For example, let's say we want to highlight the data from the Gentoo penguins. We can use the annotate function to add some text next to the data points that refer to the Gentoos. This text will clearly communicate what the plot shows and reinforce an important part of our data. 

Okay, let's check out the code. <br>
<img width="497" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cecc17df-b935-4006-824e-27c844ac8c31"> <br>
In the parentheses of the annotate function, we've got information on the type of label, the specific location of the label and the context of the label. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9736dea5-58ce-4ed0-8420-e084fc5182dd"> <br>
In this case, we want to write a text label. We also want to place it near the Gentoo data points. Let's put it at the following coordinates: x-axis equals 220 millimeters and y-axis equals 3,500 grams. Finally, let's write our text. The Gentoos are the largest. Let's run it. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0ba8d337-268f-4fdd-9035-fe0b0bf543b3"> <br>
Check it out. R automatically places the text label on the correct coordinates in our plot. We can customize our annotation even more. 

Let's say we want to change the color of our text. <br>
 <img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d604bd0a-3fa7-456d-a1a8-a3bb9299c0bc"> <br>
Well, we can add color equals followed by the name of the color. Let's try purple. 

We can also change the font style and size of our text. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/35155d11-0e50-4d65-82b9-fe40cc35e1e3"> <br>
 Use font face and size to write the code. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0b6d7a9e-777c-44d2-9c29-1528f1f1f3dd"> <br>
Let's bold our text and make it a little larger.

We can even change the angle of our text. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b5f70839-87b3-44aa-af2b-3b1c7459395a"> <br>
For example, we can tilt our text at a 25 degree angle to line it up with our data points. Let's try it.
<img width="602" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a1454c91-3559-4eab-9b7e-202e9bc8bf16"> <br>
That looks great. 

By this point, our code is getting pretty long. If you want to use less code, you can store your plot as a variable in R. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8f9672a3-7c90-436e-9726-17ab1ee21d30"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b0f467e0-3704-46eb-a5b8-94c76a948583"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ae0a8a11-55bd-4268-884f-c820553ba837"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8e758d4e-81e1-4873-a15a-28225c939694"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/77d6b4b4-f520-4bd7-97d5-afb977d25970"> <br>
As a quick reminder to create a variable in R you type the variable name then a less than sign, followed by a dash. Let's try it with the variable name p.

<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b2158858-44b5-4331-8a03-5660d18a99b0"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cf7d92ff-14b0-42c7-ad3e-abc9a26ff814"> <br>
Now, instead of writing all the code again, we can just call p and add an annotation to it like this.

You get the same result. Some people like to see every step of their code listed out in front of them. So there are advantages to doing it the longer way. It's really up to you. I just want you to know that you've got options. Hopefully, this gives you an idea of some of the ways you can customize your plots. Labels and annotations can be really helpful when it comes to highlighting important parts of your data and communicating key points. That's all for now. 

Coming up, you'll learn some useful ways to save your plots in ggplot2. See you next time.

> Question: <br>
<img width="516" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/836a2c35-c6d3-4cdb-9bd1-5ce736d9fcbc"> <br>
>> The label and annotate functions customize the look and feel of your plots.



## Adding annotations in R (Reading) 









































## Saving your visualizations (Reading)
Hi, and welcome back. 

 In this video, we'll learn how to save our plots. Saving your work so that you can access it later is so important. It lets you continue to work on it yourself or share it with others. Being able to reproduce and share your work is a key part of your future analyst role because it lets you collaborate with teammates. They can double-check your work and offer feedback to help you improve it. 

So let's save our plots. <br>
<img width="173" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b5294407-55ed-4ae3-834b-da6110737dcd"> <br>
To do this, you'll use the Export option in the plots tab of RStudio or the ggsave function provided by the ggplot2 package. 

First, we'll save our plots using the Export option. Then we'll use the ggsave function. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/75fdb888-431e-4e1a-86be-83b7e5f45386"> <br>
Let's log into RStudio Cloud. We'll load the ggplot2 package and the penguins dataset. 

<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c4ff0974-ef4f-4896-b785-9e47cff0fe37"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b348a824-bb60-4629-a6f3-2464755c78cf"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7ff6cecf-866a-49fe-a34e-d94f3f8c3fa8"> <br>
To start, let's write some code and create the plot that shows the relationship between body mass and flipper length in three penguin species.

<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a0850b7b-90b0-41ab-9db1-2df432e7b183"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/65744f54-45ee-4f60-988f-deca65530d4a"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/53bfba91-2299-41af-a6d8-5053a07ec14a"> <br>
Let's use the Export option in the plots tab to save our plot.

<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/42cba1df-f52c-4483-9751-829d966b388a"> <br>
We can save it as an image file or a PDF file. Let's try saving it as an image. There are six different options for image format, including PNG and JPEG. Let's try PNG. Next, we name our file and click Save.

<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/42cba1df-f52c-4483-9751-829d966b388a"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b54a0de6-4f03-49c7-93e0-15fdf8ac523f"> <br>
Now, if we click on the files tab, we'll find our file in the list. Let's open it up. Looks great! That covers the export option for saving a plot. Now let's check out the ggsave function. 

<img width="116" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bde14557-c550-467c-8bbb-7a4f51fc36fd"> <br>
Ggsave is a useful function for saving a plot. It defaults to saving the last plot that you displayed and uses the size of the current graphics device. Let's try saving our plot as a PNG file using ggsave. Ggsave will automatically save the plot that shows the relationship between body mass and flipper length because this is the last plot that we displayed. We have to give the file a name and say what kind of file we want to save it as. 

Let's write the code. Within the parentheses of the function we start off with a quotation mark, followed by the name of the file. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/37e6e73a-105a-456e-bf27-976700afb22d"> <br>
Let's name it Three Penguin Species. We put a period after the file name, then the type of file we want, then a closing quotation mark. Let's run it. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8f97aa01-8deb-4250-9fd5-6d0df66f4ddd"> <br>
Now, if we click on the files tab, we'll find our new file in the list. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e703b6b2-5b62-46b9-907a-8f88f4edfbda"> <br>
Let's open it up. Again, looks great. That covers the basics of saving plots. After all your hard work creating plots in ggplot2, you definitely want to remember to save them so you can access and share them later on. 

<br>

That's the end of our work on data visualization. You're off to a great start visualizing data with ggplot2. Plus the concepts we've covered are a great base for learning even more about data viz in R as you move forward. We started off by learning the basic steps for creating plots in ggplot2.

<img width="167" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/845e2497-f11b-48f8-a030-8c9760334201"> <br>
> From there, we learned how aesthetics can change the look of our plots and highlight important parts of our data. 

> We use different geoms to create different types of plots, like scatter plots and bar charts, 

> and used facet functions to show subsets of our data. 

> Then we customized our plots with labels and annotations.

 Finally, we learned how to save all our hard work so we can access and share it later on. That's a lot of ground we covered. Feel free to review the videos anytime you want and move at your own pace. It takes lots of time and practice to become familiar with new concepts and to develop new skills. 

No one gets everything right the first time around. But the more you practice, the more you'll start to feel at home in ggplot2. If it doesn't always feel easy, that's okay. That just means your mind is expanding and your skill set's getting bigger. Trust me, it's worth it. Learning ggplot2 is a game-changer for anyone interested in visualizing data. I hope you enjoyed it as much as I did. I love creating visuals in ggplot2. 

Coming up, you'll learn how to document and report your data using R. Until next time.

> Question: <br>
<img width="507" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0e12a684-a4b6-42c8-971e-7b39d864e44b"> <br>
>> In RStudio, you can find the export menu for saving plots in the plots tab. 



## Saving images without ggsave() (Reading)



































## Hands-On Activity: Annotating and saving visualizations (Practice Quiz)

















































































## Test your knowledge on annotating and saving visualizations (Practice Quiz)



























































# Moudle 4 challenge 


































***



[ Course 7 Module 4 Glossary ]()