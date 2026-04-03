pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps{
                git url: "https://github.com/SteffiJohnson/Jenkins-project1.git", branch: 'main'
            }
        }
        stage('Build') {
            steps{
                sh 'mvn clean compile'
            }
        }
        stage('Test') {
            steps{
                sh 'mvn test'
            }
        }
        stage('Archive') {
            steps{
                sh 'mvn package'
                archiveArtifacts artifacts: 'target/*.jar', followSymlinks: false
            }
        }
    }
}