<h1 align='center'>Container Engines</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

A container engine builds images and runs containers on a single host. Docker is the most popular one. For the concepts behind containerization and how containers compare to virtual machines, see [Virtualization](../../Computing%20Systems/Virtualization.md).

## Images and Registries

An image is a read-only template for creating containers. It's made of stacked **layers**, each holding the file changes made by one build instruction (`RUN`, `COPY` or `ADD`, see [Dockerfile](#dockerfile)). Layers are identified by a hash of their content, so images share common layers on disk, and a pull only downloads the layers that are missing.

A running container adds a thin writable layer on top of its image. When the container modifies a file, the file is first copied up to this layer (_copy-on-write_). The writable layer is deleted with the container, so data that must outlive it belongs in a [volume](#storage).

Images are named `REGISTRY/REPOSITORY:TAG`, e.g. `docker.io/library/nginx:alpine`. If the registry is omitted, Docker uses Docker Hub. If the tag is omitted, it uses `latest`. Tags are mutable and can be moved to a new image at any time, so refer to an image by its digest (`IMAGE@sha256:DIGEST`) when you need an exact version.

A **registry** stores and distributes images. **Docker Hub** is Docker's public registry. Others include GitHub Container Registry, Amazon ECR, Google Artifact Registry, and self-hosted registries such as Harbor.

## Open Container Initiative

The Open Container Initiative (OCI) is a Linux Foundation project that defines open standards for containers:
- _Image spec_: the format of an image and its layers.
- _Runtime spec_: how to run a container from an unpacked image. runc is its reference implementation.
- _Distribution spec_: the API that registries use to push and pull images.

Docker and the other engines follow these specs, so an image built with one tool runs on any OCI-compliant engine or runtime, including Kubernetes.

## Docker

Docker Engine is an open source container engine for building and running containerized applications. Without containers, an application is tied to the machine it runs on. Docker packages the application and its dependencies into a **Docker image**, which can then run on any other machine with Docker. This makes workloads highly portable.

Containers are a good fit for [microservices](../../Development/Architectural%20%26%20Design%20Patterns.md#system-patterns). Each service runs in its own container, isolated from the others, so many services can share one machine and scale independently.

On Windows, Docker Desktop can use WSL (Windows Subsystem for Linux) as its backend. Linux containers then run on a real Linux kernel without full emulation, which gives better performance and interoperability between Windows and Linux tools.

Docker Engine is a client-server application. The `docker` CLI sends commands to the Docker daemon (`dockerd`). The daemon delegates container management to _containerd_, which uses _runc_ to create each container.

### Dockerfile

Docker builds images by reading the instructions in a Dockerfile. A Dockerfile is a text file that describes how to package an application into an image.

Instructions are not case-sensitive, but by convention they are UPPERCASE to tell them apart from arguments. Docker runs the instructions in order. A Dockerfile must begin with a `FROM` instruction, which sets the _parent image_ you build from. Put instructions that change less often near the top, so Docker can reuse their cached layers.

#### _Dockerfile example_

```dockerfile
FROM node:alpine
# Documents the port the app listens on (optional)
EXPOSE 8080

WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
COPY ./ /usr/src/app

ENTRYPOINT ["node", "server.js"]
```

See Docker's [best practices](https://docs.docker.com/build/building/best-practices/) for writing Dockerfiles.

#### Multi-stage builds

Keeping images small is one of the hardest parts of building them. Each `RUN`, `COPY`, and `ADD` instruction adds a layer to the image, and you need to clean up any artifacts you don't need before moving on to the next layer.

With multi-stage builds, a Dockerfile has multiple `FROM` instructions. Each `FROM` starts a new build stage and can use a different base image. You copy only the artifacts you need from one stage to the next and leave everything else behind.

##### _Dockerfile with multi-stage building_

```dockerfile
# Use 'AS' to name a build stage
FROM golang:alpine AS builder

WORKDIR /go/src/app
COPY main.go .
RUN go build -o webserver main.go

# Start a new build stage
FROM alpine
WORKDIR /app
# Copy only the binary from the previous stage
COPY --from=builder /go/src/app/webserver /app/
CMD ["./webserver"]
```

#### _Dockerfile instructions_

```dockerfile
# Starts a build stage. Only comments, parser directives and ARG can come before the first FROM
FROM image
FROM image[:tag]
FROM image[@digest]

# Adds metadata to the image, e.g. the author (replaces the deprecated MAINTAINER instruction)
LABEL key=value
LABEL org.opencontainers.image.authors="company <admin@company.com>"

# Sets the user (name or UID) for the RUN, CMD and ENTRYPOINT instructions that follow it, and for the running container
USER username

# Sets the working directory for the RUN, CMD, ENTRYPOINT, COPY, and ADD instructions that follow it
WORKDIR /path/to/workdir

# Runs commands at build time, in a new image layer. Often used to install packages
RUN command
RUN ["executable", "param1", "param2"]

# Sets the executable that runs when the container starts (RUN only runs at build time)
# Arguments passed to 'docker run IMAGE ARGS' are appended to it. Override it with 'docker run --entrypoint'
ENTRYPOINT ["executable", "param1"]
# Use 'sh -c' to run several commands
ENTRYPOINT ["/bin/sh", "-c", "COMMAND_1 && COMMAND_2"]

# Sets the default command, or the default arguments for ENTRYPOINT when both are set
# Arguments passed to 'docker run IMAGE ARGS' replace it, so use CMD for anything users may want to change
CMD ["executable", "param1", "param2"]

# Copies files or directories from the build context into the image
COPY src dest
COPY ["src1", "src2", "dest/"]

# Sets an environment variable
ENV key=value

# Defines a variable that users can pass at build time (docker build --build-arg name=value)
# Values are visible to any user of the image with 'docker history', so don't use it for secrets
ARG name[=default value]

# Adds a trigger instruction that runs later, when the image is used as the base for another build
ONBUILD dockerfile_instruction

# Same as COPY, but the source can also be a URL, and local tar archives are extracted into dest
ADD src dest
ADD ["src1", "src2", "dest/"]

# Documents the port(s) the container listens on at runtime. It doesn't publish them; use 'docker run -p' for that
EXPOSE port

# Creates a mount point for volumes mounted from the host or from other containers
VOLUME path

# Tells Docker how to check that the container is still working
HEALTHCHECK [options] CMD command

# Overrides the default shell used by the shell form of commands
SHELL ["executable", "param1", "param2"]

# Sets the system call signal sent to the container to stop it
STOPSIGNAL signal
```

### Docker Compose

Docker Compose defines and runs multi-container applications from a single YAML file, usually named `compose.yaml` (the older `docker-compose.yaml` name still works). It ships with Docker as the `docker compose` command, which replaced the legacy `docker-compose` tool.

#### _A Compose file_

```yaml
services:
  calculator:
    container_name: calculator
    labels:
      app: cloud-challenge
    build:
      context: services/calculator  # Directory that contains the Dockerfile
      dockerfile: Dockerfile
    image: pexers/calculator  # Each microservice has its own image on Docker Hub
    ports:
      - "80:8080"  # HOST_PORT:CONTAINER_PORT
    depends_on:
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
    # No 'ports': only other services can reach it, at http://addition:8080

  division: ...
```
- Compose puts all services on a shared default network, where they reach each other by service name. The legacy `links` option isn't needed.
- _ports_: publishes a container port on the host. Two services can't publish the same host port.
- _depends_on_: sets the order in which services start and stop. By default, it doesn't wait for a service to be ready, only started.

### Storage

A container's writable layer is deleted with the container. To persist or share data, mount storage into it:
- **Volumes**: managed by Docker and stored in a Docker-owned directory on the host. They are the preferred way to persist data, such as a database's files, and can be shared between containers.
- **Bind mounts**: mount a file or directory from the host into the container. Useful in development, e.g. to see code changes without rebuilding the image, but they depend on the host's directory layout.
- **tmpfs mounts**: kept only in the host's memory and never written to disk. Useful for temporary or sensitive data (Linux only).

```sh
# Start a container with a named volume (created if it doesn't exist)
$ docker run -d -v VOLUME:CONTAINER_PATH IMAGE

# Start a container with a bind mount of a host directory
$ docker run -d -v HOST_PATH:CONTAINER_PATH IMAGE

# List volumes
$ docker volume ls
```

### Networking

Docker connects containers through network drivers:
- **bridge** (default): each container gets a private IP on a virtual network inside the host, and reaches the outside through NAT. Other machines can only reach a container through ports published with `-p`. On user-defined bridge networks, containers also reach each other by name, through Docker's built-in DNS. The default bridge network doesn't provide this.
- **host**: the container shares the host's network stack, with no network isolation and no port mapping.
- **none**: the container has no network interface other than loopback.
- **overlay**: connects containers running on different hosts, e.g. in Docker Swarm.

```sh
# Create a user-defined bridge network
$ docker network create NETWORK

# Start a container on that network
$ docker run -d --name CONTAINER --network NETWORK IMAGE
```

#### Configuring a static IPv4 for containers

Define a network with its own subnet, then assign a fixed IP to the container. If an existing network already uses that subnet, remove it first (e.g. `docker network prune`).
```yaml
services:
  calculator:
    # ... other settings of the service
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

### Docker CLI cheatsheet

#### _Manage images_

```sh
# Build and tag an image from a Dockerfile (add --progress=plain to see the full build output)
$ docker build -t IMAGE[:TAG] DIRECTORY

# Tag an existing image
$ docker image tag IMAGE[:TAG] NEW_IMAGE[:TAG]

# Push an image to a repository on Docker Hub
$ docker push USERNAME/REPOSITORY[:TAG]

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

#### _Manage containers_

```sh
# Start a new container in the background [-d] (detached mode)
$ docker run --name CONTAINER -d IMAGE

# Start a new container in interactive mode [-it]
$ docker run --name CONTAINER -it IMAGE EXECUTABLE  # Use '/bin/bash' or '/bin/sh'

# Start a new container in interactive mode with a custom entry point
$ docker run -it --entrypoint=/bin/bash IMAGE

# Start a new container and publish a container port on the host
$ docker run --name CONTAINER -d -p HOST_PORT:CONTAINER_PORT IMAGE

# Start a new container with environment variables (options must come before the image)
$ docker run --name CONTAINER -e ENV_VAR_NAME=ENV_VAR_VALUE IMAGE

# Add a hosts entry to the container. Useful when a service in the container needs to reach an external host by name
$ docker run --add-host HOSTNAME:IP_ADDRESS IMAGE

# Start a new container that shares the host's network stack
$ docker run --network=host IMAGE

# Start a shell inside a running container
$ docker exec -it CONTAINER EXECUTABLE  # Use '/bin/bash' or '/bin/sh'
$ docker exec -it --user root CONTAINER EXECUTABLE  # Root access

# List running containers or all containers [-a]
$ docker ps [-a]

# Copy a file from a container to the host (also works on stopped containers)
$ docker cp CONTAINER:SOURCE TARGET

# Copy a file from the host to a container
$ docker cp SOURCE CONTAINER:TARGET

# Show logs of a container
$ docker logs CONTAINER

# Create a new image from a container's current state
$ docker commit CONTAINER IMAGE

# Stop or start a container
$ docker stop CONTAINER
$ docker start CONTAINER

# Delete a container
$ docker rm CONTAINER

# Force delete a running container
$ docker rm -f CONTAINER

# Rename a container
$ docker rename OLD_NAME NEW_NAME

# Show the port mappings of a container
$ docker port CONTAINER
```

#### _Manage Docker Compose applications_

```sh
# Build the images defined in compose.yaml
$ docker compose build

# Start the application stack defined in compose.yaml in the background
$ docker compose up -d

# Stop and remove the application stack defined in compose.yaml
$ docker compose down [-v]  # [-v] also removes volumes

# Rebuild the images and recreate the containers
$ docker compose up --force-recreate --build

# Push the images defined in compose.yaml quietly
$ docker compose push --quiet
```

#### _Build multi-platform images with Buildx_

```sh
# Create a builder
$ docker buildx create --name multi-arch-builder --platform linux/amd64,linux/arm64

# List builders
$ docker buildx ls

# Switch to a builder
$ docker buildx use multi-arch-builder

# Build, tag and push an image for several platforms
$ docker buildx build --platform linux/amd64,linux/arm64 --tag IMAGE --push ./
```

#### _Other_

```sh
# Show the disk space used by Docker
$ docker system df

# Delete all containers (running or stopped) and all volumes
$ docker rm -f $(docker ps -a -q); docker volume rm $(docker volume ls -q)

# Remove unused resources with prune
$ docker system prune --all --force  # Stopped containers, unused networks, unused images and build cache (add --volumes for volumes)
$ docker builder prune --all --force  # All build cache
$ docker volume prune --all --force  # All unused volumes (without --all, only anonymous ones)
$ docker image prune --all --force  # All unused images (without --all, only dangling ones)
$ docker container prune --force  # All stopped containers

# Keep a container running indefinitely (alternatives: 'tail -f /dev/null', 'while true; do sleep 1; done')
$ docker run -d --name CONTAINER IMAGE sleep infinity
```

## Docker Alternatives

- **Podman**: an engine led by Red Hat that runs without a daemon, so containers don't depend on a single privileged background process. Containers started by a regular user run rootless (without root privileges on the host). Its CLI is compatible with Docker's, and it can group containers into pods, like Kubernetes.
- **Buildah**: builds OCI images without a daemon. Podman uses it for `podman build`.
- **containerd** and **CRI-O**: lower-level runtimes used by Kubernetes to run containers, without Docker's build tools (see [Kubernetes components](./Container%20Orchestration.md#kubernetes-components)).
