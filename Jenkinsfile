pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Food Delivery Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Food Delivery Application'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Deploying Food Delivery Application to Staging'
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful!'
        }
    }
}