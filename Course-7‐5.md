# Google Data Analytics Professional
# [Data Analysis with R Programming]

# WEEK5 - [Documentation and reports](https://www.coursera.org/learn/data-analysis-r/home/module/5)
When you’re ready to save and present your analysis, R has different options to consider. In this part of the course, you’ll explore R Markdown, a file format for making dynamic documents with R. You’ll find out how to format and export R Markdown, including how to incorporate R code chunks in your documents.
## Learning Objectives
* Demonstrate an understanding of how to export R Markdown notebooks
* Incorporate R code chunks into R Markdown notebooks
* Use basic formatting in R Markdown to create structure and emphasize content
* Describe the R Markdown notebooks and their use to document R programming code
* Create and outline a structure for an R Markdown notebook
* Access and use a customized R Markdown template included in an R package
* Demonstrate an understanding of the uses of R Markdown templates

# Develop documentation and reports in RStudio
## Documentation and reports 
Hi, and welcome back. We've covered a lot in our time working in R. We've learned the ins and outs of R and RStudio including how to analyze and visualize your data. 

Now, you'll learn how to document and report your work using R Markdown. <br>
<img width="577" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b018991e-cf0d-474b-a5ef-ec9cd8ed0ec1"> <br>
R Markdown is a file format for making dynamic documents with R. You can use an R Markdown file as a code notebook to save, organize, and document your analysis using code chunks, comments, and other features. When you finish your data cleaning and exploration, you can create a report in R Markdown to summarize your findings for stakeholders. 

The core of the work we do in my department involves analytics. When my team started getting bigger, we noticed we didn't have a shared language for data analysis. So, there was an effort for everyone to learn R so we could collaborate more easily. Now, everyone speaks the same programming language. We can review each other's code, which has led to more consistency and collaboration and better analysis. R Markdown reports are great for sharing knowledge. These reports let anyone from a small group of online users to a large company share and reproduce analysis. 

<img width="497" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/854275ea-df9e-4e89-a139-9a2f7b324e7c"> <br>
In this course, we'll start with an overview of R Markdown, and then we'll learn how to install R Markdown in RStudio. After that, we'll check out how to create an R Markdown document. We'll also explore the structure and components of the document, so you'll have an idea of how to use them to record and report your analysis. Next, we'll show you how to insert and edit pieces of code called chunks into your document. Finally, we'll check out the process of exporting your documentation. It's always good to have a report of the analysis you've done, both for yourself and your stakeholders. After that, we'll wrap up our time with R. Of course, your time with R can keep going and you can keep practicing. 

I hope you'll put R to good use in your future job as a data analyst too. It's a huge advantage in your career. 
<img width="534" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9a4dfc68-e9dc-4700-a96b-a02063ec8957"> <br>
Speaking of your career, when you've completed everything in our program, <br>
<img width="423" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/61a9c1b1-b57e-4561-9ba6-ee5be43a51c7"> <br>
you'll have the chance to add to or start building your portfolio by completing a case study. This is a great way to showcase all the skills you've learned so far, and stand out to future employers. We'll talk more about this project later. 

In the meantime, let's get back into the R groove. See you soon.



## Overview of R Markdown
Hi again. As a data analyst, you'll need to refer to your analysis at a moment's notice. You might need to share it with your fellow team members or a stakeholder might ask about one of your conclusions. Documenting your work makes it easy to quickly share your analysis with anyone, and that's where R Markdown comes in. 

