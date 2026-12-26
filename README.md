# Automated CI/CD Pipeline Using Jenkins and Docker

## Project Overview

This project demonstrates an end-to-end Continuous Integration and Continuous Deployment (CI/CD) pipeline for a Python Flask application using Jenkins, GitHub, Docker and Pytest.

Whenever new code is pushed to the GitHub repository, Jenkins automatically detects the changes, installs dependencies, runs automated tests, builds a Docker image and deploys the application.

## Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Poll SCM
    |
    v
Checkout Source Code
    |
    v
Install Dependencies
    |
    v
Run Automated Tests (Pytest)
    |
    v
Build Docker Image
    |
    v
Deploy Docker Container
    |
    v
Flask Application
    |
    v
http://localhost:5001
```

## Technologies Used

- Python
- Flask
- Jenkins
- Docker
- Git and GitHub
- Pytest
- Windows 11
- PowerShell

## CI/CD Pipeline Stages

1. **Checkout:** Retrieves the latest source code from GitHub.
2. **Install Dependencies:** Installs application requirements using pip.
3. **Run Tests:** Executes automated tests using Pytest.
4. **Build Docker Image:** Creates a Docker image with a build-specific tag and the latest tag.
5. **Deploy Application:** Replaces the previous deployment container and starts the new application container.

## Automatic Build Trigger

Jenkins uses Poll SCM to check the GitHub repository for new commits approximately every two minutes.

Schedule:

```text
H/2 * * * *
```

When changes are detected, Jenkins automatically starts the CI/CD pipeline.

## Application Access

After successful deployment:

- Application: http://localhost:5001
- Health endpoint: http://localhost:5001/health

Expected health response:

```json
{
  "status": "healthy"
}
```

## Run the Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/Arunkumar547-cse/devops-cicd-project.git
cd devops-cicd-project
```

### 2. Create a Python virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment (PowerShell)

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Run automated tests

```bash
python -m pytest -v
```

### 6. Build the Docker image

```bash
docker build -t devops-flask-app:latest .
```

### 7. Run the Docker container

```bash
docker run -d --name devops-flask-manual -p 5002:5000 devops-flask-app:latest
```

Open http://localhost:5002 to access the application.

## Jenkins Configuration

- Pipeline job: `devops-cicd-pipeline`
- Pipeline definition: Pipeline script from SCM
- Source control: Git
- Branch: `main`
- Pipeline file: `Jenkinsfile`
- Build trigger: Poll SCM

## Project Highlights

- Implemented an automated CI/CD pipeline.
- Integrated GitHub source code management with Jenkins.
- Automated application testing using Pytest.
- Containerized a Flask application using Docker.
- Automated Docker image building and application deployment.
- Configured automatic pipeline triggering when GitHub changes are detected.

## Future Enhancements

- Kubernetes deployment.
- Prometheus and Grafana monitoring.
- Docker image publishing to Docker Hub.
- Improved deployment health checks and rollback support.

## Author

**Arun Kumar Bist**

GitHub: https://github.com/Arunkumar547-cse