pipeline {
  agent any
  environment {
    REPO = '334yash/my-webhook-app'  
    IMAGE_TAG = "${env.BUILD_NUMBER}"
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Install & Test') {
      steps {
        sh 'npm install'
        sh 'npm test'
      }
    }

    stage('Build Docker Image') {
      steps {
        sh "docker build -t ${REPO}:${IMAGE_TAG} ."
      }
    }

    stage('Login & Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
          sh "docker push ${REPO}:${IMAGE_TAG}"
          sh "docker tag ${REPO}:${IMAGE_TAG} ${REPO}:latest"
          sh "docker push ${REPO}:latest"
        }
      }
    }

    stage('Deploy') {
      steps {
        sh '''
        if docker ps -q --filter "name=my-webhook-app" | grep -q .; then
          docker stop my-webhook-app || true
          docker rm my-webhook-app || true
        fi
        docker run -d --name my-webhook-app -p 3000:3000 ${REPO}:latest
        '''
      }
    }
  }
}

