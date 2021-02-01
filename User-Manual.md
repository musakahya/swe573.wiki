## Table of Content
* [Purpose](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
* [Audience](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#audience)
* [Guide: Application](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#guide)
* [Guide: Data and Analysis](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#guide)
  * [Data Source](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#guide) 
  * [Analysis of Data](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#guide) 
  * [Example Analysis and Interpretation](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#guide) 
  * [Algorithms Used](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#guide) 
* [Troubleshooting](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#troubleshooting)
* [Further Help](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#further-help)
* [Glossary](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#glossary)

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

## Guide: Application

This section of the manual is organized around the set of activities that an end-user can perform while experimenting with Social Pill. The activities are presented in an ordered fashion that provides the reader with an understanding of the flow of the application that starts from the very beginning, where the end-user signs in to the application, to the very end where all of the available functionalities are experienced by the end-user.

**Important Notice:** Before starting to go through the different sections of the application, it is worth noting that the application is currently hosted at Heroku cloud and Heroku does stop the application after a period of time where there is no usage and restarts it when there is a user visiting the application again. Even though this situation does not impact the availability of the application, it may cause the first user who visits the application after a while experience a level of slowness. When this happens, please wait until the page load is finished. It is observed that this process may take up to 2 minutes.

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

### 8. Tweets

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

### 9. Hashtags

To navigate to the Hashtags tab, click the Hashtags button from the top menu. It can be understood that the current view is the "Hashtags" view when the Hashtag button looks selected with a purple background as follows.

![](https://i.ibb.co/2NdG1t2/hashtag.png)

The information bar reveals how many tweets are processed in an effort to gather the presented Hashtag information together.

![](https://i.ibb.co/GC2DZhV/hashtags.png)

The bar chart comes next where the top 10 hashtags used in the tweets that include the search term are displayed.

![](https://i.ibb.co/P9FnQRm/Hashtagsgraph.png)

Underneath the bar chart, there is a tabular view that goes beyond only the top 10 hashtags and displays all hashtags used in the processed tweets together with a count that represents how many times they are used.

![](https://i.ibb.co/Rz9fB5y/hashtagstable.png)

### 10. Mentions

To navigate to the Mentions tab, click the Mentions button from the top menu. It can be understood that the current view is the "Mentions" view when the Mentions button looks selected with a purple background as follows.

![](https://i.ibb.co/SQXqwWf/mentions.png)

The information bar reveals how many tweets are processed in an effort to gather the presented Mentions information together.

![](https://i.ibb.co/Pg1SsWp/mentionsinfo.png)

The bar chart comes next where the top 10 mentions used in the tweets that include the search term are displayed. As the information bar suggests, the mentions can consist of people or organizations that are tagged on these tweets with an @ mention prefix.

![](https://i.ibb.co/gVyBsRq/Mentionstable.png)

Underneath the bar chart, there is a tabular view that goes beyond only the top 10 mentions and displays all mentions used in the processed tweets together with a count that represents how many times they are used.

![](https://i.ibb.co/gZN7gbm/mentionscounts.png)

### 11. Sentiments

To navigate to the Sentiments tab, click the Sentiments button from the top menu. It can be understood that the current view is the "Sentiments" view when the Sentiments button looks selected with a purple background as follows.

![](https://i.ibb.co/FYn2Nj7/sentiments.png)

The information bar reveals how many tweets are processed in an effort to gather the presented Sentiments information together. It also brings clarity to the sentiment terminology used within the analysis such as positive, neutral, or negative polarity.

![](https://i.ibb.co/rm1FYH1/sentimentsinfo.png)

Underneath the information bar, the chart that is located on the left-hand side is a high-level, aggregated pie chart representation of the sentiments of all tweets processed. It is aimed at providing the end-user with a quick idea about the distribution of different sentiments across all tweets. Percentages that represent each category always add up to 10, which means that there is no other sentiment category than the three sentiments given in the chart.

![](https://i.ibb.co/tQgnRm8/sentimentspie.png)

On the right-hand side of the page, there is a table that shows the polarity, or sentiment score in other words, at an individual tweet level. This information is useful when analyzing a tweet and comparing its actual sentiment level with the score predicted by the algorithm.

![](https://i.ibb.co/FHyFj13/sentimentstable.png)

### 12. Word Cloud

To navigate to the Word Cloud tab, click the Word Cloud button from the top menu. It can be understood that the current view is the "Word Cloud" view when the Word Cloud button looks selected with a purple background as follows.

![](https://i.ibb.co/PrpfwLZ/wordcloud.png)

The information bar reveals how many tweets are processed in an effort to gather the presented Word Cloud information together.

![](https://i.ibb.co/09nP67v/wordcloudinfo.png)

As explained in the information bar, word cloud consists of top words that are used across tweets that include the search term. The search term is excluded from the word cloud in order to ensure that the word cloud provides enough and healthy information with the words that are used together with the original keyword.

![](https://i.ibb.co/18PXK4T/wordclouditself.png)

### 13. Bigram Graph

To navigate to the Bigram tab, click the Bigram button from the top menu. It can be understood that the current view is the "Bigram" view when the Bigram button looks selected with a purple background as follows.

![](https://i.ibb.co/CBdcC4T/bigram.png)

The information bar reveals how many tweets are processed in an effort to gather the presented Bigram information together.

![](https://i.ibb.co/F324Ltr/bigraminfo.png)

As the information bar states, the bigram graph consists of the most frequently used consecutive words that come before/after each other and the relationships between them. Hovering on a node displays the nodes that are in a relationship with it.

![](https://i.ibb.co/9pTCSqK/bigramgraph.png)

### 14. Logout

The end-user can terminate the session by clicking Sign Out button from the top right corner of the application. That clears the session cookie from the browser and ensures termination of the session safely.

![](https://i.ibb.co/C8DTKSX/signout.png)

## Guide: Data and Analysis

While the previous section is dedicated to explaining how to use the application and how it works, this part puts an extensive focus on how the data that feeds the entire application is obtained, processed, and presented back to the user. Considering that the nature of this application and what it offers heavily rely on the quality and quantity of the data, providing the reader with these details serve well the purpose of this user manual.

### Data Source
Social Pill uses Twitter API v2 as its main data source. Tweets that are obtained from this source are also saved into the application database, and used across the application; however, the entry point for any tweet always stays the same: Twitter.

There are two filters that are used while querying the data from the given source:
* Language is always English.
* Retweets are always excluded.

The application already contains data starting from January 17 and it keeps saving every new tweet searched by the user. Currently, it contains 10000 tweets from various topics.

### Analysis of Data

There are 6 main reports that can be obtained from the Social Pill application: Tweets, Hashtags, Mentions, Sentiments, Word Cloud, and Bigram Co-occurrence Graph. While the first three reports are more of a straight-through reporting on the Twitter data without requiring much analytical effort, the remaining three are products of considerably complicated data cleaning and analysis activities. The rest of this subsection is dedicated to introducing every section in detail so that the user of the reports is provided with a clear understanding with respect to which reports offer what value.

**Tweets:** This report is designed to display raw tweets to the end-user in descending order by the tweet date. It helps the end-user with getting visibility on the underlying data that goes into other reports. The report also offers to expand a tweet and see the count of favorites and retweets it received.

**Hashtags**: It is a report that shows the most frequently used hashtags within the tweets that are displayed in the Tweets section. While the top 10 hashtags are presented in a bar chart, the remaining ones are listed in a tabular view. The original search term is not removed between the hashtags intentionally considering that the end-user may be willing to see how many times the given search term is used as a hashtag. Hashtags are obtained from the entities that Twitter provides with its v2 API version.

**Mentions**: It is a report that shows the most frequently used mentions within the tweets that are displayed in the Tweets section. While the top 10 mentions are presented in a bar chart, the remaining ones are listed in a tabular view. The original search term is not removed between the mentions intentionally considering that the end-user may be willing to see how many times the given search term is used as a mention. Mentions are obtained from the entities that Twitter provides with its v2 API version.
 
**Sentiments**: This is where every single tweet is analyzed from a perspective of sentiment or feeling that it expresses. Sentiment levels are expressed with numbers that fall between 1 and -1. Here, 1 represents the positive end, -1 represents the negative end and 0 means that the tweet sounds neutral. The report consists of two elements where the chart that is on the left-hand side of the page shows an aggregated view of the sentiments expressed in all tweets that are displayed in the Tweets tab. On the right-hand side, there is a table that reveals the polarity number for each tweet so that the user is able to see the reported sentiment number at an individual tweet level. Here, considering that the sentiment analysis logic is outsourced from a Python library called TextBlob, individual polarity numbers are expected to encourage the end-user with comparing the given value with the actual sentiment that is perceived by a human and be able to have an overall estimate about the healthiness of the sentiment prediction. This act of approaching the sentiment values with a sense of suspicion is the suggested behavior when the current advancement level of the sentiment estimation is taken into consideration. It is also known that sentiments may be perceived differently based on the given context. Therefore, the end-user is recommended to consume this information after running it by a self-validation mechanism.

**Word Cloud:** This report consists of one graphical representation that visualizes the most used 100 words that are used in the tweets listed in the Tweets section. The font size of the word increases in parallel to how frequently it is used within the given set of tweets. The more frequent a word is, the more space it gets in the word cloud visualization. Here, it is also worth noting that the original search term is excluded from the word cloud knowing that its existence pushes all other words to be represented by relatively smaller font sizes.

**Bigram Co-occurrence Graph:** The word bigram stands for two words that are used consecutively in a given text. In this case, the bigram that is of interest to this document finds all of the 2-words that are used together, identify which ones are used together more frequently, and creates a relationship diagram between them. That way it becomes possible to 1) see which words are used most in bigrams and 2) how words from different bigrams relate with each other and how widely they are also used with words from a different set of bigrams. The main benefit that this representation provides to the user is a network of words that constitute the main linguistic context that is built by the tweets sent for the given search term. To be more specific with explaining how the bigram works, the nodes that are seen in the graph stand for words coming from the selected set of bigrams where the edges between nodes demonstrate which words are used together in those bigrams. If any word in any given bigram graph becomes the center of the attention, that it can be accepted as a good sign that the word carries important meaning for the context of the selected topic.

### Example Analysis and Interpretation
### Algorithms Used

As mentioned before, Social Pill offers 6 types of reports and only 3 of them - sentiments, word cloud and bigram co-occurrence - are produced as a result of analytics-heavy activities. This section aims at introducing the algorithm that is used for each of these reports step-by-step so that the reader of this user manual is provided with an understanding about how the data analysis is performed and which steps raw data takes until getting presented to the end-user in the front-end.

**Sentiments:**

The sentiment analysis that is being performed in Social Pill relies on Python's Text Blob library. In this case, the steps below will include items not only about how Social Pills makes use of this library but also how the library itself works and what its internal dynamics are.

1. Tweets that will be analyzed are sent to the sentiment() function in the views.py.
2. Three empty arrays are initiated: One for negative tweets, one for positive tweets, and one for the neutral ones.
3. Each tweet is sent to the TextBlob method that is provided by the TextBlob library.
4. TextBlob calculates the polarity and subjectivity of each word in the tweet by using its dictionary of adjectives and word scores.
5. Then, TextBlob uses a Naive Baise Classifier that is trained on the movie reviews dataset in order to produce the polarity of the entire tweet.
6. Eventually, TextBlob returns a polarity number for each tweet.
7. Tweets are added into one of the three arrays that are initialized at the beginning - negative, positive and neutral arrays - based on their polarity number.
8. All three arrays are sent to the client-side of the application for becoming the data source of the sentiment chart and data table.

**Word Cloud:**

Preparation of the word cloud visualization starts in the server-side of the application and continues on the client-side of it, hence it would be fair to say that both sides are involved in making the word cloud work for the end-user. In this section, the tasks that each side performs are presented in an order where the server-side comes first and the client-side follows it.

Server-side:

1. Once tweets are pulled from Twitter and the database, they are sent into a function called cleanTweets().
2. cleanTweets() function is responsible for cleaning the textual data by keeping the important or meaningful parts of it and removing the rest.
3. It achieves this by removing URLs from the tweet, making sure that it only contains alphanumerical characters and no special characters.
4. Once the initial cleaning of the tweets is complete, then they are sent to a function called findWords().
5. This function is tasked with extracting individual words from long sentences, or in this case tweets.
6. findWords() satisfies this requirement by splitting every tweet by its words, eliminating all words that consist of less than 3 characters, turning every letter to lower case letter, and finally eliminating stopwords from the obtained set of individual words. Here, it uses stopwords that are obtained from the nltk library.
7. After all this processing effort, all words that are obtained from all tweets are sent back to the client-side of the application.

Client-side:

1. The main role that the client-side of the application plays in this scenario is that it counts the words that are retrieved from the server-side and comes up with a list of words that are used most.
2. To do this, firstly it initializes an empty array.
3. Then, it starts going through every word that is returned from the server-side one by one and adding the new ones into the empty array and increasing the count by one. If the word already exists in the array, then it only increases the count by one without adding a duplicate of it to the array.
4. At the end of this processing, the array is ready to be sorted by the count of words in order to find which words are used most.
5. After getting the sorted version of the array, only the first 100 of them are included in the word cloud visualization in order to provide user with enough valuable but still readable information.

**Bigram Co-occurrence:**

Similar to the word cloud visualization, bigram co-occurrence report also goes through a set of processing activities that are taking place in both of the server-side and the client-side of the application. Following is a step-by-step explanation of what is the process of creating a graph out of the bigram data.

Server-side:

1. The function that is dedicated to creating bigrams is called co-occurrence. This function takes raw tweets as its input and outputs a dictionary where bigram is the key and the count of bigrams (how many times it is used) is the value.
2. The first step the function takes upon receiving the raw tweets is that it goes through a set of data cleaning activities.
3. It starts this cleaning by removing URLs and creating a list of words in every tweet in the lower case format.
4. Afterwards, it runs the list of words by the nltk's stopwords library in order to eliminate words that do not contribute to the meaning of the tweet.
5. Then, it moves on with removing mentions and short words (that are shorter than 3 letters). This is to ensure what goes into the bigram analysis provides the end-user with a meaningful outcome.
6. Later on, bigram method from the nltk library is utilized for deriving bigrams from every cleaned tweet.
7. Finally, bigrams that are captured in the previous step is fed into the counter functionality of collections library so that the count for every bigram can be obtained. Here, what is meant by the word "count" is how many times a bigram (set of consecutive words) is used within the given set of tweets.
8. Once all these preprocessing and processing activities are completed, the final outcome is sent back to the client-side of the application for visualization.

Client-side:

1. This part of the application is responsible for identifying nodes and edges that will be used in the graph after receiving the data from the server-side.
2. For this purpose, it starts with initialization two empty arrays: one for keeping nodes and the other one for keeping the start and end word of every edge. That way, it will be able to place nodes in the graph and draw the edges between the related nodes by going through the second array that already contains this information.
3. After gathering the information of nodes and edges out of the data that is sent from the server-side, the client-side inputs these two arrays into a library called d3.js that takes care of development and the visualization of the graph.

## Troubleshooting

**On the home page, spinners keep running forever with no data getting populated in "Your Dashboard" or "My Search History" sections:**

This is a known issue. Its impact is already minimized in the application, therefore an end-user is not expected to come across this issue. However, in case it occurs and becomes a pain point for the user, the way to troubleshoot the problem will be either deleting the cookies of the browser or opening the application in an incognito window.

**The font size in the word cloud is very small because the original search term takes up the most space and pushes others to be represented by quite limited space:**

This is a known issue and already fixed in the first version of the application. In case an end-user still comes across this problem, the suggested way of resolving it starting the application again in a new tab, new window, or in an incognito window. Navigating to the same word cloud screen after the restart should resolve the problem with the original search word being included in the word cloud visualization.

## Further Help

For further assistance required with Social Pill, read the [system manual document](https://github.com/musakahya/swe573/wiki/System-Manual), use this [GitHub Page](https://github.com/musakahya/swe573) or email to m.musakahya@gmail.com