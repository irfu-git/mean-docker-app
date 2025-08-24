# MENStock MEAN App Deployment

This repository contains a full-stack MEAN (MongoDB, Express, Angular, Node.js) application containerized using Docker and deployed on an Ubuntu EC2 instance 
using Docker Compose and Nginx reverse proxy.
---
# Project Structure

crud-dd-task-mean-app/
├── backend/ # Node.js + Express API
│ └── Dockerfile
├── frontend/ # Angular SPA
│ └── Dockerfile
├── nginx/ # Nginx reverse proxy config
│ └── default.conf
├── docker-compose.yml
├── .env.example
└── README.md
---

# Deployment Steps
1. SSH into your EC2 instance:
ssh -i your-key.pem ubuntu@34.238.151.253

2.Clone the repo:

git clone https://github.com/irfu-git/mean-docker-app.git
cd crud-dd-task-mean-app
---
3.Create a .env file from .env.example:
cp .env.example .env

4.Start the application with Docker Compose:

docker-compose up -d

5.Verify containers:
docker-compose ps
docker-compose logs -f proxy

6.Access the application in a browser:
http://34.238.151.253/

Docker image build and push process.
-----------------------------------
1.Build Backend Image;
cd backend
docker build -t mean-backend:latest .

2.Build Frontend Image:
cd ../frontend
docker build -t mean-frontend:latest .

3.Verify Local Images:
docker images
*mean-backend:latest
*mean-frontend:latest

#Docker Image Deployment Process (via Docker Compose)
-----------------------------------------------------
1.check everything is there like docker-compose.yml is in the project root (same level as backend/, frontend/, nginx/)
Start all services:
docker-compose up -d
docker-compose ps
docker-compose logs -f proxy

Application Deployment & Working UI:-
-----------------------------------
1.EC2 Deployment – The MEAN app is deployed on an Ubuntu EC2 instance using Docker Compose.

2.Containers Running – All services (MongoDB, backend API, frontend Angular app, and Nginx reverse proxy) are running as Docker containers.

3.Verify Deployment – Run docker-compose ps on EC2 to check the status of all containers.

4.Access in Browser – Open the EC2 public IP in a browser:

Nginx Setup & Infrastructure:-
-----------------------------
1.Reverse Proxy – Nginx runs as a Docker container, serving both frontend and backend through a single entry point on port 80.

2.Frontend Routing – All Angular SPA routes are proxied to the frontend container.

3.API Routing – Requests to /api/ are proxied to the backend container.

4.Docker Network – All containers (frontend, backend, mongo, nginx) communicate over a Docker bridge network app-net.

5.Infrastructure – Application deployed on Ubuntu EC2 with Docker and Docker Compose; MongoDB runs in a container for database storage.

CI/CD Configuration & Execution
-------------------------------
1.Pipeline Concept – Intended to automate building Docker images and deploying updates on EC2 whenever code changes in GitHub.

2.GitHub Actions / Jenkins – Workflow can pull the latest code, build backend/frontend images, and restart containers automatically.

3.Manual Execution – Currently, Docker images are built and deployed manually using docker-compose up -d.

4.Future Automation – Pipeline setup would include Docker Hub integration (optional) and SSH deployment to EC2.

5.Verification – Deployment success can be verified by checking running containers (docker-compose ps) and accessing the application via EC2 public IP.




