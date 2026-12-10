pipeline {
    agent any

    tools {
        jdk 'JDK-21'
        maven 'Maven-3'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh 'mvn clean test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Deploying application to staging...'
                sh '''
                    mkdir -p /var/lib/jenkins/staging
                    cp -r target/classes /var/lib/jenkins/staging/
                '''
                echo 'Deployment completed successfully!'
            }
        }
    }
}
