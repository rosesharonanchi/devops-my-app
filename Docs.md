
# Technical Documentation
## Dockerized Web Application – End-to-End CI/CD Pipeline

## 1. Project Overview

This document describes the technical architecture, configuration, deployment process, and monitoring implementation of the Dockerized Web Application CI/CD Pipeline.

The project integrates Docker, GitHub Actions, Docker Hub, Render, and UptimeRobot to automate the delivery and monitoring of a containerized web application.

**Project Repository:**  
https://github.com/rosesharonanchi/dockerized-webapp-cicd-pipeline

## 2. Infrastructure Architecture

The application follows a container-based deployment architecture.

### Architecture Diagram

```text
                 Developer
                     |
                     v
              GitHub Repository
                     |
                     v
              GitHub Actions
                     |
                     v
              Docker Image Build
                     |
                     v
                Docker Hub
                     |
                     v
             Render Deploy Hook
                     |
                     v
             Render Cloud Service
                     |
                     v
             Live Web Application
                     |
                     v
              UptimeRobot
                     |
                     v
             Email Notifications
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| GitHub | Source code hosting and version control |
| GitHub Actions | CI/CD workflow automation |
| Docker | Application containerization |
| Docker Hub | Container image storage |
| Render | Cloud deployment and hosting |
| UptimeRobot | Application availability monitoring |
| Nginx Alpine | Web server |

### Application Delivery Flow

1. Developers push application changes to GitHub.
2. GitHub Actions detects changes based on workflow triggers.
3. Docker Buildx prepares the image build environment.
4. The application is packaged into a Docker image.
5. The image is published to Docker Hub when changes are pushed to `main`.
6. GitHub Actions calls the Render deploy hook.
7. Render initiates deployment using the configured Docker image.
8. UptimeRobot monitors the public application endpoint.

---

## 3. Docker Containerization

Docker packages the application and its runtime environment into a portable container image.

The project uses Nginx Alpine to serve the static website.

### Dockerfile

```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html

EXPOSE 80
```

### Configuration Explanation

- `FROM nginx:alpine`: Uses the lightweight Nginx Alpine base image.
- `COPY . /usr/share/nginx/html`: Copies the application files into the Nginx web directory.
- `EXPOSE 80`: Documents the HTTP port used by the container.

### Building the Docker Image

Run the following command from the project directory:

```powershell
docker build -t dockerized-webapp-cicd-pipeline:latest .
```

This builds the image using the Dockerfile in the current directory.

### Running the Container

```powershell
docker run -d -p 8080:80 --name webapp-container dockerized-webapp-cicd-pipeline:latest
```

| Option | Description |
|---|---|
| `-d` | Runs the container in detached mode |
| `-p 8080:80` | Maps host port 8080 to container port 80 |
| `--name` | Assigns a name to the container |

The application is accessible at:

http://localhost:8080

### Container Management

Check running containers:

```powershell
docker ps
```

View container logs:

```powershell
docker logs webapp-container
```

Stop the container:

```powershell
docker stop webapp-container
```

Remove the container:

```powershell
docker rm webapp-container
```

List available images:

```powershell
docker images
```

---

## 4. Source Code Management

Git and GitHub manage the application source code and version history.

The repository uses feature branches and pull requests to organize changes before they are integrated into the main branch.

### Branching Workflow

```text
          Main Branch
               |
               v
         Feature Branch
               |
               v
          Code Changes
               |
               v
          Git Commit
               |
               v
          Push to GitHub
               |
               v
          Pull Request
               |
               v
         Review and Merge
               |
               v
          Main Branch
