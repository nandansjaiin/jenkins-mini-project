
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

