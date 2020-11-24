This document, that is known as Software Requirements Specifications, aims at bringing clarity to the details of the software to be built. It starts with an introduction of the project and extends its scope to cover functional and non-functional requirements that the final product is expected to satisfy.

## Table of Contents
1. **Introduction:** purpose, intended audience, project scope
2. **Project Description:** operating environment, constraints, assumptions
3. **External Interface Requirements:** user interfaces, software interfaces
4. **Functional Requirements**: authentication and authorization, keyword search, display results, search history, others
5. **Non-functional Requirements:** performance, security, quality

## 1. Introduction
### Purpose
To create a web based application that helps users with finding up to date social media insights for a given keyword in the form of aggregated reports or charts.
### Intended Audience
People who wants to become more familiar with recent social media interactions for a given keyword, but do not have enough time to scan all entries one by one.
### Project Scope
It is a web based application that works with authenticated login. A user is able to search for any keyword, and be presented with data that is pulled from the selected social media source, preprocessed and aggregated for quick consumption. User can see and reuse previous search terms.
## 2. Project Description
### Operating Environment
Project is hosted on AWS. Django framework is used for establishing front and back ends of the application.
### Constraints
* Time limitation: Completion of the project is scheduled to January 20, 2020, which marks the end of the fall semester.
* Budget limitation: Project needs to be completed within the free-tier usage offered by AWS.
* Data privacy limitation: No user profiling is allowed. The application must satisfy the terms of usage of the selected social media platform.
### Assumptions
* There is already customer demand for the end product.
* User is familiar with the way the selected social media platform works.
* Maximum traffic is 100 concurrent users and the computing resources are allocated accordingly.
## 3. External Interface Requirements
### User Interfaces

Pages that constitute the entire user experience are depicted as follows.

Login Page

![](https://i.ibb.co/0hxyKWJ/login.png)

Home Page

![](https://i.ibb.co/4drQBKP/landing-page.png)

Results Page

![](https://i.ibb.co/zGnH6gq/popular-people.png)

### Software Interfaces

Software components used in the development of this product is presented as follows. The architecture is still in progress.

![](https://i.ibb.co/NWmVTp8/573-Project-Architecture.jpg)

The application is expected to have interaction with the following external APIs:

* Reddit API
* Wikidata API
* TagMe API

## 4. Functional Requirements

Functional requirements are grouped under authentication and authorization, keyword search, search history, reporting and others categories.
### Authentication and Authorization
| No | Functional Requirement|
| :------------- |:-------------|
| FR1      | Unauthenticated usage is not allowed. Every user must have a valid account. |
| FR2      | User can create a new account. New accounts must have a unique email address. |
| FR3      | New accounts must use a unique email address. |
| FR4      | User can reset password when forgotten. Resetting password sends an email to the account owner. |
| FR5      | User can enable "Remember Me" option and stay authenticated for a predefined duration. |
| FR6      | There is only one type of user, that is standard user. There is no administrative role. |

### Keyword Search
| No | Functional Requirement|
| :------------- |:-------------|
| FR7 | User can search for a keyword in free text form and submits it via clicking a submit button from the landing page.      |
| FR8 | Search box displays suggested search terms after user enters at least three characters into the search area.      |
| FR9 | Selecting a suggested search term via keyboard or mouse puts that value into the search box. Clicking submit starts the search process.      |

### Display Results
| No | Functional Requirement|
| :------------- |:-------------|
| FR10 | Upon searching for a topic, user is presented with a list of recent posts for the given subject from last 7 days.      |
| FR11 | Upon searching for a topic, user is presented with a list of people who are sending most posts for the given subject from last 7 days.      |
| FR12 | Upon searching for a topic, user is presented with a list of people who are getting the most interaction for the given subject from last 7 days.    |
| FR13 | Upon searching for a topic, user is presented with a daily line chart showing the count of posts under the given topic from last 7 days.      |

### Search History
| No | Functional Requirement|
| :------------- |:-------------|
| FR14 | User sees last 10 keywords searched by him in the landing page in a tabular format.    |
| FR15 | User is able to repeat a previous search by clicking "Repeat" button.    |
| FR16 | Repeating a previous search starts a fresh search for the given keyword.    |

### Others
| No | Functional Requirement|
| :------------- |:-------------|
| FR17 | Data is updated in the back end and user view is refreshed on a regular cadence.      |

## 5. Non-functional Requirements

Non-functional requirements are grouped under performance, security, privacy, sustainability and usability categories.

### Performance
| No | Non-functional Requirement|
| :------------- |:-------------|
| NFRPE1      | The app is able to serve 100 concurrent users. |
| NFRPE2      | Site is highly available to users from different regions. |

### Security
| No | Non-functional Requirement|
| :------------- |:-------------|
| NFRSE1      | User credentials are kept safe and encrypted. |
| NFRSE2      | Secret values are not hard coded in the codebase and not shared in GitHub. |

### Privacy
| No | Non-functional Requirement|
| :------------- |:-------------|
| NFRPR1      | Historical data is kept safe and private. |
| NFRPR2      | No user can see other user's historical data. |
| NFRPR3      | No profiling is done based on the data collected from the social media. |

### Sustainability
| No | Non-functional Requirement|
| :------------- |:-------------|
| NFRSU1      | Database can scale to higher capacity. |
| NFRSU2      | Disaster recovery is planned. |
| NFRSU3      | It is easy to do future deployments. |
| NFRSU4      | Project is documented with details. |

### Usability
| No | Non-functional Requirement|
| :------------- |:-------------|
| NFRU1      | Searching is easy and doesn't require user training. |
| NFRU2      | Analysis is easy to understand and readable. |