pipeline {
    agent any

    parameters {
        string(name: 'APP_NAME', defaultValue: 'student-app', description: 'Application image name')
        choice(name: 'DEPLOY_ENV', choices: ['development', 'testing', 'production'], description: 'Select the environment')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run tests before deployment')
        booleanParam(name: 'APPROVED', defaultValue: false, description: 'Notify the team after deployment')

    }

    stages {
        stage('checkout code') {
            steps {
                echo 'Checking out code...'

                git branch: 'main', url: 'https://github.com/karthibalaraman/student-app-jenkins.git'

            }
        }
        stage('build') {
            steps {
            
                sh '''
                    echo "Building the application..."
                    docker build -t ${APP_NAME}:$BUILD_NUMBER .

                '''
            }
        }
        stage('test') {
            when {
                    expression { params.RUN_TESTS == true }

                }
            steps {
                echo 'Running tests...'
                sh '''
                    echo "Running tests..."
                    
                '''
            }
                
        }

        stage('docker login') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        echo "Logging in to Docker Hub..."
                        echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
                        echo "Docker login successful."
                    '''
                }
            }
        }

        stage('Docker push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        echo "Logging in to Docker Hub..."
                        echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin

                        docker tag ${APP_NAME}:$BUILD_NUMBER $DOCKER_USERNAME/${APP_NAME}:$BUILD_NUMBER
                        docker push $DOCKER_USERNAME/${APP_NAME}:$BUILD_NUMBER

                    '''
                }
            }
        }

        stage('Development Deployment') {
            when {
                expression { params.DEPLOY_ENV == 'development' }
            }
            
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        echo "Logging in to Docker Hub..."
                        echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
                    '''

                    sh '''
                    echo "Deploying to development environment..."
                    docker rm -f ${APP_NAME}_dev || true
                    docker run -d --name ${APP_NAME}_dev -p 8083:80 $DOCKER_USERNAME/${APP_NAME}:$BUILD_NUMBER
                    
                '''
                }
                
            }
        }

        stage('Testing Deployment') {
            when {
                expression { params.DEPLOY_ENV == 'testing' }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        echo "Logging in to Docker Hub..."
                        echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
                    '''

                    sh '''
                    echo "Deploying to testing environment..."
                    docker rm -f ${APP_NAME}_test || true
                    docker run -d --name ${APP_NAME}_test -p 8084:80 $DOCKER_USERNAME/${APP_NAME}:$BUILD_NUMBER
                    '''
                }
                
            }
        }
        
        stage('Production Deployment') {
            when {
               allOf {
                    expression { params.DEPLOY_ENV == 'production' }
                    expression { params.APPROVED == true }
                }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        echo "Logging in to Docker Hub..."
                        echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
                    '''

                    sh '''
                    echo "Deploying to production environment..."
                    docker rm -f ${APP_NAME}_prod || true
                    docker run -d --name ${APP_NAME}_prod -p 8085:80 $DOCKER_USERNAME/${APP_NAME}:$BUILD_NUMBER
                    
                '''
                }
                
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Verifying deployment...'
                sh '''
                    echo "Verifying deployment..."

                    docker inspect -f '{{.State.Running}}' ${APP_NAME}_dev || true
                    docker logs ${APP_NAME}_dev

                    docker ps -a | grep $DOCKER_USERNAME/${APP_NAME}:$BUILD_NUMBER
                    
                '''
            }
        }
    }

    post {
        always {
            echo 'Cleaning up...'
            sh '''
                echo "Cleaning up..."
                docker logout || true
            '''
        }
        success {
            echo 'Build and deployment completed successfully!'
        }

        failure {
            echo 'Build or deployment failed.'
        }

    }
}
