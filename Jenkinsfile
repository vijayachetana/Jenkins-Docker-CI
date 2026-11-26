
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        PYTHON = "C:\\Users\\VVCE\\AppData\\Local\\Programs\\Python\\Python311\\python.exe"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Check Python') {
            steps {
                bat '"%PYTHON%" --version'
            }
        }

        stage('3. Application Build & Test') {
            steps {
                bat '"%PYTHON%" app.py'
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                bat 'docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Docker image pushed successfully."
        }

        failure {
            echo "Pipeline failed. Check the console output."
        }
    }
}
