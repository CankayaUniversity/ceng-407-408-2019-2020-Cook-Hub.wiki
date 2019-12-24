###  ÇANKAYA UNIVERSITY

#   Software Design Document

###  Cook Hub: Cook Recipes and Virtual Fridge 

   Evrim Tugay MUTLU-201411039

   Hasan Batuhan HASANOĞLU-201511030

   Tolga TOLLUOĞLU-201511061

   Didem ERDİVAN - 201511021

[Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/Documents/SDD-COOKHUB.edited.docx)
## Contents

[1.List of Figures](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/wiki/Software-Design-Document#list-of-figures)

[2.INTRODUCTION](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/wiki/Software-Design-Document#1introduction)

[3. Recommender System](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/wiki/Software-Design-Document#24-recommender-system)

[4.DESIGN OVERVIEW](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/wiki/Software-Design-Document#2design-overview)

[5.USE CASE REALIZATION](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/wiki/Software-Design-Document#3-use-case-realization)


 ## List of Figures

 * Figure 1 Glossary of SDD
 * Figure 2 Sequence Diagram
 * Figure 3 Activity Diagram
 * Figure 4 Class Diagram
 * Figure 5 Login Screen
 * Figure 6 Register Screen 
 * Figure 7 Home Page  
 * Figure 8 Search by Recipe                                          
 * Figure 9 Search Screen           
 * Figure 10 Search by Ingredient                                       
 * Figure 11 Search by Tag        
 * Figure 12 Shopping List			
 * Figure 13 Virtual Fridge 
 * Figure 14 Favourite Recipes
 * Figure 15 Block Diagram of System Components
 * Figure 16 Subsystem Decomposition Diagram

##  1.INTRODUCTION

### 1.1 Purpose

Aim of this document is; delineate the Project which called as Cook Hub. Cook Hub is a recipe recommendation Android application. You can create your own virtual fridge which will be used for how to cook page. Also you can find the recipes you are looking for. However, the app can also give you recommendation. But it doesn't make the same suggestions to everyone. Instead, we offer personalized meals that meet certain conditions.

### 1.2 Scope 

This software system will be an cross platform application for any people who want to use in their daily life.The system will be designed to help the user to:

* Do we have the necessary ingredients to prepare recipes? In order to answer this question, we have created a virtual fridge in which we record the already existing food in the house. 

* Search for cookable food according to virtual fridge data

* Create Diet Plan 

* Filter search by tags, ingredients or recipes

* Recommendation system according to users choices

* Create Shopping List 

### 1.3 Overview of the Document

This section provides information about the contents of the rest of the document as follows: Part 2 describes the problem and details the design of this project along with the class architecture. Part 3 displays and explains the block diagram of the system, which is designed according to use cases in SRS document.

### 1.4 Glossary

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/Glosary.png)

**Figure 1** Glossary of SDD

### 1.5 Motivation

We are a group of senior students in computer engineering department who are interested in mobile application and machine learning. We aimed to create a program that offers recipes that are suitable for people, their tastes and their health. We choose Pyhton language for development because Python is a high-level programming language that is widely used in web development, app development, analysing and computing scientific and numeric data, creating desktop GUIs, and for software development. Also Python is a cut out for our recommender system. As a framework for application we choose Kivy Framework. Kivy is a free and open source Python library for developing mobile apps and other multitouch application software with a natural user interface (NUI). Kivy released their stable version on 21 June 2019. Our database will be on MySQL. Our program development environment will be Spyder IDE. 

The target platform will be Android but our application will be cross-platform application and the development environment is Microsoft Visual Studio 2019.

## 2.DESIGN OVERVIEW

### 2.1 Problem Definition

Nowadays, most people are in a hustle. They have a busy work tempo or other daily hassle. So they neglect themselves. They don't even think about their health when preparing or eating food. At the same time, with the developing technology, people become lazy. Even when making plans, they use these high-tech machines. For examples in the evening, they even get help with what to cook at home. There are applications suggesting recipes for this. According to research on people, nowadays, time is more important than their health.

### 2.2 Architecture Design

### 2.2.1 Simulation Design Approach

### 2.2.1.1 Sequence Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/SequenceDiagram.png)

**Figure 2** Sequence Diagram

Figure 2 displays sequence diagram. The user enters information about her/his taste and health. Recommend System creates recommendations to user. Then user chooses the any recipe from recommends. I f user cooked this recipe, s/he should mark the “I cooked it” button. With this method, the following recommendations will be even more accurate and personalized.

### 2.2.1.2 Activity Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/ActivityDiagram.png)

**Figure 3** Activity Diagram

The Figure 3, shows that how the scenario generation works as an activity diagram. When the user open to the application, she/he sees the home page of the application. If user goes to search page, they can find three searching method; Search by Tag, Search by Ingredient, Search by Recipe. After searching, user reaches the accurate recipes.

### 2.2.1.3 Class Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/ClassDiagram.png)

**Figure 4** Class Diagram

Figure 4 shows the main components of system and their functions. Relationships between these tables are showed with links.

### 2.3  User Interfaces

1. Profile management

**Summary:** Users can Register, Login, Edit profile. The information that has entered in register part will help the system to recommend customized recipes.

**Actor:** User

**Precondition:** Download Cook Hub Application from app market.

**Basic Sequence:**
1. User must register if he/she doesn’t have an account.
2. User should specify the personal health information during registration.
3. User shall login to the system by entering his/her username and password. 
4. User can update his/her personal information by selecting edit profile button from user menu.

**Exception:** Database connection can be failed. 

**Post Conditions:** None 

**Priority:** Low

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/LoginUI.jpg)

**Figure 5** Login Screen 

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/RegisterUI.jpg)

**Figure 6** Register Screen 

2. What should I cook? (Home Page)

**Summary:**  This system used by registered users. The Home Page will host for several recipes which was recommend by the Cook Hub AI. Although users can search for food if they have wanted to. Users can search for food recipes by 3 ways; search by tag, search by ingredient, search by recipe. 

**Actor:** User

**Precondition:** Login the system 

**Basic Sequence:**
    1. User must login if he/she has an account.
    2. User can see the ten most popular recipes (according to user's personal information and tastes) on Home Page if s/he uses the application for the first time.
3. As the user chooses from the recipes s/he sees here, s/he will encounter even more personalized recipes each time.
4.User can update his/her personal information by selecting edit profile button from user menu.

**Exception:** None 

**Post Conditions:** None 

**Priority:** High

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/HomePageUI.jpg)

**Figure 7** Home Page

3. Search Screen

**Summary:**  Users can manually search for recipes. They can search for food recipes by 3 ways; search by tag, search by ingredient, search by recipe. The recipes presented to them as a result of the search will again be limited according to their personal information. 

**Actor:** User

**Precondition:** Click Search Button. 

**Basic Sequence:**

1. If user chooses the “Search by Recipe”, with the name of the meal s/he can reach the recipe directly.
2. If user chooses the “Search by Ingredient”, users will encounter two search methods. 
3. With “Enter Ingredients” button the user will type the material name by hand. S/he will choose the materials s/he finds. Multisearch can be done here.
4. When user click the “Virtual Fridge” button, a drop down list will be opened below. This list shows the ingredients already exist in the refrigerator. Multisearch can be done here.
5. When user click “Search”, these two methods will be combined.  
6. If user chooses the “Search by Tag”, users will encounter an eye symbol. If user clicks this eye, a pop up that shows all tags will be appear on the screen. They can choose more than one tags by clicking.
7. Also if user clicks the “Enter Tag”, they can manually add tags. Recommended recipes will be include intersection of these tags.

**Exception:** Database connection can be failed.  

**Post Conditions:** None 

**Priority:** Medium

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/SearchMainPageUI.jpg)

**Figure 9** Search Screen

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/SearchRecipeUI.jpg)

