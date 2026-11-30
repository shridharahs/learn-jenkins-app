
pipeline {
    agent any

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    args '--network install-jenkins-docker_jenkins'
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

                    echo "===== DNS Resolution ====="
                    node -e "require('dns').lookup('registry.npmjs.org', (err, address) => {
                        if (err) {
                            console.error(err);
                            process.exit(1);
                        }
                        console.log('Resolved IP:', address);
                    })" || exit 1

                    echo "===== NPM Connectivity ====="
                    npm ping || exit 1

                    echo "===== Install Dependencies ====="
                    npm ci --verbose || exit 1

                    echo "===== Verify React Scripts ====="
                    npm ls react-scripts || exit 1

                    echo "===== Build Application ====="
                    npm run build

                    echo "===== Build Completed ====="
                    ls -la
                '''
            }
        }
    }
}