<img width="575" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6de1f9bb-cd3a-4f16-992d-182fae8d3326"> <br>
Earlier, we learned that R Markdown is a file format for making dynamic documents with R. <br>
R Markdown lets you create a record of your analysis and conclusions in a document. It ties together your code and your report so you can share every step of your analysis. The best part is, you don't even have to leave RStudio to do this. This document will help stakeholders and team members understand what you did in your analysis to reach your conclusions. Their feedback will also help you improve your analysis. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/94cce6b4-2090-423e-a7bb-414a48ebeaf6"> <br>
R Markdown documents are written in Markdown. <br>
<img width="422" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ad8359c9-7945-45e7-94c6-eedc11397a83"> <br>
Markdown is a syntax for formatting plain text files. Using Markdown makes it easier to write and format text in your document. <br>
Markdown is also easy to read and to learn. For example, if you want to italicize a word or phrase in Markdown, 
<img width="347" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5404cd93-9b13-4efa-96ae-e8ad2ecf5e8b"> <br>
<img width="346" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/01a7b2c7-9a92-48f3-bf88-059c306fb2a0"> <br>
just add a single underscore or asterisk right before and after the word. <br>
<img width="398" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1b1f8da0-8c10-409d-ad92-6d47c371fbb5"> <br>
When you create a report of the document, the Markdown formatting is no longer visible, just the word or phrase in italics. We'll show you more formatting options soon, but they're all similar to this example. 

<br>

Basically, they're simple enough to let you focus on descriptions and explanations of your analysis without having to think too much about how to format them. <br>
<img width="516" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4e23aab0-01b0-46f0-9e29-bd8a28509ba8"> <br>
Besides text, R Markdown also includes an interactive option called an R Notebook that lets users run your code and show the graphs and charts that visualize the code. Any R Markdown document can be used as a notebook. This creates a clear overall picture of your analysis and conclusions. 

<br>

R Markdown lets you convert your files into lots of different formats too. <br>
<img width="380" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f612e305-7ec3-49d7-bceb-522222c67d09"> <br>
You can create HTML, PDF, and Word documents, or you can convert to a slide presentation or dashboard. Having these options makes it easy to share the same analysis in a variety of ways, depending on your audience. The Markdown language was originally designed for HTML output. <br>
<img width="505" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d06ff997-058a-4868-990a-c4dff628d528"> <br>
HTML is the set of markup symbols and codes used to create a web page. R Markdown has the most available features for this format, but you can get good results in any of the formats. While R Markdown is a great way to record and share your analysis, there are other options too. <br>

<img width="401" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0b15c2be-e3fe-4051-b403-8d6ea662643a"> <br>
Notebooks like Jupyter, Kaggle, and Google Colab do a lot of the same things as an R Markdown notebook, including the interactive elements. You'll read more about these options in a little bit.

 Coming up, we'll create an R Markdown document. You'll get to see this effective analysis tool in action. See you soon. 

> Question: <br>
<img width="507" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/659b348d-e05c-4db2-9ac2-42f0bb665430"> <br>
>> R Markdown is a file format for making dynamic documents with R. 

> Question2: <br>
<img width="897" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/398fe4fc-c5fb-48f9-a211-4e39f50ce9bb"> <br>
>> R notebooks are an interactive R Markdown option that allows other users to run your code and display graphs and charts that visualize that code. 



## R Markdown resources (Reading) 









































## Optional: Jupyter notebooks (Reading)

































## Using R Markdown in RStudio
Welcome back. Exploring the different tools available for analysis is one of the more fun parts of being a data analyst. By now, you've had the chance to try out tools like spreadsheets, BigQuery or other SQL tools and Tableau. 

Now we'll check out a tool you can use in RStudio, R Markdown. <br>
<img width="489" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0e7f8e31-3889-44e9-a6a5-c5df01f0efb4"> <br>
As a reminder R Markdown is a great tool for documenting your analysis at any stage. But especially when you've completed a project. Let's open up RStudio and get started with R Markdown. Feel free to follow along with the video and try it out on your own later. Or go ahead and join us now in your own RStudio account.
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2ecac8a7-9a4c-486e-b981-7824045ec93f"> <br>
 We'll first install the R Markdown package by using our install packages function and R Markdown in parentheses. <br>
<img width="607" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/251b0cb0-91b6-4812-a1a8-52f290acbc45"> <br>
As a reminder, installing packages can take some time. Bright red text may show up in your console as it installs. That's all perfectly normal. Okay, let's open up a new R Markdown or RMD file using the File menu. 
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a2eff4ee-2458-4385-9900-f2afb52d2465"> <br>
If you're working along with us and you're prompted to install packages that you'll need to open your file, go ahead and click Yes. Right away, you might notice some of the outputs available in R Markdown. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dd1e9003-8138-4fd8-8cef-c2da11b4d617"> <br>
 For now, we'll use the default HTML and document options. The other output options will also be available later. We'll add a file name and author, and then open our file. <br>
