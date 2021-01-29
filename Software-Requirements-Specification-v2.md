This document, which is known as Software Requirements Specifications, aims at bringing clarity to the details of the software to be built. It starts with an introduction of the project and extends its scope to cover functional and non-functional requirements that the final product is expected to satisfy.

What is changed with the second iteration of the SRS file is as follows:

* Grammatical improvements
* Updates in the "Display Results" requirements

## Table of Contents
* [Introduction](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#1-introduction)
  * [Purpose](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#purpose)
  * [Intended audience](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#intended-audience)
  * [Project scope](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#project-scope)

* [Project Description](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#project-scope)
  * [System requirements](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#system-requirements)
  * [Constraints](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#constraints)
  * [Assumptions](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#assumptions)
  * [Definitions](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#definitions)

* [Functional Requirements](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#3-functional-requirements)
  * [Authentication and authorization](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#fr1-authentication-and-authorization)
  * [Search](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#fr2-search)
  * [Display results](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#fr3-display-results)
  * [Search history](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#fr4-search-history)
  * [Others](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#fr5-others)

* [Non-functional Requirements](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#5-non-functional-requirements)

* [Scenarios](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#5-scenarios)

* [Use Case Diagram](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#6-use-case-diagram)

* [External Interface Requirements](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#6-external-interface-requirements)
  * [User interfaces (mockups)](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#user-interfaces)
  * [Software interfaces](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#software-interfaces)

* [References](https://github.com/musakahya/swe573/wiki/Software-Requirements-Specification#7-references)

## 1. Introduction
### Purpose
To create a web based application that helps users with finding up to date social media insights for a given keyword in the form of aggregated reports or charts.
### Intended Audience
People who want to become more familiar with recent social media interactions for a given keyword, but do not have enough time to scan all entries one by one.
### Project Scope
It is a web based application that works with authenticated login. A user is able to search for any keyword and be presented with data that is pulled from the selected social media source, preprocessed, and aggregated for quick consumption. Users can see and reuse previous search terms.
## 2. Project Description
### System requirements
* Project is hosted on AWS. 
* Django framework is used for establishing front and back ends of the application. Python > v3.5 is used.
* PostgreSQL is used as the data storage facility.
### Constraints
* Time limitation: Completion of the project is scheduled for January 20, 2020, which marks the end of the fall semester.
* Budget limitation: The project needs to be completed within the free-tier usage offered by AWS.
* Data privacy limitation: No user profiling is allowed. The application must satisfy the terms of usage of the selected social media platform.
* Technology constraint: Project is to be developed with the Python Django framework.
### Assumptions
* Application is web based.
* There is already customer demand for the end product.
* User is familiar with the way the selected social media platform works.
* Maximum traffic is 100 concurrent users and the computing resources are allocated accordingly.
### Definitions
* **Priority**: Same priority scale is used throughout this file. 

  * 5 indicates that the given item is of critical importance to the success of the project and can not be left out.
  * 4 stands for an item that is important to the project success and its inclusion is highly encouraged.
  * 3 means that the item is nice to have and the project can still satisfy business requirements without its existence.
  * 2 is for describing a low priority nice to have item, that contributes to the project, but may not be included in the first iteration. 
  * 1 priority level indicates that the item's contribution to the project is minimal and should be omitted at the beginning of the project.

## 3. Functional Requirements

The product consists of four main functional activities: authentication and authorization, search, display results, search history. Other requirements that is not represented by a specific category are gathered under "Other" group.

### FR.1 Authentication and Authorization

This group of requirements ensures that authentication and authorization flow satisfy customer requirements.

| Req. # | Requirement | Priority |
| :------------- |:-------------|:-------------|
| FR.1.1      | User can log in with a valid email address and password. | 5 |
| FR.1.2      | User can create a new account by providing first name, last name, email address and password. New accounts must have a unique email address. | 4 |
| FR.1.3      | User can reset password when forgotten. Resetting the password sends an email to the account owner. | 4 |
| FR.1.4      | User can enable "Remember Me" option and stay authenticated for a predefined duration. | 1 |
| FR.1.5      | User can logout. Logging out safely terminates the current session. | 3 |

### FR.2 Search

This group of requirements contribute to the main functionality of the web application, that is searching for a keyword within the posts obtained from the given social media platform.

| Req. # | Requirement | Priority |
| :------------- |:-------------|:-------------|
| FR.2.1 | User can search for a search term in free text form.      | 5 |
| FR.2.2 | Search box displays suggested search terms after the user enters at least three characters into the search area.      | 4 |
| FR.2.3 | Suggestion mechanism works based on a dictionary source. Related words are pulled from the selected dictionary and presented to the user as suggested search terms. 5 suggested terms are displayed for a given search term at maximum.   | 4 |5 |
| FR.2.4 | Search term is looked up in the selected social media platform and derived analysis are presented to the user in results screen.     |5 |
| FR.2.5 | Search box has a placeholder text that shows example search term such as COVID-19.     | 4 |

### FR.3 Display Results

Displaying aggregated social media insights to the end user for the entered keyword is the key component of the entire initiative. This is where the web application connects to the external APIs, fetches required data, preprocesses, and aggregates it in a way that it is for end users to consume.

| Req. # | Requirement | Priority |
| :------------- |:-------------|:-------------|
| FR.3.1 | System fetches data from the selected social media platform for the given search term.      | 5 |
| FR.3.2 | System turns data into easy to consume reports and charts via preprocessing and aggregation.      | 5 |
| FR.3.3 | System identifies and highlights entities in the reports for the end-user.    | 5 |
| FR.3.4 | Offer a view where a list of recent posts for the given subject from the last 7 days is presented.      | 5 |
| FR.3.5 | Offer a view where a list of hashtags that are used most from the last 7 days is presented.     | 5 |
| FR.3.6 | Offer a view where a list of mentions that are used most from the last 7 days is presented.| 5 |
| FR.3.7 | Offer a view where a sentiment analysis of a given set of posts is provided.      | 5 |
| FR.3.8 | Offer a view where a word cloud visualization of a given set of posts is provided.      | 5 |
| FR.3.9 | Offer a view where a bigram co-occurrunce graph visualization of a given set of posts is provided.      | 5 |

### FR.4 Search History

The search history section that will be located inside the landing page gives end users the flexibility of repeating previous searches without having to remember each.

| Req. # | Requirement | Priority |
| :------------- |:-------------|:-------------|
| FR.4.1 | System saves all search actions performed by the user.    | 5 |
| FR.4.2 | User sees the last 10 keywords searched by him/her on the landing page in a tabular format.    | 5 |
| FR.4.3 | User is able to repeat a previous search by clicking the "Repeat" button.    | 5 |
| FR.4.4 | Repeating a previous search starts a fresh search for the given keyword.    | 5 |

### FR.5 Others
| Req. # | Requirement | Priority |
| :------------- |:-------------|:-------------|
| FR.5.1 | Data is updated in the back end and the user view is refreshed on a regular cadence.      | 5 |

## 4. Non-functional Requirements

Non-functional requirements are grouped under categories such as performance, security, privacy, sustainability, and usability.

| Req. # | Category | Requirement | Priority | 
| :------------- | :------------- |:-------------|:-------------|
| NFR.1.1      | Performance      | The app is able to serve 100 concurrent users. | 5 |
| NFR.1.2      | Performance      | Site is highly available to users from different regions. | 3 |
| NFR.2.1      | Security      | User credentials are kept safe and encrypted. | 5 |
| NFR.2.2      | Security      | Secret values are not hardcoded in the codebase and not shared in GitHub. | 5 |
| NFR.3.1      | Privacy      | Historical data is kept safe and private. | 5 |
| NFR.3.2      | Privacy      | No user can see other user's historical data. | 5 |
| NFR.3.3      | Privacy      | No profiling is done based on the data collected from social media. |
| NFR.4.1      | Sustainability      | Database can scale to a higher capacity. | 3 |
| NFR.4.2      | Sustainability      | Disaster recovery is planned. | 3 |
| NFR.4.3      | Sustainability      | It is easy to do future deployments. | 4 |
| NFR.4.4      | Sustainability      | Project is documented with details. | 5 |
| NFR.5.1      | Usability      | Searching is easy and doesn't require user training. | 5 |
| NFR.5.2      | Usability      | Analysis is easy to understand and readable. | 5 |

## 5. Scenarios

This section describes the main user flows that can be performed within the application.

### Scenario 1: Brand new user registers to the application and searches for a keyword
 
1. A brand new user visits the application link and is presented with a login screen
2. User signs up by clicking the Register button from the login screen
3. After completing the registration process and verifying the email address, the user is welcomed to the landing page of the application
4. User searches for a keyword by using the search box on the home page
5. Results page shows the reports and charts for the given keyword

### Scenario 2: Existing user searches for a new keyword
 
1. An existing user visits the application link and is presented with a login screen
2. User logs into via providing a valid username and a password
3. Upon successful login, the user is directed to the landing page of the application
4. User searches for a keyword by using the search box on the home page
5. Results page shows the reports and charts for the given keyword

### Scenario 3: Existing user repeats a previous search
 
1. An existing user visits the application link and is presented with a login screen
2. User logs into via providing a valid username and a password
3. Upon successful login, the user is directed to the landing page of the application
4. User navigates to the Search History section on the landing page
5. User clicks Repeat button for a search term that was previously used
6. Results page shows the reports and charts for the given keyword with up to date information