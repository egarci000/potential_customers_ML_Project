#### Project overview:



A machine learning model that predicts the likelihood of any one person being a customer of the fictitious company, Radius Solutions. Radius Solutions has given me their customer data and I have to feed it to the model so it can recognize trends. Then after the training phase, the model should be able to give a number from 1 to 5 to any person or group of people we give it, 5 being most likely to be a customer and thus should be marketed to.





#### Training method:



Supervised Learning

Using a table with the names, addresses, contact\_info, occupation, age, and other relevant info for each person, and another table that has their buying habits, hobbies, past purchase histories, surveys, etc. I want to create a machine learning model that detects the likelihood of any one person in that person table being a customer of a fictitious company. Say Radius Solutions. 



The training data will have to be customer information from Radius Solutions along the stored data of each customer's hobbies, likes, occupations, ages, etc. Using this training data the model should test the likelihood of any other person being a potential customer. It should also assign them a number from 1 to 5, 5 being the most likely to be a potential customer.



#### Potential use cases:



Use the information to create 'leads' for sales team, market to these customers and the subsets which represent them, know where and how to market to that subset of customers, etc.



Data files:

people\_data.csv - 10,000 entries of various fictitious people with their relevant data attached



people\_habits - habits of those 10,000 people. Could be past purchases, hobbies, likes, dislikes, anything that could reasonably be collected in some manner, either through surveys or data scraping.



customers.csv - 5,456 entries of customer data given by Radius Solutions

customers\_habits.csv - habits of the customers of Radius Solutions



Both fed into tables in a database in MySQL for data cleaning, etc.



I'll use Claude LLM to generate the data files, and I will ask it to create realistic entries, where fields or rows may be missing, data is formatted incorrectly or in various different forms for each column, etc. I'll then have to clean the data using some sort of method.

