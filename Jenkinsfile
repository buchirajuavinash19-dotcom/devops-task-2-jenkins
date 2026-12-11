
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Node.js Application'
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
                sh 'npm test'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker Image'
                sh 'docker build -t devops-task2-app .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
                sh 'docker rm -f devops-task2-container || true'
                sh 'docker run -d --name devops-task2-container -p 3000:3000 devops-task2-app'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Completed Successfully!'
        }

        failure {
            echo 'Pipeline Failed!'
        }
    }
}
