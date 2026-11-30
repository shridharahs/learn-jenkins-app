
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
        stages ('E2E') {
            agent {
                docker {
                    image 'mcr.microsoft.com/playwright:v1.64.1-noble'
                    args '--dns 192.168.65.7'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    npm install serve
                    node_modules/.bin/serve -s build &
                    sleep 10
                    npx playwright test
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
