pipeline {
    agent any

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    ls -la
                    node --version
                    npm --version
                    npm config get registry
                    npm config get omit
                    npm config get legacy-peer-deps
                    npm ci
                    npm run build
                    ls -la
                '''
            }
        }
    }
}
