pipeline {
    agent any

    stages {
        stage('checkout') {
            steps {
                echo 'Checking out code...'
                git branch: 'main', url: 'https://github.com/karthibalaraman/student-app-jenkins.git'
            }
        }
        stage('build') {
            steps {
                echo 'Building...'
                sh 'docker build -t student-app:$BUILD_NUMBER .'

            }
        }
        stage('retry') {
            steps {
                echo 'Retrying...'
                retry(3) {
                    sh '''
                    docker run --rm student-app:$BUILD_NUMBER \
                    sh -c 'test -s /usr/share/nginx/html/index.html'

                    '''
                }
            }
        }

        stage('timeout') {
                steps {
                    echo 'Timeout...'

                     catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
                       timeout(time: 1, unit: 'MINUTES') {
                           sh 'sleep 90'
                              }
                         }
                 }
            }

        stage('test'){
            steps {
                echo 'Testing...'
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    sh '''
                    docker run --rm student-app:$BUILD_NUMBER \
                    sh -c 'test -s /usr/share/nginx/html/index.html'
                     '''
                    
                }
            }
        }

        stage('deploy') {
            steps {
                echo 'Deploying...'
                sh 'docker rm -f student-app || true'
                sh 'docker run -d --name student-app -p 8089:80 student-app:$BUILD_NUMBER'
                sh 'docker inspect student-app | grep IPAddress'
                sh 'curl -I http://localhost:8089'
                
            }
        }
    }
    post {
        always {
            echo 'Cleaning up...'
            sh 'docker rmi student-app:$BUILD_NUMBER || true'
        }
        success {
            echo 'Build succeeded!'
        }
        failure {
            echo 'Build failed!'
        }
        unstable {
            echo 'Build is unstable!'
        }
    }
}
