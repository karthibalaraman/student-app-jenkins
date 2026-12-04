pipeline 
{
    agent any

    stages {
        stage('Docker Verification') {
            steps {
               sh '''
                    docker --version
                    docker version --format '{{.Client.Version}}'
                    docker version --format '{{.Server.Version}}'

                    echo "Docker and Docker Compose versions verified successfully."
               '''
            }
        }
        stage('Build Docker Image') {
            steps {
                sh '''
                    echo "Building Docker image..."
                    docker build -t student-app:$BUILD_NUMBER .

                    echo "Docker image built successfully: student-app:$BUILD_NUMBER"
                '''
            }
        }
        stage('Docker Hub Login') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "Logging in to Docker Hub..."
                        echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin

                        echo "Docker Hub login successful."
                    '''
                }
            }
        }

        stage('Push Docker Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "Logging in to Docker Hub..."
                        echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin

                        echo "Docker Hub login successful."

                        echo "Pushing Docker image to Docker Hub..."
                    docker tag student-app:$BUILD_NUMBER $DOCKER_USER/student-app:$BUILD_NUMBER
                    docker push $DOCKER_USER/student-app:$BUILD_NUMBER

                    echo "Docker image pushed successfully to Docker Hub: $DOCKER_USER/student-app:$BUILD_NUMBER"
                    '''
                }
            }
        }

        
    }

    post {
            always {
                sh 'docker logout || true'
                echo "Logged out from Docker Hub."

            }
        }
}
