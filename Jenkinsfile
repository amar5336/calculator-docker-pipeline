pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
        DOCKER_REPO = 'amareshg/simple-calculator'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Validate') {
            steps {
                bat 'mvn validate'
            }
        }

        stage('Maven Clean Package') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('JUnit Test Results') {
            steps {
                junit '**/target/surefire-reports/*.xml'
            }
        }
        stage('SonarQube Analysis') {

            steps {

                withSonarQubeEnv('SonarQube-Server') {

                    withCredentials([string(
                        credentialsId: 'sonarqube-token',
                        variable: 'SONAR_AUTH_TOKEN'
                    )]) {

                        bat 'mvn sonar:sonar -Dsonar.token=%SONAR_AUTH_TOKEN%'

                    }

                }

            }

        }

        stage('Docker Image Build') {
            steps {
                bat 'docker build -t %DOCKER_REPO%:%BUILD_NUMBER% .'
            }
        }

        stage('Docker Image Tag') {
            steps {
                bat 'docker tag %DOCKER_REPO%:%BUILD_NUMBER% %DOCKER_REPO%:latest'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off
                        powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"
                        if errorlevel 1 exit /b 1
                        docker push %DOCKER_REPO%:%BUILD_NUMBER%
                        if errorlevel 1 (docker logout & exit /b 1)
                        docker push %DOCKER_REPO%:latest
                        if errorlevel 1 (docker logout & exit /b 1)
                        docker logout
                        exit /b 0
                    '''
                }
            }
        }
    }
}
