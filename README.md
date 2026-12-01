# Jenkins Mini Project – Automated CI/CD Pipeline Using Jenkins, GitHub & Docker

## 1. Project Overview

This project demonstrates how to build a basic automated CI/CD pipeline using **Jenkins, Git, GitHub, Docker, and Ubuntu Linux**.

The main objective is to automate the software development and deployment process. Whenever application code is updated, Jenkins can retrieve the latest source code, perform basic testing, build a Docker image, and deploy the application inside a Docker container.

This project is designed for DevOps beginners who want practical experience with Jenkins and CI/CD automation.

## 2. Project Objectives

- Install and configure Jenkins on Ubuntu.
- Understand Jenkins architecture and pipeline concepts.
- Integrate Jenkins with GitHub.
- Manage application source code using Git.
- Create a Jenkinsfile using Declarative Pipeline syntax.
- Automate application testing.
- Build Docker images through Jenkins.
- Deploy applications using Docker containers.
- Understand CI/CD workflows and troubleshooting.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu Linux | Operating system |
| Jenkins LTS | CI/CD automation server |
| Java 21 | Runtime environment for Jenkins |
| Git | Version control |
| GitHub | Remote source code repository |
| Docker | Application containerization |
| Nginx | Web server |
| HTML | Application frontend |
| Bash | Shell scripting |
| Jenkinsfile | Pipeline configuration |

## 4. Project Architecture

```text
                 Developer
                     |
                     |
               Push Code
                     |
                     v
                  GitHub
                     |
                     |
                Jenkins
                     |
                     v
              Checkout Code
                     |
                     v
               Test Stage
                     |
                     v
           Build Docker Image
                     |
                     v
              Deploy Stage
                     |
                     v
              Docker Container
                     |
                     v
                Nginx Server
                     |
                     v
              Web Application
                     |
                     v
             http://localhost:8081
```

## 5. Project Directory Structure

```text
jenkins-mini-project/
│
├── Dockerfile
│
├── Jenkinsfile
│
├── index.html
│
└── README.md
```

### File Descriptions

**Dockerfile**
- Contains instructions to create the Docker image.
- Uses Nginx Alpine as the base image.
- Copies the HTML application into the Nginx web directory.

**Jenkinsfile**
- Contains Jenkins pipeline instructions.
- Defines checkout, testing, Docker build, and deployment stages.
- Automates the CI/CD process.

**index.html**
- Contains the frontend application.
- Displays the project deployment success message.

**README.md**
- Documents the project, technologies, installation, and implementation steps.

## 6. Application Installation and Configuration

### Step 1: Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 2: Install Java 21

```bash
sudo apt install fontconfig openjdk-21-jre -y
```

Verify Java:

```bash
java -version
```

### Step 3: Install Jenkins

Add the Jenkins repository key:

```bash
sudo mkdir -p /etc/apt/keyrings

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

Add the Jenkins repository:

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

Install Jenkins:

```bash
sudo apt update
sudo apt install jenkins -y
```

Start and enable Jenkins:

```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

Verify Jenkins:

```bash
sudo systemctl status jenkins
```

Access Jenkins:

```text
http://localhost:8080
```

Unlock Jenkins:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the initial administrator password and complete the setup through the browser.

### Step 4: Install Git

```bash
sudo apt install git -y
```

Verify:

```bash
git --version
```

Configure Git:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

### Step 5: Install Docker

Install prerequisites:

```bash
sudo apt install ca-certificates curl -y
```

Add Docker's official repository key:

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Configure the repository:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "\${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Install Docker:

```bash
sudo apt update

sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

Start Docker:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

Verify:

```bash
sudo docker --version
sudo docker run hello-world
```

Allow Jenkins to access Docker in this single-machine learning environment:

```bash
sudo usermod -aG docker jenkins

sudo systemctl restart jenkins
```

**Note:** Docker group membership grants powerful host-level privileges. Use appropriate isolation and access controls in production environments.

## 7. Create the Application

Create the project directory:

```bash
mkdir jenkins-mini-project

