pipeline {
    agent any

    environment {
        REGISTRY   = "localhost:5002"
        IMAGE_NAME = "anil-demo-app"
        PATH = "/opt/homebrew/bin:/Applications/Docker.app/Contents/Resources/bin:/usr/local/bin:${env.PATH}"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Pulling source code from GitHub...'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Executing Python application...'
                sh '/usr/bin/python3 app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t localhost:5002/abh-app:2 .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image to local registry...'
                sh 'docker push localhost:5002/abh-app:2'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI/CD Pipeline completed successfully!'
            echo 'Docker image built and pushed to registry.'
        }

        failure {
            echo 'FAILURE: Pipeline execution failed.'
            echo 'Please check the Jenkins console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
