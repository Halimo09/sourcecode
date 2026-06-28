pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t sourcecode:latest .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh '''
                docker rm -f sourcecode-container || true
                docker run -d --name sourcecode-container -p 3000:3000 sourcecode:latest
                '''
            }
        }
    }

    post {

        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }

    }
}