```

### Common Git Commands

Check repository status:

```powershell
git status
```

Create a feature branch:

```powershell
git checkout -b update-project
```

Stage and commit changes:

```powershell
git add .
git commit -m "Update project configuration"
```

Push the branch:

```powershell
git push -u origin update-project
```

After pushing, create a pull request on GitHub to merge the changes into `main`.

---

## 5. CI/CD Pipeline with GitHub Actions

GitHub Actions automates Docker image building, publishing, and deployment triggering.

### Workflow Location

```text
.github/workflows/docker-build.yml
```

### Workflow Triggers

| Trigger | Behavior |
|---|---|
| Push to `main` | Builds and publishes the Docker image |
| Pull request to `main` | Builds the image for validation without publishing |
| `workflow_dispatch` | Allows manual workflow execution |

### Pipeline Stages

**1. Source Checkout**

The checkout action retrieves the repository contents so the workflow can access the application files and Dockerfile.

**2. Docker Buildx Setup**

Configures Docker Buildx for building the container image.

**3. Docker Hub Authentication**

Authenticates with Docker Hub using GitHub repository secrets. Authentication is skipped for pull request builds.

**4. Docker Image Build**

Executes the Dockerfile to package the application into a container image.

**5. Image Publishing**

Publishes the image to Docker Hub when code is pushed to `main`.

**6. Render Deployment Trigger**

Calls the Render deploy hook after successful image publishing.

### Docker Image Tagging

The pipeline uses two image tags:

| Tag | Purpose |
|---|---|
| `latest` | Identifies the latest published image |
| Git commit SHA | Identifies the exact source revision used for the build |

Commit SHA tagging supports image traceability and helps identify the source code associated with a particular build.

### GitHub Actions Secrets

The following secrets are configured under:

**GitHub Repository → Settings → Secrets and variables → Actions**

| Secret | Description |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub account username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `RENDER_DEPLOY_HOOK` | Render deployment hook URL |

These credentials allow the workflow to authenticate with external services without exposing sensitive information in the repository.

---

## 6. Docker Hub Integration

Docker Hub serves as the container image registry.

It stores the image produced by GitHub Actions and makes it available to the Render deployment service.

### Docker Hub Repository

https://hub.docker.com/r/rosesharon/dockerized-webapp-cicd-pipeline

### Published Image

```text
rosesharon/dockerized-webapp-cicd-pipeline:latest
```

### Pulling the Image

```powershell
docker pull rosesharon/dockerized-webapp-cicd-pipeline:latest
```

### Verifying the Image

```powershell
docker images
```

The output should display the published repository and its associated image tag.

### Why Docker Hub Is Used

Docker Hub separates application source code from the built container image.

This allows deployment platforms to retrieve a ready-to-run image without building the application directly from its source repository.

---

## 7. Cloud Deployment with Render

Render hosts the application using the Docker image published to Docker Hub.

### Deployment Configuration

The Render service is configured to use:

```text
docker.io/rosesharon/dockerized-webapp-cicd-pipeline:latest
```

Render retrieves the image from Docker Hub and runs the Nginx container as a web service.

### Automated Deployment Using a Deploy Hook

A Render deploy hook is stored in GitHub repository secrets under:

```text
RENDER_DEPLOY_HOOK
```

After the Docker image is successfully published, GitHub Actions calls the deploy hook to initiate deployment.

**Deployment sequence:**

1. GitHub Actions builds the image.
2. The image is pushed to Docker Hub.
3. The workflow calls the Render deploy hook.
4. Render initiates a new deployment using the configured image.
5. The application becomes available through its public URL after successful deployment.

**Important:** Updating a Docker image tag in Docker Hub does not automatically guarantee that an image-backed Render service will redeploy. The deploy hook provides the deployment trigger.

### Live Application

https://dockerized-webapp-cicd-pipeline.onrender.com

### Deployment Verification

Verify the deployment by checking:

- The Render deployment status.
- The availability of the public application URL.
- Whether the website loads correctly.
- Whether the latest application changes are reflected.

---

## 8. Application Monitoring with UptimeRobot

UptimeRobot monitors the availability of the deployed application.

### Monitor Configuration

| Setting | Configuration |
|---|---|
| Monitor Type | HTTP(s) |
| Target | Render public application URL |
| Alert Method | Email notifications |

### Monitoring Process

UptimeRobot periodically sends HTTP requests to the configured application endpoint.

The monitoring service evaluates the response to determine whether the application is available.

When an outage is detected, an alert is sent through the configured notification channel.

### Monitoring Capabilities

- Application availability checks.
- Uptime tracking.
- Response-time visibility.
- Downtime detection.
- Email notifications for downtime.
- Recovery notifications when service availability returns.

### Monitoring Verification

Verify the monitor through the UptimeRobot dashboard.

Confirm that:

- The monitor is active.
- The configured application URL is correct.
- The endpoint responds successfully.
- Email notifications are configured.

---

## 9. Testing and Verification

The following checks validate the major components of the deployment infrastructure.

| Component | Verification | Expected Result |
|---|---|---|
| Docker | `docker images` | Application image exists |
| Container | `docker ps` | Container is running |
| Local application | `http://localhost:8080` | Website loads |
| GitHub Actions | Repository Actions tab | Workflow succeeds |
| Docker Hub | Image repository | Published image is available |
| Render | Public application URL | Application is accessible |
| UptimeRobot | Monitoring dashboard | Monitor is active |

