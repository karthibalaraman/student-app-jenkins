pipeline {
    agent any

    stages{
        stage("Checkout"){
            steps{
                echo "========Checkout========"
                git branch: 'main', url: 'https://github.com/karthibalaraman/student-app-jenkins.git'
            }
        }
        stage("Build"){
            steps{
                echo "========Build========"
                sh '''
                docker build -t student-app-jenkins:$BUILD_NUMBER .
                '''
            }
        }

        stage('test'){
            steps{  
                echo "========test========"
                sh '''
                docker image inspect student-app-jenkins:$BUILD_NUMBER
                '''
            }
        }
        stage('Login'){
            steps{  
                script{
                    withCredentials([usernamePassword(credentialsId: 'dockerhub-demo', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                        echo "========Login========"
                        sh 'docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD'

                        sh '''
                        echo "========push========"

                docker tag student-app-jenkins:$BUILD_NUMBER $DOCKER_USERNAME/student-app-jenkins:$BUILD_NUMBER
                docker push $DOCKER_USERNAME/student-app-jenkins:$BUILD_NUMBER

                '''
                    }
                
                
            }
        }

        stage('Deploy'){
            steps{  
                echo "========Deploy========"
                sh '''

                docker rm -f student-app-new || true
                docker run -d -p 8082:80 --name student-app-new $DOCKER_USERNAME/student-app-jenkins:$BUILD_NUMBER

                docker inspect -f '{{.State.Running}}' student-app-new | grep true
                '''
            }
        }
        }
    }
}