**Figure 9** Search by Recipe 

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/SearchIngredientUI.jpg)

**Figure 10** Search by Ingredient  

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/SearchTagUI.jpg)

**Figure 11** Search by Tag

4. Virtual fridge and Shopping List

**Summary:**  After all searching steps, finally user find and select a recipe to prepare.  

**Actor:** User

**Precondition:** Choose a recipe. 

**Basic Sequence:**
1. The necessary ingredients in the recipe selected by the user are compared with the ingredients in your Virtual Fridge.
2. If there are no more than 2 missing, these are automatically added to the shopping list.
3. Also shopping list can be controlled manually. You can manipulate the list by adding something (marked with a tick) or delete something (unmark).
4. When user buys the missing ingredients, then s/he should tick them from shopping list. These ingredients will be included to Virtual Fridge anymore. 
5. Users can create many shopping list by clicking the plus sign above. Then a new list will be created as a new tab.

**Exception:** Database connection can be failed.  

**Post Conditions:** None 

**Priority:** Low

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/ShoppingListUI.jpg)

**Figure 12** Shopping List

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/VirtualFridgeUI.jpg)

**Figure 13** Virtual Fridge

5. Favourite Recipes 

**Summary:**   Purpose of this page, user can click the star sign when they are on recipe screen. These starred recipes will be added to the favourite recipe list. 

