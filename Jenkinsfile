
pipeline {
    agent any

    stages {
        stage('Versions') {
            steps {
                sh 'php -v'
                sh 'composer --version'
            }
        }

        stage('Source') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/AnissaHub/pilotage-commercial.git'
            }
        }
    }
}
