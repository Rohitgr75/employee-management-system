pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Employee Management System'
                sh './mvnw clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Creating Docker Image'
                sh 'docker build -t employee-management:latest .'
            }
        }

        stage('Complete') {
            steps {
                echo 'Build and Docker image creation completed!'
            }
        }
    }
}
