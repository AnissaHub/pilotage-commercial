pipeline {
    agent any

    stages {
        stage('Versions') {
            steps {
                sh 'php -v'
                sh 'composer --version'
            }
        }
    }
}