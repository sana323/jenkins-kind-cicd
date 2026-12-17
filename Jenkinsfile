pipeline {
    agent any

    environment {
        IMAGE_NAME = 'kind-app'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sana323/jenkins-kind-cicd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.IMAGE = "${env.DOCKERHUB_USER}/${IMAGE_NAME}:${BUILD_NUMBER}"
                }

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    sh '''
                    docker build -t $DOCKERHUB_USER/kind-app:$BUILD_NUMBER .
                    '''
                }
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    sh '''
                    echo "$DOCKERHUB_PASS" | docker login \
                    -u "$DOCKERHUB_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    sh '''
                    docker push $DOCKERHUB_USER/kind-app:$BUILD_NUMBER
                    '''
                }
            }
        }

    }
}
