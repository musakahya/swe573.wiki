## Table of Content
* [Introduction](https://github.com/musakahya/swe573/wiki/Software-Design-Document#introduction)
  * [Purpose](https://github.com/musakahya/swe573/wiki/Software-Design-Document#purpose)
  * [Scope](https://github.com/musakahya/swe573/wiki/Software-Design-Document#scope)
* [Design Considerations](https://github.com/musakahya/swe573/wiki/Software-Design-Document#design-considerations)
  * [Assumptions](https://github.com/musakahya/swe573/wiki/Software-Design-Document#assumptions)
  * [Constraints](https://github.com/musakahya/swe573/wiki/Software-Design-Document#constraints)
  * [System Environment](https://github.com/musakahya/swe573/wiki/Software-Design-Document#system-environment)
* [System Architecture](https://github.com/musakahya/swe573/wiki/Software-Design-Document#system-architecture)
  * [Key Qualifications](https://github.com/musakahya/swe573/wiki/Software-Design-Document#key-qualifications)
  * [System Design](https://github.com/musakahya/swe573/wiki/Software-Design-Document#system-design)
* [Interface Design](https://github.com/musakahya/swe573/wiki/Software-Design-Document#interface-design)
  * [Mockups](https://github.com/musakahya/swe573/wiki/Software-Design-Document#mockups)
  * [Final Views](https://github.com/musakahya/swe573/wiki/Software-Design-Document#final-views)
* [UML Diagrams](https://github.com/musakahya/swe573/wiki/Software-Design-Document#uml-diagrams)

## Introduction
### Purpose
This document aims at presenting design details and decisions that are taken into consideration during the development of the Social Pill web application. Being a term project for the 2020/2021 SWE573 Fall class, the target audience of the application, as well as this document, is the professor and the members of the class. However, all of the project resources are made freely available on the internet considering that the project itself makes heavy usage of open-source resources. Therefore, anyone who is interested in the design aspect of the project can be accepted as a valid consumer of this document.

### Scope

This document is mainly scoped around explaining critical design decisions that constitute the essential building blocks of the Social Pill software. The first step taken towards this purpose is setting the stage for the high-level parameters of the design framework by revealing which assumptions and considerations are made during the design phase, and what qualifications the system environment is expected to satisfy. Following that, a detailed walk-through of the system architecture, data design, component design, and interface design is provided so that the reader of the document can get a holistic understanding of the core elements that make up the entire system.

## Design Considerations
### Assumptions

* The user is familiar with how Twitter functions.
* The user has a basic understanding of how to access and use web applications.
* The maximum website traffic is 100 users at a moment and the computing resources are allocated accordingly.
* The maximum number of tweets that can be queried from Twitter is no more than 500K in a month.

### Constraints

* The web application relies on Heroku's free plan.
* Heroku stops the application after a period of time where there is no usage and restarts it again upon a new user visiting. This may cause the first user who is coming after a while experience a slowness as the application would be rebooted by Heroku.
* The database relies on Amazon's free RDS PostgreSQL offering.
* React framework is used for building the front-end side of the application.
* Django framework is used for building the back-end side of the application.
* The application and its main functionality, which is analyzing Twitter data, purely relies on the Twitter V2 API and is subject to its free usage quota.
* The web application is subject to Heroku's container management policy. This becomes more visible when the application is visited for the first time after a while. In that case, Heroku restarts the container and it requires the end-user to spend some time waiting for the application to show up. This idle time is observed to be around 25-30 seconds on average.

### System Environment

Being a web-based application, Social Pill is always available and accessible on the internet. It can be used by any device that can connect to the internet; however, it is best experienced via a computer interface. That is mainly because the application is not built with mobile phone standards in mind. The application relies on different cloud services such as Heroku and AWS RDS PostgreSQL. It is built by joining forces of different development and deployment tools such as React, Django, and Docker.

## System Architecture

Social Pill is a cloud-based web application that follows well-known design strategies by adapting modern development tools that establish a scalable, sustainable, reliable infrastructure. This particular section is dedicated to explaining the reflection of each one of these "-ilities" in specific of this project and revealing the essentials of the architectural design of Social Pill with the help of various UML diagrams.

### Key Qualifications
**Scalability:** Social Pill is the end product of the work that has been conducted for the term project of the SWE573 class. As its usage and purposes are only limited to the class requirements at the moment, it is supported and deployed with a minimal set of resources. However, it is designed with a mindset of introducing enough flexibility to the system so that the chance of expanding the resources when needed always remains on the table and the owner or customer of the application can always reorganize the resources based on the changing demand. Therefore, scalability is accepted as one of the key qualifications that the product is expected to satisfy and the system development and deployment were realized by taking this requirement into consideration. The most visible reflection of the scalability rule on the technical architecture of the application is setting up all resources cloud-based and inside Docker containers. What these provide is flexibility with the management of the resources by scaling up or down them based on the fluctuating demand.

**Sustainability:** Even though the product comes to life as an outcome of a school class that is subject to a limited timeframe, the application is planned to be built in a way that its future maintenance is possible and easy for the maintainers of the application. That being the reason, the entire project, starting from the requirements gathering to the completion of the development and the deployment are tracked, saved and documented in the well-known source control and collaboration platform, GitHub. This way it is made possible that the project can always be maintained or extended to further use cases by wasting almost no time by referring to the resources that are already captured in the GitHub repository.

**Reliability:** As this is a web application that directly targets and serves end-users, the reliability of the service has been considered as a top priority during the setup of the project. The reliability word here mainly represents the need for ensuring data privacy, information security, and compliance with regulatory data privacy laws. In order to satisfy this level of reliability, the application is designed to keep minimal information about the user using it. The data flow within the system is also designed carefully by paying special attention to not collecting or keeping any personally identifiable information for the user of the application or the owner of the tweets presented in the application.

### System Design

After presenting the key qualifications that the system is built upon, now it's time to provide insights with respect to the architectural development of the desired functionalities, and this is achieved by taking a deep dive into the building blocks that constitute the entirety of the system. For this purpose, the following system context diagram is presented to the reader's attention in order to provide visibility on how the system looks like from a bird's eye view and what elements it consists of. The following sections that are coming after the diagram will help making more progress towards getting familiar with the architecture of the system.

**System Context Diagram**
![](https://i.ibb.co/Byw653h/Blank-diagram.png)

## Interface Design

User interfaces of the Social Pill application are produced in an iterative manner. In the first iteration, mockup views are developed based on the requirements obtained from the customer. Other iterations that followed the first iteration helped the project move from mockup level to final user interface design. During this process, the customer's feedback is sought at every iteration and the layouts are rearranged accordingly. Therefore, this section also starts with presenting mockups, and then it continues with showcasing the page layouts that are currently being used in the application.

### Mockups

Login Page

![](https://i.ibb.co/0hxyKWJ/login.png)

Home Page

![](https://i.ibb.co/4drQBKP/landing-page.png)

Results Page

![](https://i.ibb.co/zGnH6gq/popular-people.png)

### Final Views

Login Page



Home Page


Results Page

## UML Diagrams

This section studies the Social Pill application with the help of structural and behavioral UML diagrams. Class and deployment diagrams are used from the structural diagrams category while sequence, use case, and activity diagrams are the ones that represent the behavioral category.

### Structural: Deployment Diagram

![](https://i.ibb.co/MZjkdPm/System-Context.png)

### Structural: Class Diagrams

### Behavioral: Activity Diagram

![](https://i.ibb.co/026XqNC/System-Context-2.png)

### Behavioral: Sequence Diagrams

The sequence diagram is selected to represent two different behavioral processes where each of which is of critical importance to the functioning of the application. With the selection of the sequence diagram type, it is aimed that the interaction between different parts of the application and the end-user are laid out clearly. In this context, the first diagram demonstrates how the application behaves during a login event where the second diagram visualizes the process of triggering a new search with the Twitter data.

**Diagram 1: Login** 

![](https://i.ibb.co/TMgQM9Q/Blank-diagram-1.png)

**Diagram 2: Search**

![](https://i.ibb.co/D80pzVH/Sequence-Diagram-Search.png)

### Behavioral: Use Case Diagram

This document utilizes use case diagrams in order to provide a high-level view that shows what significant actions a user can perform within the application. This type of diagrams is found to be useful to articulate the variety of actions that the system offers and the interrelations between the user and actions, and also different actions.

![](https://camo.githubusercontent.com/77820efb653b3630fb7a20de95dbf391d877bdf369b697e7c01a99a80aebf335/68747470733a2f2f692e6962622e636f2f5051545643574a2f7573652d636173652e706e67)
