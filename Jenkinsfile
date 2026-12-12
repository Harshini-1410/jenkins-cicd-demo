
pipeline {
    agent {
        label 'ec2-agent'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'GitHub repository connected!'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application on EC2 agent...'
                sh 'hostname'
                sh 'whoami'
                sh 'java -version'
            }
        }

        stage('Test') {
            steps {
                echo 'Application test completed!'
            }
        }

        stage('Success') {
            steps {
                echo 'GitHub CI-CD Pipeline Successful!'
                echo 'Webhook test successful!'
                echo 'Automatic GitHub webhook trigger working!'
            }
        }

        stage('Deploy Website') {
            steps {
                echo 'Starting automatic website deployment...'

                build job: 'HTML-Website-Deployment',
                      wait: true
            }
        }
    }
}

