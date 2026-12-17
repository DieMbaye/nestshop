// Envoie un message dans le salon Discord
def notifier(String statut) {
    def message = "${statut} NestShop | branche ${env.BRANCH_NAME} | build #${env.BUILD_NUMBER} | ${env.BUILD_URL}"
    withCredentials([string(credentialsId: 'discord-webhook', variable: 'WEBHOOK')]) {
        withEnv(["MESSAGE=${message}"]) {
            sh 'curl -fsS --form-string "content=$MESSAGE" "$WEBHOOK" > /dev/null || echo "Notification non envoyée"'
        }
    }
}

// Vérifie que l'application répond sur /health (6 essais)
def smokeTest(String port) {
    sh """
        for i in 1 2 3 4 5 6; do
            if curl -fsS http://host.docker.internal:${port}/health; then
                echo ""
                echo "Smoke test OK sur le port ${port}"
                exit 0
            fi
            echo "Tentative \$i échouée, nouvel essai dans 10 secondes"
            sleep 10
        done
        echo "Smoke test ÉCHOUÉ sur le port ${port}"
        exit 1
    """
}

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
        GITLEAKS_IMAGE = 'zricethezav/gitleaks:v8.30.1'
        TRIVY_IMAGE    = 'aquasec/trivy:0.77.0'
        SYFT_IMAGE     = 'anchore/syft:v1.58.0'
        ZAP_IMAGE      = 'ghcr.io/zaproxy/zaproxy:stable'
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

        stage('Secrets (Gitleaks)') {
            steps {
                sh '''
                    mkdir -p reports
                    docker run --rm --user 0:0 --volumes-from jenkins \
                      -w "$WORKSPACE" "$GITLEAKS_IMAGE" \
                      git --config .gitleaks.toml --redact -v \
                      --report-format json --report-path reports/gitleaks-report.json .
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'reports/gitleaks-report.json', allowEmptyArchive: true
                }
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

        stage('Qualité (SonarQube)') {
            steps {
                script {
                    def scannerHome = tool 'sonar-scanner'
                    withSonarQubeEnv('sonarqube') {
                        sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectVersion=${env.IMAGE_TAG}"
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Dépendances (Trivy fs)') {
            steps {
                sh '''
                    mkdir -p reports
                    docker run --rm --volumes-from jenkins \
                      -v trivy-cache:/root/.cache \
                      -w "$WORKSPACE" "$TRIVY_IMAGE" \
                      fs --scanners vuln --no-progress \
                      --format table --output reports/trivy-fs.txt .
                    cat reports/trivy-fs.txt
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'reports/trivy-fs.txt', allowEmptyArchive: true
                }
            }
        }

        stage('Build') {
            steps {
                sh '''
                    docker build -t "$API_IMAGE:$IMAGE_TAG" api
                    docker build -t "$FRONT_IMAGE:$IMAGE_TAG" frontend
                    docker build -t "nestshop-db:$IMAGE_TAG" db
                '''
            }
        }

        stage('Images (Trivy)') {
            steps {
                sh '''
                    mkdir -p reports
                    # 1. Rapport complet (HIGH et CRITICAL) pour chaque image
                    for IMG in "$API_IMAGE:$IMAGE_TAG" "$FRONT_IMAGE:$IMAGE_TAG" "nestshop-db:$IMAGE_TAG"; do
                        NOM=$(echo "$IMG" | sed 's#.*/##; s#:.*##')
                        docker run --rm --volumes-from jenkins \
                          -v trivy-cache:/root/.cache \
                          -w "$WORKSPACE" "$TRIVY_IMAGE" \
                          image --no-progress --severity HIGH,CRITICAL \
                          --format table --output "reports/trivy-$NOM.txt" "$IMG"
                    done

                    # 2. Barrière : on bloque si une faille CRITIQUE corrigeable est trouvée
                    for IMG in "$API_IMAGE:$IMAGE_TAG" "$FRONT_IMAGE:$IMAGE_TAG"; do
                        echo "=== Barrière Trivy : $IMG ==="
                        docker run --rm --volumes-from jenkins \
                          -v trivy-cache:/root/.cache \
                          "$TRIVY_IMAGE" \
                          image --no-progress --severity CRITICAL --ignore-unfixed \
                          --exit-code 1 "$IMG"
                    done
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'reports/trivy-*.txt', allowEmptyArchive: true
                }
            }
        }

        stage('SBOM (Syft)') {
            steps {
                sh '''
                    mkdir -p reports
                    docker run --rm --user 0:0 --volumes-from jenkins \
                      -w "$WORKSPACE" "$SYFT_IMAGE" \
                      "docker:$API_IMAGE:$IMAGE_TAG" -o cyclonedx-json=reports/sbom-nestshop-api.cdx.json
                    docker run --rm --user 0:0 --volumes-from jenkins \
                      -w "$WORKSPACE" "$SYFT_IMAGE" \
                      "docker:$FRONT_IMAGE:$IMAGE_TAG" -o cyclonedx-json=reports/sbom-nestshop-frontend.cdx.json
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'reports/sbom-*.json', allowEmptyArchive: true
                }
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
                script { smokeTest('8085') }
            }
        }

        stage('Sécurité dynamique (ZAP)') {
            when { branch 'develop' }
            steps {
                sh '''
                    mkdir -p reports
                    docker run --rm --volumes-from jenkins \
                      --user 0:0 -w "$WORKSPACE" "$ZAP_IMAGE" \
                      sh -c "mkdir -p /zap/wrk && zap-baseline.py -t http://host.docker.internal:8085 -r zap-report.html -I ; cp /zap/wrk/zap-report.html reports/zap-report.html"
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'reports/zap-*.html', allowEmptyArchive: true
                }
            }
        }

        stage('Validation production') {
            when {
                beforeInput true
                branch 'main'
            }
            options { timeout(time: 30, unit: 'MINUTES') }
            input {
                message 'Déployer cette version en production ?'
                ok 'Déployer'
            }
            steps {
                echo 'Déploiement en production validé'
            }
        }

        stage('Deploy production') {
            when { branch 'main' }
            environment {
                POSTGRES_PASSWORD = credentials('prod-db-password')
                APP_PORT          = '8086'
            }
            steps {
                sh 'docker compose -p nestshop-prod -f docker-compose.deploy.yml up -d --wait --wait-timeout 180'
            }
        }

        stage('Smoke test production') {
            when { branch 'main' }
            steps {
                script { smokeTest('8086') }
            }
        }
    }

    post {
        success { script { notifier(' Succès') } }
        failure { script { notifier(' Échec') } }
        aborted { script { notifier('⏹ Annulé') } }
    }
}