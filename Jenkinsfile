pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Railway Ticket Reservation project'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Railway Ticket Reservation project'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing project files'
                bat 'if exist index.html (echo HTML file found) else (exit 1)'
                bat 'if exist style.css (echo CSS file found) else (exit 1)'
                bat 'if exist script.js (echo JavaScript file found) else (exit 1)'
            }
        }

        stage('Package') {
            steps {
                powershell 'Compress-Archive -Path index.html,style.css,script.js,Jenkinsfile -DestinationPath Railway-Ticket-Reservation.zip -Force'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
            archiveArtifacts artifacts: 'Railway-Ticket-Reservation.zip', fingerprint: true
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
