pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
                sh 'ls -l'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Python application'
                sh 'python3 -m py_compile helloworld.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Python application'
                sh 'python3 helloworld.py'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
                echo 'Deployment completed successfully!'
            }
        }
    }
}
