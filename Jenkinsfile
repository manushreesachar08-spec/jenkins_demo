pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'GitHub Repository Connected'
            }
        }

        stage('Build') {
            steps {
                bat 'python --version'
            }
        }

        stage('Execute') {
            steps {
                bat 'python main.py'
            }
        }

        stage('Success') {
            steps {
                echo 'Project Executed Successfully!'
            }
        }
    }
}
