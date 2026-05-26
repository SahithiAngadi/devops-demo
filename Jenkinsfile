pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'sudo docker build -t devops-demo .'
            }
        }

        stage('Remove Old Container') {
            steps {
                sh 'sudo docker rm -f devops-container || true'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'sudo docker run -d -p 5000:5000 --name devops-container devops-demo'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'sudo docker ps'
            }
        }
    }
}
