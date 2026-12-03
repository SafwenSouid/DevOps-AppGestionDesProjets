    agent any

    stages {
       pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    environment {
        IMAGE_LOCAL  = 'backend-app:latest'
        IMAGE_REMOTE = 'safwensouid/backend-app:latest'
        NETWORK      = 'app-network'
        MYSQL_PASS   = 'root'          // à adapter selon ton docker-compose
        MYSQL_DB     = 'devops_db'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean package'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t ${IMAGE_LOCAL} .'
                    sh 'docker tag ${IMAGE_LOCAL} ${IMAGE_REMOTE}'
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin
                        docker push ${IMAGE_REMOTE}
                        docker logout
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create ${NETWORK} || true
                    docker rm -f mysql || true
                    docker run -d --name mysql --network ${NETWORK} \
                        -e MYSQL_ROOT_PASSWORD=${MYSQL_PASS} \
                        -e MYSQL_DATABASE=${MYSQL_DB} \
                        -p 3306:3306 mysql:8.0

                    echo "Attente de MySQL..."
                    for i in $(seq 1 30); do
                        docker exec mysql mysqladmin ping -uroot -p${MYSQL_PASS} --silent && break
                        sleep 3
                    done
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm backend-app || true
                    docker pull ${IMAGE_REMOTE}
                    docker run -d --name backend-app --network ${NETWORK} \
                        -p 8081:8080 \
                        -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/${MYSQL_DB} \
                        -e SPRING_DATASOURCE_USERNAME=root \
                        -e SPRING_DATASOURCE_PASSWORD=${MYSQL_PASS} \
                        ${IMAGE_REMOTE}
                '''
            }
        }

        stage('Vérification') {
            steps {
                sh '''
                    sleep 25
                    docker ps
                    docker logs backend-app
                '''
            }
        }
    }

    post {
        success { echo 'Pipeline CD terminé avec succès' }
        failure { echo 'Échec du pipeline' }
    }
}
