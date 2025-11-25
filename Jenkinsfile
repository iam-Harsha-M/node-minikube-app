pipeline {
    agent any
    environment {
        KUBECONFIG = credentials('kubeconfig-credentials-id')
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials-id')
        IMAGE_NAME = 'yourdockerhubuser/node-minikube-app'
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }
    stages {
        stage('Checkout Code') {
            steps {
                git url: 'https://github.com/youruser/node-minikube-app.git', branch: 'master'
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    docker.withRegistry('', 'dockerhub-credentials-id') {
                        def customImage = docker.build("${IMAGE_NAME}:${IMAGE_TAG}")
                        customImage.push()
                        customImage.push('latest')
                    }
                }
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig-credentials-id', variable: 'KUBECONFIG')]) {
                    sh "helm upgrade --install node-app helm-node-app --set image.repository=${IMAGE_NAME} --set image.tag=${IMAGE_TAG} --kubeconfig \$KUBECONFIG"
                }
            }
        }
    }
}

