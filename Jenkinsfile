pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Code is checked out by Jenkins'
                sh 'ls -la'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-project:lab .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                    if docker ps -a --format '{{.Names}}' | grep -q '^docker-container$'; then
                        docker rm -f docker-container
                    fi
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh 'docker run -d --name docker-container -p 8081:80 jenkins-project:lab'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -f http://localhost:8080'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}