
pipeline {
    agent any

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    args '--dns 192.168.65.7'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    echo "===== Environment ====="
                    node --version
                    npm --version
               
                    echo "===== Install Dependencies ====="
                    npm ci 

                    echo "===== Build Application ====="
                    npm run build

                    echo "===== Build Completed ====="
                    ls -la
                '''
            }
        }

        stage ('Test') {
            agent {
                docker {
                    image 'node:18-alpine'
                    args '--dns 192.168.65.7'
                    reuseNode true
                }
            }
            steps {
                sh '''
                test -f build/index.html
                npm test
                '''
            }
        }
    }
    post {
        always {
            junit 'test-results/junit.xml'
        }
    }
}
