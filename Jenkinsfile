pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Repository checkout completed'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-python-app .'
            }
        }

        stage('Test Application') {
            steps {
                sh 'docker run --rm jenkins-python-app'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image built successfully!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Notification required!'
        }
    }
}
