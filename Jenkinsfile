
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'DOCKERHUB_USERNAME/dockerhub-java-app'
        IMAGE_TAG = 'latest'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Tools') {
            steps {
                bat 'java -version'

                bat '''
                    call "C:\\Users\\Sushmitha K\\Downloads\\apache-maven-3.10.3-bin\\apache-maven-3.10.3\\bin\\mvn.cmd" -version
                '''

                bat 'docker --version'
            }
        }

        stage('Build') {
            steps {
                bat '''
                    call "C:\\Users\\Sushmitha K\\Downloads\\apache-maven-3.10.3-bin\\apache-maven-3.10.3\\bin\\mvn.cmd" -B clean package
                '''
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    bat '''
                        @echo off

                        echo %DOCKER_TOKEN% | docker login -u %DOCKER_USER% --password-stdin
                        if errorlevel 1 exit /b 1

                        docker push %IMAGE_NAME%:%IMAGE_TAG%
                        if errorlevel 1 exit /b 1

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Application built and Docker image pushed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