<img width="608" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c0725443-01a2-4263-bf30-d72f866064a1"> <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c0ea16c9-c519-48c7-ad97-ba1e36513fea"> <br>
Next, we'll save it so we can use it later.

<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1b5e65f1-4f87-4df4-9232-58fb192c2b29"> <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eb5f71c6-aaba-43a7-9c16-62e4904dac70"> <br>
So now we have an RMD file filled with metadata at the top and chunks of code in the gray sections. There's text in between for explaining the code and adding comments on your analysis and conclusions. This R Markdown document's in its original format. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6a0e630a-1c05-4643-9a73-debafa0145c0"> <br>
It's definitely useful and can be edited and added to, but if we want to produce a report containing all text, code and results, we need to click the knit button. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f6903ea8-279d-4086-aee1-6529b3c99c97"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c36b7b13-213d-469e-a128-9801c0ed2d2b"> <br>
Now we've got the report. It's an HTML file that you can share with others. 

<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bbbbc4f6-a619-443b-b7bd-dfd5735c635e"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/20396a28-ca6e-45e3-83b2-b89cb982c775"> <br>
Let's compare the original .rmd file with the HTML report. You can tell that the text has been transformed into a more viewer-friendly format. Also, the code chunks have all been run. And we now have their output: both the columns of data and the plot from an analysis on the cars dataset.

The report's clear and formatted in a way that's easy to follow and understand. 

