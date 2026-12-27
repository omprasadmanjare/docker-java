pipeline {

    agent any

    parameters {

        choice(
            name: 'ACTION',
            choices: ['DEPLOY', 'ROLLBACK'],
            description: 'Select deployment or rollback'
        )

        choice(
            name: 'VERSION',
            choices: ['v1', 'v2', 'v3'],
            description: 'Select Java website version'
        )
    }

    stages {

        stage('GitHub Checkout') {

            when {
                expression {
                    params.ACTION == 'DEPLOY'
                }
            }

            steps {

                checkout scm
            }
        }

        stage('Docker Build') {

            when {
                expression {
                    params.ACTION == 'DEPLOY'
                }
            }

            steps {

                sh '''
                docker build -t docker-java:${VERSION} .
                '''
            }
        }

        stage('Deploy Java Website') {

            steps {

                sh '''
                docker image inspect docker-java:${VERSION}

                docker rm -f java-container || true

                docker run -d \
                --name java-container \
                -p 8092:8080 \
                docker-java:${VERSION}
                '''
            }
        }

        stage('Check Deployment') {

            steps {

                sh '''
                docker ps

                for i in $(seq 1 30)
                do
                    if curl --fail http://localhost:8092
                    then
                        exit 0
                    fi

                    sleep 2
                done

                docker logs java-container

                exit 1
                '''
            }
        }
    }

    post {

        success {

            echo "Java ${params.VERSION} deployed successfully"
        }

        failure {

            echo "Java deployment failed"
        }
    }
}
