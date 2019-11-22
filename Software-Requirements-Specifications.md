###  ÇANKAYA UNIVERSITY

#   Software Requirements Specification

###  Cook Hub: Cook Recipes and Virtual Fridge 

   Evrim Tugay MUTLU-201411039

   Hasan Batuhan HASANOĞLU-201511030

   Tolga TOLLUOĞLU-201511061

   Didem ERDİVAN - 201511021

   12/11/2019



  ## List of Figures 

   Figure1 Download Cook Hub Use Case Diagram

   Figure 2 User Registration Use Case Diagram 

   Figure 3 Virtual Fridge Screen Use Case Diagram 

   Figure 4 Search a Recipe Use Case Diagram 

   Figure 5 Set Time Use Case Diagram 

   Figure 6 Shopping List Use Case Diagram 

## 1. INTRODUCTION 


### 1.1 Problem Definition 

Nowadays, most people are in a hustle. They have a busy work tempo or other daily hassle. So they neglect themselves. They don't even think about their health when preparing or eating food. At the same time, with the developing technology, people become lazy. Even when making plans, they use these high-tech machines. For examples in the evening, they even get help with what to cook at home. There are applications suggesting recipes for this. According to research on people, nowadays, time is more important than their health

### 1.2 Purpose 

The purpose of this document is to present a detailed description of the Cook Hub, an android application. It will explain the purpose and features of the system, interfaces of the system, what will the system do, the constraints under which it must operate and how the system will react to external stimuli. This document is intended for the acquirer which is the owner in this case.


### 1.3 Scope 
This software system will be an cross platform application for any people who want to use in their daily life.The system will be designed to help the user to: 

* Create virtual fridge for which food can cook 
* Search for cookable food 
* Set Timer 
* Create Diet Plan 
* Filter search by tags 
* Recommendation system according to users choices
* Create Shopping List

### 1.4 Definitions, acronyms, and abbreviations

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SRSPictures/SRSDEF2.png)

### 1.5 References

[1] Spyder: The Scientific Python Development Environment – Documentation

https://docs.spyder-ide.org/#spyder-the-scientific-python-development-environment-documentation

## 2.OVERALL DESCRIPTION 

In this part, the system allows users to add or search any desired ingredient, food or tag. In order to do this, background information about specific requirements of the system will be provided briefly. In Cook Hub the user can tag based search, ingredient based search, set timer, add ingredient in virtual fridge then the application will run along and communicate with a database server and running in between each part of the system.

### 2.1 Product Perspective 

Cook Hub is a cross platform mobile application with a database server in order to find recipe or create shopping list or create diet plan. The mobile application will work on mobile Android or IOS devices. It will have functions as data managing, machine learning and AI. When users run the application, they can use the functionalities the device. All information will be kept on database which can be accessed by users with or without login.

### 2.2 Product Functions 

Cook Hub consists of these main tasks:

* Authentication 

* Data Managing: We work with a very large data set. These data sets include recipes. We classified the characteristics of the recipe with short words that we call tag. We also use many different tags to describe the ingredients. Both of these information are stored in the data set.

* Tag based search: The user is able to search for food of his/her choice from a feature suggestion table that we provide him/her. These features are matched to the tags in the data set in the background. Thus, suggestions become more customized.

* Ingredient based search: This type of search has same logic with tag based search. The users see a list of all the materials. They mark what they want to remove from the list. Or vice versa, they mark what they want to use. They can also use this search method as follows ; marking materials that already exist at their home. So that we can help them cook without leaving the house. Via Ingredients Tags, we recommend recipes with the ingredients they want.

* Set Timer: Like alarms in kitchen appliances, we have put a set timer option into the application. We intended to be a reminder to the user during cooking.

* Add ingredient in Virtual Fridge: The users can mark materials that already exist at their home. We will use it for two purposes. First, we will offer the user recipes that he/she can make with the ingredients s/he has. Or let's say the user chose a recipe. Via this virtual fridge we will determine what is missing at home to prepare this recipe.

* Create Diet Plan: At the register stage, we asked if the user had any significant health problems. We offer even more personalized recipes to the user if these health problems are associated with nutrition.

* Create Shopping List: This is a task associated with the “Add ingredient in virtual Fridge” step. When you select a recipe, your virtual fridge and ingredients are compared. Then, this application create a shopping list of missing materials in your home.

### 2.3 Constraints, Assumptions and Dependencies 

