
# DevOps My App

### A Customized Frontend Application Containerized with Docker and Automated with GitHub Actions

## Project Overview

DevOps My App is a customized frontend website built from a ThemeForest template and enhanced with Docker containerization and CI/CD automation using GitHub Actions.

The project demonstrates the practical implementation of DevOps principles, starting from frontend customization, containerization, and application deployment to automating the build and delivery process.

Initially, the application was built and deployed manually using Docker commands. To eliminate repetitive manual operations and improve the deployment workflow, GitHub Actions was introduced to automate the Docker image build and configured delivery process.

## Project Objectives

The main objectives of this project are to:

- Customize an existing ThemeForest website template.
- Package the frontend application into a Docker image.
- Run the application inside a Docker container.
- Expose the application through a host port for browser access.
- Automate the Docker build and delivery process using GitHub Actions.
- Understand and implement a practical CI/CD workflow.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Website styling |
| JavaScript | Frontend functionality |
| ThemeForest | Original website template |
| Docker | Application containerization |
| Nginx | Web server for serving the frontend |
| Git | Version control |
| GitHub | Source code repository |
| GitHub Actions | CI/CD automation |

## Project Structure

```text
devops-my-app/
│
├── css/                  # Website stylesheets
├── img/                  # Website images and assets
├── js/                   # JavaScript files
│
├── .github/
│   └── workflows/        # GitHub Actions workflows
│
├── .dockerignore         # Excludes unnecessary files from Docker builds
├── Dockerfile            # Docker image build instructions
├── index.html            # Main application entry point
├── Docs.md               # Detailed project documentation
└── README.md             # Project overview
```

## Docker Implementation

The application was containerized using Docker and Nginx.

### 1. Build the Docker Image

```bash
docker build -t devops-my-app:1.0 .
```

This command builds a Docker image using the instructions defined in the Dockerfile.

- `docker build`: Builds a Docker image.
- `-t`: Assigns a name and tag to the image.
- `devops-my-app`: Image name.
- `1.0`: Image version tag.
- `.`: Uses the current directory as the build context.

### 2. Run the Docker Container

```bash
docker run -d -p 8080:80 --name devops-my-app-container devops-my-app:1.0
```

This command creates and starts a container from the previously built image.

- `-d`: Runs the container in the background.
- `-p 8080:80`: Maps host port 8080 to container port 80.
- `--name`: Assigns a name to the container.
- `devops-my-app:1.0`: Specifies the image used to create the container.

### 3. Access the Application

Once the container is running, the application can be accessed through:

http://localhost:8080

Docker forwards requests from port 8080 on the host machine to port 80 inside the container, where Nginx serves the application.

## CI/CD Automation with GitHub Actions

Initially, the Docker image had to be rebuilt and the container recreated manually whenever the application was updated.

To improve this process, GitHub Actions was introduced to automate the CI/CD workflow.

The automated workflow is designed to:

1. Detect changes pushed to the configured GitHub branch.
2. Check out the latest source code.
3. Build the Docker image.
4. Publish the image to the configured container registry, if enabled.
5. Execute the configured deployment process, if enabled.

This reduces repetitive manual operations and provides a more consistent application delivery process.

## Key DevOps Concepts Demonstrated

- Docker image creation and management.
- Docker containerization.
- Docker port mapping.
- Dockerfile configuration.
- Docker build context and `.dockerignore`.
- Git version control and GitHub repository management.
- CI/CD pipeline automation.
- GitHub Actions workflow configuration.
- Automated application build and delivery.

## Future Improvements

Potential improvements include:

- Implement automated application testing.
- Integrate Docker image vulnerability scanning.

## Project Documentation

For a detailed explanation of the implementation process, challenges, commands, and lessons learned, see [Docs.md](Docs.md).

## Author

**Project:** DevOps My App

**Focus:** Frontend Development, Docker, Containerization and CI/CD Automation.

---

*This project was developed as a practical demonstration of DevOps principles and continuous integration and delivery.*

