pipeline {
  agent any

  environment {
    DOCKERHUB_REPO = 'ebaadddd/react-frontend'
    CONTAINER_NAME = 'react-frontend-live'
    HOST_PORT      = '3000'
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Unit Tests & Quality Gate') {
      steps {
        sh '''
          docker run --rm -v "$PWD":/app -w /app node:20-alpine sh -c "npm install && npm run test:ci"
        '''
      }
      post {
        always {
          junit allowEmptyResults: false, testResults: 'reports/junit.xml'
        }
      }
    }

    stage('Build & Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh '''
            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
            docker build -t "${DOCKERHUB_REPO}:${BUILD_NUMBER}" -t "${DOCKERHUB_REPO}:latest" .
            docker push "${DOCKERHUB_REPO}:${BUILD_NUMBER}"
            docker push "${DOCKERHUB_REPO}:latest"
          '''
        }
      }
    }

    stage('Deploy Live Container') {
      steps {
        sh '''
          docker pull "${DOCKERHUB_REPO}:latest"
          docker rm -f "${CONTAINER_NAME}" || true
          docker run -d --name "${CONTAINER_NAME}" --restart unless-stopped \
            -p "${HOST_PORT}:80" "${DOCKERHUB_REPO}:latest"
          sleep 2
          test "$(docker inspect -f '{{.State.Running}}' "${CONTAINER_NAME}")" = "true"
        '''
      }
    }
  }
}
