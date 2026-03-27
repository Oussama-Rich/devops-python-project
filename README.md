# DevOps Python Project

## Description
This project implements a CI/CD pipeline using a Python Flask application.

## Architecture
- Backend: Flask
- Database: PostgreSQL
- Docker & Docker Compose

## Tools
- GitHub
- GitHub Actions
- Jenkins
- Docker
- SonarQube (concept)
- Slack (concept)

## Pipeline
1. Push to GitHub
2. CI with GitHub Actions
3. Jenkins pipeline triggered
4. Docker build
5. Deployment with Docker Compose

## Run
docker build -t python-devops-app .
docker-compose up