# AWS CI/CD Pipeline with Docker

[![CI/CD Pipeline](https://github.com/manu-mishra-cloud/aws-cicd-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/manu-mishra-cloud/aws-cicd-pipeline/actions/workflows/ci.yml)

An automated CI/CD pipeline that tests, builds, and deploys a Python Flask application to AWS EC2 using GitHub Actions and Docker.

**Live Demo:** https://wa-front.duckdns.org/ci-demo/

**Health Check:** https://wa-front.duckdns.org/ci-demo/health

---

## Project Overview

This project demonstrates an automated application deployment workflow using GitHub Actions, Docker, and AWS EC2.

When code is pushed to the `main` branch:

1. GitHub Actions checks out the repository.
2. Python dependencies are installed.
3. Automated tests run using pytest.
4. If tests pass, GitHub Actions connects to AWS EC2 through SSH.
5. The latest code is pulled from GitHub.
6. A Docker image is built on EC2.
7. Tests run inside the Docker image.
8. The previous application container is replaced with the new container.
9. A health check verifies the deployment.

Pull requests targeting `main` run the CI test job without deploying.

## Architecture

```mermaid
flowchart TD
    A[Developer] --> B[Git Push to GitHub]
    B --> C[GitHub Actions]
    C --> D[Install Dependencies]
    D --> E[Run Pytest]
    E -->|Tests Pass on main push| F[SSH into AWS EC2]
    F --> G[Pull Latest Code]
    G --> H[Build Docker Image]
    H --> I[Run Docker Tests]
    I --> J[Start Flask Container]
    J --> K[Health Check]
    K --> L[Nginx Reverse Proxy]
    L --> M[HTTPS Live Application]
```

## Technology Stack

| Category | Technology |
|---|---|
| Language | Python 3.12 |
| Backend | Flask |
| Testing | Pytest |
| CI/CD | GitHub Actions |
| Containerization | Docker |
| Cloud | AWS EC2 |
| Operating System | Ubuntu Linux |
| Web Server | Nginx |
| HTTPS | Let's Encrypt |
| Version Control | Git and GitHub |

## Project Features

- Automated testing on pushes and pull requests.
- Automated deployment after successful tests on `main`.
- Docker-based application deployment.
- SSH-based deployment to AWS EC2.
- Application health-check endpoint.
- Nginx reverse proxy configuration.
- HTTPS access using Let's Encrypt.
- Non-root user inside the Docker container.
- Docker container restart policy.

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Application homepage |
| `/health` | Application health status |
| `/api/info` | Application information |

## Automated Tests

The project includes three pytest tests:

- Homepage response validation.
- Health endpoint validation.
- API information validation.

Run tests locally:

```bash
pytest -v
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/manu-mishra-cloud/aws-cicd-pipeline.git
cd aws-cicd-pipeline
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Activate on Linux:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run tests:

```bash
pytest -v
```

Start the application:

```bash
python app.py
```

Open:

- http://localhost:5000/
- http://localhost:5000/health
- http://localhost:5000/api/info

## Docker

Build the Docker image:

```bash
docker build -t aws-cicd-pipeline:latest .
```

Run the container:

```bash
docker run -d \
  --name aws-cicd-pipeline-container \
  -p 127.0.0.1:5001:5000 \
  aws-cicd-pipeline:latest
```

Test the application:

```bash
curl http://localhost:5001/health
```

## GitHub Actions Secrets

The deployment workflow uses these GitHub repository secrets:

- `EC2_HOST`
- `EC2_USER`
- `EC2_SSH_KEY`
- `EC2_KNOWN_HOSTS`

Sensitive credentials are stored in GitHub Secrets rather than committed to the repository.

## Repository Structure

```text
aws-cicd-pipeline/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── app.py
├── test_app.py
├── requirements.txt
├── Dockerfile
├── .gitignore
└── README.md
```

## What I Learned

- Building CI/CD workflows with GitHub Actions.
- Writing and running automated tests with pytest.
- Containerizing Python applications with Docker.
- Deploying applications to AWS EC2.
- Managing Linux servers using SSH.
- Configuring Nginx as a reverse proxy.
- Setting up HTTPS using Let's Encrypt.
- Managing deployment credentials using GitHub Secrets.

## Author

**Manoranjan Mishra**

Portfolio: https://manu-mishra.vercel.app/

GitHub: https://github.com/manu-mishra-cloud

Project Repository: https://github.com/manu-mishra-cloud/aws-cicd-pipeline