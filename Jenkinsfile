pipeline {
    agent any
    stages {
        stage('Stop Existing Containers') {
            steps {
                sh 'docker compose down || true'
            }
        }
        stage('Build & Deploy') {
            steps {
                sh 'docker compose up -d --build'
            }
        }
        stage('Verify Running Containers') {
            steps {
                sh 'docker ps'
            }
        }
    }
}

