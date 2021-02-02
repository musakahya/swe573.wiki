The Social Pill application has been taken through a couple of different test steps that includes unit testing, dependency check and an end-user testing. This section presents outcomes obtained from each test initiative.

## Unit Testing

In the first iteration of the Social Pill application, unit tests are developed only for the main functionalities that are of critical importance to the server-side application. In total, the number of tests written and run are 6. All 6 of them are producing expected results and come back with OK status. Following is the list of tests that are available.
* removeUrlTestCase: It is tested whether the function that removes URLs from tweets is working correctly. The outcome is positive.
* cleanTweetsTestCase: It is tested whether other cleaning work that needs to be done on the tweets is getting completed correctly. The outcome is as expected.
* findWordsTestCase: This test case checks whether the functionality that divides a tweet into its words is working as expected. It is also coming back with a positive result.
* findMostCommonWordsTestCase: This is for validating the function that finds the most used word in a set of tweets. It is able to find it correctly.
* getTextFromTweetTestCase: This test scenario is for checking whether the function that extracts the “tweet” attribute from a Tweet object is working properly. It shows that the function is working nicely.
* queryTwitter: This test case as being one of the most critical test cases tests the connection to Twitter and whether the Social Pill application is able to get any response back from it. The test case is working properly and able to perform this check.
Following is a screenshot captured from the command line that reveals which command to use in order to get the tests run and what is the final result. As discussed above, it is seen that the command returns the OK status for all 6 of the tests.

![](https://i.ibb.co/RTb7fCg/unit.png)

Currently, unit tests only cover the server-side of the application; however, there is a strong intention for extending this scope to the client-side in the later iterations of the Social Pill application. It is planned that the client-side testing will be developed by using Enzyme and Jest libraries together, which are two well-known libraries for client-side testing.

## Dependency Check

Social Pill has its client-side built with React framework. In React, the application relies on many packages, therefore many direct and indirect dependencies. Regular audit of these dependencies play a critical role in ensuring the security of a system. In the first iteration of Social Pill, this check is performed manually by running “npm audit” command from the command line; however, in the later iterations as the application starts receiving more production usage, this testing needs to become a part of the CI/CD pipeline and be performed by dedicated tools such as Twistlock. That way Twistlock would be scanning every container that is being built and failing the build operation when there is a vulnerability detected. This ensures the health check of every container that is going to the production.
For now, this requirement is satisfied via relying on manually triggering the “npm audit” check. Following is a result obtained from the command line that says that there is no vulnerability identified for the packages and their dependencies used in the Social Pill application.

## End-user Testing

An end-user who is not involved in the development stage of the application was invited to be the early adopter of the application and provide feedback. The feedback process took three cycles where every step was an improvement based on the user feedback compared to the previous state of the application. Here, each of these three cycles are explained in detail.

### First Feedback Cycle (January 29, 2021)

The end user was not able to sign up to the application, therefore failed to sign in and test it. This was an unexpected situation that resulted in a pure negative feedback. The development team, in case the owner of this project, had to identify the root cause, fix it and restart the feedback process. This problem is tracked under the GitHub issue with the title “[Bug18] Sign up form doesn't work” that can be found at this link https://github.com/musakahya/swe573/issues/96. Upon resolution of the issue, the second iteration of the feedback process is started.

### Second Feedback Cycle (January 31, 2021)

This time the user was able to login to the application successfully. The feedback that is captured from the user with this iteration is as follows:
* The data is not loading in the home page (dashboard and search history) after using the application a while
* The Search History section in the home page is showing duplicate records for the same search term. A search term should be displayed only once with the latest search date.
* Bar charts presented in the hashtags and mentions sections are not readable as their labels get mixed up when the user screen size is relatively small.
* The pie chart in the sentiments section is shifted.
All of these items raised by the end-user is processed with the following GitHub issues. The issues are presented in the same order with the items above.
* [Enh16] Extend user session: https://github.com/musakahya/swe573/issues/107
* [Bug21] My Search History shows duplicate values: https://github.com/musakahya/swe573/issues/112
* [Bug22] Reduce columns in the bar charts in the hashtags and mentions pages: https://github.com/musakahya/swe573/issues/114
* [Bug23] Avoid shift of the chart in the sentiments page: https://github.com/musakahya/swe573/issues/116

### Third Feedback Cycle (February 1, 2021)

In the third iteration of the feedback process with the early adopter user, the user was satisfied with the way the application works and how it responds to different user actions. Besides that, the user shared that the “Topics Searched by You” metric in the Dashboard section of the Home Page is increasing upon searching the same topic more than once. This is, indeed, an expected behavior of that functionality that it lets the user know how many times they performed a search. Therefore, the decision was to keep the functionality as it is but rename it so that it avoids confusion and make it clear that the metric actually represents the number of search operations performed by the logged-in user.
