pipeline {
    agent any

    stages {

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build React App') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Upload to S3') {
            steps {
                sh '''
                aws s3 sync dist/ s3://enterprise-devops-frontend-dev --delete
                '''
            }
        }

    }
}
