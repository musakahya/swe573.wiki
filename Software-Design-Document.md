## Table of Content
* [Introduction](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
  * [Purpose](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
  * [Scope](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
* [Design Considerations](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#audience)
  * [Assumptions](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
  * [Constraints](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
  * [System Environment](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
* [Architecture](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#guide)
  * [System Design](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
  * [System Decomposition](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
* [Data Design](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#troubleshooting)
  * [Data Description](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
  * [Data Dictionary](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
* [Component Design](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#faq)
* [Interface Design](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#further-help)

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
* The database relies on Amazon's free RDS PostgreSQL offering.
* React framework is used for building the front-end side of the application.
* Django framework is used for building the back-end side of the application.
* The application and its main functionality, which is analyzing Twitter data, purely relies on the Twitter V2 API and is subject to its free usage quota.
* The web application is subject to Heroku's container management policy. This becomes more visible when the application is visited for the first time after a while. In that case, Heroku restarts the container and it requires the end-user to spend some time waiting for the application to show up. This idle time is observed to be around 25-30 seconds on average.

### System Environment

Being a web-based application, Social Pill is always available and accessible on the internet. It can be used by any device that can connect to the internet; however, it is best experienced via a computer interface. That is mainly because the application is not built with mobile phone standards in mind. The application relies on different cloud services such as Heroku and AWS RDS PostgeSQL. It is built by joining forces of different development and deployment tools such as React, Django and Docker.

## Architecture
