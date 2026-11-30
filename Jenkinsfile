pipeline {
    agent any

    environment {
        IMAGE_NAME = 'school-management-demo'
        PORT = '8080'
        // Ensure Homebrew & Docker CLI paths are available to Jenkins on macOS
        PATH = "/opt/homebrew/bin:/usr/local/bin:${env.PATH}"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:latest .'
            }
        }

        stage('Run Test Container') {
            steps {
                sh 'docker run -d --name school-demo-test -p ${PORT}:80 ${IMAGE_NAME}:latest'
            }
        }

        stage('Health Check') {
            steps {
                sh 'sleep 3 && curl -f -I http://localhost:${PORT}'
            }
        }
    }

    post {
        always {
            sh 'docker stop school-demo-test || true'
            sh 'docker rm school-demo-test || true'
        }
    }
}
