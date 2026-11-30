<h1 align='center'>Container Engines</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Docker is the most popular container engine. For the concepts behind containerization and how containers compare to virtual machines, see [Virtualization](../../Computing%20Systems/Virtualization.md).

## Docker Engine

The Docker Engine is an open source containerization technology for building and containerizing applications. Before Docker, an application was entirely tied to the machine/server it was running on. With Docker, we can now take this application and _contain it_ in a **docker image**, and redeployed it later in any other server to duplicate its functionality. Therefore, Docker's container-based platform allows for highly portable workloads.

Docker also promotes the usage of microservices. Microservices decentralize packages and divide tasks into separate, stand-alone integrations that collaborate with each other. These are much easier to scale when compared to monoliths. Organizations can deploy multiple services or applications on a machine through containers while maintaining a degree of isolation between them.

Docker can fully run in WSL 2. This means that Linux containers can run natively without emulation, resulting in better performance and interoperability between Windows and Linux tools.

**Docker Hub**: a hosted repository service provided by Docker for finding and sharing container images.

## Dockerfile

Docker can build images automatically by reading the instructions from a Dockerfile. A Dockerfile is a text document that contains instructions for packaging an application into an image that can be run anywhere using Docker.

Instruction are not case-sensitive. However, convention is for them to be UPPERCASE to distinguish them from arguments more easily. Docker runs instructions in a Dockerfile in order. A Dockerfile must begin with a `FROM` instruction. The `FROM` instruction specifies the _parent image_ from which you are building. Commands that are less likely to change should be placed higher on the Dockerfile.

### _Dockerfile example_

```dockerfile
FROM node:alpine
EXPOSE 8080  # Target port (optional)

WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
COPY ./ /usr/src/app

ENTRYPOINT ["node", "server.js"]
```

