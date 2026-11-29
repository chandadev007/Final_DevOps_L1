pipeline {
  agent any

  environment {
    REGISTRY   = 'ghcr.io'
    IMAGE_NAME = "${REGISTRY}/chandadev007/final_devops_l1"
    IMAGE_TAG  = "${env.BUILD_NUMBER}"
    SWARM_HOST = '10.0.2.149'
  }

  options { timestamps() }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build & Unit Test') {
      steps { sh './mvnw -B clean verify' }
      post { always { junit 'target/surefire-reports/*.xml' } }
    }

    stage('Build Image') {
      steps { sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${IMAGE_NAME}:latest .' }
    }

    stage('Push Image') {
      when { anyOf { branch 'develop'; branch 'main' } }
      steps {
        withCredentials([usernamePassword(credentialsId: 'github-registry',
                         usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
          sh '''
            echo "$REG_PASS" | docker login $REGISTRY -u "$REG_USER" --password-stdin
            docker push ${IMAGE_NAME}:${IMAGE_TAG}
            docker push ${IMAGE_NAME}:latest
          '''
        }
      }
    }

    stage('Deploy to Swarm') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'github-registry',
                         usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
          sshagent(credentials: ['swarm-leader-ssh']) {
            sh '''
              scp -o StrictHostKeyChecking=no docker-compose.yml ec2-user@${SWARM_HOST}:/home/ec2-user/docker-compose.yml
              ssh -o StrictHostKeyChecking=no ec2-user@${SWARM_HOST} \
                "echo '$REG_PASS' | docker login ${REGISTRY} -u '$REG_USER' --password-stdin && \
                 IMAGE=${IMAGE_NAME}:${IMAGE_TAG} docker stack deploy -c /home/ec2-user/docker-compose.yml --with-registry-auth demo"
            '''
          }
        }
      }
    }
  }

  post {
    success { echo 'Pipeline succeeded' }
    failure { echo 'Pipeline failed' }
  }
}