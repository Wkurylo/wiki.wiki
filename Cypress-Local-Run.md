### Run Docker container with System test locally

## Run from root project folder:

docker run --name systemContainer -e ENV_NAME="dev" -e RUN_TAGS="DEV" -e BASE_URL="https://URL" path.to.cypress.container.on.repository