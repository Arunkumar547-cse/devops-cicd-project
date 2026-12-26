
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'python --version'
                bat 'if not exist .venv\\Scripts\\python.exe python -m venv .venv'
                bat '.venv\\Scripts\\python.exe -m pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                bat '.venv\\Scripts\\python.exe -m pytest -v'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t devops-flask-app:%BUILD_NUMBER% -t devops-flask-app:latest .'
            }
        }

        stage('Deploy Application') {
            steps {
                bat '''
                    docker rm -f devops-flask-deployment 2>NUL
                    docker run -d --name devops-flask-deployment -p 5001:5000 devops-flask-app:%BUILD_NUMBER%
                '''
            }
        }
    }
}
