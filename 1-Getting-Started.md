1. <a href="#web">Running Deployed Web App</a>
1. <a href="#local">Running Locally Through Docker</a>

<a name="web" />

## Running Deployed Web App

Our app is hosted on Pivotal Cloud Foundry. You can run the commands found in the API Docs on the url `https://ga-reddit-api.cfapps.io`.

<a name="local" />
## Running Locally Through Docker

Make sure you have Docker installed and running

Start by cloning the repo

```git@github.com:magfurulabeer/ga-reddit-api-microservices.git```

Then cd into it

```cd ga-reddit-api-microservices```

Then start it up on Docker Compose

```docker-compose up```

Once it's up and running, the app will be running on `http://localhost:8080`