pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    stages {
        stage('Build') {
            steps { sh 'docker build -t mysite:${BUILD_NUMBER} .' }
        }
        stage('Deploy') {
            steps {
                sh '''
                docker rm -f mysite || true
                docker run -d --name mysite --restart unless-stopped -p 8081:80 mysite:${BUILD_NUMBER}
                '''
            }
        }
        stage('Test') {
            steps { sh 'sleep 5 && curl -f http://localhost:8081' }
        }
    }
}
