pipeline {
    agent any
    
    parameters {
        string(name: 'APP_NAME', defaultValue: 'student-app', description: 'Application name')
        string(name: 'IMAGE_VERSION', defaultValue: 'v1.0', description: 'Docker image name')
        booleanParam(name: 'PUSH_IMAGE', defaultValue: false, description: 'Push image to Docker Hub')

    }

    stages {
        stage('checkout') {
            steps {
                script {
                    echo "Checking out code for ${params.APP_NAME}"
                    // Add checkout steps here
                    git branch: 'main', url: 'https://github.com/karthibalaraman/student-app-jenkins.git'
                }
            }
        }

        stage('build') {
            steps {
                script {
                    echo "Building ${params.APP_NAME} with image version ${params.IMAGE_VERSION}"
                    // Add build steps here
                    sh ' docker build -t ${APP_NAME}:${IMAGE_VERSION} .'
                }
            }
        }

        stage('tag') {
            when {
                expression { return params.PUSH_IMAGE }
            }
                steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    script {
                    echo "Tagging ${params.APP_NAME} with image version ${params.IMAGE_VERSION}"
                    // Add tagging steps here
                   sh 'docker tag ${APP_NAME}:${IMAGE_VERSION} ${DOCKER_USERNAME}/${APP_NAME}:${IMAGE_VERSION}'

                }
            }
        }
        }

        stage('docker login') {
            when {
                expression { return params.PUSH_IMAGE }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                script {
                    echo "Logging in to Docker registry"
                    // Add docker login steps here
                    sh 'docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD'
                }
            }
            }
            
        }
        stage('push') {
            when {
                expression { return params.PUSH_IMAGE }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    script {
                    echo "Pushing ${params.APP_NAME} with image version ${params.IMAGE_VERSION} to Docker registry"
                    // Add push steps here
                    echo "docker push ${params.APP_NAME}:${params.IMAGE_VERSION}"
                }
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
    }
}
