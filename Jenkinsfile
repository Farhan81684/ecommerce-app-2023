    pipeline {
        agent any
        environment {
            DOCKER_USER = "farhanraju"
            BACKEND_IMAGE = "mern-backend"
            FRONTEND_IMAGE = "mern-frontend"
            K8S_CRED = "k8s-config"
        }
    
        stages {
            stage('1 git checkout') {
                steps {
                    git branch: 'main', credentialsId: '17', url: 'https://github.com/farhanGit25/mern-k8s-project.git'
                }
            }
            stage('2 Build and Push Backend') {
                steps {
                     script{
                    sh "docker build -t ${DOCKER_USER}/${BACKEND_IMAGE}:latest ./server"
                    
                    withCredentials([string(credentialsId: 'id_for_imagepush', variable: 'dockerhubpwd')]) {
                        sh "docker login -u ${DOCKER_USER} -p ${dockerhubpwd}"
                        sh "docker push ${DOCKER_USER}/${BACKEND_IMAGE}:latest"
                        }
                    }
                    
                }
            }
            stage('3 Build and Push Frontend') {
                 steps{
                     script{
                        sh "docker build -t ${DOCKER_USER}/${FRONTEND_IMAGE}:latest ./client"
                        sh "docker push ${DOCKER_USER}/${FRONTEND_IMAGE}:latest"
                     }
                 }
            }
            stage('4. K8s Connectivity Check'){
                steps{
                    script{
                        withKubeConfig([credentialsId: 'k8s-config']) {
                            sh "kubectl get nodes"
                        }
                    }
                }
            }
            stage('5. Deploy to Kubernetes') {
            steps {
                script {
                    withKubeConfig([credentialsId: 'k8s-config']) {
                        // Sab se pehle Database aur Configs apply karte hen
                        sh "kubectl apply -f k8s/database/"
                        sh "kubectl apply -f k8s/backend/configmap.yaml"
                        
                        // Phir Backend aur Frontend deployments
                        sh "kubectl apply -f k8s/backend/deployment.yaml"
                        sh "kubectl apply -f k8s/backend/service.yaml"
                        sh "kubectl apply -f k8s/frontend/"
                        
                        // Nayi images ko force pull karne ke liye restart
                        sh "kubectl rollout restart deployment -n mern-prod"
                        }
                    }
                }
            }
        }
    }
