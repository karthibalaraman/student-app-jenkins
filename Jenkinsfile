pipeline{
    agent any

    stages {
        stage('Parallel Testing') {
            parallel {
                stage('unit testing') {
                steps {
                   sh 'sleep 10'
                    echo "unit"
                }

            }

            stage('Integration Test') {
                steps {
                    sh 'sleep 15'
                    echo "integration"
                }

            }

            stage('Security Test') {
                steps {
                    sh 'sleep 20'
                    echo "security"
                }


            }
            }
        }
    }
}
