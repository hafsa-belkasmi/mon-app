pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code récupéré depuis GitHub'
            }
        }

        stage('Install') {
            steps {
                sh 'docker run --rm -v "$PWD":/app -w /app node:20-alpine npm install'
            }
        }

        stage('Build') {
            steps {
                sh 'docker run --rm -v "$PWD":/app -w /app node:20-alpine npm run build'
            }
        }
    }
}