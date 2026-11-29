// Chart pipeline (multibranch, job "wso2-apim-helm" declared in JCasC).
// Option retained over a stage in the app pipeline: the chart is validated on every chart change
// (including the CI tag-bump commits), independently of an image build.

void runCheckedStep(String checkName, String title, Closure body) {
    String completed = 'COMPLETED'
    publishChecks name: checkName, title: title, status: 'IN_PROGRESS'
    try {
        body()
        publishChecks name: checkName, title: title, status: completed, conclusion: 'SUCCESS'
    } catch (err) {
        publishChecks name: checkName, title: title, status: completed, conclusion: 'FAILURE',
                      summary: "Failed: ${err.message}"
        throw err
    }
}

pipeline {
    agent any
    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 20, unit: 'MINUTES')
    }
    environment {
        CHART = 'wso2-chart'
    }
    stages {
        stage('Helm Lint') {
            steps {
                script {
                    runCheckedStep('helm-lint', 'helm lint') {
                        sh 'mkdir -p reports && helm lint ${CHART} --strict'
                    }
                }
            }
        }
        stage('Helm Unit Tests') {
            steps {
                script {
                    runCheckedStep('helm-unittest', 'helm-unittest') {
                        sh 'helm unittest ${CHART} -t JUnit -o reports/junit-helm.xml'
                    }
                }
            }
        }
        stage('Trivy Config (K8s misconfig)') {
            steps {
                script {
                    // Not blocking by policy (security/POLICY.md): report archived for review.
                    runCheckedStep('trivy-config', 'Trivy config scan of the chart') {
                        sh '''
                          trivy config --quiet --format table --output reports/trivy-config.txt ${CHART} || true
                          trivy config --quiet --format json  --output reports/trivy-config.json ${CHART} || true
                        '''
                    }
                }
            }
        }
    }
    post {
        always {
            junit allowEmptyResults: true, testResults: 'reports/junit-*.xml'
            archiveArtifacts allowEmptyArchive: true, artifacts: 'reports/**'
        }
    }
}
