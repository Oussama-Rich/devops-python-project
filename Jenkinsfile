pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/FRIEND_USERNAME/devops-python-project.git'
            }
        }

        stage('Build Docker') {
            steps {
                sh 'docker build -t python-devops-app .'
            }
        }

        stage('Run') {
            steps {
                sh 'docker-compose up -d'
            }
        }
    }

    post {
        success {
            echo 'Build success ✅'
        }
        failure {
            echo 'Build failed ❌'
        }
    }
}