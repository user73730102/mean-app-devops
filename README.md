# MEAN App Containerization & Deployment Task

This repository contains the containerized MEAN stack application and CI/CD pipelines as requested in the task.

## Repository Setup and Configuration

This repository includes:
- **Backend Directory**: Node.js API with a `Dockerfile` for containerization. The MongoDB connection string has been updated to use an environment variable (`MONGODB_URL`).
- **Frontend Directory**: Angular application with a multi-stage `Dockerfile`. It builds the Angular app and serves it via an Nginx container, configured to proxy `/api` requests to the backend.
- **Docker Compose**: `docker-compose.yml` for local development and testing. `docker-compose.prod.yml` configured to use pre-built Docker Hub images.
- **CI/CD Pipeline**: A GitHub Actions workflow (`.github/workflows/ci-cd.yml`) responsible for building, pushing to Docker Hub, and deploying to an Ubuntu VM.

## Containerization Details

### Backend
The backend runs on `node:18-alpine`, exposing port `8080`.
Run `docker build -t mean-app-backend ./backend`.

### Frontend & Nginx Reverse Proxy
The frontend uses a multi-stage build:
1. `node:18-alpine` to compile Angular files.
2. `nginx:alpine` to serve static files. 
The Nginx configuration (`nginx.conf`) specifically serves the static app on port `80` and implements a **Reverse Proxy** routing `/api` requests directly to the backend container (via Docker DNS `http://backend:8080/api/`).

## Deployment Instructions

### Prerequisites for Production VM
1. An **Ubuntu VM** (e.g., AWS EC2, Azure VM).
2. Install **Docker** and **Docker Compose** on the VM.
3. In the GitHub repository, set up the following secrets for CI/CD:
   - `DOCKERHUB_USERNAME`: Your Docker Hub username.
   - `DOCKERHUB_TOKEN`: Your Docker Hub Access Token.
   - `VM_HOST`: The IP structure of your target VM.
   - `VM_USERNAME`: The SSH username (usually `ubuntu` or `root`).
   - `VM_SSH_KEY`: The private SSH key for accessing the VM.

### CI/CD Execution
1. Push changes to the `main` branch.
2. The pipeline triggers and first authenticates with Docker Hub.
3. Automatically builds the newest Backend and Frontend images and tags them as `<username>/mean-app-{backend/frontend}:latest`.
4. The GitHub Action initiates an SSH tunnel to your VM utilizing the provided secrets.
5. Issues a `docker compose pull` to the `docker-compose.prod.yml` (make sure it's placed in `~/mean-app/` in your VM) and uses `docker compose up -d` to restart the application with the new modifications cleanly decoupled.

### Local Deployment using Docker Compose
For testing locally:
```sh
# Start the entire MEAN stack including MongoDB, Backend, and Frontend.
docker-compose up --build -d
```
Navigate to `http://localhost/` to see the live Angular application functioning with backend API integration reliably.
