pipeline {
    agent any
    
    tools {
    maven 'maven3'
	}

    stages {

        stage('Checkout Code') {
            steps {
                echo "Cloning repository..."
                checkout scm
            }
        }

        stage('Build JAR') {
            steps {
                echo "Building Spring Boot application..."
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                sh 'docker build -t my-spring-app:latest .'
            }
        }

        stage('Run Docker Container') {
            steps {
                echo "Running Docker container..."
                sh 'docker rm -f my-spring-app || true'
                sh 'docker run -d --name my-spring-app -p 8181:8080 my-spring-app:latest'
            }
        }
    }
}