# Dockerfile Project

## Description

This project was created as part of the Docker introduction exercises.

The goal is to understand how Docker images are built using a Dockerfile and how containers are created from those images.

## Project Structure

* `Dockerfile` : Defines how the custom image is built.
* `message.txt` : Simple text file copied into the image during the build process.

## Dockerfile Instructions Used

### FROM

Uses the Alpine Linux image as the base image.

### COPY

Copies `message.txt` into the image filesystem.

### RUN

Installs the `curl` package during the image build process.

### CMD

Displays the contents of `/message.txt` when a container starts.

## Build the Image

```bash
docker build -t mycustomimage .
```

## Run the Container

```bash
docker run mycustomimage
```

## Expected Output

```text
Hello from inside the image
```

## Learning Objectives

* Understand the difference between images and containers.
* Create a custom Docker image using a Dockerfile.
* Use Dockerfile instructions such as FROM, COPY, RUN, and CMD.
* Build and run custom Docker images.
