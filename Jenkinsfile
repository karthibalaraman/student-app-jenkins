pipeline {
    agent any
    
    parameters {
        booleanParam(name: 'FORCE_FAILURE', defaultValue: false, description: 'Run tests after build')
    }


    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code...'
                // Add your checkout steps here
                git branch: 'main', url: 'https://github.com/karthibalaraman/student-app-jenkins.git'
            }
        }
        stage('Build') {
            steps {
                echo 'Building...'
                // Add your build steps here
                sh '''
                    echo "Building the project..."
                    # Add your build commands here
                    docker build -t student-app:$BUILD_NUMBER .
                '''
            }
        }
        
        stage('Test') {
            when {
                expression { return !params.FORCE_FAILURE}
            }
            steps {
                echo 'Running tests...'
                // Add your test steps here

                sh '''
                    docker run --rm student-app:$BUILD_NUMBER \
                        sh -c 'test -s /usr/share/nginx/html/index.html'
                '''
            }
        }
        stage{'Force Failure'} {
            when {
                expression { return params.FORCE_FAILURE }
            }
            steps {
                echo 'Forcing pipeline failure...'
                // Add your steps to force failure here
                error('Pipeline failed due to FORCE_FAILURE parameter being set to true.')
            }
        }
    }
    post {
        always {
            echo 'Cleaning up...'
            // Add your cleanup steps here
            sh 'docker rmi student-app:$BUILD_NUMBER || true'
        }
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
        unstable {
            echo 'Pipeline is unstable!'
        }
        cleanup {
            echo 'Performing cleanup after pipeline execution...'
            // Add any additional cleanup steps here
        }
    }


}
