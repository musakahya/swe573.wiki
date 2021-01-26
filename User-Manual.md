## Table of Content
* Purpose
* Audience
* Guide
* Troubleshooting
* FAQ
* Further Help
* Glossary
* Purpose

## Purpose

The main purpose of this document is to provide the end-user with a solid understanding of how Social Pill works. Even though its first version is intended to satisfy only a set of basic Twitter reporting requirements, it still comes with various functionalities that may require instructions. This user manual aims at becoming the go-to place for the ones who want to understand how to use the application and how to get support when a problem arises. For this purpose, the user manual follows a step-by-step approach by starting from setting the stage for the end-user by presenting who is expected to be the audience of the application and what is the scope of functionalities offered within its first version. After removing every confusion by setting a clear expectation with the audience and the scope, this manual continues with the guide section where each functionality is introduced in very much detail and with an end-user viewpoint. These detailed instructions are then followed by the troubleshooting section that is dedicated to warning the end-user about known and expected problems of the application and how they can be remediated while experimenting with Social Pill. After all, the manual is concluded with providing a list of frequently asked questions, which is a live platform that gets updated on a regular cadence, and the introduction of ways for getting further help for the cases where this document falls short with helping the end-user.

## Audience

The audience of the first version of this application is intended to be the members of the SWE573 class from the 2020-2021 Fall Semester. Upon completion of the internal review of the application with the class professor and the class members, the application will be publicly announced to the end-users who are interested in getting a quick report on what people are tweeting about a specific topic. Having said that the expected audience is limited to the SWE573 class professor and members, there is no physical barrier that stops someone else from accessing the application. From that point of view, the site is already made publicly available on the internet; however, everything that is communicated via this user manual and the project report target the understanding and the consumption of the class professor and the members.

## Scope

What is in the scope of this user manual is as follows:
* Guide: Instructions that explain how to use the main functionalities offered
* Troubleshooting: Known issues with the application and ways of remediating them
* FAQ: A set of questions that are most likely to be asked by an end-user
* Further Help: Ways to ask for technical support in case this file does not suffice
* Glossary: Terms that carry special meaning within the Social Pill application together with a one-sentence explanation

There are also items that are out of the scope for this user manual which mostly fall under the responsibility area of the system manual document:
* Interpretation of tweets and analysis
* Preprocessing of tweets
* Technical details of how the program works

## Guide

This section of the manual is organized around the set of activities that an end-user can perform while experimenting with Social Pill. The activities are presented in an ordered fashion that provides the reader with an understanding of the flow of the application that starts from the very beginning, where the end-user signs in to the application, to the very end where all of the available functionalities are experienced by the end-user.

### 1. Access

Application link: [https://tranquil-cliffs-31744.herokuapp.com/app](https://tranquil-cliffs-31744.herokuapp.com/app)

### 2. Login

Provide the sample user email id, test@swe573.com, in the Email Address field in the Login page, and the password that is shared with the class professor and members in the password field. After making sure that the entered information is valid, hit the Sign In button to get started.

![](https://i.ibb.co/D7H3WWs/login-with-sample.png)

Alternatively, you can also take the sign-up path by hitting the Sign-Up button and registering a new account by providing a unique email address and a valid password. Upon successful creation of the new account, you will be routed to the Home page of the application.

![](https://i.ibb.co/TqFHNQY/signup.png)

### 3. Perform a New Search

The main functionality of the Social Pill is that it lets the end-user search for a topic that is then looked upon on the Twitter platform and be summarized with different types of analysis. The entry point to this journey starts with typing in the search box that is made available on the home page of the application. It is a free text field that accepts any input provided by the end-user. 

![](https://i.ibb.co/f8gNXDY/newsearch.png)

Once the user starts typing in the search term, a message gets displayed that lets the user know that it is only hitting the Enter key that starts the searching process.

![](https://i.ibb.co/h22Qxxg/search2.png)

Hitting the enter key triggers the search process and takes the user to the next page where results are displayed. In order to pull together all the analyses, the tweets that include the word that is provided by the end-user are pulled from Twitter and also from the application database.

### 4. Your Dashboard

Before going to the result page where the results of the search process are presented, it is worth covering other functionalities that are provided within the home page of the application. One of these functionalities is the "Your Dashboard" section, which is dedicated to demonstrating useful usage metrics to the end-user. It shows how many topics searched by the logged in user and how many tweets returned as a result of the searches performed. These metrics get updated automatically and immediately upon running a new search.

![](https://i.ibb.co/f4GMW1F/your-dashboard.png)

### 5. See Search History

Another functionality provided to the end-user within the home page is the ability to see more details about the previous searches performed by the logged-in user. This information not only provides the end-user with a record of searches but also shows when the search was performed. With this, it aims at making the end user's life easier with remembering what exact words were used.

![](https://i.ibb.co/6wFK3Xr/Searchhistory.png)

### 6. Repeat a Previous Search

It is also possible to repeat a previous search by clicking the "Repeat" button from the My Search History section. This allows you to trigger a new search with fresh data for the given search term without having to do this manually from the search box again.

![](https://i.ibb.co/5TLVKyN/repeat.png)

### 7. Results

After covering every use case on the home page, now it's time to go to the result page to see the reports prepared for the given search term by making use of the Twitter data. The result page contains several different tabs each of which provides the end-user with a different level of aggregated information and analysis.

The result is made available to the end-user immediately after hitting the Enter key with a valid keyword provided in the search box area of the home page. As mentioned, results are represented with the help of different sections, which are tweets, hashtags, mentions, sentiments, word cloud, and the co-occurrence bigram graph in the order they are located on the page. Subsequent sections will provide details with respect to each one of these sections.

### 7. Tweets

The tweets tab is active when it is shown as selected.

![](https://i.ibb.co/gFkSL0K/tweets.png)

The information bar tells how many tweets are processed to prepare the data that is showcased in the Tweets tab. It also informs the end-user about the maximum number of tweets that can be returned as a result of a single query.

![](https://i.ibb.co/4ZhQ3m7/tweetsinfo.png)

As described before, every new search triggers data pull from Twitter and the database. As a result of this querying activity, a list of tweets is returned and listed in the table view presented in the Tweets screen.

![](https://i.ibb.co/h9SGPVr/Tweetslist.png)

Clicking on the See More button, which can be found in every row, opens a pop-up view where more details regarding the tweet are shared.

![](https://i.ibb.co/tX5YpnW/tweetsseemore.png)

Tweet details pop-up contains the full version of the text content of the tweet together with favorite and retweet counts. Here, the favorite count represents the number of times this tweet is favorited by other people and the retweet count represents the number of times this tweet is retweeted by other people.

![](https://i.ibb.co/SQGXwSJ/tweetdetails.png)

### 8. Hashtags
### 9. Mentions
### 10. Sentiments
### 11. Word Cloud
### 12. Bigram Graph
### 13. Logout

## Troubleshooting

## FAQ

### Further Help

### Glossary