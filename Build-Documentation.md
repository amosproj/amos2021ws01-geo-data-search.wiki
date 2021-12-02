This page contains a guide on how to build and deploy the Geo Data Search Project.


## Build instructions

### Get API Key for Backend
1. Get an API key for HERE API
   1. Go to [https://developer.here.com/](https://developer.here.com/)
   2. Register for Freemium option
   3. You can find your key in your profile
2. Save the key to `src\backend\src\main\resources`
> Please keep your key on your local machine and make sure that you don't publish it


## General
#### Running on a local machine
1. install docker: https://docs.docker.com/get-docker/
2. install docker-compose: https://docs.docker.com/compose/install/
3. From this directory, run in your command line: `docker-compose up -d`
- The service will be available under http://localhost:8080

#### Starting a single container
- `docker compose up backend` - for Backend
- `docker compose up frontend` - for Frontend
- `docker compose up nlp` - for NLP

#### Restarting the backend container (for development)
- `docker-compose up -d backend --build`

#### Running example commands inside a container
- `docker-compose run --rm backend <COMMAND>`
- `docker-compose run --rm backend pwd`
- `docker-compose run --rm backend java main/HelloWorldMain.java`
- `docker-compose run --rm nlp python3 [filename].py`

***

## At first execution of NLP Container
Currently, in the container for the NLP Component a preparation script has to be executed, otherwise the NLP container does not respond.
1. Open terminal in nlp container
2. `cd src`
3. `python main.py`
4. Restart the nlp container