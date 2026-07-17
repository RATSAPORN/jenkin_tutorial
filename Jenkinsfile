pipeline {
    agent { docker { image 'golang:1.26.5-alpine3.24' } }
    stages {
        stage('build') {
            steps {
                sh 'go version'
            }
        }
    }
}