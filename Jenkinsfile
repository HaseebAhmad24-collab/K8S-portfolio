pipeline { 
    agent any 

    options {
        // Loop rokne aur resources manage karne ke liye
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }

    environment { 
        REPO_URL      = 'https://github.com/HaseebAhmad24-collab/K8S-portfolio' 
        SONARQUBE_ENV = 'SonarQube-Server' 
        DOCKER_IMAGE  = 'haseebahmad12/portfolio-app' 
        AWS_REGION    = 'us-east-1'
        EKS_CLUSTER   = 'my-k8s-cluster'
    } 

    stages { 
        stage('Checkout Code') { 
            steps { 
                git branch: 'master', 
                    url: "${REPO_URL}", 
                    credentialsId: 'github-credentials' 
            } 
        } 

        stage('SonarQube Analysis') { 
            steps { 
                script { 
                    def scannerHome = tool 'SonarQube Scanner' 
                    withSonarQubeEnv("${SONARQUBE_ENV}") { 
                        // Fast scan ke liye exclusions
                        sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=portfolio-cloud -Dsonar.sources=. -Dsonar.exclusions=**/node_modules/**,**/*.png -Dsonar.scm.disabled=true"
                    }
                }  
            } 
        } 

        stage('Docker Build & Push') { 
            steps { 
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                    sh """
                    docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .
                    docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest
                    echo ${DOCKER_PASS} | docker login -u ${DOCKER_USER} --password-stdin
                    docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                    docker push ${DOCKER_IMAGE}:latest
                    """
                }
            } 
        } 

        stage('Deploy & Autoscale') { 
            steps { 
                withAWS(credentials: 'aws-creds', region: "${AWS_REGION}") {
                    sh """
                    # Connect to EKS
                    aws eks update-kubeconfig --region ${AWS_REGION} --name ${EKS_CLUSTER}
                    
                    # Apply Deployment, Service and HPA
                    kubectl apply -f deployment.yaml
                    kubectl apply -f hpa.yaml
                    
                    # Update image with current build number for unique deployment
                    kubectl set image deployment/portfolio-deployment portfolio-container=${DOCKER_IMAGE}:${BUILD_NUMBER}
                    
                    # Check rollout status
                    kubectl rollout status deployment/portfolio-deployment
                    """
                }
            } 
        } 
    } 

    post { 
        success { 
            echo "Successfully Deployed and Autoscale configured!" 
            cleanWs() 
        }
        failure { 
            echo "Pipeline Failed! Check logs for errors." 
        }
    } 
}