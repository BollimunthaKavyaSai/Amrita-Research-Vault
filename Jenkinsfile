pipeline {
    agent any

    stages {
        stage('Run Python App') {
            steps {
                bat 'python --version'
                bat 'python app.py'
            }
        }
    }
}
