pipeline {
    agent any

    parameters {
        string(name: 'APP_NAME', defaultValue: 'student-app', description: 'Name of the application to build')
        choice(name: 'DEPLOY_ENV', choices: ['dev', 'test', 'production'], description: 'Deployment environment')
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Checking out code for application: ${params.APP_NAME}"
                // Add checkout steps here
                git branch: 'main', url: 'https://github.com/karthibalaraman/student-app-jenkins.git'
            }
        }
        stage('Build') {
            steps {
                echo "Building application: ${params.APP_NAME}"
                // Add build steps here
                sh '''
                    echo "Building the application..."
                    # Add your build commands here
                    docker build -t ${APP_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Test') {
            steps {
                echo "Running tests for application: ${params.APP_NAME}"
                // Add test steps here

                sh '''
    docker run --rm ${APP_NAME}:$BUILD_NUMBER \
        sh -c 'test -s /usr/share/nginx/html/index.html'
'''
                
            }
        }

        stage('Docker login') {
            steps {
                echo "Logging into Docker registry"
                // Add Docker login steps here
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        echo "Logging into Docker Hub..."
                        docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                    echo "Pushing the Docker image..."
                    docker tag ${APP_NAME}:$BUILD_NUMBER ${DOCKER_USERNAME}/${APP_NAME}:$BUILD_NUMBER
                    docker push ${DOCKER_USERNAME}/${APP_NAME}:$BUILD_NUMBER
                ''' 
                }
                // Add Docker push steps here           
            }
        }

        stage('dev Deployment') {
            when {
                expression { params.DEPLOY_ENV == 'dev' }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        echo "Logging into Docker Hub..."
                        docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD
                    '''
                    echo "Deploying application: ${params.APP_NAME} to dev environment"
                // Add deployment steps for dev environment here
                sh '''
                    echo "Deploying to dev environment..."
                    # Add your deployment commands here
                    docker rm -f ${APP_NAME}-dev || true
                    docker run -d --name ${APP_NAME}-dev -p 8086:80 ${DOCKER_USERNAME}/${APP_NAME}:$BUILD_NUMBER

                    docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ${APP_NAME}-dev > ip_address.txt
                   echo "Application deployed. Access it at http://localhost:8086"
                '''
                }
                
            }
        }

        stage('test Deployment') {
            when {
                expression { params.DEPLOY_ENV == 'test' }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')])
                 {
                    sh '''
                        echo "Logging into Docker Hub..."
                        docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD
                    '''
                echo "Deploying application: ${params.APP_NAME} to test environment"
                // Add deployment steps for test environment here
                sh '''
                    echo "Deploying to test environment..."
                    # Add your deployment commands here
                    docker rm -f ${APP_NAME}-test || true
                    docker run -d --name ${APP_NAME}-test -p 8087:80 ${DOCKER_USERNAME}/${APP_NAME}:$BUILD_NUMBER
                    docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ${APP_NAME}-test > ip_address.txt
                    echo "Application deployed. Access it at http://localhost:8087"
                '''
            }
            }
        }

        stage('production Deployment') {
            when {
                expression { params.DEPLOY_ENV == 'production' }
            }
            steps {
                echo "production Deployment requested. Please ensure you have the necessary approvals before proceeding."
                input message: 'Do you want to proceed with production deployment?', ok: 'Yes, Deploy'
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        echo "Logging into Docker Hub..."
                        docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD
                    '''
                echo "Deploying application: ${params.APP_NAME} to production environment"
                // Add deployment steps for production environment here
                
                sh '''
                    echo "Deploying to production environment..."
                    # Add your deployment commands here

                    
                    docker rm -f ${APP_NAME}-prod || true
                    docker run -d --name ${APP_NAME}-prod -p 8088:80 ${DOCKER_USERNAME}/${APP_NAME}:$BUILD_NUMBER
                    docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ${APP_NAME}-prod > ip_address.txt
                    echo "Application deployed. Access it at http://localhost:8088"
                '''
            }
            }
        }
    }
    post {
        always {
            echo "Cleaning up workspace"
            cleanWs()
            sh 'docker logout || true'
        }
        success {
            echo "Pipeline completed successfully"
    }
        failure {
            echo "Pipeline failed"
    }
    aborted {
            echo "Pipeline was aborted"
    }
    
}

}
