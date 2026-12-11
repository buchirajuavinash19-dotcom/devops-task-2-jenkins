
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Node.js Application'
                bat 'npm install'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
                bat 'npm test'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker Image'
                bat 'docker build -t devops-task2-app .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
                bat 'docker rm -f devops-task2-container 2>NUL || exit /b 0'
                bat 'docker run -d --name devops-task2-container -p 3000:3000 devops-task2-app'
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
