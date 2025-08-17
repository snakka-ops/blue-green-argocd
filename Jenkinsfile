pipeline {
  agent {
    kubernetes {
      yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: bluegreen-pipeline
spec:
  serviceAccountName: jenkins-agent
  containers:
  - name: docker
    image: docker:24.0.7-cli
    command:
      - cat
    tty: true
    volumeMounts:
      - name: docker-sock
        mountPath: /var/run/docker.sock
  - name: kubectl
    image: lachlanevenson/k8s-kubectl:latest
    command:
      - cat
    tty: true
  - name: argocd-cli
    image: argoproj/argocd:latest
    command:
      - cat
    tty: true
  volumes:
    - name: docker-sock
      hostPath:
        path: /var/run/docker.sock
        type: Socket
"""
    }
  }

  environment {
    NAMESPACE    = "jenkins"
    IMAGE_BLUE   = "myapp:blue"
    IMAGE_GREEN  = "myapp:green"
    ARGOCD_SERVER = "argocd-server.argocd.svc.cluster.local:443"
    ARGOCD_APP_NAME = "myapp-bluegreen"
  }

  parameters {
    choice(name: 'COLOR', choices: ['blue','green'], description: 'Color to deploy')
    booleanParam(name: 'PROMOTE', defaultValue: false, description: 'Promote to active?')
  }

  stages {
    stage('Build Image') {
      steps {
        container('docker') {
          sh """
            cd ${params.COLOR}
            docker build -t ${params.COLOR == 'blue' ? IMAGE_BLUE : IMAGE_GREEN} .
          """
        }
      }
    }

    stage('Update Rollout Image') {
      steps {
        container('kubectl') {
          sh """
            kubectl argo rollouts set image myapp-rollout -n ${NAMESPACE} \\
              myapp=${params.COLOR == 'blue' ? IMAGE_BLUE : IMAGE_GREEN}
          """
        }
      }
    }

    stage('Wait for Rollout') {
      steps {
        container('kubectl') {
          sh """
            kubectl argo rollouts get rollout myapp-rollout -n ${NAMESPACE} --watch --timeout=300s
          """
        }
      }
    }

    stage('Promote Rollout') {
      when { expression { params.PROMOTE } }
      steps {
        container('kubectl') {
          sh """
            kubectl argo rollouts promote myapp-rollout -n ${NAMESPACE}
          """
        }
      }
    }

    stage('Sync ArgoCD App') {
      steps {
        container('argocd-cli') {
          withCredentials([usernamePassword(credentialsId: 'argocd-credentials', usernameVariable: 'ARGOCD_USERNAME', passwordVariable: 'ARGOCD_PASSWORD')]) {
            sh """
              argocd login ${ARGOCD_SERVER} --username ${ARGOCD_USERNAME} --password ${ARGOCD_PASSWORD} --insecure
              argocd app sync ${ARGOCD_APP_NAME}
              argocd app wait ${ARGOCD_APP_NAME} --timeout 300
            """
          }
        }
      }
    }
  }

  post {
    always {
      container('kubectl') {
        sh """
          echo "=== Rollout Status ==="
          kubectl argo rollouts get rollout myapp-rollout -n ${NAMESPACE}
          echo "=== Services ==="
          kubectl get svc -n ${NAMESPACE} -l app=myapp
        """
      }
    }
    success {
      echo "✅ ArgoCD Blue-Green pipeline succeeded."
    }
    failure {
      echo "❌ Pipeline failed."
    }
  }
}
