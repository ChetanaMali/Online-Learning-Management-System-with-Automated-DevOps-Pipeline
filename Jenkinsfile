pipeline {
  agent any
  triggers { githubPush() }
  environment {
    IMAGE = "chetanamali/lms-app"
    APP1  = "10.0.2.54"
    APP2  = "10.0.2.116"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build Image') {
      steps { sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .' }
    }
    stage('Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'U', passwordVariable: 'P')]) {
          sh 'echo $P | docker login -u $U --password-stdin'
          sh 'docker push $IMAGE:$BUILD_NUMBER && docker push $IMAGE:latest'
        }
      }
    }
    stage('Deploy to App Servers') {
      steps {
        sh '''
        for h in $APP1 $APP2; do
          ssh -o StrictHostKeyChecking=no ubuntu@$h "docker pull $IMAGE:latest && docker rm -f lms || true && docker run -d --name lms --restart always -p 8080:80 $IMAGE:latest"
        done
        '''
      }
    }
  }
}
