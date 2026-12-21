
pipeline {
    agent any

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t localhost:5000/python-app:1 .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/python-app:1'
            }
        }
    }

    post {
        success {
            echo "Pushed localhost:5000/python-app:1"
        }
    }
}
