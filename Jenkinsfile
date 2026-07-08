pipeline {

    agent any

    stages {

        stage('Install Dependencies') {
            steps {
                sh 'pip3 install -r requirements.txt'
            }
        }

        stage('Run Python Program') {
            steps {
                sh 'python3 code.py'
            }
        }

        stage('Run Unit Tests') {
            steps {
                sh 'python3 -m pytest'
            }
        }
    }

    post {

        success {
            echo 'Build Successful'
        }

        failure {
            echo 'Build Failed'
        }

        always {
            echo 'Pipeline Finished'
        }
    }
}
