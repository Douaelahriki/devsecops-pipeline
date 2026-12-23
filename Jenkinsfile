pipeline {
    agent any

    stages {
        stage('Secrets - Gitleaks') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE:/repo" ghcr.io/gitleaks/gitleaks:v8.28.0 git /repo --log-opts=HEAD --redact --verbose --report-format json --report-path /repo/gitleaks-report.json'
            }
        }
        stage('SAST - Semgrep') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE:/src" semgrep/semgrep:1.139.0 semgrep scan --config p/python --config p/flask --config p/dockerfile --error --metrics=off --json-output=/src/semgrep-report.json /src/app'
            }
        }
        stage('Build') {
            steps {
                sh 'docker build -t devsecops-app:${BUILD_NUMBER} ./app'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*-report.json', allowEmptyArchive: true
        }
    }
}
