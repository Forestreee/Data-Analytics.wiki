# Google Data Analytics Professional
# [Prepare Data for Exploration](https://www.coursera.org/learn/data-preparation/home/module/1)

# WEEK2 - Bias, credibility, privacy, ethics, and access
When data analysts work with data, they always check that the data is unbiased and credible. In this part of the course, you’ll learn how to identify different types of bias in data and how to ensure credibility in your data. You’ll also explore open data and the relationship between and importance of data ethics and data privacy.
## Learning Objectives
* Explain what is involved in reviewing data to identify bias.
* Discuss the difference between biased and unbiased data.
* Identify different types of bias including confirmation, interpretation, and observer bias.
* Discuss characteristics of credible sources of data including reference to untidy data.
* Explain the concept of open data with reference to the ongoing debate in data analytics.
* Define data ethics and data privacy.
* Explain the relationship between data ethics and data privacy.
* Demonstrate an understanding of the benefits of anonymizing data.
* Demonstrate an awareness of the accessibility issues associated with open data.

## Unbiased and objective data
### Ensuring data integrity
 In an earlier course, we talked about how to prepare data in a way that helps you tell a meaningful story. Now let's find out what comes next. Like all good tales, your data story will be filled with characters, questions, challenges, conflict, and hopefully a resolution. The trick is to avoid the conflict, overcome the challenges and answer the questions. That's what this course is all about. Here's how we'll do it. 

<img width="318" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/afb930ce-76b9-420f-9a80-f814df9846bf"> <br>
> First, you'll learn how to analyze data for bias and credibility. This is very important because even the most sound data can be skewed or misinterpreted. 

<img width="222" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/63dc1a34-2d97-47d7-9060-b4da11b617f3">
> Then we'll learn about the importance of being good and bad. Yep, just like when we were kids. But in this case, we'll be exploring good data sources and learning how to steer clear of their nemesis, bad data. 

<img width="282" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/64efb410-2c13-4be8-9f87-89d3817b3ee3">
> After that, we'll learn more about the world of data ethics, privacy and access. As more and more data becomes available, and the algorithms we create to use this data become more complex and sophisticated, new issues keep popping up. 

We need to ask questions like, who owns all this data? How much control do we have over the privacy of data? Can we use and reuse data however we want to? As a data analyst, it's important to understand data ethics and privacy because in your work, you'll make a lot of judgment calls on the correct use and application of data. 

### Bias: From questions to conclusions

<img width="220" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/658c680a-6776-4b2e-b88d-bd077f3c4c2b"> <br>
<img width="223" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d476f6e7-d3a7-42d4-b16e-acad35932569"> <br>
Let's kick things off by traveling back in time, well, in our minds at least. My real time machine's in the shop. Imagine you're back in middle school and you've entered a project for the science fair. You worked hard for weeks perfecting every element and they're about to announce the winners. You close your eyes, take a deep breath, and you hear them call your name for second place. Bummer, you really wanted that first-place trophy, but hey, you'll take the ribbon for recognition. The next day you learn the judge was the winner's uncle. How is that fair!? Can he really be expected to choose a winner fairly when his own family member is one of the contestants? He's probably biased! Maybe his niece deserved to win and maybe not.

But the point is: it's very easy to make a case for bias in that scenario. This is a super-simple example, but the truth is, we run into bias all the time in everyday life. Our brains are biologically designed to streamline thinking and make quick judgments. 

<img width="394" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/142f3e2f-e7e3-4587-8111-9b00c5a8716b"> <br>
Bias has evolved to become a preference in favor of or against a person, group of people, or thing. It can be conscious or subconscious. The good news is once we know and accept that we have bias, we can start to recognize our own patterns of thinking and learn how to manage it. It's important to know that bias can also find its way into the world of data.

<img width="367" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/c4ca595e-c101-4f62-96e2-24d483918b96"> <br>
Data bias is a type of error that systematically skews results in a certain direction. Maybe the questions on a survey had a particular slant to influence answers, or maybe the sample group wasn't truly representative of the population being studied. 
> For example, if you're going to take the median age of the US patient population with health insurance, you wouldn't just use a sample of Medicare patients who are 65 and older. 

