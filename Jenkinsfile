pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        DOCKERHUB_USER = 'diemb'
        API_IMAGE      = "${DOCKERHUB_USER}/nestshop-api"
        FRONT_IMAGE    = "${DOCKERHUB_USER}/nestshop-frontend"
        PY_IMAGE       = 'python:3.13-slim-trixie'
        POSTGRES_USER  = 'nestshop'
        POSTGRES_DB    = 'nestshop'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_SHORT = sh(script: 'git rev-parse --short=7 HEAD', returnStdout: true).trim()
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_SHORT}"
                }
                echo "Branche : ${env.BRANCH_NAME} | Tag des images : ${env.IMAGE_TAG}"
            }
        }

        stage('Lint') {
            steps {
                sh '''
                    RUFF_REQ=$(grep -i '^ruff==' api/requirements-dev.txt)
                    echo "Version de ruff : $RUFF_REQ"
                    docker run --rm --volumes-from jenkins \
                      -v nestshop-pip-cache:/root/.cache/pip \
                      -w "$WORKSPACE/api" "$PY_IMAGE" \
                      sh -c "pip install --quiet $RUFF_REQ && ruff check app tests"
                '''
            }
        }

        stage('Tests') {
            steps {
                sh '''
                    docker run --rm --volumes-from jenkins \
                      -v nestshop-pip-cache:/root/.cache/pip \
                      -w "$WORKSPACE/api" "$PY_IMAGE" \
                      sh -c "pip install --quiet -r requirements-dev.txt && pytest -v --junitxml=reports/junit.xml --cov=app --cov-report=term --cov-report=xml:reports/coverage.xml"
                '''
            }
            post {
                always {
                    junit 'api/reports/junit.xml'
                    archiveArtifacts artifacts: 'api/reports/*.xml', allowEmptyArchive: true
                }
            }
        }

        stage('Build') {
            when { anyOf { branch 'develop'; branch 'main' } }
            steps {
                sh '''
                    docker build -t "$API_IMAGE:$IMAGE_TAG" api
                    docker build -t "$FRONT_IMAGE:$IMAGE_TAG" frontend
                    docker build -t "nestshop-db:$IMAGE_TAG" db
                '''
            }
        }

        stage('Push') {
            when { anyOf { branch 'develop'; branch 'main' } }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker push "$API_IMAGE:$IMAGE_TAG"
                        docker push "$FRONT_IMAGE:$IMAGE_TAG"
                    '''
                }
            }
            post {
                always { sh 'docker logout || true' }
            }
        }

        stage('Deploy staging') {
            when { branch 'develop' }
            environment {
                POSTGRES_PASSWORD = credentials('staging-db-password')
                APP_PORT          = '8085'
            }
            steps {
                sh 'docker compose -p nestshop-staging -f docker-compose.deploy.yml up -d --wait --wait-timeout 180'
            }
        }

        stage('Smoke test staging') {
            when { branch 'develop' }
            steps {
                sh '''
                    for i in 1 2 3 4 5 6; do
                        if curl -fsS http://host.docker.internal:8085/health; then
                            echo ""
                            echo "Smoke test OK : le staging répond"
                            exit 0
                        fi
                        echo "Tentative $i échouée, nouvel essai dans 10 secondes"
                        sleep 10
                    done
                    echo "Smoke test ÉCHOUÉ"
                    exit 1
                '''
            }
        }
    }
}