cd jenkins-mini-project
```

Create the HTML file:

```bash
nano index.html
```

Add the following code:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Jenkins CI/CD Project</title>
</head>
<body>

    <h1>Welcome to Jenkins CI/CD Project</h1>

    <h2>Application deployed successfully!</h2>

    <p>Built using Jenkins, GitHub and Docker.</p>

    <p>DevOps Engineer Practical Project.</p>

</body>
</html>
```

## 8. Create Dockerfile

Create the Dockerfile:

```bash
nano Dockerfile
```

Add:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

### Dockerfile Explanation

- `FROM`: Specifies the base Docker image.
- `nginx:alpine`: Uses a lightweight Nginx image.
- `COPY`: Copies application files into the container.
- `/usr/share/nginx/html/`: Default Nginx web root.
- `EXPOSE 80`: Documents the application's container port.

## 9. Create Jenkinsfile

Create the pipeline file:

```bash
nano Jenkinsfile
```

Add the following Declarative Pipeline:

```groovy
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code'
                checkout scm
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'

                sh '''
                    test -f index.html
                    grep -q "Welcome to Jenkins CI/CD Project" index.html
                    echo "Application test passed"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                sh '''
                    docker build -t jenkins-mini-app:${BUILD_NUMBER} .
                    docker tag jenkins-mini-app:${BUILD_NUMBER} jenkins-mini-app:latest
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'

                sh '''
                    docker rm -f jenkins-mini-container || true

                    docker run -d \
                    --name jenkins-mini-container \
                    -p 8081:80 \
                    jenkins-mini-app:${BUILD_NUMBER}

                    sleep 3

                    curl --fail http://localhost:8081
                '''
            }
        }
    }

    post {

        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
```

## 10. Jenkins Pipeline Explanation

### Stage 1: Checkout

```groovy
checkout scm
```

Retrieves the source code from the configured GitHub repository.

### Stage 2: Test

```bash
test -f index.html
```

Checks whether the application file exists.

```bash
grep -q "Welcome to Jenkins CI/CD Project" index.html
```

Checks whether the expected text exists in the application.

### Stage 3: Build Docker Image

```bash
docker build -t jenkins-mini-app:${BUILD_NUMBER} .
```

Builds a Docker image using the current application source code.

`BUILD_NUMBER` is a Jenkins environment variable that identifies each pipeline execution.

### Stage 4: Deploy

```bash
docker rm -f jenkins-mini-container || true
```

Removes an existing container if present.

```bash
docker run -d \
--name jenkins-mini-container \
-p 8081:80 \
jenkins-mini-app:${BUILD_NUMBER}
```

Starts the application inside a Docker container.

### Stage 5: Post

The post section executes actions after pipeline completion.

- `success`: Executes when the pipeline succeeds.
- `failure`: Executes when the pipeline fails.
- `always`: Executes regardless of the final pipeline result.

## 11. Upload Project to GitHub

Initialize Git:

```bash
git init
```

Add files:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Initial Jenkins CI CD project"
```

Rename the branch:

```bash
git branch -M main
```

Add the GitHub remote:

```bash
git remote add origin https://github.com/YOUR_USERNAME/jenkins-mini-project.git
```

Push the code:

```bash
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## 12. Configure Jenkins Pipeline Job

1. Open Jenkins at `http://localhost:8080`.
2. Click **New Item**.
3. Enter the job name `jenkins-mini-cicd`.
4. Select **Pipeline**.
5. Click OK.
6. Find the Pipeline configuration section.
7. Select **Pipeline script from SCM**.
8. Select Git.
9. Enter your GitHub repository URL.
10. Set the branch to `*/main`.
11. Set Script Path to `Jenkinsfile`.
12. Click Save.

## 13. Execute the Pipeline

Open the Jenkins job:

```text
jenkins-mini-cicd
```

Click:

```text
Build Now
```

Jenkins will execute these stages:

1. Checkout
2. Test
3. Build Docker Image
4. Deploy

Check the execution logs through:

**Build Number → Console Output**

Expected messages:

```text
Application test passed
```

```text
CI/CD Pipeline completed successfully!
```

## 14. Verify Docker Deployment

Check running containers:

```bash
sudo docker ps
```

Check Docker images:

```bash
sudo docker images
```

