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

<img width="222" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/63dc1a34-2d97-47d7-9060-b4da11b617f3"> <br>
> Then we'll learn about the importance of being good and bad. Yep, just like when we were kids. But in this case, we'll be exploring good data sources and learning how to steer clear of their nemesis, bad data. 

<img width="282" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/64efb410-2c13-4be8-9f87-89d3817b3ee3"> <br>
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
Hey, what's good!? No, really, I want to know: What is good? Let me put it this way. If I asked you to name a good song, I might not like it. That's because good is subjective. What I think is good and what you think is good might be different.

So what about good data sources? Are those subjective, too? In some ways they are, but luckily, there's some best practices to follow that'll help you measure the reliability of data sets before you use them. 

 I think we can all agree that we all want good data. The more high quality data we have, the more confidence we can have in our decisions. Let's learn how we can go about finding and identifying good data sources. First things first, we need to learn how to identify them. A process I like to call ROCCC, R-O-C-C-C. <br>
<img width="118" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/f142f262-0fd6-4810-9c8f-ac8210c7a2ac"> <br>
Okay. I just made that up, but I think acronyms are a really great way to help new information to stick in the brain.

<img width="190" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/55562a84-6ad9-4f2a-a787-7dc8ef20379c"> <br>
> Kicking things off is R for reliable. 
>> Like a good friend, good data sources are reliable. With this data you can trust that you're getting accurate, complete and unbiased information that's been vetted and proven fit for use. 

> Okay. Onto O. O is for original. 
>> There's a good chance you'll discover data through a second or third-party source. To make sure you're dealing with good data, be sure to validate it with the original source. 

> Time for the first C. C is for comprehensive. The best data sources contain all critical information needed to answer the question or find the solution. 
>> Think about it like this. You wouldn't want to work for a company just because you found one great online review about it. You'd research every aspect of the organization to make sure it was the right fit. It's important to do the same for your data analysis. 

> The next C is for current. The usefulness of data decreases as time passes. 
>> If you wanted to invite all current clients to a business event, you wouldn't use a 10-year-old client list. The same goes for data. The best data sources are current and relevant to the task at hand. 

> The last C is for cited. If you've ever told a friend where you heard that a new movie sequel was in the works, you've cited a source. 
>> Citing makes the information you're providing more credible. When you're choosing a data source, think about three things. Who created the data set? Is it part of a credible organization? When was the data last refreshed? 

If you have original data from a reliable organization and it's comprehensive, current, and cited, it ROCCCs!

There's lots of places that are known for having good data. Your best bet is to go with the vetted public data sets, academic papers, financial data, and governmental agency data. Now that you know how to spot the good data, which ROCCCs, you're ready to learn about the mountain of bad data and how to avoid it. 

