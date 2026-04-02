// Jenkinsfile - Multibranch Pipeline for OCP 4.15
// Supports: main, develop, feature/*, release/*, hotfix/*

def APP_NAME = 'ocp-sample-app'
def REGISTRY = 'default-route-openshift-image-registry.apps.lab.ocp.local'
def IMAGE_NAME = "${REGISTRY}/cicd/${APP_NAME}"
def ARTIFACTORY_REPO = 'docker-local'

pipeline {
    agent {
        kubernetes {
            label 'jenkins-agent'
            yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: jenkins-agent
spec:
  containers:
  - name: podman
    image: quay.io/podman/stable:latest
    command: ['sleep']
    args: ['infinity']
    securityContext:
      privileged: true
    volumeMounts:
    - name: podman-storage
      mountPath: /var/lib/containers
  - name: oc
    image: quay.io/openshift/origin-cli:4.15
    command: ['sleep']
    args: ['infinity']
  - name: python
    image: python:3.11-slim
    command: ['sleep']
    args: ['infinity']
  volumes:
  - name: podman-storage
    emptyDir: {}
"""
        }
    }

    environment {
        GIT_COMMIT_SHORT = sh(script: "echo ${GIT_COMMIT} | cut -c1-7", returnStdout: true).trim()
        IMAGE_TAG = "${BRANCH_NAME}-${GIT_COMMIT_SHORT}-${BUILD_NUMBER}"
        GITHUB_TOKEN = credentials('github-creds')
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        // =====================================================================
        // STAGE 1: Checkout
        // =====================================================================
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    echo "=== Build Info ==="
                    echo "Branch: ${BRANCH_NAME}"
                    echo "Commit: ${GIT_COMMIT_SHORT}"
                    echo "Image Tag: ${IMAGE_TAG}"
                }
            }
        }

        // =====================================================================
        // STAGE 2: Unit Tests
        // =====================================================================
        stage('Unit Tests') {
            steps {
                container('python') {
                    sh '''
                        pip install -r requirements.txt 2>/dev/null || true
                        pip install pytest pytest-cov
                        python -m pytest tests/ -v \
                          --junitxml=test-results.xml \
                          --cov=src \
                          --cov-report=xml \
                          --cov-report=html
                    '''
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'test-results.xml'
                }
            }
        }

        // =====================================================================
        // STAGE 3: Code Quality (only for main/develop/release branches)
        // =====================================================================
        stage('Code Quality') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                    branch pattern: "release/*", comparator: "GLOB"
                }
            }
            steps {
                container('python') {
                    sh '''
                        pip install flake8 bandit safety
                        echo "=== Linting ==="
                        flake8 src/ --max-line-length=120 --output-file=flake8-report.txt || true
                        echo "=== Security Scan ==="
                        bandit -r src/ -f json -o bandit-report.json || true
                        echo "=== Dependency Check ==="
                        safety check --file requirements.txt || true
                    '''
                }
            }
        }

        // =====================================================================
        // STAGE 4: Build Container Image
        // =====================================================================
        stage('Build Image') {
            steps {
                container('podman') {
                    sh """
                        echo "=== Building image: ${IMAGE_NAME}:${IMAGE_TAG} ==="
                        podman build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                        podman tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:${BRANCH_NAME}-latest
                    """
                }
            }
        }

        // =====================================================================
        // STAGE 5: Push to OCP Internal Registry
        // =====================================================================
        stage('Push to OCP Registry') {
            steps {
                container('podman') {
                    sh """
                        echo "=== Pushing to OCP registry ==="
                        podman login --tls-verify=false \
                          -u jenkins \
                          -p \$(cat /var/run/secrets/kubernetes.io/serviceaccount/token) \
                          ${REGISTRY}
                        podman push --tls-verify=false ${IMAGE_NAME}:${IMAGE_TAG}
                        podman push --tls-verify=false ${IMAGE_NAME}:${BRANCH_NAME}-latest
                    """
                }
            }
        }

        // =====================================================================
        // STAGE 6: Push to Artifactory (main and release only)
        // =====================================================================
        stage('Push to Artifactory') {
            when {
                anyOf {
                    branch 'main'
                    branch pattern: "release/*", comparator: "GLOB"
                }
            }
            steps {
                container('podman') {
                    withCredentials([usernamePassword(
                        credentialsId: 'artifactory-creds',
                        usernameVariable: 'ART_USER',
                        passwordVariable: 'ART_PASS'
                    )]) {
                        sh """
                            echo "=== Pushing to Artifactory ==="
                            podman login --tls-verify=false \
                              -u \$ART_USER -p \$ART_PASS \
                              artifactory-artifactory.apps.lab.ocp.local
                            podman tag ${IMAGE_NAME}:${IMAGE_TAG} \
                              artifactory-artifactory.apps.lab.ocp.local/${ARTIFACTORY_REPO}/${APP_NAME}:${IMAGE_TAG}
                            podman push --tls-verify=false \
                              artifactory-artifactory.apps.lab.ocp.local/${ARTIFACTORY_REPO}/${APP_NAME}:${IMAGE_TAG}
                        """
                    }
                }
            }
        }

        // =====================================================================
        // STAGE 7: Deploy to Dev (feature/* and develop branches)
        // =====================================================================
        stage('Deploy to Dev') {
            when {
                anyOf {
                    branch 'develop'
                    branch pattern: "feature/*", comparator: "GLOB"
                    branch pattern: "hotfix/*", comparator: "GLOB"
                }
            }
            steps {
                container('oc') {
                    sh """
                        echo "=== Deploying to cicd-dev ==="
                        oc project cicd-dev || oc new-project cicd-dev
                        cd k8s/overlays/dev
                        kustomize edit set image ${APP_NAME}=${IMAGE_NAME}:${IMAGE_TAG}
                        oc apply -k .
                        oc rollout status deployment/${APP_NAME} -n cicd-dev --timeout=120s
                        echo "=== Dev URL ==="
                        oc get route ${APP_NAME} -n cicd-dev -o jsonpath='{.spec.host}' || true
                    """
                }
            }
        }

        // =====================================================================
        // STAGE 8: Deploy to Staging (release/* branches)
        // =====================================================================
        stage('Deploy to Staging') {
            when {
                branch pattern: "release/*", comparator: "GLOB"
            }
            steps {
                container('oc') {
                    sh """
                        echo "=== Deploying to cicd-staging ==="
                        oc project cicd-staging || oc new-project cicd-staging
                        cd k8s/overlays/staging
                        kustomize edit set image ${APP_NAME}=${IMAGE_NAME}:${IMAGE_TAG}
                        oc apply -k .
                        oc rollout status deployment/${APP_NAME} -n cicd-staging --timeout=120s
                    """
                }
            }
        }

        // =====================================================================
        // STAGE 9: Integration Tests (develop and release)
        // =====================================================================
        stage('Integration Tests') {
            when {
                anyOf {
                    branch 'develop'
                    branch pattern: "release/*", comparator: "GLOB"
                }
            }
            steps {
                container('python') {
                    sh '''
                        pip install requests pytest
                        python -m pytest tests/integration/ -v \
                          --junitxml=integration-results.xml || true
                    '''
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'integration-results.xml'
                }
            }
        }

        // =====================================================================
        // STAGE 10: Promote to Production (main branch - via ArgoCD GitOps)
        // =====================================================================
        stage('Promote to Production') {
            when {
                branch 'main'
            }
            steps {
                script {
                    echo "=== Updating GitOps manifests for production ==="
                    echo "ArgoCD will detect the change and sync automatically"
                }
                container('oc') {
                    sh """
                        cd k8s/overlays/prod
                        kustomize edit set image ${APP_NAME}=${IMAGE_NAME}:${IMAGE_TAG}
                        git config user.email "jenkins@lab.ocp.local"
                        git config user.name "Jenkins CI"
                        git add .
                        git diff --cached --quiet || git commit -m "chore: update prod image to ${IMAGE_TAG}"
                        git push origin main || echo "Push will be handled manually or via ArgoCD"
                    """
                }
            }
        }
    }

    // =========================================================================
    // POST ACTIONS
    // =========================================================================
    post {
        success {
            echo "Pipeline completed SUCCESSFULLY for branch: ${BRANCH_NAME}"
            echo "Image: ${IMAGE_NAME}:${IMAGE_TAG}"
        }
        failure {
            echo "Pipeline FAILED for branch: ${BRANCH_NAME}"
            echo "Check the logs above for details"
        }
        always {
            cleanWs()
        }
    }
}
