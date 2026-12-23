
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Pkothale/jenkins-project-1.git'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                sh 'test -f index.html'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                sh 'mkdir -p build'
                sh 'cp index.html build/'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
                sh 'cp build/index.html /var/www/html/devops/'
            }
        }

        stage('Verify') {
            steps {
                sh 'curl -f http://localhost/devops/'
            }
        }
    }

    post {
        success {
            echo 'Deployment successful'
        }

        failure {
            echo 'Pipeline failed'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
