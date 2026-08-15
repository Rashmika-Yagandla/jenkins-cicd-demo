pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage started'
                sh 'ls -la'
                echo 'Build completed'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing website...'
                sh 'test -f index.html'
                echo 'Test passed'
            }
        }

       stage('Deploy') {
    steps {
        echo 'Deploying website to Nginx...'

        sh '''
            sudo cp -r ./* /var/www/html/
        '''

        echo 'Deployment completed'
    }
}

        stage('Verify') {
            steps {
                echo 'Verifying deployment...'

                sh '''
                    curl -f http://localhost
                '''

                echo 'Website verification successful'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