Users of this application are any Android or IOS device user that loads this application to their devices. All of the users are in the same class, only one type of user exists. Operating environment is, as just mentioned above, is an Android OS or IOS mobile device. An android or IOS device that can support basic dependencies of the application is expected for proper user experience. On the other hand, our database server and services can operate on any OS like Windows or Ubuntu that can supply the database server’s fundamental dependencies and needs. One important constraint is privacy and security. Users should be accessing only the authenticated data.

## 3.SPECIFIC REQUIREMENTS 

In this chapter and its sections, the requirements are explained.

### 3.1 Interface Requirements 

There will be two interfaces in our system, one will be between user and system, and the other will be between system and database.

### 3.2 Functional Requirements

This section explains the use cases.

### 3.2.1 Download Cook Hub Use Case

 **Use Case:** 

* App Market 

* Apple Store

* Google Play Store

* Download Cook Hub

 **Diagram:**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SRSPictures/SRS1.png)

**Figure 1** Download Cook Hub Use Case

**Brief Description:**

Figure 1 shows participant Download Cook Hub Use Case diagram. When user opens his currently phone’s market application, he/she can download Cook Hub and start to use it.

**Initial Step-By-Step Description:**

1. User must have a smart phone in order to download and use Cook Hub application.

2. User must have select Cook Hub from his currently phone’s market application in order to download Cook Hub application.

### 3.2.2 User Registration Use Case

**Use Case:**

* User Registration
* Agree with term and Conditions
* Check Previous Password and correctness
* Login 
* Check Login Detail
* Confirm Login
* Login Failed
* Login Without Registration
* Mistyped Password

**Diagram:**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SRSPictures/SRS2.png)

**Figure 2** User Registration Use Case

**Brief Description:**

Figure 2 shows participant User Registration Use Case diagram. When the user opens the application he/she can login the application if he/she has already an account. If he/she is not has an account, can be register using the button.

**Initial Step-By-Step Description:**

1. If user has already an account (Registered User), he/she can login the application by selecting Login button. Application will look for the password through the database and confirm if user has write the password correctly. 

2. If user has not an account before he/she can create an account by using Register button. User must have, fill all the blanks with their personal information and their desired diet type in order to register the application and then must agree with term and conditions in order to success his account.

3. If user, writes a password that is not matched with account name or tried to login without registration, login will be failed.

### 3.2.3 Virtual Fridge Screen Use Case

**Use Case:**

* Add Ingredient
* Delete Ingredient
* Edit Ingredient Quantity
* Save
* Exit

**Diagram:**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SRSPictures/SRS3.png)

**Figure 3** Virtual Fridge Screen Use Case

**Brief Description:**

Figure 3 shows participant Virtual Fridge screen use case diagram. User can create his own virtual fridge which will be used for how to cook page and online marketplace page. User can select from the options which were Add Ingredient, Delete Ingredient, and Edit Ingredient Quantity, Save, Exit.

**Initial Step-By-Step Description:**

1. If user selects Add Ingredient, user will select or write the ingredients that he/she wanted to add his virtual fridge.
2. If user selects Delete Ingredient, user will remove the unwanted ingredient from his own Virtual Fridge.
3. If user selects Save, user allows program to save changes.
4. If user selects Exit, user will be back for main page.


### 3.2.4 Search a Recipe Use Case

**Use Case:**

* Search
* Search by Food
* Search by Ingredient
* With Virtual Fridge
* Without Virtual Fridge

**Diagram:**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SRSPictures/SRS4.png)

**Figure 4** Search a Recipe Use Case

**Brief Description:**

Figure 4 shows participant Search a Recipe use case diagram. User can search recipes in three ways which were; Search by Food, Search by Ingredient, Search by Tag. After the user has been select from these option and fulfil the selected option’s properties, he/she can review the result of the desired recipe/recipes.

**Initial Step-By-Step Description:**

1. User will select one of three search options.
2. If user select Search by Food option, user can review the recipes by typing their desired food and application will display the desired food’s recipe if that food’s recipe exists on the application’s database.
3. If user selects Search by Ingredient option, user can review the recipes from the application with two options which were; typing their desired ingredient by using auto-complete typing system or choosing ingredients by using multi search selecting system from among the ingredients that has been saved before on the virtual fridge by the user.
4. If user selects Search by Tag option, user can review the recipes by selecting from search criteria’s by using auto-complete typing system or multi search selecting system.
5. After the user has select one of these options and use it the application will display the desired recipe/recipes result.