> Bias can also happen if a sample group lacks inclusivity. For example, people with disabilities tend to be under-identified, under-represented, or excluded in mainstream health research. 

> The way you collect data can also bias a data set. For example, if you give people only a short time to answer questions, their responses will be rushed. When we're rushed, we make more mistakes, which can affect the quality of our data and create biased outcomes.

As a data analyst, you have to think about bias and fairness from the moment you start collecting data to the time you present your conclusions. After all, those conclusions can have serious implications. 
> Think about this: it's been acknowledged that clinical studies of heart health tend to include a lot more men than women. This has led to women failing to recognize symptoms and ultimately having their heart conditions go undetected and untreated. That's just one way bias can have a very real impact.

While we've come a long way in recognizing bias, it still led to you losing out to the judge's niece at that science competition. It's still influencing business decisions, health care choices and access, governmental action, and more. So we've still got work to do. Coming up, we'll show you how to identify bias in the data itself, and explore some scenarios when you may actually benefit from it.

### Biased and unbiased data
So far we've learned that the biases we have as people can end up creating biased data, we're biased when we have preferences based on our own preconceived or even subconscious notions. When data is biased, it can systematically skew results in a certain direction, making them unreliable. 

<img width="374" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/73bd0950-49a4-4765-9e82-a74760054af8"> <br>
We covered this earlier using sampling bias as an example. Sampling bias is when a sample isn't representative of the population as a whole. You can avoid this by making sure the sample is chosen at random, so that all parts of the population have an equal chance of being included. 
>  If you don't use random sampling during data collection, you end up favoring one outcome. Here's a simple way to look at it. Let's say there are 50 students in one class, and you want to know if the majority of the class prefers warm or cold weather. you decide to survey the first 10 students you meet, and based on their responses, you determine that the entire class prefers warm weather. 
>> But wait, there's some bias there. those first 10 people were all women, so only women were included in your survey. Your survey wasn't a fair representation of the entire class because it didn't include other identifiers across the gender spectrum.

<img width="346" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d521e15a-66f9-451a-9411-304ecc4bb175"> <br>
> If you'd use a more randomized sample of the population that included all genders, you'd have an unbiased sample. Unbiased sampling results in a sample that's representative of the population being measured.
>> Another great way to discover if you're working with unbiased data is to bring the results to life with visualizations. In the class example we just covered, you could visualize the number of students in the class overall, and their gender identities with a bar chart. You could then compare that to a similar bar chart showing the students you surveyed. This will help you easily identify any misalignment with your sample. 

Now that we know what bias looks like from a sampling perspective, let's explore some other types of bias, and how to recognize them.

<img width="593" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3448790e-a841-4bc0-866c-7ee7b4f66938"> <br>
<img width="841" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8e771b57-8ab5-4a56-bfbf-bf844c21432c">

### [Discussion Prompt: Accounting for bias](https://www.coursera.org/learn/data-preparation/discussionPrompt/g4GCA/accounting-for-bias)
(click the link above)


### Understanding bias in data
I may be biased, but I think learning about the good, and the bad traits of data, is pretty fascinating. Next up, we'll discover that there's lots of different types of data bias, besides sampling bias, which we covered earlier.

<img width="460" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/cbdd2ebb-587a-4c08-a7b2-0f689013aa6c"> <br>
As a quick refresher, sampling bias, is when a sample isn't representative of the population as a whole. 
> For example, if you're doing research on commuters, and only survey people walking by in the sidewalk, you'll miss out on input from people who ride bicycles, drive, or take the subway. You need all sides of the story to avoid sampling bias.

<img width="303" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d5c8fc32-ff49-4d21-a95e-41f93fb28b52"> <br>
We'll explore three more types of data bias, observer bias, interpretation bias, and confirmation bias, and we'll learn how to avoid them. 

