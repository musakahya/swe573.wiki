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

* Pull the code from the **release** branch of [the Git repository](https://github.com/musakahya/swe573)
* In the root folder (where backend and frontend folders available), run the Dockerfile
* Dockerfile instructions are shared below without secret keys and environment variables. These are only included in the "System Manual" section of the final project report that is sent to the professor.

`FROM python:3.6`

`# Install curl, nodejs, & yarn`

`RUN apt-get -y install curl \`
  `&& curl -sL https://deb.nodesource.com/setup_12.x | bash \`
  `&& apt-get install nodejs \`
  `&& curl -o- -L https://yarnpkg.com/install.sh | bash`

`# Go to backend directory`

`WORKDIR /app/backend`

`# Install back-end dependencies`

`COPY ./backend/requirements.txt /app/backend/`

`RUN pip3 install --upgrade pip -r requirements.txt`

`# Install front-end dependencies`

`WORKDIR /app/frontend`

`COPY ./frontend/package.json ./frontend/yarn.lock /app/frontend/`

`RUN $HOME/.yarn/bin/yarn install`

`# Move everything under the app directory`

`COPY . /app/`

`# Build static front-end files with yarn`

`RUN $HOME/.yarn/bin/yarn build`

`# Move all static files to the root folder except index.html`

`WORKDIR /app/frontend/build`

`RUN mkdir root && mv *.ico *.json root`

`# Collect static files`

`RUN mkdir /app/backend/staticfiles`

`# Change directory to /app`

`WORKDIR /app`

`# SECRET_KEY is included only as a placeholder. Please use the real secret key together with other environment variables that are shared in the system manual section of the final project report.`

`RUN DJANGO_SETTINGS_MODULE=api.settings.production \`

  `SECRET_KEY=somethingsupersecret \`

  `python3 backend/manage.py collectstatic --noinput`

`# Decision of which port to use needs to be left to Heroku for the cloud deployment. For running the application locally, it needs to be set manually to the desired port.`

`EXPOSE $PORT`

`# Start the application`

`CMD python3 backend/manage.py runserver 0.0.0.0:$PORT`