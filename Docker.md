# Docker Quick Start

```bash
# list images
docker images

# build current directory to an image
docker build -t <image-name> .

# run the container
# -p maps the public port to the internal container port
docker run -p 49160:8080 -d <image-name>

# get container ids
docker ps

# to get the logs of a container
docker logs <container id>

# to go inside a container
docker exec -it <container id> /bin/bash

# stop the container
docker stop <container id>
```
# Dockerizing
## Nodejs
[Dockerizing a Node.js web app](https://nodejs.org/de/docs/guides/nodejs-docker-webapp/)


# Dockerfile
[Dockerfile Instructions](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#dockerfile-instructions)