# Docker CI/CD Demo - GitHub Actions

![CI](https://github.com/Sohail-DevOps/docker-cicd-demo/actions/workflows/ci.yml/badge.svg)

A small Flask web app, containerized with Docker and tested and published automatically with GitHub Actions. I built it as a hands-on DevOps practice project.

## What it does

- Serves a simple dashboard that shows app status, container ID, Python version and server time
- Exposes a `/health` endpoint that the pipeline uses as a test
- Runs the same way everywhere with Docker and Docker Compose
- On every push to `main`, GitHub Actions builds the image, tests it and pushes it to Docker Hub

## Tech stack

Python (Flask) · Docker · Docker Compose · GitHub Actions · Docker Hub

## Project structure

```
docker-cicd-demo/
├── app.py                  # Flask application
├── requirements.txt        # Python dependencies
├── Dockerfile              # Image definition
├── docker-compose.yml      # Run the container with one command
├── templates/
│   └── index.html          # Dashboard UI
├── docs/                   # Screenshots
└── .github/workflows/
    └── ci.yml              # CI/CD pipeline
```

## Run locally

Requirements: Docker Desktop (running) and Git.

```bash
git clone https://github.com/Sohail-DevOps/docker-cicd-demo.git
cd docker-cicd-demo
docker compose up --build
```

Open http://localhost:5000

Or without Compose:

```bash
docker build -t demo-app .
docker run -p 5000:5000 demo-app
```

## Run the published image

```bash
docker run -p 5000:5000 YOUR_DOCKERHUB_USERNAME/demo-app:latest
```

## CI/CD pipeline

The workflow in `.github/workflows/ci.yml` runs on every push to `main` and on pull requests:

1. Check out the code
2. Build the Docker image
3. Start the container
4. Test that `/health` responds (`curl --fail`)
5. Print the container logs if anything fails
6. On `main` only: log in to Docker Hub and push the image

Docker Hub credentials are stored as GitHub repository secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`). They are never committed to the code.

## Screenshots

**Pipeline**

![Pipeline](docs/pipeline.png)

**Dashboard**

![UI](docs/ui.png)

## Issues I faced and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| `error during connect ... dockerDesktopLinuxEngine: The system cannot find the file specified` | Docker Desktop was not running, so the Docker engine was unreachable | Started Docker Desktop and waited for "Engine running" before using `docker build` |
| `wsl --update` failed with `WININET_E_NAME_NOT_RESOLVED` | Temporary DNS / unstable internet connection | Checked with `ping` and `nslookup`, switched DNS to 8.8.8.8 / 1.1.1.1, and retried |
| `src refspec master does not match any` | My branch was named `main`, but I pushed to `master` | Used `git push -u origin main` |
| `git push` did nothing ("No refs in common") | The branch had no upstream set yet | Set it once with `git push -u origin main` |
| Could not find "Secrets" in GitHub Settings | I was in my account settings, not the repository's Settings tab | Opened the repo's Settings, then Secrets and variables, then Actions |
| Docker push failed with `access token has insufficient scopes` | The Docker Hub access token did not have write permission | Created a new token with **Read & Write** access and updated the GitHub secret |

## What I learned

- How to write a `Dockerfile` (base image, working directory, dependencies, exposed port, start command)
- Building and running containers locally, and mapping ports with `-p`
- Using Docker Compose to run a container with a single command
- Why Docker needs a running engine, and how Docker Desktop uses WSL 2 on Windows
- Writing a GitHub Actions workflow with checkout, build, test and push steps
- Using a `/health` endpoint as a simple automated test
- Keeping credentials safe with GitHub Secrets and scoped Docker Hub access tokens
- Git basics: branches (`main` vs `master`), upstream branches and pushing to a remote
- Reading pipeline logs and error messages to find the cause of a failure

## What I plan to do next

- Create an Azure VM with Terraform and deploy the container to it from the pipeline
- Add Nginx and HTTPS on a Linux server
- Add a database container (for example PostgreSQL or Redis) with Docker Compose
- Tag images with the commit SHA instead of only `latest`

## Author

**Sohail Abbas**
DevOps practice project | [GitHub](https://github.com/Sohail-DevOps) | [LinkedIn](https://linkedin.com/in/sohail-abbas-anjum-42a2a399)
