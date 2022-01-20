This page contains a guide on how to build and deploy the Geo Data Search Project.


## Build instructions

### Get API Key for Backend
1. Get an API key for HERE API
   1. Go to [https://developer.here.com/](https://developer.here.com/)
   2. Register for Freemium option
   3. You can find your key in your profile
2. Save the key to `secrets/here-api-key.txt`
> Please keep your key on your local machine and make sure that you don't publish it

### Change Log Level for Backend
1. Open the `backend/src/main/resources/application.properties`
2. Change the value for the key `logging.level.root`
> Possible values with respect to importance level -> OFF - FATAL - ERROR - WARN - INFO - DEBUG - TRACE - ALL ([see for more details](https://www.sentinelone.com/blog/logging-levels/))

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

## Preparing the NLP Component without a Docker container
The nlp Docker container does the following steps automatically, but if Docker isn't used, a preparation script has to be executed, otherwise the NLP Component does not respond:
1. Open terminal
2. `cd src/nlp`
3. `pip install -r requirements.txt`
4. `cd src` (Path in poject should then be src/nlp/src)
5. `python main.py`

These steps should be executed once before the API is then started, if training date were changed or in case to re-train the model.

### Start NLP API
1. Open terminal 
2. `cd src/nlp/src/api`
2. `uvicorn main:app`