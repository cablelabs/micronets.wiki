## Abstract
Docker images are created on development/build machines and published to a remote registry. On the deployment side, docker images are pulled and stored in a local registry and finally instantiated at runtime as Docker containers.

## Prerequisites
* A private registry host, such as Artifactory or GitLab must be setup as place to store the docker images
* Docker and all dependencies have to be installed on both build and deployment environments

## Build Setup
In the root directory of the project, create a Dockerfile similar to this:
`FROM node:8

# Create app directory
WORKDIR /usr/src/app

# Install app dependencies
COPY package.json .
COPY package.json package-lock.json ./

ENV mso_portal_url="http://localhost:3010"

RUN npm install

# Bundle app source
COPY . .

EXPOSE 3000
CMD [ "npm", "start" ]
`
Build the Docker image. It will be stored in your local Docker registry.
`docker build -t community.cablelabs.com:4567/micronets-docker/micronets-reg-server .`

Publish the Docker image to your remote registry.
`docker login community.cablelabs.com:4567; docker push community.cablelabs.com:4567/micronets-docker/micronets-reg-server`

