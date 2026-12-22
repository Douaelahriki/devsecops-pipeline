pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t devsecops-app:${BUILD_NUMBER} ./app'
            }
        }
    }
}
