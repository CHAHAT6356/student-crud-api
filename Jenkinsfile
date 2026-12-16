
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/CHAHAT6356/student-crud-api.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:/Users/NIKUNJ MAKWANA/AppData/Local/Programs/Python/Python312/python.exe" -m pip install -r requirements.txt'
            }
        }

        stage('Deploy to Render') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'render-deploy-hook',
                        variable: 'RENDER_DEPLOY_HOOK'
                    )
                ]) {
                    bat 'curl -X POST "%RENDER_DEPLOY_HOOK%"'
                }
            }
        }
    }
}
