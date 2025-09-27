pipeline {
    agent any 
    
    stages { 
        stage('SCM Checkout') {
            steps {
                retry(3) {
                    git branch: 'main', url: 'https://github.com/SachinthaNimesh370/CI_CD_Pipeline_Test_Atomic.git'
                }
            }
        }
        stage('Build Docker Image') {
            steps {  
                bat 'docker build -t sachinthanimesh/test-app-doc:%BUILD_NUMBER% .'
            }
        }
        stage('Login to Docker Hub') {
            steps {
                withCredentials([string(credentialsId: 'test-app-doc', variable: 'test-app-doc')]) {
                    script {
                        bat "docker login -u sachinthanimesh -p %test-app-doc%"
                    }
                }
            }
        }
        stage('Push Image') {
            steps {
                bat 'docker push sachinthanimesh/test-app-doc:%BUILD_NUMBER%'
            }
        }
    }
    post {
        always {
            bat 'docker logout'
        }
    }
}