### 3.2.5 Set Timer Use Case

**Use Case:**

* Set Time
* Display Hours
* Display Minutes
* Set Date
* Enable Alarm
* Disable Alarm

**Diagram:**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SRSPictures/SRS5.png)

**Figure 5** Set Timer Use Case

**Brief Description:**

Figure 5 shows participant Set Timer use case diagram. User can enable an alarm with some notifications write on it whenever he/she desires.

**Initial Step-By-Step Description:**

1. User can make an alarm by selecting the Time which have components of hours and minutes.
2. User can change or make an alarm by setting date on it. User can, enable alarm by everyday if he/she is desired this or can enable the wanted days by user has selected.
3. User can disable the alarm that he/she had done before.

### 3.2.6 Shopping List Use Case

**Use Case:**

* Manipulate Shopping lists
* Add a new shopping list
* Delete a shopping list
* Save changes
* Manipulate content of shopping lists
* Add an item
* Delete an item/items
* Check off an item/items

**Diagram:**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SRSPictures/SRS6.png)

**Figure 6** Shopping List Screen Use Case

**Brief Description:**

Figure 6 shows participant Shopping List use case diagram. User can create one or more shopping lists which will help them reduce the time on their time during shopping. After user has done the market shopping, they can select add to fridge option and all the ingredients in the list will be goes to virtual fridge automatically.

**Initial Step-By-Step Description:**

1. If user want’s to a create one or more shopping lists he/she can create one that will help in reduce their shopping time.
2. User can add or remove items in their current shopping list.
3. User can check of an item if the selected items has already in the virtual fridge or not. 
4. User can rename the shopping list that he/she has created.
5. User can switch between the shopping lists by choosing among the list names
6. User can delete the shopping lists by choosing among the list names.
7. After user has done and bought all of the shopping list items, he/she can use add to fridge button that will instantly remove all the current shopping list items and add them on the user’s own virtual fridge.

### 3.3	Non-Functional Requirements 

* System recommendation will avoid suggesting a recipe that will trigger the user’s disease or allergies that user has specified before.

* When the user searches for any recipe system will load rapidly

* System will recommend the recipe to user at least %50 similarity as the taste of the user.

* System will hold the calorie data of the each meal user has eat then calculate the average calorie of the user gain’s from his meals in a day row then system will primarily recommends foods with similar calories. To succeed with this a user must have specify the all meal they have eat at least for 7 days.

* System will check the calorie values	 of the user’s meals during the day then review the user’s average calorie per day then primarily based on recommend the recipes which has calorie’s close to the average calorie value.

* Whenever user has search for a food that will exceed the average daily calorie value, system will gives a warning. User can skip the warning if he/she wanted to review the recipe

### 3.4	Design Constraints

* We will use “agile method” and Object – Oriented Programming paradigm. 
* We will use Python as programming language. The Android version of the device should be 2.3 or higher. The system does not requires Internet connection.

### 3.5	Performance Requirements 

The Cook Hub project’s respond and match system must run smoothly without delay. Because of the non-visual contents project do not need a high system. Any user that download the Cook Hub should be able to use the system any time. The response time of the system should be 5 seconds at most.

* NETWORK: Technology GSM / HSPA / LTE/ WIFI
* DISPLAY: No minimum requirement
* PLATFORM : OS Android 4.4.2 (KitKat)
* Chipset: Qualcomm MSM8974AC Snapdragon 801
* CPU: Quad-core 2.5 GHz Krait 400
* MEMORY: 350MB
* RAM: 1GB

### 3.6	Software System Attributtes 

### 3.6.1 Portability

* Cook Hub is intended for any kind of android OS mobile platform.
* After installation there is no need for any internet connection to use the Cook Hub.

### 3.6.2 Performance

* Back-ground calculations work every time a recipe is cooked, does not stack.

### 3.6.3 Usability

* Every recipe contains multiple tags
* Every recipe contains multiple ingredents
* Every recipe contains multiple levels of calorie

### 3.6.4 Adaptability

* Dataset is fetched by the data set since the dataset is internal at phone Android OS is required.

### 3.6.5 Scalability

* Because of the offline working system every user’s information is stored at the internal storage. There is no scalability requirement


### 3.7	Safety Requirements 

People have to consider and choose their diseases and allergies before they are searching the food they liked otherwise they can take harm. While using the Cook Hub application users should have check the oven and stove frequently and care for the timer at the application to avoid unexpected results.
