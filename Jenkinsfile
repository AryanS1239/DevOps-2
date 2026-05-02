pipeline {
    agent any
    environment {
        DOCKER_IMAGE = 'aryansonawane1239/devops-assignment:green'
        DOCKER_CREDENTIALS_ID = 'dockerhub-login' 
    }
    stages {
        stage('Initialize Live Blue Env') {
            steps {
                echo "Deploying existing V1 as the LIVE Blue environment..."
                sh "cat blue-env.yaml | docker exec -i -u root minikube kubectl --kubeconfig=/etc/kubernetes/admin.conf apply -f -"
            }
        }
        stage('Build New Version (Green)') {
            steps {
                echo "Building V2 (Green)..."
                sh "docker build -t ${DOCKER_IMAGE} ."
            }
        }
        stage('Push Green Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: env.DOCKER_CREDENTIALS_ID, passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                    sh "echo \$DOCKER_PASSWORD | docker login -u \$DOCKER_USERNAME --password-stdin"
                    sh "docker push ${DOCKER_IMAGE}"
                }
            }
        }
        stage('Deploy Green Env') {
            steps {
                echo "Deploying V2 (Green) alongside Blue..."
                sh "cat green-env.yaml | docker exec -i -u root minikube kubectl --kubeconfig=/etc/kubernetes/admin.conf apply -f -"
            }
        }
        stage('Approval: Cutover Traffic') {
            steps {
                input message: 'Both environments running securely. Switch LIVE K8s traffic to Green?'
            }
        }
        stage('Execute Switch') {
            steps {
                echo "Routing live-service to Green pods..."
                sh "cat switch-to-green.yaml | docker exec -i -u root minikube kubectl --kubeconfig=/etc/kubernetes/admin.conf apply -f -"
            }
        }
    }
}