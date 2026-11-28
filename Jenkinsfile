pipeline {
  agent any

  tools {
    maven 'Maven3'
    jdk   'JDK17'
  }

  environment {
    // A MODIFIER : ton identifiant Docker Hub
    IMAGE   = "TON_USER_DOCKERHUB/task-manager"
    TAG     = "${env.BUILD_NUMBER}"
    NVD_KEY = credentials('nvd-api-key')
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build & Tests') {
      steps { sh 'mvn -B clean verify' }
      post { always { junit 'target/surefire-reports/*.xml' } }
    }

    stage('SonarQube (SAST)') {
      steps {
        withSonarQubeEnv('SonarQube') {
          sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=task-manager'
        }
      }
    }

    stage('Quality Gate') {
      steps {
        timeout(time: 5, unit: 'MINUTES') { waitForQualityGate abortPipeline: true }
      }
    }

    stage('Dependency-Check') {
      steps {
        sh 'mvn -B org.owasp:dependency-check-maven:check -DnvdApiKey=$NVD_KEY -Dformat=HTML -DfailBuildOnCVSS=9'
      }
      post { always { archiveArtifacts artifacts: 'target/dependency-check-report.html', allowEmptyArchive: true } }
    }

    stage('Docker Build') {
      steps { sh 'docker build -t $IMAGE:$TAG -t $IMAGE:latest .' }
    }

    stage('Trivy Scan') {
      steps {
        sh '''
          trivy image --severity HIGH     --exit-code 0 --no-progress -o trivy-high.txt     $IMAGE:$TAG
          trivy image --severity CRITICAL --exit-code 1 --no-progress -o trivy-critical.txt $IMAGE:$TAG
        '''
      }
      post { always { archiveArtifacts artifacts: 'trivy-*.txt', allowEmptyArchive: true } }
    }

    stage('Push Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh '''
            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
            docker push $IMAGE:$TAG
            docker push $IMAGE:latest
          '''
        }
      }
    }

    stage('Deploy Kubernetes') {
      steps {
        sh '''
          sed "s|IMAGE_PLACEHOLDER|$IMAGE:$TAG|" k8s/deployment.yaml | kubectl apply -f -
          kubectl apply -f k8s/service.yaml
          kubectl rollout status deployment/task-manager --timeout=180s
        '''
      }
    }

    stage('OWASP ZAP (DAST)') {
      steps {
        sh '''
          NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[0].address}')
          mkdir -p zap && chmod 777 zap
          docker run --rm -v "$PWD/zap:/zap/wrk:rw" ghcr.io/zaproxy/zaproxy:stable \
            zap-baseline.py -t http://$NODE_IP:30080 -r zap-report.html -I
        '''
      }
      post { always { archiveArtifacts artifacts: 'zap/zap-report.html', allowEmptyArchive: true } }
    }
  }

  post { always { sh 'docker logout || true' } }
}