### End-to-End Pipeline Validation

A complete validation should confirm that:

1. A code change is pushed to `main`.
2. GitHub Actions executes successfully.
3. A new Docker image is published.
4. The Render deploy hook is called.
5. Render completes the deployment.
6. The public application is accessible.
7. UptimeRobot continues monitoring the endpoint.

---

## 10. Troubleshooting

### Docker Build Failure

**Possible causes:**
- Docker Desktop is not running.
- The Dockerfile contains an invalid instruction.
- Required application files are missing.

**Verification:**

```powershell
docker version
docker build -t dockerized-webapp-cicd-pipeline:latest .
```

### Container Is Not Running

Check container status:

```powershell
docker ps -a
```

Inspect container logs:

```powershell
docker logs webapp-container
```

### Local Application Is Not Accessible

Verify the container and port mapping:

```powershell
docker port webapp-container
```

The expected mapping is host port `8080` to container port `80`.

### GitHub Actions Authentication Failure

Verify that:

- `DOCKERHUB_USERNAME` is correct.
- `DOCKERHUB_TOKEN` is valid.
- Repository secrets are configured correctly.

### Docker Image Is Not Published

Check the GitHub Actions execution logs and confirm that:

- The workflow runs on a push to `main`.
- Docker Hub authentication succeeds.
- The image publishing step completes successfully.

### Render Deployment Does Not Update

Verify that:

- The image was successfully published.
- Render references the correct Docker image.
- The deploy hook secret is configured.
- The deployment trigger succeeds.

### UptimeRobot Reports Downtime

Check the Render service status and confirm that the public application URL is correct and accessible.

---

## 11. Security and Operational Practices

The project follows these security practices:

- Store sensitive credentials in GitHub Actions secrets.
- Use Docker Hub access tokens for authentication.
- Never commit access tokens or deployment hook URLs.
- Keep sensitive configuration outside source-controlled files.
- Use commit SHA image tags for build traceability.
- Validate pull request builds without publishing images.

For production environments, additional measures such as dependency scanning, image vulnerability scanning, and restricted deployment permissions can strengthen the pipeline.

---

## 12. Maintenance and Future Improvements

The implementation can be extended through:

- Automated application testing before image publishing.
- Docker image vulnerability scanning.
- Dependency and security scanning.
- Deployment rollback procedures.
- Infrastructure as Code using Terraform.
- Centralized application logging.
- More advanced monitoring and alerting.

These improvements can increase deployment reliability, security, and operational visibility.

---

## 13. Conclusion

This project demonstrates an integrated DevOps delivery workflow covering source code management, Docker containerization, automated image publishing, cloud deployment, and application monitoring.

The combination of GitHub Actions, Docker, Docker Hub, Render, and UptimeRobot provides a repeatable approach to delivering and maintaining containerized web applications.

---

## Project Information

**Project:** Dockerized Web Application – End-to-End CI/CD Pipeline

**Author:** Rose Sharon Anchi

**GitHub:**  
https://github.com/rosesharonanchi

**Repository:**  
https://github.com/rosesharonanchi/dockerized-webapp-cicd-pipeline

**Docker Hub:**  
https://hub.docker.com/r/rosesharon/dockerized-webapp-cicd-pipeline

**Live Application:**  
https://dockerized-webapp-cicd-pipeline.onrender.com
