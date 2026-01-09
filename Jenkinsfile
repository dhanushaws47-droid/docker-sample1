pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t docker-sample1:1.0 .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh 'docker push dhanushdock1/docker-sample1:1.0'
            }
        }
    }
}
