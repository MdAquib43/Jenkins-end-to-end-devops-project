
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh '''
                    . .venv/bin/activate
                    python3 -m unittest discover -s tests -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t flask-devops-app:latest .
                '''
            }
        }

        stage('Push to AWS ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 237162087889.dkr.ecr.us-east-1.amazonaws.com

                    docker tag flask-devops-app:latest 237162087889.dkr.ecr.us-east-1.amazonaws.com/flask-devops-app:v1

                    docker push 237162087889.dkr.ecr.us-east-1.amazonaws.com/flask-devops-app:v1
                '''
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline, Docker build and ECR push completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}

