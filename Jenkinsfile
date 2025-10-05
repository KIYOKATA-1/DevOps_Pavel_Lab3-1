pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        echo 'Building project...'
        sh 'mvn compile'
      }
    }
    stage('Package') {
      steps {
        echo 'Packaging JAR...'
        sh 'mvn package -DskipTests'
      }
    }
    stage('Build Docker Image') {
      steps {
        script {
          def app = docker.build("your_dockerhub_username/jenkins-lab")
        }
      }
    }
    stage('Push Docker Image') {
      steps {
        script {
          docker.withRegistry('', 'dockerhub-creds') {
            docker.image("your_dockerhub_username/jenkins-lab").push("latest")
          }
        }
      }
    }
  }
}
