pipeline {
    agent any

    parameters {
        string(name: 'APP_NAME', defaultValue: 'student-app', description: 'Application name')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run tests after build')
    }

    stages {
        stage('Checkout') {
            steps {
                echo "checkout git"
                git branch: 'main', url: 'https://github.com/karthibalaraman/student-app-jenkins.git'

            }
        }

        stage('Validate Files') {
            steps {
                echo "Validating files..."
                sh ' if [ ! -f Dockerfile ]; then echo "Dockerfile not found!"; exit 1; fi'
                sh ' if [ ! -f index.html ]; then echo "index.html not found!"; exit 1; fi'
                sh ' if [ ! -f Jenkinsfile ]; then echo "Jenkinsfile not found!"; exit 1; fi'
            }
        }

        stage('build') {
            steps {
                echo "Building ${params.APP_NAME}..."
                sh ' docker build -t ${params.APP_NAME}:${BUILD_NUMBER } .'
            }
        }

        stage('Test') {
            when {
                expression { return params.RUN_TESTS }
            }
            steps {
                echo "Running tests..."

                sh '''
                mkdir -p test-reports
                touch test-reports/test-results.txt

                echo "application name: ${params.APP_NAME}" > test-reports/test-results.txt
                echo "application build number: $BUILD_NUMBER" >> test-reports/test-results.txt
                echo "application build date: $(date)" >> test-reports/test-results.txt
                '''
            }
        }
        stage('Archive Test Results') {
            when {
                expression { return params.RUN_TESTS }
            }
            steps {
                echo "Archiving test results..."
                archiveArtifacts artifacts: 'test-reports/test-results.txt', allowEmptyArchive: true
            }
        }
    }

    post {
        always {
            echo "Cleaning up..."
        }
        success {
            echo "Build succeeded!"
        }
        failure {
            echo "Build failed!"
        }
    }
}
