pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Food Delivery Application'
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                if not exist "C:\\Jenkins\\staging\\Food-Delivery-App" mkdir "C:\\Jenkins\\staging\\Food-Delivery-App"

                copy /Y "index.html" "C:\\Jenkins\\staging\\Food-Delivery-App\\index.html"
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful!'
        }
        failure {
            echo 'Deployment Failed!'
        }
    }
}