Verify the application:

```bash
curl http://localhost:8081
```

Open the browser:

```text
http://localhost:8081
```

Expected result:

- Welcome to Jenkins CI/CD Project
- Application deployed successfully!
- Built using Jenkins, GitHub and Docker.

## 15. Jenkins Webhook Integration (Optional)

GitHub Webhooks can trigger Jenkins automatically when code changes are pushed.

Configuration:

1. Open your Jenkins job.
2. Click Configure.
3. Select **GitHub hook trigger for GITScm polling**.
4. Save the configuration.
5. Open GitHub repository Settings.
6. Select Webhooks.
7. Click Add Webhook.
8. Enter your reachable Jenkins webhook endpoint.

Payload URL:

```text
http://YOUR_JENKINS_PUBLIC_IP:8080/github-webhook/
```

Content type:

```text
application/json
```

Select the push event and activate the webhook.

**Important:** Jenkins must be reachable from GitHub. Do not expose an unsecured Jenkins instance publicly. Use HTTPS, authentication, firewall restrictions and a secured network endpoint.

## 16. Troubleshooting Commands

| Purpose | Command |
|---|---|
| Check Jenkins status | `sudo systemctl status jenkins` |
| Restart Jenkins | `sudo systemctl restart jenkins` |
| View Jenkins logs | `sudo journalctl -u jenkins -f` |
| Check Docker status | `sudo systemctl status docker` |
| Check Docker containers | `sudo docker ps -a` |
| Check Docker images | `sudo docker images` |
| Check Jenkins user groups | `id jenkins` |
| Check port 8080 | `sudo ss -lntp \| grep 8080` |
| Check port 8081 | `sudo ss -lntp \| grep 8081` |
| Check Git version | `git --version` |

## 17. Important Jenkins Concepts Learned

| Concept | Description |
|---|---|
| Jenkins | Open-source automation server |
| CI | Continuous Integration |
| CD | Continuous Delivery / Continuous Deployment |
| Pipeline | Collection of automated stages |
| Jenkinsfile | Pipeline configuration file |
| Agent | Environment that executes pipeline tasks |
| Controller | Central Jenkins management component |
| Stage | Logical section of a pipeline |
| Step | Individual pipeline operation |
| Build | One pipeline execution |
| Workspace | Directory where Jenkins performs build operations |
| Plugin | Extension that adds Jenkins functionality |
| Webhook | Event-based notification |
| BUILD_NUMBER | Jenkins build identification variable |
| Docker Image | Packaged application template |
| Docker Container | Running instance of an image |

## 18. Learning Outcomes

After completing this project, I gained practical knowledge of:

- Jenkins installation and configuration on Ubuntu.
- Linux commands and system administration.
- Git and GitHub integration.
- Jenkins Declarative Pipeline.
- Writing and understanding Jenkinsfile.
- Docker image creation.
- Container deployment.
- Automated application testing.
- CI/CD pipeline implementation.
- Basic application verification and troubleshooting.

## 19. Future Enhancements

The project can be upgraded with the following technologies:

1. **SonarQube:** Automated source code quality analysis.
2. **Trivy:** Docker image vulnerability scanning.
3. **Docker Hub:** Publishing Docker images to a container registry.
4. **Kubernetes:** Container orchestration and application deployment.
5. **Terraform:** Infrastructure provisioning.
6. **Ansible:** Configuration management.
7. **Prometheus and Grafana:** Monitoring and visualization.
8. **Email Notifications:** Pipeline success and failure notifications.

## 20. Conclusion

This project demonstrates a basic end-to-end CI/CD workflow using Jenkins, GitHub, Docker and Ubuntu.

It reduces manual deployment activities by automating source code retrieval, testing, image building and application deployment.

This hands-on project provides a foundation for understanding Jenkins and implementing more advanced DevOps automation workflows.

---

**Project Category:** DevOps / CI/CD Automation

**Difficulty Level:** Beginner

**Author:** Nandan Jain

**Repository:** https://github.com/nandansjaiin/jenkins-mini-project

**Technologies:** Jenkins | Git | GitHub | Docker | Ubuntu | Nginx | HTML
