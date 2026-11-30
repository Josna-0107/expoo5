pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Josna-0107/expoo5.git'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building the application...'
                bat 'dir'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"C:\\Users\\josna\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t josnajohnson/jenkins-demo:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub_credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat 'echo %DOCKER_PASSWORD% | "C:\\Users\\josna\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" login -u %DOCKER_USERNAME% --password-stdin'
                    bat '"C:\\Users\\josna\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push josnajohnson/jenkins-demo:latest'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
