# PROJECT-3
docker-file
## Overview

`PROJECT-3` is a lightweight Docker-based static website deployment project. It uses `nginx` served through Docker Compose to expose a simple HTML page and includes `watchtower` for automated container updates.

## Contents

- `docker-compose.yml` — defines the `nginx` and `watchtower` services.
- `html/index.html` — static web page content served by the `nginx` container.
- `screenshots/` — visual evidence of the build, running containers, and site access.

## Features

- Static website served by `nginx`.
- Container orchestration via Docker Compose.
- Self-updating container management with `watchtower`.
- Read-only volume mount for secure static content delivery.

## Prerequisites

- Docker installed
- Docker Compose available
- macOS or Linux environment with Docker support

## Usage

1. Open a terminal in the `PROJECT-3` directory.
2. Start the services:
   ```bash
   docker compose up -d
   ```
3. Verify the containers are running:
   ```bash
   docker compose ps
   ```
4. Open a browser and visit:
   ```
   http://localhost
   ```
5. To stop and remove containers:
   ```bash
   docker compose down
   ```

## Project Structure

- `docker-compose.yml` — Docker Compose file for service definitions.
- `html/index.html` — static HTML page served by `nginx`.
- `screenshots/` — contains validation screenshots.

## Screenshots

- `screenshots/docker-compose-build-sucess.png` — shows successful Docker Compose startup.
- `screenshots/nginx-server.png` — shows the browser view of the served page.
- `screenshots/running-containers.png` — shows active Docker containers.

## Notes

- The `nginx` service uses a read-only mount for the `html` folder to keep the content secure.
- `watchtower` will monitor and update running containers automatically when new images are available.

## Contact

For questions or improvements, review the Docker Compose configuration and adjust the service definitions as needed.
