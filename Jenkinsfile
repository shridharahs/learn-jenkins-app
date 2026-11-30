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
                    echo "===== Environment ====="
                    node --version
                    npm --version

                    echo "===== DNS Configuration ====="
                    cat /etc/resolv.conf

                    echo "===== Container Network ====="
                    hostname -i

                    echo "===== DNS Lookup ====="
                    node -e "require('dns').lookup('registry.npmjs.org', console.log)"

                    echo "===== npm Connectivity ====="
                    npm ping

                    echo "===== DNS Resolution ====="
                    node -e "require('dns').lookup('registry.npmjs.org', console.log)"

                    echo "===== NPM Connectivity ====="
                    npm ping

                    echo "===== Install Dependencies ====="
                    npm ci --verbose || exit 1

                    echo "===== Verify React Scripts ====="
                    npm ls react-scripts

                    echo "===== Build Application ====="
                    npm run build

                    echo "===== Build Completed ====="
                    ls -la
                '''
            }
        }
    }
}