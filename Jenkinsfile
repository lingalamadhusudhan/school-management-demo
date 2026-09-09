pipeline {
    agent any

    environment {
        IMAGE_NAME = 'school-management-demo'
        PORT = '8080'
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:latest .'
            }
        }

        stage('Run Test Container') {
            steps {
                bat 'docker run -d --name school-demo-test -p %PORT%:80 %IMAGE_NAME%:latest'
            }
        }

        stage('Health Check') {
            steps {
                bat 'curl -I http://localhost:%PORT%'
            }
        }
    }

    post {
        always {
            bat 'docker stop school-demo-test || exit 0'
            bat 'docker rm school-demo-test || exit 0'
        }
    }
}