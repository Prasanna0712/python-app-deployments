pipeline {
    agent any

    environment {
        # Load environment variables (or you can keep them in .env)
        SECRET_KEY = credentials('SECRET_KEY_JENKINS')  // add in Jenkins credentials
        DEBUG = 'False'
        DB_URL = 'postgres://postgres:postgres@db:5432/mydb'
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/your-username/myproject-api.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    dockerImage = docker.build("my-django-app:${env.BUILD_NUMBER}")
                }
            }
        }

        stage('Run Linter & Tests') {
            steps {
                sh '''
                docker run --rm -v $PWD:/app -w /app my-django-app:${BUILD_NUMBER} \
                sh -c "pip install flake8 && flake8 . && python manage.py test"
                '''
            }
        }

        stage('Push Docker Image (Optional)') {
            steps {
                withDockerRegistry([ credentialsId: 'dockerhub-credentials', url: '' ]) {
                    script {
                        dockerImage.push()
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker-compose down
                docker-compose up -d --build
                '''
            }
        }
    }

    post {
        success {
            echo "Deployment successful!"
        }
        failure {
            echo "Deployment failed. Check logs."
        }
    }
}
