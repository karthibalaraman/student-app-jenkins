
pipeline {
    agent any

    stages {

        // Stage 1: Checkout source code
        stage('Checkout') {
            steps {
                echo '======== Checkout ========'

                git branch: 'main',
                    url: 'https://github.com/karthibalaraman/student-app-jenkins.git'
            }
        }

        // Stage 2: Build Docker image
        stage('Build') {
            steps {
                echo '======== Build ========'

                sh '''
                    docker build -t student-app-jenkins:$BUILD_NUMBER .
                '''
            }
        }

        // Stage 3: Verify Docker image
        stage('Test') {
            steps {
                echo '======== Test ========'

                sh '''
                    docker image inspect student-app-jenkins:$BUILD_NUMBER
                '''
            }
        }

        // Stage 4: Docker Hub login
        stage('Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-demo',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    echo '======== Login ========'

                    sh '''
                        printf '%s' "$DOCKER_PASSWORD" | docker login \
                            -u "$DOCKER_USERNAME" --password-stdin
                    '''
                }
            }
        }

        // Stage 5: Push image to Docker Hub
        stage('Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-demo',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    echo '======== Push ========'

                    sh '''
                        docker tag student-app-jenkins:$BUILD_NUMBER \
                            "$DOCKER_USERNAME/student-app-jenkins:$BUILD_NUMBER"

                        docker push "$DOCKER_USERNAME/student-app-jenkins:$BUILD_NUMBER"
                    '''
                }
            }
        }

        // Stage 6: Deploy container
        stage('Deploy') {
            steps {
                echo '======== Deploy ========'

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-demo',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        docker rm -f student-app-new || true
                        docker stop  student-app-container
                        docker rm -f  student-app-container

                        docker run -d \
                            -p 8082:80 \
                            --name student-app-new \
                            "$DOCKER_USERNAME/student-app-jenkins:$BUILD_NUMBER"
                    '''
                }
            }
        }

        // Stage 7: Verify deployment
        stage('Verify Deployment') {
            steps {
                echo '======== Verify Deployment ========'

                sh '''
                    docker inspect -f '{{.State.Running}}' student-app-new | grep true

                    docker ps
                '''
            }
        }
    }

    // Pipeline-level post actions
    post {
        always {
            echo '======== Pipeline Completed ========'
        }

        success {
            echo 'CI/CD Pipeline executed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline execution failed!'
        }
    }
}
