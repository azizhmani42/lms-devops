pipeline {
    agent any

    environment {
        VM_IP        = 'localhost'
        BACKEND_IMG  = 'azizhmani20/lms-backend:1.0.0'
        FRONTEND_IMG = 'azizhmani20/lms-frontend:1.0.0'
        COMPOSE_PROJECT_NAME = 'lms'
    }

    stages {
        stage('Git') {
            steps {
                checkout scm
            }
        }

        stage('Building image') {
            steps {
                sh 'docker build -t $BACKEND_IMG ./lms-backend'
                sh """
                   sed -i 's|http://localhost:8080|http://${VM_IP}:8082|g' lms-frontend/src/app/_service/*.ts
                   docker build -t $FRONTEND_IMG ./lms-frontend
                """
            }
        }

        stage('Deploy Image') {
            steps {
                withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'HUB_USER',
                        passwordVariable: 'HUB_PASS')]) {
                    sh 'echo "$HUB_PASS" | docker login -u "$HUB_USER" --password-stdin'
                    sh 'docker push $BACKEND_IMG'
                    sh 'docker push $FRONTEND_IMG'
                }
            }
        }

        stage('Docker Compose') {
            steps {
                sh 'docker compose down'
                sh 'docker compose up -d'
                sh 'docker compose ps'
            }
        }

        stage('Monitoring') {
            steps {
                sh '''
                   docker compose -p monitoring -f monitoring/docker-compose.monitoring.yml up -d --remove-orphans
                   sleep 5
                   curl -sf -X POST http://localhost:9090/-/reload || true
                   docker compose -p monitoring -f monitoring/docker-compose.monitoring.yml ps
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                   for i in $(seq 1 12); do
                     curl -sf http://localhost:9090/-/ready \
                       && curl -sf http://localhost:3000/api/health \
                       && curl -sf http://localhost:8081/healthz \
                       && exit 0
                     echo "En attente des services de monitoring... ($i/12)"
                     sleep 5
                   done
                   echo "Monitoring non disponible" && exit 1
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
