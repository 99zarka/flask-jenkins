pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                script {
                    cleanWs()
                    bat 'git clone https://github.com/99zarka/flask-jenkins .'
                }
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    bat 'docker build -t flask-hello-world .'
                }
            }
        }
        stage('Run Docker Container') {
            steps {
                script {
                    bat 'docker stop flask-app 2>NUL || EXIT /B 0'
                    bat 'docker rm flask-app 2>NUL || EXIT /B 0'
                    bat 'docker run -d -p 5000:5000 --name flask-app flask-hello-world'
                }
            }
        }
    }
    post {
        always {
            cleanWs()
        }
    }
}