<img width="455" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8303cee6-402d-485e-be65-f3b6b2447110"> <br>
 Let's start with observer bias, which is sometimes referred to as experimenter bias or research bias. Basically, it's the tendency for different people to observe things differently. 
>  You might remember earlier, we learned that scientists use observations a lot in their work, like when they're looking at bacteria under a microscope to gather data. While two scientists looking into the same microscope might see different things, that's observer bias.

> <img width="400" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/22b92042-65f1-47b4-87ba-d507f8f2206f"> <br>
Another time observer bias might happen is during manual blood pressure readings. Because the pressure meter is so sensitive, health care workers often get pretty different results. Usually, they'll just round up to the nearest whole number to compensate for the margin of error. But if doctors consistently round up, or down the blood pressure readings on their patients, health conditions may be missed, and any studies involving their patients wouldn't have precise, and accurate data. 

> <img width="396" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/26a2920c-79e1-4a76-87d9-f28f649e0712"> <br>
Another common type of data bias is interpretation bias. The tendency to always interpret ambiguous situations in a positive, or negative way. 
>> Here's an example. Let's say you're having lunch with a colleague, when you get a voicemail from your boss, asking you to call her back. You put the phone down in a huff, certain that she's angry, and you're on the hot seat for something. But when you play the message for your friend, he doesn't hear anger at all, he actually thinks she sounds calm and straightforward. <br>
Interpretation bias, can lead to two people seeing or hearing the exact same thing, and interpreting it in a variety of different ways, because they have different backgrounds, and experiences. <br>
Your history with your boss made you interpret the call one way, while your friend interpreted it in another way, because they're strangers. Add these interpretations to a data analysis, and you can get bias results. 

> <img width="463" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/86521325-0a81-45ea-a6df-d9ab44719158"> <br>
The last type of bias we'll cover, reminds me of the saying, people see what they want to see. That pretty much sums up confirmation bias in a nutshell. Confirmation bias, is the tendency to search for, or interpret information in a way that confirms preexisting beliefs. 
>> Someone might be so eager to confirm a gut feeling, that they only notice things that support it, ignoring all other signals. This happens all the time in everyday life. We might get our news from a certain website because the writers share our beliefs, or we socialize with people because we know that they hold similar views.

 After all, conflicting viewpoints might cause us to question our worldview, which can lead us to changing our whole belief system, and let's face, it, change is tough. But you know what's even tougher? Doing good work when you have bad data, so it's important to keep bias out of it.

<img width="236" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/87622f63-0a04-45d1-a5b4-0e4d978ca77c"> <br>
The four types of data bias we covered, sampling bias, observer bias, interpretation bias, and confirmation bias, are all unique, but they do have one thing in common. They each affect the way we collect and make sense of the data. Unfortunately, they're also just a small sample, pun intended, of the types of bias you may encounter in your career as a data analyst. <br>
But the good news is, once you know a few, you'll find yourself constantly on guard for bias in any form. It's also important to remember, that no matter what kind of data you use, all of it needs to be inspected for accuracy, and trustworthiness. 

### Practice Quiz: unbiased and objective data

<img width="590" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/10a5b17e-0f41-4159-9613-bf81bc98a682"> <br>
<img width="584" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/5c339990-dc59-4518-b561-effa6f0f4356"> <br>
<img width="586" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/78a7b5cc-5fca-46f1-84c9-a461b80642fc"> <br>
<img width="441" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/12926923-e3a4-44a2-a1c9-38185fc29a98"> <br>

## Explore data credibility
### Identifying good data sources



### What is "bad" data?



### Practice Quiz: data credibility



## Data ethics and privacy
### Introduction to data ethics



### Alex: The importance of data ethics



### Introduction to data



### Data anonymization



### Andrew: The ethical use of data



### Practice Quiz: data ethics and privacy

## Understanding open data
### Features of open data



### The open-data debate



### Andrew: Steps for ethical data use



### Sites and resources for open data



### Hands-On Activity: Kaggle datasets



### Practice quiz: open data