**Actor:** User

**Precondition:**  Choose a recipe. 

**Basic Sequence:** 

1. Users can create many recipe list by clicking the plus sign above. Then a new list will be created as a new tab.

**Exception:**  None  

**Post Conditions:**  None 

**Priority:**  Low

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/FavouriteUI.jpg)

**Figure 14** Favourite Recipes

## 2.4 Recommender System

**Recommender System:**  A recommender system refers to a system that is capable of predicting the future preference of a set of items for a user and recommend the top items. The system will use one of the three algorithm. These are Singular Value decomposition (SVD) - Jaccard Similarity Coefficient - Naive Bayes.

**Jaccard Similarity** - The Jaccard Similarity Index (sometimes referred to as the Jaccard Similarity Coefficient) compares members for two sets to see which members are shared and which are separate. It is a test of correlation for the two data sets, varying from 0 percent to 100 percent. The higher the percentage, the more similar the two populations are. While simple to interpret, it is extremely sensitive to small sample sizes and may provide incorrect results, particularly with very small samples or data sets with missing observations.

**The Naive Bayes** - The Naive Bayes algorithm is a simple probabilistic classifier that calculates a set of probabilities by counting a given data set's frequency and value combinations. The algorithm uses Bayes theorem which claims that, given the value of the category function, all attributes are equal. This contingent presumption of freedom seldom occurs to real-world applications, hence the description as Naive yet the algorithm continues to do well and learn quickly in various supervised classification problems. Classification algorithm performance is usually examined by evaluating the classification accuracy. Since classification is often a confusing issue, the correct answer can depend on the user. Standard analysis methods to algorithms such as evaluating the overhead space and time can be used, but these strategies are typically secondary. Evaluating which is better relies on consumers understanding the problem.

**Singular Value decomposition** - SVD is used as a collaborative filtering (CF) algorithm in the context of recommendation systems. Collaborative filtering is a method for predicting a user-item pair rating based on the user's history of ratings given to the item. Most CF algorithms are based on a user-item rating matrix where each row represents a user, each column represents an item. The entries in this matrix are the ratings given to items by users.


## 3. USE CASE REALIZATION

### 3.1. Project Components

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/ComponenentDiagram.png)

**Figure 15** Block Diagram of System Components

All designed systems of the system are displayed in the block diagram in the figure. There are two main components of the system which have their own sub-systems.

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Cook-Hub/blob/master/SDDPictures/DecompositionDiagram.jpg)

**Figure 16** Subsystem Decomposition Diagram

## 4. References