### What is "bad" data?
<img width="201" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ff442902-770e-42b2-81d0-111209d1968f"> <br>
We learned how to identify and find good data sources. A process I ended up coining ROCCC. We found that if the data set is reliable, original, comprehensive, current and cited, it ROCCCs (or more seriously: it's good). Hopefully this is refreshing your memory. 

<img width="294" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a3121ab0-962b-4097-b256-89a022ecd7bb"> <br>
<img width="202" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/060fc4dc-3ab5-45ee-968e-9e14ff451c6b"> <br>
Now it's time to pull from what we learned about good data and apply it to today's lesson: bad data sources that don't ROCCC. They're not reliable, original, comprehensive, current or cited. Even worse, they could be flat-out wrong or filled with human error. 

<img width="125" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9c175727-e4f2-4bd9-a220-52d0eb1d4a18"> <br>
>  We'll start again with R. R is for not reliable. Bad data can't be trusted because it's inaccurate, incomplete, or biased. 
>> This could be data that has sample selection bias because it doesn't reflect the overall population. <br>
 Or it could be data visualizations and graphs that are just misleading. Check out these 2 bar graphs, for example. <br>
<img width="460" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/78fd11db-ae2c-42f5-92a3-9f5569b24a89"> <br>
 The one on the left uses a y-axis starting point of 3.14%. And the one on the right uses 0. This makes it seem like interest rates have skyrocketed over a four year period when they've actually remained pretty flat. 

<img width="107" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a4ffeece-1e40-453c-9338-c3ed4eb9f418"> <br>
> Okay, onto O. O is for not original. 
>> If you can't locate the original data source and you're just relying on second or third party information, that can signal you may need to be extra careful in understanding your data.

<img width="187" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e889a190-3221-4566-89bd-ccdf043b6aab"> <br>
> Now, C is for not comprehensive. 
>> Bad data sources are missing important information needed to answer the question or find the solution. What's worse, they may contain human error, too.

<img width="198" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7e310239-ea8d-44a7-81fb-1581214cc966"> <br>
> The next C is for not current. Bad data sources are out of date and irrelevant. >> Many respected sources refresh their data regularly, giving you confidence that it's the most current info available. For example, you can always trust Data.gov, which is home to the U.S. government's open data.

<img width="213" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/2f5a33a3-a161-42f4-8e4b-d330804bc609"> <br>
>  The last C is for not cited. If your source hasn't been cited or vetted, it's a no-go.

<img width="188" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a171dadb-2cf1-405b-87a4-5259d90c323a"> <br>
<img width="50" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3a8cbe9c-affc-4f3a-a760-20f15d8fc9ee"> <br>
So to sum up, good data should be original data from a reliable organization, comprehensive, current, and cited. It should ROCCC! 

 If you need a great reliable data source, check out the U.S. Census Bureau, which regularly updates their information. It's important for data analysts to understand and keep an eye out for bad data because it can have serious and lasting impacts. 

Whether it's an incorrect conclusion leading to one bad business decision, or inaccurate information causing processes to fail and putting populations at risk, every good solution is found by avoiding bad data. <br>
<img width="429" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0835eece-15a4-4584-91be-0af4ce5044da"> <br>
 For good data, stick with vetted public data sets, academic papers, financial data and governmental agency data. And with that, we've come to the end of our adventure with bias and credibility. 

### Practice Quiz: data credibility
<img width="519" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d087fee5-7ef1-43c5-b744-24ed8d5ca61d"> <br>
<img width="551" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e6b292e9-448d-4454-9a6f-23db9cb623d0"> <br>
<img width="585" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6150619a-a893-4fa9-a043-1070177564c1">


## Data ethics and privacy
### Introduction to data ethics
<img width="67" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/646492d4-e604-4aef-878f-14f12d86ceee"> <br>
 What comes to your mind when you think of the word, ethics? For me, it's a set of principles to live by. Most people have a personal code of ethics that helps them navigate the world. <br> 
When we're young, it could be as simple as never lie, cheat or steal, but as we get older, it's a much broader list of do's and don'ts. <br>
Our personal ethics evolve and become more rational, giving us a moral compass to use as we face life's questions, challenges, and opportunities. <br>
When we analyze data, we're also faced with questions, challenges, and opportunities, but we have to rely on more than just our personal code of ethics to address them. 

As we learned earlier, we all have our own personal biases, not to mention subconscious biases that make ethics even more difficult to navigate. <br>
<img width="107" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/df8bb172-e0ec-4bf6-8ef4-8dbce05ec18c"> <br>
 As we learned earlier, we all have our own personal biases, not to mention subconscious biases that make ethics even more difficult to navigate. That's why we have data ethics, an important aspect of analytics that we'll explore right here.

<img width="423" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/59346001-46a5-4619-8756-cafda3b9259d"> <br>
But first, let's go back to the general idea of ethics. While an exact definition is still under discussion in philosophy, one practical view is that ethics refers to well-founded standards of right and wrong that prescribe what humans ought to do, usually in terms of rights, obligations, benefits to society, fairness or specific virtues. 

Just like humans, data has standards to live up to as well. <br>
<img width="381" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/d13c0aaf-14e0-4333-b9cd-6e15c46ee8b6"> <br>
Data ethics refers to well-founded standards of right and wrong that dictate how data is collected, shared, and used. 

Since the ability to collect, share and use data in such large quantities is relatively new, the rules that regulate and govern the process are still evolving. The importance of data privacy has been recognized by governments worldwide and they started creating data protection legislation to help protect people and their data. <br>
<img width="376" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3c896bc2-efe2-436e-ba86-2d02d46de123"> <br>
The GDPR of the European Union was created to do just this. While policymakers continue their work, companies like Google have a responsibility to lead the effort and will do so in the same spirit we always have by offering products that make privacy a reality for everyone. The concept of data ethics and issues related to transparency and privacy are part of the process. 

Data ethics tries to get to the root of the accountability companies have in protecting and responsibly using the data they collect. <br> 
<img width="282" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e7062872-322e-41ef-a2ba-5f85aa606d58"> <br>
There are lots of different aspects of data ethics but we'll cover six: ownership, transaction transparency, consent, currency, privacy, and openness. 

<img width="431" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/3fafb4e7-c620-4867-a813-a19dd839a30d"> <br>
> First up is ownership. This answers the question who owns data? 
>> It isn't the organization that invested time and money collecting, storing, processing, and analyzing it. It's individuals who own the raw data they provide, and they have primary control over its usage, how it's processed and how it's shared.

<img width="399" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/ba8c2ba6-8b89-487a-ace4-e365779ad1c6"> <br>
> Next, we have transaction transparency, which is the idea that all data processing activities and algorithms should be completely explainable and understood by the individual who provides their data. 
>> This is in response to concerns over data bias, which we discussed earlier, is a type of error that systematically skews results in a certain direction. <br>
Biased outcomes can lead to negative consequences. To avoid them, it's helpful to provide transparent analysis especially to the people who share their data. This lets people judge whether the outcome is fair and unbiased and allows them to raise potential concerns.

<img width="456" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/de6818c4-620b-4d52-9cd2-7224ce6da94e"> <br>
> Now let's talk about another aspect of data ethics, consent. This is an individual's right to know explicit details about how and why their data will be used before agreeing to provide it. 
>> They should know answers to questions like why is the data being collected? How will it be used? How long will it be stored? <br> 
The best way to give consent is probably a conversation between the person providing the data and the person requesting it. But with so much activity happening online these days, consent usually just looks like a terms and conditions checkbox with links to more details. <br>
 Let's face it, not everyone clicks through to read those details. Consent is important because it prevents all populations from being unfairly targeted which is a very big deal for marginalized groups who are often disproportionately misrepresented by biased data.

<img width="457" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/9a6a6fc1-7deb-4e80-807f-803be4d4ffd9"> <br>
> Next, there's currency. Individuals should be aware of financial transactions resulting from the use of their personal data and the scale of these transactions. 
>> So if your data is helping to fund a company's efforts, you should know what those efforts are all about and be given the opportunity to opt-out. 

The last two aspects of data ethics, privacy and openness, deserve their own spotlight on this data stage. Coming up, you'll see why.


### Alex: The importance of data ethics
"Hi, I'm Alex. I'm a research scientist at Google. My team is called the Ethical AI Team. We're a group of folks that really are concerned not only about how AI, the technology operates, but how it interacts with society and how it might help or harm marginalized communities. So when we talk about data ethics, we think about, What is the good and right way of using data? What are going to be ways that are going to be uses of data that are going to be beneficial to people? <br>
When it comes to data ethics it's not just about minimizing harm, but it's actually this concept of beneficence. <br>
<img width="429" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/811e018b-e55b-4471-b636-1a2ebe5db697"> <br>
How do we actually improve the lives of people by using data? When we think about data ethics we're thinking about who's collecting the data? Why are they collecting it? How are they collecting it? And for what purpose? <br>
Because of the way that organizations have imperatives to make money, or to report to somebody, or provide some analysis, we also have to keep strongly in mind how this is actually going to benefit people at the end of the day. Are the people represented in this data going to be benefited by this? I think that's the thing you never want to lose sight of as a data scientist or a data analyst. <br>

<img width="410" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/b3140196-c242-4fcb-b208-fc36fabaab88"> <br>
  I think aspiring data analysts need to keep in mind that a lot of the data that you're going to encounter is data that comes from people. So at the end of the day, data are people. And you want to have a responsibility to those people that are represented in those data. <br>
  Second, is thinking about how to keep aspects of their data protected and private. We don't want to go through our practice thinking about data instances as something we can just throw on the web. No, there needs to be considerations about how to keep that information and likenesses, like their images, or their voices or their text. How do we keep that private? <br>
  We also need to think about how we can have mechanisms of giving users and giving consumers more control over their data. It's not going to be sufficient just to say, we collected all this data and trust us with all these data, but we need to ensure that there's actionable ways in which people can consent to giving those data and ways that they can ask for it to be revoked or removed. Data's growing, and at the same time, we need to empower people to have control over their own data. The future is that data is always growing. We haven't seen any kind of evidence that data is actually shrinking. And with the knowledge that data's growing, these issues become more and more piqued and more and more important to think about."

### Introduction to data
<img width="283" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/e4b84a18-a6db-4957-98ec-4a1afa8e77c4"> <br>
We've been exploring some important aspects of data ethics, and one of the most personal areas involves privacy. Privacy is personal. We may all define privacy in our own way, and we're all entitled to it. Whether it's family members wanting privacy when using a shared computer, a teenager wanting to share a selfie with only specific people, or a company wanting to keep their customers' credit card info secure, we're all concerned how our data is used and shared.  

<img width="385" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8eabede7-efb7-4acf-92bd-9bd769653e36"> <br>
> Data privacy is big in today's culture, so let's explore it fully. When talking about data, privacy means preserving a data subject's information and activity any time a data transaction occurs. 
>> <img width="406" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/db0b6661-5256-4c75-b812-b0d04935630c"> <br>
  This is sometimes called **information privacy or data protection**. It's all about **access, use, and collection of data**. It also covers a person's **legal right to their data**. This means someone like you or me should have protection from unauthorized access to our private data, **freedom from inappropriate use of our data**, **the right to inspect, update, or correct our data**, **ability to give consent to use our data**, and **legal right to access our data**. <br>
 For companies, it means putting privacy measures in place to **protect the individuals' data**. Data privacy is important, even if you're not someone who thinks about it on a day-to-day basis. <br>
 The importance of data privacy has been recognized by governments worldwide, and they've started creating data protection legislation to help protect people and their data. <br>
 Being able to trust companies with your data is important. It's what makes people want to use a company's product, share their information, and more.  Trust is a really big responsibility that can't be taken lightly.

<img width="349" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/7d99fae4-6241-48c9-8ef3-87fbddb44e85"> <br>
 The final aspect involving data ethics is one that's constantly being discussed. The idea of openness, free access, usage, and sharing of data. Cover in next session. 


### Data anonymization
**What is data anonymization?** <br>
You have been learning about the importance of privacy in data analytics. Now, it is time to talk about **data anonymization** and what types of data should be anonymized. **Personally identifiable information**, or **PII**, is information that can be used by itself or with other data to track down a person's identity. 

Data anonymization is the process of protecting people's private or sensitive data by eliminating that kind of information. Typically, data anonymization involves blanking, hashing, or masking personal information, often by using fixed-length codes to represent data columns, or hiding data with altered values. 

**Your role in data anonymization** <br>
Organizations have a responsibility to protect their data and the personal information that data might contain. As a data analyst, you might be expected to understand what data needs to be anonymized, but you generally wouldn't be responsible for the data anonymization itself. A rare exception might be if you work with a copy of the data for testing or development purposes. In this case, you could be required to anonymize the data before you work with it.  

**What types of data should be anonymized?** <br>
Healthcare and financial data are two of the most sensitive types of data. These industries rely a lot on data anonymization techniques. After all, the stakes are very high. That’s why data in these two industries usually goes through de-identification, which is a process used to wipe data clean of all personally identifying information.

<img width="677" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/4eb18e09-40d2-4243-8880-60a2aab0e6b1">

Data anonymization is used in just about every industry. That is why it is so important for data analysts to understand the basics. Here is a list of data that is often anonymized:

- Telephone numbers
- Names
- License plates and license numbers
- Social security numbers
- IP addresses
- Medical records
- Email addresses
- Photographs
- Account numbers

For some people, it just makes sense that this type of data should be anonymized. For others, we have to be very specific about what needs to be anonymized. Imagine a world where we all had access to each other’s addresses, account numbers, and other identifiable information. That would invade a lot of people’s privacy and make the world less safe. Data anonymization is one of the ways we can keep data private and secure!

### Andrew: The ethical use of data
"My name is Andrew. I am a senior developer advocate on the ethical AI research group at Google. As a senior developer advocate, I try and help the larger community build socially responsible AI systems. <br>
<img width="427" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/edb079a1-876a-4847-9822-5f8c6cc7b49f"> <br>
One consequence of not using this technology responsibly is the possibility of amplifying or reinforcing unfair biases. <br>
 Now these algorithms, these data sets, are often being used in settings where they are deciding the outcome. Whether it's curating content for an individual or determining whether or not they're eligible for a loan, all these different decision-making processes depend on the algorithms and the data sets that are being used in that context. And so if this were to be handled irresponsibly, then the very outcomes of these systems could potentially harm underrepresented communities, minority groups. There's a lot that the field, the industry, the community, is learning about the responsible use of data and AI. <br>
So what I try to do is I try to correlate all those different elements, whether it's working with various research groups within Google, working with various product teams at Google, engaging with the larger community. We have to go above and beyond and actually educate those that are striving to build this technology for good but may not necessarily have the resources or the institutional community wisdom to actually carry out their good intentions. <br>
So the truth of the matter is that AI, data, and any technology that's built around that, there's a lot of great benefits to that. It's improving the lives of many people out there. It's enabling us to do things we couldn't ordinarily do. It's providing us with affordances to think about other things in life. This is all the more reason why it's important that we together, collectively, not just one organization, but the entire community, and even non-technologists, too, everyone needs to be involved. That's the role of, that I play here, is that I try to help AI evolve ethically together, and to do that is contingent on the democratization of the responsible use of AI. 


### Practice Quiz: data ethics and privacy
<img width="594" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/330d0a41-b262-446e-9370-e30e5336280d"> <br>

<img width="559" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/a213cf94-6f97-4eae-9922-8f5748574e27"> <br>

<img width="598" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/8c72c3f6-5dff-4963-a108-ec3ceba4db25">


## Understanding open data
### Features of open data
There's just something so liberating about being able to find information on any subject at all on the Internet. Can't remember the 3rd line of your favorite childhood song, curious who had the most home runs in 1986, want to teach yourself sign language? Just pop open your laptop, type up some text and poof, you have what you need. <br>
Many groups think we should also have this level of access to data. There's even a global movement that believes the openness of data can transform society and how decisions are made. So far, we've talked a lot about the power of data and the importance of data ethics concerns including ownership, transaction transparency, consent, currency, and privacy. 

<img width="267" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/958919ee-1237-4be4-a90d-978220793e7b"> <br>
So far, we've talked a lot about the power of data and the importance of data ethics concerns including ownership, transaction transparency, consent, currency, and privacy.

<img width="271" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0313b4af-977b-4a87-9c99-b587262c0085"> <br>
Now, let's talk about openness. <br>
<img width="351" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/0e148a9a-75b7-4df0-ae78-edece881a583"> <br>
 When referring to data, openness refers to free access, usage and sharing of data. Sometimes we refer to this as open data, but it doesn't mean we ignore the other aspects of data ethics we covered. We should still be transparent, respect privacy, and make sure we have consent for data that's owned by others. **This just means we can access, use, and share that data if it meets these high standards.** 

<img width="108" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/6e3abca7-7842-48c9-9e42-ed88b0f8805f"> <br>
> For example, there are standards around availability and access. Open data must be available as a whole, preferably by downloading over the Internet in a convenient and modifiable form. 
>> The website data.gov is a great example. You can download science and research data for a wide range of industries in simple file formats like a spreadsheet. 

<img width="123" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/eb003536-797b-4118-9403-c2990e1cab92"> <br>
> Another standard surrounds reuse and redistribution. Open data must be provided under terms that allow reuse and redistribution including the ability to use it with other datasets.

<img width="123" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/de9157ad-902b-4c6c-9620-05cf1604f83b"> <br>
> And the last area is universal participation. Everyone must be able to use, reuse, and redistribute the data. There shouldn't be any discrimination against fields, persons, or groups. No one can place restrictions on the data like making it only available for use in a specific industry. 

Now let's talk a little more about why open data is such a great thing and how it can help you as a data analyst. One of the biggest benefits of open data is that credible databases can be used more widely. <br>
More importantly, all of that good data can be leveraged, shared, and combined with other data. Just imagine the impact that would have on scientific collaboration, research advances, analytical capacity, and decision-making. 
> For example, in human health, openness allows us to access and combine diverse data to detect diseases earlier and earlier. In government, you can help hold leaders accountable and provide better access to community services. The possibilities and benefits are almost endless. 

But of course, every big idea has its challenges. A whole lot of resources are needed to make the technological shift to open data. Interoperability is key to open data's success. <br>
<img width="347" alt="image" src="https://github.com/Forestreee/Data-Analytics/assets/127470270/deaea4ae-c0c3-40a0-93fd-954b2db654c2"> <br>
Interoperability is the ability of data systems and services to openly connect and share data.
> For example, data interoperability is important for health care information systems where multiple organizations such as hospitals, clinics, pharmacies, and laboratories need to access and share data to ensure patients get the care that they need. This is why your doctor is able to send your prescription directly to your pharmacy to fill. They have compatible databases that allow them to share information. <br>
 But this kind of interoperability requires a lot of cooperation. While there is serious potential in the open, timely, fair, and simple sharing of data, its future will depend on how effectively larger challenges are addressed. 

As a data analyst, I say the sooner the better. Speaking of which, we're going to talk more about open data and see its use in action next. 





### The open-data debate



### Andrew: Steps for ethical data use



### Sites and resources for open data



### Hands-On Activity: Kaggle datasets



### Practice quiz: open data

