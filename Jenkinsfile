pipeline {
    agent any

    stages {
        stage('Versions') {
            steps {
                sh 'php -v'
                sh 'composer --version'
            }
        }

        stage('Dépendances') {
            steps {
                sh 'composer install --no-interaction --prefer-dist'
            }
        }

        stage('Syntaxe PHP') {
            steps {
                sh 'find application -name "*.php" -print0 | xargs -0 -n1 php -l'
            }
        }
    }
     post {
        success { echo 'Build vert' }
        failure { echo 'Build rouge : voir la console' }
    }
}