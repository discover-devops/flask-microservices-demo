pipeline {

    agent {
        label 'myslave'
    }

    stages {

        stage('Workspace Verification') {
            steps {
                sh 'echo "Current Workspace:"'
                sh 'pwd'

                sh 'echo "Project Files:"'
                sh 'ls -l'
            }
        }

        stage('Build Auth Service Image') {
            steps {
                sh 'docker build -t auth-service:v1 ./auth-service'
            }
        }

        stage('Build Product Service Image') {
            steps {
                sh 'docker build -t product-service:v1 ./product-service'
            }
        }

        stage('Build Order Service Image') {
            steps {
                sh 'docker build -t order-service:v1 ./order-service'
            }
        }

        stage('Verify Docker Images') {
            steps {
                sh 'docker images'
            }
        }
    }
}