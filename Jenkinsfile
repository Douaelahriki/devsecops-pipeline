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
        stage('Dépendances - Trivy') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE:/src" -v trivy-cache:/root/.cache/trivy aquasec/trivy:0.76.2 fs --timeout 60m --scanners vuln --format json --output /src/trivy-fs-report.json /src/app'
                sh 'docker run --rm -v "$WORKSPACE:/src" -v trivy-cache:/root/.cache/trivy aquasec/trivy:0.76.2 fs --timeout 60m --scanners vuln --severity HIGH,CRITICAL --exit-code 1 /src/app'
            }
        }
        stage('Build') {
            steps {
                sh 'docker build -t devsecops-app:${BUILD_NUMBER} ./app'
            }
        }
        stage('Image - Trivy') {
            steps {
                sh 'docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$WORKSPACE:/src" -v trivy-cache:/root/.cache/trivy aquasec/trivy:0.76.2 image --timeout 60m --scanners vuln --format json --output /src/trivy-image-report.json devsecops-app:${BUILD_NUMBER}'
                sh 'docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/trivy aquasec/trivy:0.76.2 image --timeout 60m --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 devsecops-app:${BUILD_NUMBER}'
            }
        }
        stage('Livraison') {
            steps {
                sh 'docker rm -f devsecops-prod || true'
                sh 'docker run -d --name devsecops-prod -p 5000:5000 devsecops-app:${BUILD_NUMBER}'
                sh 'curl -f --retry 10 --retry-delay 2 --retry-all-errors http://localhost:5000'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*-report.json', allowEmptyArchive: true
        }
    }
}