Take a look at the official [docs](https://github.com/docker-library/official-images) to find out about the best practices when writing a Dockerfile.

### Multi-stage builds

One of the most challenging things about building images is keeping the image size down. Each `RUN`, `COPY`, and `ADD` instruction in the Dockerfile adds a layer to the image, and you need to remember to clean up any artifacts you don't need before moving on to the next layer.

With multi-stage builds, we can use multiple `FROM` statements in a Dockerfile. Each `FROM` instruction can use a different base, and each of them begins a new stage of the build. We can selectively copy artifacts from one stage to another, leaving behind everything we don't want in the final image. 

#### _Dockerfile with multi-stage building_

```dockerfile
# Use 'AS' to tag multi-stage builds
FROM golang:alpine AS builder

WORKDIR /go/src/app
COPY main.go .
RUN go build -o webserver .

# Starts a new stage build
FROM alpine
WORKDIR /app
# Copy binaries from the previous stage
COPY --from=builder /go/src/app /app
CMD ["./webserver"]
```

### _A Dockerfile_

```dockerfile
# FROM must be the first non-comment instruction in the Dockerfile
FROM image
FROM image[:tag]
FROM image[@digest]

# Allows you to set the Author field of the generated images. MAINTAINER is deprecated
MAINTAINER company <admin@company.com>
LABEL org.opencontainers.image.authors="company <admin@company.com>"

# Sets the user name or UID to use when running the image and for any RUN, CMD and ENTRYPOINT instructions that follow it in the Dockerfile
USER username

# Sets the working directory for any RUN, CMD, ENTRYPOINT, COPY, and ADD instructions that follow it
WORKDIR /path/to/workdir

# Executes commands always on a new image layer. Often used to install software packages and applications
RUN command
RUN ["executable", "param1", "param2"]

# Used to configure the executables that will always run after the container is initiated, for instance, a script
# Unlike RUN, CMD and ENTRYPOINT only execute when the container is started
# Unlike CMD, the ENTRYPOINT is not overridden by default, extra arguments are used as parameters 
ENTRYPOINT ["executable"]
# Use [-c] flag to pass a String of commands
ENTRYPOINT ['/bin/sh', '-c', 'COMMAND_1 && COMMAND_2']

# CMD parameters can be overridden when running the Docker image, unlike ENTRYPOINT. When something can be parameterized we should use CMD
CMD ["executable", "param1", "param2"]

# Copies new files or directories from source directory and adds them to the filesystem of the image at the path destination
COPY src dest
COPY ["src", ... "dest"] # Copy multiple sources into dest

# Sets an environment key to a value
ENV key=value

# Defines a variable that users can pass at build-time. These are visible to any user of the image with the docker history command
ARG name[=default value]

# Adds to the image a trigger instruction to be executed at a later time, when the image is used as the base for another build
ONBUILD dockerfile_instruction

# ADD does the same as COPY, but in addition, it also supports 2 other sources: (i) a URL instead of a local file/directory, and (ii) extract tar from the source directory into the destination
ADD src dest
ADD ["src", ... "dest"]

# Adds metadata to the image
LABEL key=value

# Informs Docker that the container listens on the specified network port(s) at runtime (optional)
EXPOSE port

# Creates a mount point with the specified name and marks it as holding externally mounted volumes from native host or other containers
VOLUME path

# Tells Docker how to test a container to check that it is still working
HEALTHCHECK [options] CMD command

# Allows the default shell used for the shell form of commands to be overridden
SHELL ["executable", "param1", "param2"]

# Sets the system call signal that will be sent to the container to exit
STOPSIGNAL signal
```

### _A docker-compose YAML file_

```yaml
services:
  calculator:
    container_name: calculator
    labels:
      app: cloud-challenge
    build:
      context: services/calculator  # To locate the Dockerfile
      dockerfile: Dockerfile
    # Each microservice has its own image with its own sources on Docker Hub
    image: pexers/calculator
    ports:
      - 80:8080  # EXPOSED_PORT:CONTAINER_PORT
    links:  # Docker creates env. variables and adds containers to the "known hosts" so that they can discover each other
      - addition
      - division
      - multiplication
      - subtraction

  addition:
    container_name: addition
    labels:
      app: cloud-challenge
    build:
      context: services/addition
      dockerfile: Dockerfile
    image: pexers/addition
    ports:
      - 80:8080
      
  division: ...
```
- _links_: instructs Docker to link containers over a network. Docker creates environment variables and adds containers to the known hosts list so that they can discover each other.
- _depends_on_: sets the order in which services must start and stop.

## Configuring a static IPv4 for containers

Do not forget to *prune* any existing networks before creating the new one.
```yaml
calculator:
    ...
    networks:
      app-network:
        ipv4_address: 172.19.0.3

networks:
  app-network:
    ipam:
      driver: default
      config:
        - subnet: 172.19.0.0/16
```

## Docker CLI cheatsheet

### _Manage images_

```sh
# Build and tag an image from a Dockerfile
# --progress=plain
$ docker build -t IMAGE[:TAG] DIRECTORY

# Tag existing images
$ docker image tag IMAGE[:TAG] NEW_IMAGE[:TAG]

# Push an image to a repository on DockerHub
$ docker push USERNAME/REPOSITORY

# Download an image with an optional tag
$ docker pull IMAGE[:TAG]

# List all images
$ docker images

# Delete an image
$ docker rmi IMAGE

# Save an image to a .tar file
$ docker save IMAGE > TAR_FILE

# Load an image from a .tar file
$ docker load -i TAR_FILE
```

### _Manage containers_

```sh
# Start a new container in the background [-d] with no input or output (detached mode)
$ docker run --name CONTAINER -d IMAGE

# Start a new container in interactive mode [-it]
$ docker run --name CONTAINER -it IMAGE EXECUTABLE  # Use '/bin/bash' or '/bin/sh'

# Start a new container in interactive mode with custom entry point
$ docker run -it --entrypoint=/bin/bash IMAGE

# Run and map a port on the Docker host
$ docker run --name CONTAINER -d -p EXPOSED_PORT:CONTAINER_PORT IMAGE

# Start a new container with environment variables
$ docker run --name CONTAINER IMAGE -e ENV_VAR_NAME=ENV_VAR_VALUE

# Run and add a DNS entry. Useful when a service within the container needs to connect to an external host
$ docker run --add-host HOSTNAME:IP_ADDRESS IMAGE
$ docker run --network=host IMAGE  # Shares the host's networking namespace

# Start a shell inside a running container
$ docker exec -it CONTAINER EXECUTABLE  # Use '/bin/bash' or '/bin/sh'
$ docker exec -it --user root CONTAINER EXECUTABLE  # Root access

# List running containers or all containers [-a]
$ docker ps [-a]

# Copy a file from a container to the host
$ docker cp CONTAINER:SOURCE TARGET

# Copy a file from the host to a container
$ docker cp SOURCE CONTAINER:TARGET

# Show logs of a container
$ docker logs CONTAINER

# Access files of stopped container
$ docker commit CONTAINER IMAGE

# Stop/Start a container
$ docker stop/start CONTAINER

# Delete a container
$ docker rm CONTAINER

# Force delete a running container
$ docker rm -f CONTAINER

# Rename a container
$ docker rename OLD_NAME NEW_NAME

# Show mapped ports of a container
$ docker port CONTAINER
```

### _Other_

```sh
# Display information regarding the amount of disk space used by the docker daemon
$ docker system df

# Delete all running containers and attached volumes:
$ docker rm -f $(docker ps -a -q); docker volume rm $(docker volume ls -q)

# Docker remove resources with prune
$ docker system prune --all --force # Removes everything basically
$ docker builder prune --all --force  # Remove all cache
$ docker volume prune --all --force  # Remove all volumes
$ docker image prune --all --force  # Remove all images
$ docker container prune --force  # Remove all containers

# Running containers indefinitely
sleep infinity
tail -f /dev/null
while true; do sleep 1; done
```

## Docker Compose CLI cheatsheet

### _Manage Docker Compose containers_

```sh
# Build docker images defined in docker-compose.yaml
$ docker compose build

# Start application stack in background defined in docker-compose.yaml
$ docker compose up -d

# Remove application stack defined in docker-compose.yaml
$ docker compose down [-v]  # [-v] includes volumes

# Force recreation of containers images
$ docker compose up --force-recreate --build

# Push images defined in docker-compose.yaml quietly
$ docker compose push --quiet
```

## Docker Buildx CLI cheatsheet

```sh
# Create buildx driver
$ docker buildx create --name multi-arch-builder --platform linux/amd64,linux/arm64

# List created drivers
$ docker buildx ls

# Use driver
$ docker buildx use multi-arch-builder

# Build, Tag and Push a Docker image for different platforms
$ docker buildx build --tag IMAGE --push ./ --platform linux/amd64,linux/arm64
```