> Note: <br>
<img width="422" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c91cccab-505f-4fcb-a052-40a861d81042"> <br>
>> With the HTML report shown along side the .RMD file, notice that headings in the report are created when you include one or more hashtags (#) before the heading text, such as ## Including Plots. The more hashtags used, the smaller the heading font. # Including Plots creates a Header 1 style heading whereas ## Including Plots creates a Header 2 style heading. 

We could share it with stakeholders even if they've got no experience in R. R Markdown files are definitely an effective way to complete the data analysis process. You can start your analysis in R and create a report, complete with code and visualizations, all in the same workspace. 

Coming up, we'll show you more examples of how to use R Markdown to make your documentation even more effective. Bye for now. 

> Question: <br>
<img width="896" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0e24ffd2-b1a7-4f72-9f61-c9b9361130c5"> <br>
>> Hashtags are used for headers; for example, ### Results indicates that Results is a Header 3 style heading because there three hashtags. 

> Question2: <br>
<img width="580" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ac6f57c6-2006-44f8-be5f-3d842b92725c"> <br>
>> The knit button creates a shareable HTML report of the R Markdown file. 

> Question2: <br>
<img width="617" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/497b5aff-19de-4e16-a3ff-b4009ae629bb"> <br>
>> The code chunks are run and the output appears in the HTML report.



## Hands-On Activity: Your R Markdown notebook (Practice Quiz)



















































## Test your knowledge about documentation and reports (Practice Quiz)





# Create R Markdown documents
## Structure of markdown documents 
Hello there. Earlier, we showed you how to get started using R markdown. We created a Markdown document called an RMD file, which is super useful for making and saving a final report that summarizes your data exploration and analysis findings. 

In this video, we'll check out the structure of the text in an RMD file and how you could format it to better organize and emphasize your findings. <br>
<img width="652" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d447b352-ede1-49be-90b9-19e89a11227f"> <br>
Let's go into RStudio and open the file we saved earlier called R Markdown Intro. 

(If you're working along with us and don't have a file saved, you can open up a new R Markdown or RMD file using the file menu. If you're prompted to install packages, go ahead and click Yes. Click Okay to open with the default options and then save your file.)

Now let's dig deeper into this file. We'll start at the top. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/36c2cc27-a063-4c8a-8ebd-fd7a64c6ebe4"> <br>
This is the YAML header section. <br>
<img width="444" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dc28b63c-f21c-4029-b634-afec3a0013b4"> <br>
YAML is a language for data that translates it, so it's readable. Fun fact: YAML originally stood for yet another markup language. <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8123853c-e56d-4f1e-9a5d-959ec3eb80e8"> <br>
This section is called out using three dashes on the first and last lines. This syntax automatically creates the YAML header section when it's used in an RMD file. In an RMD file, this section's basically for metadata or the data about the data in the rest of the file. The title, author, date and file type of an output are automatically included when you create a new file. There's lots of different functions and formatting options in this section. 

For now, just make sure you have at least the four details we've got in our file now. You can use the template that appears when you open the file and just edit over it. Or you can start from scratch using the three dashes to create the YAML section and the rest of the content in the file. We'll cover these steps over the next few videos and in the other program resources.

  Next, let's check out the text in the white areas of our file. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a58c8765-ec45-45c0-926c-8ba73404ba37"> <br> 
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/68068981-5793-4f26-aa70-316def418079"> 
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/bd77b19b-950f-4893-a3d9-0d0c2dae5c35"> <br>
Think of the text as a way to comment on and explain your code and analysis and any visualizations you're including. You can format the text to include links, ordered lists, equations and more. <br>
The text is formatted using Markdown, the syntax we introduced earlier. We've included a reading that shows you all of the ways to format text, as well as lots of other great Markdown tips and tricks. You'll also learn some more formatting examples in the next video.

 For now, let's try some examples that are in this file. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9da6295f-37ea-4b53-9e4e-be983efa2d85"> <br>
On line 12, there's two hashtags and a space before the words R Markdown. Hashtags are used for headers. The more hashtags, the smaller the header. The space is important as well. Otherwise RStudio won't recognize that this is a header. <br> 
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/dff661f9-50ff-4cf1-a8de-47c3cf9e5592"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1a43b4d9-3b4f-4762-bb72-72abe581024a"> <br>
Let's knit our file again. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/693d3b26-010b-4865-b87f-7d3d2e8ea3fe"> <br>
There's the R Markdown header in the HTML file. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4f517d8a-3dfc-4397-9f6c-cbe6de73fa99"> <br>
If we add two more hashtags in the dot RMD file and click knit once again, the output changes. 
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/16916659-7697-4ea5-845d-c12e54446420"> <br>
The header's now smaller. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/12adb745-1937-4472-b6ae-f379b1509cac"> <br>
We'll change it back because the original format made sense. <br>
Since this header is introducing information about R Markdown that comes in the next two paragraphs, we want to emphasize it. In the first paragraph of this section, there's a brief summary of Markdown. 
 
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/16268ac6-9aa0-407b-8495-551dfedf1e18"> <br>
There's a link in the text, and it's formatted using angle brackets. Using these brackets results in a clickable link in the output. That's a handy feature if you want to refer to any helpful links or include them as sources for your analysis. 

<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a9a88692-f39f-469c-8c0d-1741eed46110"> <br>
In the next paragraph, knit is set off with two asterisks on either side of the word. This bolds the word. Using one asterisk on either side would instead italicize the word. 

<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/da3feebd-e01f-4ff5-a607-91dafea9f163"> <br>
 Let's scroll down to the last paragraph. Here we've got some in-line code, which can be inserted directly into the text of a dot RMD file. The code appears in a gray box like the code chunks we'll talk about soon. Using in-line code like this lets you refer to the code directly as you explain it. 

<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/46f71b11-ff35-405e-981c-2c536e2f7666"> <br>
<img width="607" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1517654-5054-4308-bfb3-ae0a2b66be57"> <br>
Let's knit our file one more time. All the formatting works together to make a well designed, readable file that's easy to share with stakeholders and team members. That's it for now. But there's lots more to learn about creating your own reports. Stay tuned.

> Question: <br>
<img width="898" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0e1bb6dc-6b34-43f3-adf3-9e8ec4c569f5"> <br>
>> Hashtags are used for headers; the more hashtags, the smaller the header.

> Question2: <br>
<img width="875" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/788d9642-2474-4109-abf3-5942707de480">
>> Inline code can be inserted directly into the text of an .rmd file. 



## Using R Markdown notebooks (Discussion Prompt)



















































## Meg: Programming is empowering 
I'm Meg and I'm a product lead at Google. As a product lead, I work with designers and web developers to build features that our users will love. Specifically, I work for Kaggle, which is an online data science community for people who are learning data science and machine learning. We get to build exciting features that help people learn from data and advance in their careers. I work with designers and researchers to do studies to understand what our users want and what they need in the product, and I work with engineers to figure out exactly how to write out those requirements for the features that we decide to build. 

<img width="574" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/707d1613-5b5b-407f-8068-d679304ec4b9"> <br>
Learning any programming language is really empowering because your only limits are your creativity and your curiosity. It's really the curiosity that I have about the world that led me to research and data analysis, especially with R. I just felt it was really freeing to be able to ask a question about the world and know how I could work with data to get an answer to that question. The second thing that I think is really exciting and empowering about knowing a programming language is the transferable skills that it gives you. Then the last thing that I think is really exciting is really the community and ecosystem that comes along with it. R is really no exception when it comes to that. In fact, I think R's community is really outstanding. To have the community and that public ecosystem of resources right at your fingertips is really going to supercharge what you can do with data as a data analyst and I think that's super exciting. 

Its completely normal to feel intimidated or confused or stuck as you're first learning R. There are things that are quirky about the language, and it's not your fault. You just have to get past those things and I can promise that things will make a lot more sense, especially once you're able to start using the tidyverse. I would say stick with it. The other piece of advice I'd have is try to connect with the R community as early as possible in your R-learning journey. The thing that's just fantastic about R is the fact that its community is really vibrant, it's really welcoming and you're going to find things like people who are expert practitioners in R who are sharing their mistakes and they're willing to share their learning journey as well. I think it'll really help you see that you're not alone. I definitely had these moments where I was pretty frustrated when I was first learning R. <br>
<img width="562" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2c9a0d07-cdee-4326-8adc-d1d74895903f"> <br>
When it really clicked for me, was when I had the opportunity to use R to answer my own personal research questions. That is when you feel you have a personal vested interest in the outcome of your analysis. That feeling of reward and satisfaction when you push through is something that can help really build that momentum to keep learning.



## Even more document elements
Great to see you again. As we've explored R Markdown, we've learned how the interactive elements work. when you change something in your RMD file, RStudio automatically applies it to your report. 

In this video, we'll show you a few more formatting options for making your report more complete and dynamic. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a38750ae-8d4a-4058-9380-67755e903692"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/521a2715-2c7f-4ea6-aa4a-7b2e50797b28"> <br>
Let's go back once again to our dot RMD file called R Markdown Intro. <br>
We'll make some edits, add some elements, and then convert it to an HTML document. We'll start by adding bullets. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/47024ddb-f3d9-497a-8395-121224edf9a7"> <br>
Just like in a standard document, bullets can help you organize your content. In our file, we'll turn the list of the documents that R Markdown can author into bullet points. We use asterisks in the dot RMD file to create the bullets in the output document. We'll revise this section so that the bullet points are set up in the right way. 

Now let's check out a different way to include a link in the file. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fde78d27-a4c3-4268-8c3f-2df5b3377464"> <br>
When you're writing a report, you might want to link to the company website or to pages you used for research. Right now, in the first paragraph, we have the website URL inside of angle brackets. To embed the link in text instead, let's change the formatting. We'll start by changing the text to better fit the embedded link. Then we'll add square brackets and the word we want to embed the link in, and we'll change the angle brackets around the URL to parentheses. Both types of links work great, but some URLs are long and might clutter your report. In those cases, embedding links saves space and can look cleaner.

 Let's say you want to embed an image too. Images are good for showing your workflow or displaying visualizations you want to reference in your report. Or maybe you just want to add a GIF or another fun image. That's great. Just make sure your stakeholders will appreciate it. <br>
Let's go ahead and have some fun with this example. <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9e7ebd4a-f34a-4125-ba01-f993047e8d2b"> <br>
We'll embed an image with the plot example. Then we'll add an exclamation point and a caption for the image in square brackets. Next, we'll copy the URL for our image and paste it inside parentheses. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5f0bd0cc-dd95-40e1-a3f3-59399075e62f"> <br>
Now let's check out our finished product. <br>

<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/030cc51b-8c13-434a-86a9-4aea6cc2f5a3"> <br>
We'll view it in our browser. That way when we click the embedded link, it opens up in a new tab in the same browser. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3a8eafc2-cdb8-4726-be47-6cf7b304098d"> <br>
Here's our bullet points and our image and caption.

<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ac2b82b8-591d-4a05-b35a-1245e0128369">

<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6898e8a4-56b9-459a-b77c-5d487cff02ce"> <br>
<img width="603" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e51e0b4f-a918-4b23-878b-8550cf2449e1"> <br>
And here's our embedded link, which we can click to open the website, and there's lots more ways to format an RMD file to get it ready to turn into a complete, organized, and effective report. While reports are a key part of presenting your analysis to stakeholders, they can be just as important for your own learning, you can use dot RMD documents to keep track of your learning by including notes and linking to online resources. You can embed useful images and add bullet points too. 

Speaking of learning, let's find out more about code chunks and RMD files in the next video. See you.

> Question: <br>
<img width="892" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d1e24841-2e3b-44a2-8280-8ffea3af91a1">
>> This syntax is incorrect. The analyst should enclose the text that they want to appear in the document in brackets. The URL should be in parenthesis after that. This data analyst has switched the formatting. It should be [click here](rstudio.com).

> Question2: <br>
<img width="902" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e582caf6-5721-4f35-baf1-db14dfb6d9ab"> <br>
The correct syntax for adding an image with the caption example 1 to an RMarkdown file is ![example 1](r-project.org/logo/Rlogo.png). The syntax is an exclamation mark followed by the caption in brackets and the image URL or pathway in parentheses. 



## Test your knowledge about creating R Markdown documents (Practice Quiz)






# Understand code chunks and exports
## Code chunks
Hi again, we've learned a lot about R Markdown or RMD Files and how they can be formatted and converted into reports for stakeholders. We've also explored the YAML header and the comments, descriptions, and explanations for the analysis shown in the report. 

Now comes the heart of an RMD File. The code. <br>
<img width="318" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/88599973-7d88-4f4f-840b-ee1c8e5bc493"> <br>
Code added to an RMD File is usually called a code chunk. We've shown you these code chunks in some of the RStudio sessions we've been running. You may have noticed code chunks if you've been practicing along with us. Now we'll show you what they're all about. 

Earlier, we worked with the PalmerPenguins dataset. We ran some code to analyze the data and create visualizations. After this step, we'd probably want to set up a practice report with notes about our analysis. We'll do that here and incorporate some code and visuals. Let's start by opening up RStudio and then the script with R programming. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9a68b7b6-882f-494f-820d-878afffa632a"> <br>
The GGplot_hook file. <br>

> <img width="902" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/40b6d84d-e318-4459-b56f-9a3fd36a9746"> <br>
Note: If you would like to follow along with the video, then complete the steps below to access the **ggplot_hook.R file**: <br>
>> To start, log into your RStudio (Posit) Cloud account in a new tab. Open the project that you have been working with [this link](https://posit.cloud/content/6208304). If you haven't gone through this process already, at the top right portion of the screen you will see a "red stamp" indicating this project as a Temporary Copy. Click on the adjacent button, **Save a Permanent Copy**, and the project will be saved in your main dashboard for use with future lessons. Once that is completed, navigate to the file explorer in the bottom right and click through to access the **R script** file: **Course 7 -> Week 5 -> ggplot_hook.R** <br>
Once opened, you may follow along with the rest of the video to create an **R Markdown (.rmd)** file for sharing purposes. <br>
 
We could share this file directly with others, but it's not very effective. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/030536f0-27c8-4128-9607-f598d9ff10bc"> <br>
It's hard to read and doesn't always include any takeaways so we'll create a new.Rmd file instead. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4eaa4aea-07ca-4c34-96af-50483204a738"> <br>
 We'll add a title and author. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/27805fa1-0641-4549-955b-2d73eaf2c436"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/923d55c2-a8cc-4084-bae9-8457745dddb5"> <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6abfca8c-f0d7-4f6f-846d-426c9878776f"> <br>
Now we have two tabs in our script pane. We can toggle between them. Just like with browser tabs. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9b672920-8930-4e64-b38c-88b048316fce"> <br>
We'll save our new.Rmd file.

<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/db28e4f4-4b26-4025-9570-fdb106a15e59"> v
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9af4ffa8-164a-47ba-92ea-71aeba28d203"> <br>
This file is in the template format. We'll delete everything except the header section and start our own. We already set up the header section. We don't need to make any changes there. 

Instead of deleting, we could make edit section by section. Adding our own comments and code along the way. But deleting the file contents gives us a blank space to work in and helps us avoid potential errors from mixing our own comments and code with the pre-existing ones in the template. Before we add any code, we want to describe its purpose. The first code chunk, we'll set up our R environment by  loading our packages using the library function. <br>
<img width="612" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d741c97b-4c78-44c7-b8d3-e9743d9cc0b3"> <br>
On a new line, we'll type two hashtags to format a header for this section, followed by the header text setting up my environment. Then we'll add a note about the code. We've added apostrophes before and after tidyverse and palmerpenguins because they're the names of the packages which makes them part of the actual code. 

Now we'll add our code. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/91c3a578-d1d2-4c33-9dc7-1c14d0e6e9de"> <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fb8a8f51-e367-415a-bb3f-efc2a83b09d4"> <br> 
 RStudio has a handy code menu that we can use to insert a code chunk. There's also a button in our script pane that lets us add code chunks. This creates a gray section in our file and chunk delimiters. <br>
<img width="533" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ce225e2e-d578-4279-8279-1fe43f206f42"> <br>
A delimiter is a character that indicates the beginning or end of a data item. You could also type these delimiters directly in the file. <br>
<img width="374" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0e475a8f-3596-49ed-bc92-62dd15c7bf20"> <br>
Three backticks, followed by an r in braces to begin the code chunk and three backticks to end it. <br>
<img width="528" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0e87d0a8-014f-44f3-b85c-c366ebc8475d"> <br>
Or you could use the keyboard shortcuts, Control plus Alt plus I on a PC or Chromebook, and Command plus Option plus I on a Mac. Since we're in RStudio, the code menu works just fine. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/273901b5-354a-4e67-b688-1ed500fca42e"> <br>
Inside the first brace, we'll label our code chunk. After the R we'll add a space and then type loading packages. This adds another layer to our organization. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c1815ff9-615b-45ca-b66a-8d31224207fd"> <br>
We can now easily find this code chunk and its label using the contents menu at the bottom of our script pane.

Next, between our delimiters, we'll add our first code chunk, which we use to load our two packages. Even if they're already loaded, loading them again make sure that our packages will be updated to the latest version. We can type starting on the line after the first delimiter. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/100b6914-89c5-429d-91a0-c0929623eb6d"> <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/fa836252-02a9-41da-9322-04aaa2329fb6">

But since we also have our programming file available, we'll copy and paste from there. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4a57e9fc-e3ab-4fb5-90ae-021a1874b957"> <br>
Now we can run our code right in the file to check it for errors. There's the code output. <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f4e6ca72-0062-476b-a5c3-a9308c899d67"> <br>
We can also change our code chunk options. There's options for changing the output and for turning off warnings and messages. These are useful for when you're ready to create a final report for stakeholders. You'll have control over what you'll show them in the report. For example. if you get warnings with your output that don't impact your findings, you can turn off the warnings for stakeholders.

> Question: <br>
<img width="500" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/392ff138-8f58-45f5-8189-a61331c7d671"> <br>
>> Code added to a .rmd file is usually called a code chunk. 

<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6d4eaef5-28b6-4c4b-aae9-34f46311f91f"> <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9803f6f8-7c58-4aa0-b40e-914654b4a00c"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ff590456-c6bf-4301-a1c8-574c3f5a76e2"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/240542a4-e603-4c55-a8ee-c91341446d6f"> <br>
So the code chunks are the key to making this report a good learning tool and eventually a document worth presenting to stakeholders. 

> <img width="841" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7eaba01f-d26a-4951-9ba2-c349e3c89cf6"> <br>
**Note**: You may have noticed that the instructor had created an .html version from the R Markdown document for sharing purposes. <br>
>> In order to generate a highly structured and quality R Markdown document, you may want to review the video lecture on [_Structure of markdown_ documents](https://www.coursera.org/learn/data-analysis-r/lecture/ix21Z/structure-of-markdown-documents) before moving to the next activity.

When you have code embedded in a file and can show its output, you can provide evidence for your findings and share your sources. If you need more evidence for how R Markdown can help you document your analysis we've got it coming next. See you then. 

> Question2: <br>
<img width="923" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/93f20d6f-3333-4bd7-ac0e-9a58d3aed235">
>> The delimiter is a character that indicates the beginning or end of a data item. In RMarkdown, ```{r } and ``` can be used as delimiters for code chunks.  



## Exporting documentation
Hi again. One of the most powerful things about an R Markdown file is that you can convert it to different output types to create shareable reports. We've been focusing on HTML documents, but there are other options we can explore.

 Let's start by opening our earlier report. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b4aa61c5-00c5-43bb-9784-d9156d5cd114"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/76802e2f-75cc-46af-9e5c-e50099d6375c"> <br>
We created this report as a learning document to help you think through your code and analysis. 

For this video, imagine it's a report you need to share with stakeholders. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a3e0580e-c44c-4525-b9f6-b471a63a9f11"> <br>
The file is currently in the dot RMD format, but as we've shown, it can be converted using the Knit button. 
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8a1e9e0a-da3a-4413-88f6-467f9e11149a"> <br>
The Knit drop-down menu includes three main options: HTML, PDF, and a Word document. You can use Knit to convert your file to any of these types whenever you want, but it's good practice to wait to convert to a PDF or Word doc. Instead, stick with HTML while you're working. HTML doesn't have page breaks, so you can focus on generating content for your report and not its appearance.

The Knit button isn't the only option for converting your file. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/1586fcd1-c51b-4cdb-8835-2676aae1a595"> <br>
The YAML can be edited to change your metadata or incorporate more details. <br>
<img width="609" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4ee94e7e-3848-45b9-8a23-ecb139b73f53"> <br>
For example, we'll change our output in this file to PDF. <br>
<img width="611" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/401eb8cd-1450-49e5-bd66-f9c84fce3ad7"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/30740123-c928-490a-ba28-94325374df25"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7a22d927-8888-484a-b988-b76ddab1e8d3"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ce7fdecb-c2a0-425e-907d-9970a337e705"> <br>
<img width="610" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/44197e46-3d3f-4c48-a8de-ba881b0557f5"> <br>
When we click the Knit button to render the file and run the code, the output's in a PDF format. You know how changing the metadata can have an effect on the whole report.

<img width="542" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a70c234a-ed80-4265-9690-39f87ead9fbf"> <br>
If you need to create a certain type of document over and over or if you want to customize the appearance of your final report, you can create a template. If it's a monthly or annual report that you're creating for stakeholders, you can just run one line of code to update your data, and your report's ready. We won't cover creating a template here, but it's something you might want to learn more about on your own as you get more experience in R.

We've now explored a big part of R Markdown and R documentation. <br>
<img width="501" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/564ddb2b-70e5-4ab6-b8ea-35e7c5718e99"> <br>
We've explained what R Markdown is and how to use it in RStudio to create dot RMD files. We've checked out the structure of these files and how you can format them to make reports. We've shown you what code chunks are and how to include them in your documentation. We've shown you how to take all of that analysis plus your explanation of that analysis and transform it from a dot RMD file into a report that you can use as a learning document or share with stakeholders. 

It's a great way to wrap up the data analytics process in R and RStudio. It's nearly time for you to wrap things up in this program, but if you want to review any concepts or practice some more in RStudio, feel free to rewatch the videos anytime for some extra help. See you soon. 



## Output formats in R Markdown (Reading)


























## Hands-On Activity: Exporting your R Markdown notebook (Practice Quiz) 



























## Hands-On Activity: Using R Markdown templates (Practice Quiz)















































## Test your knowledge on code chunks (Practice Quiz)



# Module 5 challenge 






































***



[ Course 7 Module 5 Glossary ]()








































# Course wrap-up
## Course challenge