
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'py -m pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                bat 'py -m pytest -v'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t devops-demo-app .'
            }
        }
    }
}
