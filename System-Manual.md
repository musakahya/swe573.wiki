## Table of Content
* [Purpose](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#purpose)
* [Audience](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#audience)
* [System Requirements](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#guide)
* [Installation Instructions](https://github.com/musakahya/swe573/wiki/User-Manual/_edit#guide)

## Purpose

The purpose of this system manual document is to provide the reader with the required information to build Social Pill from scratch.

## Audience

The target audience of this document is those who are looking for running Social Pill application on their local machine or cloud environment.

## System Dependencies

### Languages Used
* Javascript for front-end
* HTML for front-end
* CSS for front-end
* Python for back-end
* Dockerfile for containerization

### APIs Used
* Twitter v2

### Libraries Used
**Front-end**
* @material-ui/core: "^4.11.0",
* @material-ui/icons": "^4.9.1",
* @material-ui/lab: "^4.0.0-alpha.56",
* @testing-library/jest-dom: "^5.11.4",
* @testing-library/react: "^11.1.0",
* @testing-library/user-event: "^12.1.10",
* axios: "^0.21.1",
* js-base64: "^3.6.0",
* prop-types: "^15.7.2",
* react: "^17.0.1",
* react-d3-graph: "^2.6.0",
* react-data-export: "^0.6.0",
* react-dom: "^17.0.1",
* react-idle-timer: "^4.3.7",
* react-router-dom: "^5.2.0",
* react-scripts: "4.0.1",
* react-table: "^7.6.0",
* react-vis: "^1.11.7",
* react-wordcloud: "^1.2.7",
* validator: "^13.1.17",
* web-vitals: "^0.2.4",
* d3: "^5.5.0"

**Back-end**
* Django==3.1.4
* psycopg2==2.8.6
* djangorestframework==3.12.2
* tweepy==3.9.0
* djangorestframework-jwt==1.11.0
* django-cors-headers==3.6.0
* numpy==1.19.4
* wordcloud==1.8.1
* python-dotenv==0.15.0 
* textblob==0.15.3
* more-itertools==8.6.0
* nltk==3.5
* whitenoise==5.2.0
* dj-database-url==0.5.0

## Installation Instructions

**Running the application locally:**

* Install the latest version of Docker and docker-compose command on the computer.
* Pull the code from the **release** branch of [the Git repository](https://github.com/musakahya/swe573)
* Navigate to the root folder of the project - the folder where backend and frontend folders exist.
* Create a new file called docker-compose.yml. Its content is delivered to the course instructor in the final report considering that it can not be shared here or checked out to the git repository because of security reasons.
* After creating the docker-compose.yml file, open terminal and run "docker-compose up" command in the same root folder.
* Upon successful build of the application, navigate to localhost:3000/app to start using the application.

**Deploying the application to cloud:**

* Install the latest version of Docker on the computer.
* Pull the code from the **release** branch of [the Git repository](https://github.com/musakahya/swe573)
* Navigate to the root folder of the project - the folder where backend and frontend folders exist.
* Open Dockerfile and replace its content with the content that is delivered to the course instructor in the final report. This is again for keeping secret keys secure.
* Build containers using the Dockerfile.
* Push the container to the desired cloud provider.