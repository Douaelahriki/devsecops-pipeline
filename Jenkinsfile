pipeline {
    agent any

    stages {
        stage('Secrets - Gitleaks') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE:/repo" ghcr.io/gitleaks/gitleaks:v8.28.0 git /repo --log-opts=HEAD --redact --verbose --report-format json --report-path /repo/gitleaks-report.json'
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
            archiveArtifacts artifacts: 'gitleaks-report.json', allowEmptyArchive: true
        }
    }
}
