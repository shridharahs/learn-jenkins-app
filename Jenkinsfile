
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
                    echo "===== Environment Details ====="
                    ls -la
                    node --version
                    npm --version
                    npm config get registry
                    npm config get omit
                    npm config get legacy-peer-deps

                    echo "===== Installing Dependencies ====="

                    npm ci --verbose
                    NPM_STATUS=$?

                    if [ "$NPM_STATUS" -ne 0 ]; then
                        echo "===== npm ci failed ====="
                        echo "Exit code: $NPM_STATUS"

                        LOG_FILE=$(ls -t /home/node/.npm/_logs/*debug-0.log 2>/dev/null | head -1)

                        if [ -n "$LOG_FILE" ]; then
                            echo "===== Latest npm debug log ====="
                            tail -n 80 "$LOG_FILE"
                        fi

                        exit "$NPM_STATUS"
                    fi

                    echo "===== Checking react-scripts ====="
                    npm ls react-scripts

                    echo "===== Building React Application ====="
                    npm run build

                    echo "===== Build Output ====="
                    ls -la
                '''
            }
        }
    }
}
