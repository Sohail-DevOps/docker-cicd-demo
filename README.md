# Docker CI/CD Demo

A small Flask app, containerized with Docker and tested automatically with GitHub Actions.

## Run locally
docker compose up --build
Open http://localhost:5000

## Pipeline
On every push: build the image, start the container, and check the /health endpoint.

![Pipeline](docs/pipeline.png)

## Tech
Python (Flask), Docker, Docker Compose, GitHub Actions
