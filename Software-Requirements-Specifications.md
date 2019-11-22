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

## 3.1 Interface Requirements 

There will be two interfaces in our system, one will be between user and system, and the other will be between system and database.

## 3.2 Functional Requirements

This section explains the use cases.

## 3.2.1 3.2.1	Download Cook Hub Use Case

**Use Case: **

* App Market 

* Apple Store

* Google Play Store

* Download Cook Hub

**Diagram: **

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SRSPictures/SRS1.png)