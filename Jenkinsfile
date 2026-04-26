pipeline {
 agent any

 environment {
   IMAGE_NAME = "vikrantrana13/myapp"
 }

 stages {

 stage('Clone Source'){
   steps{
      git 'https://github.com/vikrantrana13/my-app.git'
   }
 }

 stage('Build Docker Image'){
   steps{
      sh 'docker build -t $IMAGE_NAME:latest .'
   }
 }

 stage('Login Docker Hub'){
   steps{
     withCredentials([
      string(
      credentialsId:'dockerhub-token',
      variable:'DOCKER_TOKEN'
      )
     ]) {
      sh '''
      echo $DOCKER_TOKEN | docker login \
      -u vikrantrana13 \
      --password-stdin
      '''
     }
   }
 }

 stage('Push'){
   steps{
      sh 'docker push $IMAGE_NAME:latest'
   }
 }

 }
}