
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
                    AWS_ACCOUNT_ID=237162087889
                    AWS_REGION=us-east-1
                    ECR_REPO=flask-devops-app
                    IMAGE_TAG=$(git rev-parse --short HEAD)
                    ECR_URI=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPO

                    aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

                    docker tag flask-devops-app:latest $ECR_URI:$IMAGE_TAG
                    docker tag flask-devops-app:latest $ECR_URI:latest

                    docker push $ECR_URI:$IMAGE_TAG
                    docker push $ECR_URI:latest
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

