pipeline {
    agent any

    environment {
        // Company Physical Server Configuration
        SERVER_SSH_CREDENTIALS_ID = 'practice-sathya'
        SERVER_HOST_CREDENTIALS_ID = 'ip-netflix'
        SERVER_USER = 'sathya'
        DEPLOY_DIR = '/home/sathya/netflix-clone'
        // Per-workspace known_hosts because /var/lib/jenkins/.ssh/known_hosts has Permission denied
        SSH_OPTS = "-o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new -o UserKnownHostsFile=${WORKSPACE}/.known_hosts"

        // Uploaded .env Secret File Credential ID (Manage Jenkins -> Credentials -> Secret file)
        BACKEND_ENV_CREDENTIALS_ID = 'backend-env-file'

        // Image Names & Tag
        FRONTEND_IMAGE = 'netflix-frontend'
        BACKEND_IMAGE = 'netflix-backend'
        BUILD_TAG = "${BUILD_NUMBER}"
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('🔌 Verify Server SSH Connection') {
            steps {
                echo '=== Verifying SSH Connection to Physical Server ==='
                withCredentials([
                    string(credentialsId: "${SERVER_HOST_CREDENTIALS_ID}", variable: 'SERVER_HOST'),
                    sshUserPrivateKey(credentialsId: "${SERVER_SSH_CREDENTIALS_ID}", keyFileVariable: 'KEY')
                ]) {
                    sh '''
                        ssh -i "$KEY" ${SSH_OPTS} \
                            ${SERVER_USER}@${SERVER_HOST} 'echo "SSH connection OK on $(hostname)"'
                    '''
                }
            }
        }

        stage('🛠️ Ensure Docker on Server') {
            steps {
                echo '=== Verifying Docker & Docker Compose on Physical Server ==='
                withCredentials([
                    string(credentialsId: "${SERVER_HOST_CREDENTIALS_ID}", variable: 'SERVER_HOST'),
                    sshUserPrivateKey(credentialsId: "${SERVER_SSH_CREDENTIALS_ID}", keyFileVariable: 'KEY')
                ]) {
                    sh '''
                        ssh -i "$KEY" ${SSH_OPTS} ${SERVER_USER}@${SERVER_HOST} '
                            command -v docker >/dev/null 2>&1 || { echo "ERROR: Docker is not installed on server"; exit 1; }
                            docker --version
                            docker compose version
                        '
                    '''
                }
            }
        }

        stage('📥 Checkout Code') {
            steps {
                echo '=== Pulling latest code from GitHub into Jenkins workspace ==='
                checkout scm
            }
        }

        stage('🔨 Build & Push Backend Image') {
            steps {
                echo '=== Building Backend Docker Image & Transferring to Server ==='
                withCredentials([
                    string(credentialsId: "${SERVER_HOST_CREDENTIALS_ID}", variable: 'SERVER_HOST'),
                    sshUserPrivateKey(credentialsId: "${SERVER_SSH_CREDENTIALS_ID}", keyFileVariable: 'KEY')
                ]) {
                    sh '''
                        docker build -t ${BACKEND_IMAGE}:${BUILD_TAG} -t ${BACKEND_IMAGE}:latest ./backend
                        docker save ${BACKEND_IMAGE}:latest | ssh -i "$KEY" ${SSH_OPTS} ${SERVER_USER}@${SERVER_HOST} "docker load"
                    '''
                }
            }
        }

        stage('🎨 Build & Push Frontend Image') {
            steps {
                echo '=== Building Frontend Docker Image & Transferring to Server ==='
                withCredentials([
                    string(credentialsId: "${SERVER_HOST_CREDENTIALS_ID}", variable: 'SERVER_HOST'),
                    sshUserPrivateKey(credentialsId: "${SERVER_SSH_CREDENTIALS_ID}", keyFileVariable: 'KEY')
                ]) {
                    sh '''
                        docker build -t ${FRONTEND_IMAGE}:${BUILD_TAG} -t ${FRONTEND_IMAGE}:latest ./frontend
                        docker save ${FRONTEND_IMAGE}:latest | ssh -i "$KEY" ${SSH_OPTS} ${SERVER_USER}@${SERVER_HOST} "docker load"
                    '''
                }
            }
        }

        stage('📁 Copy Configs to Server') {
            steps {
                echo '=== Copying docker-compose.yml and Secret .env File to Server ==='
                withCredentials([
                    string(credentialsId: "${SERVER_HOST_CREDENTIALS_ID}", variable: 'SERVER_HOST'),
                    file(credentialsId: "${BACKEND_ENV_CREDENTIALS_ID}", variable: 'BACKEND_ENV'),
                    sshUserPrivateKey(credentialsId: "${SERVER_SSH_CREDENTIALS_ID}", keyFileVariable: 'KEY')
                ]) {
                    sh '''
                        ssh -i "$KEY" ${SSH_OPTS} ${SERVER_USER}@${SERVER_HOST} "mkdir -p ${DEPLOY_DIR}/backend"
                        scp -i "$KEY" ${SSH_OPTS} docker-compose.yml ${SERVER_USER}@${SERVER_HOST}:${DEPLOY_DIR}/docker-compose.yml
                        scp -i "$KEY" ${SSH_OPTS} "$BACKEND_ENV" ${SERVER_USER}@${SERVER_HOST}:${DEPLOY_DIR}/backend/.env
                        ssh -i "$KEY" ${SSH_OPTS} ${SERVER_USER}@${SERVER_HOST} "chmod 600 ${DEPLOY_DIR}/backend/.env"
                    '''
                }
            }
        }

        stage('🚀 Deploy Backend & Frontend to Server') {
            steps {
                echo '=== Pulling Images and Starting Containers on Server ==='
                withCredentials([
                    string(credentialsId: "${SERVER_HOST_CREDENTIALS_ID}", variable: 'SERVER_HOST'),
                    sshUserPrivateKey(credentialsId: "${SERVER_SSH_CREDENTIALS_ID}", keyFileVariable: 'KEY')
                ]) {
                    sh '''
                        ssh -i "$KEY" ${SSH_OPTS} ${SERVER_USER}@${SERVER_HOST} "
                            cd ${DEPLOY_DIR} && \
                            docker compose --env-file ./backend/.env up -d --force-recreate
                        "
                    '''
                }
            }
        }

        stage('🩺 Post-Deploy Smoke Test') {
            steps {
                echo '=== Verifying Live Application Status on Server ==='
                withCredentials([string(credentialsId: "${SERVER_HOST_CREDENTIALS_ID}", variable: 'SERVER_HOST')]) {
                    sh '''
                        echo "Waiting 12 seconds for Backend & Frontend containers to initialize..."
                        sleep 12

                        echo "1. Checking Frontend Web UI (HTTP 200)..."
                        curl -s -o /dev/null -w "%{http_code}\n" http://${SERVER_HOST}/ | grep -E "200|301|302" || exit 1

                        echo "2. Checking Backend Health Endpoint..."
                        curl -s -f http://${SERVER_HOST}/api/health || exit 1

                        echo "=== SMOKE TEST PASSED: Application is live & healthy! ==="
                    '''
                }
            }
        }
    }

    post {
        always {
            echo '=== Cleaning up Jenkins workspace ==='
            cleanWs()
        }
        success {
            echo "SUCCESS: Netflix Clone built & deployed successfully on build #${BUILD_NUMBER}"
        }
        failure {
            echo "FAILURE: Pipeline failed on build #${BUILD_NUMBER}"
        }
    }
}
