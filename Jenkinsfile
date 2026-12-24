pipeline {
    agent none

    environment {
        DOCKERHUB_USERNAME      = 'DOCKERHUB_USERNAME'
        DOCKERHUB_REPOSITORY    = 'DOCKERHUB_REPOSITORY'
        DOCKERHUB_CREDENTIAL_ID = 'DOCKERHUB_CREDENTIAL_ID'
        GITHUB_REPOSITORY_URL   = 'GITHUB_REPOSITORY_URL'
        IMAGE_NAME              = "${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}"
        IMAGE_TAG               = "${env.BUILD_NUMBER}"
        CONTAINER_NAME          = 'company-landing-page'
        HOST_PORT               = '9090'
        CONTAINER_PORT          = '80'
    }

    stages {
        stage('Fetch Repository') {
            agent { label 'build-server' }
            steps {
                git branch: 'main', url: "${GITHUB_REPOSITORY_URL}"
            }
        }

        stage('Build Docker Image') {
            agent { label 'build-server' }
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t${IMAGE_NAME}:latest ."
            }
        }

        stage('Login and Push to Docker Hub') {
            agent { label 'build-server' }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKERHUB_CREDENTIAL_ID}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "${IMAGE_NAME}:${IMAGE_TAG}"
                        docker push "${IMAGE_NAME}:latest"
                        docker logout
                    '''
                }
            }
        }

        stage('Pull Image on Deploy Server') {
            agent { label 'deploy-server' }
            steps {
                sh "docker pull ${IMAGE_NAME}:latest"
            }
        }

        stage('Replace Running Container') {
            agent { label 'deploy-server' }
            steps {
                sh '''
                    if [ "$(docker ps -aq -f name=^/${CONTAINER_NAME}$)" ]; then
                        docker stop "${CONTAINER_NAME}" || true
                        docker rm "${CONTAINER_NAME}" || true
                    fi
                    docker run -d --name "${CONTAINER_NAME}" --restart unless-stopped -p ${HOST_PORT}:${CONTAINER_PORT} "${IMAGE_NAME}:latest"
                '''
            }
        }

        stage('Verify Deployment') {
            agent { label 'deploy-server' }
            steps {
                sh '''
                    sleep 3
                    docker ps --filter "name=^/${CONTAINER_NAME}$" --filter "status=running"
                    curl -fsS http://localhost:${HOST_PORT} | grep -q "Company Landing Page"
                '''
            }
        }
    }

    post {
        always {
            node('build-server') {
                sh "docker rmi ${IMAGE_NAME}:${IMAGE_TAG} || true"
            }
        }
    }
}
