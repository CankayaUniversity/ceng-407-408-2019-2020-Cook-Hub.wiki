# A Review of the Machine Learning Literature Relating to Digital Cooking Recipe Recommendation Service

Hasan Batuhan HASANOGLU, Didem ERDIVAN, Evrim Tugay MUTLU, Tolga TOLLUOGLU

c1511030@student.cankaya.edu.tr , c1511021@student.cankaya.edu.tr , c1411039@student.cankaya.edu.tr , c1511061@student.cankaya.edu.tr

Department of Computer Engineering, University of Cankaya
October 17, 2019, version 0.1



## Abstract

  Nowadays, most people are in a hustle. They have a busy work tempo or other daily hassle. So they neglect themselves. They don't even think about their health when preparing or eating food. At the same time, with the developing technology, people become lazy. Even when making plans, they use these high-tech machines. For examples in the evening, they even get help with what to cook at home. There are applications suggesting recipes for this. According to research on people, nowadays, time is more important than their health. Therefore, they prefer fast prepared meals like fastfood. And this threatens their health. Or let's say we cook at home. We can easily reach the recipes we want. The problem is that we don't know what should we eat for our health and body. At the same time, this recipe must comply with our taste. At this point, our application is created as a solution to these problems.  CookHub is a recipe recommendation  Android application. You  can find the recipes you are looking for. However, the app can also give you suggestions. But  it doesn't make the same suggestions to everyone. Instead , we offer personalized meals that meet certain conditions. For example, the health status of the person, taste, already existing materials in the house. While we were preparing this report, we reviewed the articles about Machine Learning, AI and Data Science. We also searched articles on health and diet to classify recipes that fit the health status of users.

Keywords: Health, Recipe Recommendation, Machine Learning, Data Science, Android Application, Big Data analysis, Matching Algorithms


## 1.Introduction

With the developing technology, people meet all their needs with technology. The most practical for this is the use of mobile applications. Nowadays, people care about their time and want to speed up their work. Therefore, they prefer to look at a recipe from applications rather than from a book. The data sets of the applications contain an incredible amount of data (millions of recipes). Users cannot decide which of these data to choose. CookHub is designed to help these people. We ask questions to these users at the register step. We learn their health conditions, body mass measurements, the flavors they like to eat (roughly sweet, bitter, salty, spicy, etc.) via these questions. We prepare our recommendations based on this initial information. Later, users can evaluate recipes. We now consider these evaluations as we prepare new recommendations. Of course, we teach the algorithm to do this to our machine (application). 

In order to provide diversity in our application, we have presented thousands of recipes to the user. We have done long dataset research. A dataset is a collection of data. In the case of tabular data, a dataset corresponds to one or more database tables. Each column has a certain variable and each row has a specific record. [27] We first tried to answer that question: “Where can we find datasets?” Then we came across a lot of websites. Like “FiveThirtyEight, BuzzFeed News, Kaggle, Socrata, Awesome-Public-Datasets on GitHub, Google Public Datasets, UCI Machine Learning Repository, Data.gov”.  

We chose to use “Kaggle”.  Kaggle allows users to find and publish data sets, explore and build models in a web-based data-science environment, work with other data scientists and machine learning engineers, and enter competitions to solve data science challenges. [28] Most of the datasets are available to use.  But it depends on the dataset. Some of the bigger companies have extra conditions that their data cannot be used without extra written permission. 

The data set we use contains the following information; a step-by-step description of how to prepare and cook the food, ingredients in the food, calorie information, nutritional values, cooking time and so on.

We used MySQL to hold this large data set. We chose Python to use Machine Learning effectively. In addition, we will use Pandas, Mathplotlib, Numpy, which are important Python libraries for us. Pandas is a software library for the Python programming language. it is used in computer programming, data processing and analysis. First, it provides data structures and operations for modifying tables and time series. [1] Matplotlib is a Python 2D plotting library which produces publication quality figures in a variety of hardcopy formats and interactive environments across platforms. We can generate plots, histograms, power spectra, bar charts, error charts, scatterplots, etc [2] NumPy (Numerical Python) is a mathematical library that allows us to perform scientific calculations quickly. It is based on numpy arrays. [3]

We will use these libraries together. So we can process our large data set. When we recommend new recipes to users, we consider based on their previously preferred recipes and specified health status. We describe the characteristics of the recipes with short tags. For example, spicy, with eggs, lactose-free… We also keep these tags in the data set. With these tags are made from the best match to users. We scale the matching rate of the newly proposed recipe and user information with a term called “accuracy".

The most distinctive point of our application is to care about the health of the user while finding personalized recipes. For example, a user with a lactose allergy adds this to his / her information when registering. So we offer her recipes with the label "lactose-free" while we suggest recipe. We ask a lot of questions when registering for users who want to do diet. So we want to provide him with the most suitable diet. “Who should consume what? Who should avoid what? Who should take how many calories per day?” We aim to be a recipe app that can help you to answer questions. 

Another feature of the application is a screen where you can click on the materials already available in your home. These materials of your choice will be matched to the tags in the data set in the background. And you will be offered what you can do with the materials in your home.

     We also consider users' health conditions.  We could not do this without using certain mathematical formulas and research on this topic. In order to get the best efficiency in calorie and diet, we examined similar applications that serve the same purpose. We found that all of them used a BMI Calculator. So we will use it.

     Height and weight are an important variable in nutrition. Metrics that adjust weight for height, weight, and weight-related health risks and mortality. Ideal body weight (IBW) 2 was considered as “healthy” weight. The right conditions for BMI are:

1) Adult weight increases proportionally to height squared

2) BMI is a stature-independent measure of weight

3) BMI has a good correlation with fat mass (i.e., population studies the r values are ∼0.7) [4]
