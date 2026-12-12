
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'sushmitha416/dockerhub-java-app'
        IMAGE_TAG = 'latest'

        DOCKER_PATH = 'C:\\Users\\Sushmitha K\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'

        MAVEN_PATH = 'C:\\Users\\Sushmitha K\\Downloads\\apache-maven-3.10.3-bin\\apache-maven-3.10.3\\bin\\mvn.cmd'
    }

    stages {

        stage('Check Tools') {
            steps {
                echo 'Checking Java, Maven and Docker...'

                bat 'java -version'

                bat 'call "%MAVEN_PATH%" -version'

                bat '"%DOCKER_PATH%" --version'

                bat '"%DOCKER_PATH%" info'
            }
        }

        stage('Build Java Application') {
            steps {
                echo 'Building Java application using Maven...'

                bat 'call "%MAVEN_PATH%" -B clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat '"%DOCKER_PATH%" build -t %IMAGE_NAME%:%IMAGE_TAG% .'
            }
        }

        stage('Login to Docker Hub') {
            steps {
                echo 'Logging in to Docker Hub...'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    bat '''
                        @echo off
                        echo %DOCKER_TOKEN% | "%DOCKER_PATH%" login -u %DOCKER_USER% --password-stdin
                        if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                echo 'Pushing Docker image to Docker Hub...'

                bat '"%DOCKER_PATH%" push %IMAGE_NAME%:%IMAGE_TAG%'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Java application built and Docker image pushed to Docker Hub!'
        }

        failure {
            echo 'FAILURE: Pipeline execution failed. Check Console Output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