* [1]	https://pandas.pydata.org/
* [2] 	https://matplotlib.org/
* [3]	https://numpy.org/ 
* [4]	The American Journal of Clinical Nutrition, Volume 103, Issue 5, May 2016, Pages 1193–       1194,
*  	Available:  https://doi.org/10.3945/ajcn.116.134221
* [5]	http: //www.google.com/insidesearch/ features / recipes /
* [6]	http://microformats.org/wiki/ recipe formats
* [7]	https://www.aclweb.org/anthology/W14-2407/
* [8]	http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.666.1434&rep=rep1&type=pdf
* [9]	https://ieeexplore.ieee.org/abstract/document/7169757
* [10]	https://help.netflix.com/en/node/100639
* [11]	The Effectiveness of a Smartphone Application on Modifying the Intakes of Macro and Micronutrients in Primary Care: A Randomized Controlled Trial. The EVIDENT II Study (10 October 2018)
* [12]	Steven S Coughlin, Mary S. Whitehead, Joyce Q Sheats, January 2016,  Smartphone Applications for Promoting Healthy Diet and Nutrition: A Literature Review
*  [13] 	Kivy – A Framework for Rapid Creation of Innovative User Interfaces 
* Available: https://www.semanticscholar.org/paper/Kivy-A-Framework-for-Rapid-Creation-of-Innovative-Virbel-Hansen/bae0df60195a86fa7fd12172b026b32ff7cfbe1b
* [14.1]	Cookpad. http://cookpad.com/ , (Accessed 20 October 2019)
* [14.2]	AllRecipes. https://www.allrecipes.com/ , (Accessed 20 October 2019)
* [14]	M. Ueda, M. Takahata, and S. Nakajima. User’s food preference extraction for cooking recipe recommendation. In Proc. of the 2nd Workshop on Semantic Personalized Information Management: Retrieval and Recommendation, 2011 
* [15]	Ulrich Sch¨afer, Frederik Arnold, Simon Ostermann, and Saskia Reifers, 2013, Ingredients and Recipe for a Robust Mobile Speech-Enabled Cooking Assistant for German
* [16]	http://www.oaijse.com/VolumeArticles/FullTextPDF/224_40.BON_VIVANT_AN_ARTIFICIAL_INTELLIGENCE_COOKING_APP.pdf
* [17]	https://loco.yahoo.co.jp/gourmet/recipes/
* [18]	https://medium.com/cookpadteam/cookpad-the-story-behind-the-platform-used-by-100-million-people-7060f7fa4833
* [19]	Brants, T.: TnT – A statistical part-of-speech tagger. In: Proc. of 6th ANLP, Seattle, Washington, pp. 224–231 (2000)Google Scholar Hamada, R., Okabe, J., Ide, I.: Cooking navi: Assistant for daily cooking in kitchen. In: Proc. of 13th ACM Int. Conf. on Multimedia, Singapore, pp. 371–374 (2005)Google Scholar
* [20]	Chouambe, L.C.: Dynamische Vokabularerweiterung für ein grammatikbasiertes Dialogsystem durch Online-Ressourcen, Studienarbeit, University of Karlsruhe (2006)Google Scholar
* [21]	Drozdzynski, W., Krieger, H.U., Piskorski, J., Schäfer, U., Xu, F.: Shallow processing with unification and typed feature structures — Foundations and applications. Künstliche Intelligenz 1, 17–23 (2004)Google Scholar
* [22]	Hamada, R., Okabe, J., Ide, I.: Cooking navi: Assistant for daily cooking in kitchen. In: Proc. of 13th ACM Int. Conf. on Multimedia, Singapore, pp. 371–374 (2005)Google Scholar
* [23] 	Martins, F.M., Pardal, J.P., Franqueira, L., Arez, P., Mamede, N.J.: Starting to cook a tutoring dialogue system. In: SLT Workshop 2008, pp. 145–148. IEEE (2008)Google Scholar
* [24] 	Petitpierre, D., Russell, G.: MMORPH – the Multext morphology program. Tech. rep., ISSCO, University of Geneva (1995)Google Scholar
* [25] 	Ribeiro, R., Batista, F., Pardal, J.P., Mamede, N.J., Pinto, H.S.: Cooking an ontology. In: Euzenat, J., Domingue, J. (eds.) AIMSA 2006. LNCS (LNAI), vol. 4183, pp. 213–221. Springer, Heidelberg (2006)CrossRefGoogle Scholar
* [26] 	Wasinger, R.: Dialog-based user interfaces featuring a home cooking assistant, University of Sydney, Australia (2001) (unpublished manuscript)Google Scholar
* [27]	https://en.wikipedia.org › wiki › Data_set
* [28]	https://en.m.wikipedia.org › wiki › Kaggle
* [29]      Pearson Correlation score [http://en.wikipedia.org/wiki/Pearson_productmoment_correlation_coefficient]


