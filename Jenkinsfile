pipeline {
    agent any

    stages{
        stage('build stage'){
            steps{
                sh '''
                echo "Application build started"
                echo "Application build completed"
                '''
            }
        }

        stage('testing stage'){
            steps{
                script{
                    sh 'mkdir -p tmp && rm -f tmp/reports.txt'
                    retry(3){
                        sh '''
                        if [ ! -f tmp/reports.txt ]; then
                        echo "first attempt"
                        touch tmp/reports.txt
                        exit 1
                        else
                        echo "second attempt"
                        fi
                        '''

                    }
                }
            }
        }
        
stage('SonarQube Analysis') {
    steps {
        script {
            def scannerHome = tool 'SonarScanner'

            withSonarQubeEnv('SonarQube-Server') {
                sh "${scannerHome}/bin/sonar-scanner"
            }
        }
    }
}


        stage('Quality Check'){
            steps{
                script {
                    catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE')
                    {
                        timeout(time: 15, unit: 'SECONDS'){
                        sh 'sleep 20'
                    }
                    }
                    
                }
            }
        }
        stage ('deploy'){
            steps{
                script{
                    try{
                        sh 'invalid command'
                    }
                    catch(Exception err){
                        echo "error is :${err}"
                    }
                }
            }
        }
    }

    post{
        always{
            echo "Pipeline execution finished"
        }

        success{
            echo "Pipeline completed successfully"
        }

        failure{
            echo "Pipeline failed"
        }
        unstable{
            echo "Pipeline is unstable"
        }
    }
}
