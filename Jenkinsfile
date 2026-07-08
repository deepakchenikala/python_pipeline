pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo "Downloading code..."
                checkout scm
            }
        }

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
                sh 'pytest'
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
