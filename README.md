# devops-task-2-jenkins
Simple Jenkins Pipeline for CI/CD using Docker
# DevOps Task 2 - Jenkins CI/CD Pipeline using Docker

## Project Overview
This project demonstrates a simple CI/CD pipeline using Jenkins, GitHub, Node.js, and Docker. The pipeline automatically builds, tests, creates a Docker image, and deploys the application inside a Docker container.

## Technologies Used
- Jenkins
- Git and GitHub
- Node.js
- NPM
- Docker
- Windows 11
- WSL 2

## CI/CD Pipeline Stages

1. **GitHub Checkout** – Fetches the source code from the GitHub repository.
2. **Build** – Installs project dependencies using `npm install`.
3. **Test** – Checks the JavaScript file using `npm test`.
4. **Docker Build** – Creates a Docker image named `devops-task2-app`.
5. **Deploy** – Runs the application inside a Docker container.

## Docker Details

- Docker Image: `devops-task2-app`
- Container Name: `devops-task2-container`
- Port Mapping: `3000:3000`

## How to Run

Clone the repository:

```bash
git clone https://github.com/buchirajuavinash19-dotcom/devops-task-2-jenkins.git
```

Build Docker image:

```bash
docker build -t devops-task2-app .
```

Run Docker container:

```bash
docker run -d --name devops-task2-container -p 3000:3000 devops-task2-app
```

Check running containers:

```bash
docker ps
```

Open the application:

http://localhost:3000

## Project Status

**Successfully Completed**

- Jenkins CI/CD pipeline executed successfully.
- Build and Test stages passed.
- Docker image created successfully.
- Docker container deployed and running.

## Author
B. Avinash

DevOps Internship - Task 2
