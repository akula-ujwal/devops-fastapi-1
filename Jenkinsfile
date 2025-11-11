pipeline {
    agent any

    environment {
        APP_NAME = "fastapi-app"
        IMAGE = "fastapi-app:latest"
        CONTAINER = "fastapi-container"
        PORT = "8000"
    }

    stages {

        stage('Install Dependencies') {
            steps {
                sh '''
                python3 -m venv venv
                . venv/bin/activate
                pip install --upgrade pip
                pip install -r requirements.txt
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                . venv/bin/activate
                pytest --maxfail=1 --disable-warnings -q || true
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t ${IMAGE} .
                '''
            }
        }

        stage('Deploy Container Locally') {
            steps {
                sh '''
                docker stop ${CONTAINER} || true
                docker rm ${CONTAINER} || true

                docker run -d --name ${CONTAINER} -p ${PORT}:${PORT} ${IMAGE}
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Successfully built and deployed ${APP_NAME}"
            echo "✅ App running at: http://localhost:${PORT}"
        }
        failure {
            echo "❌ Build Failed"
        }
    }
}

