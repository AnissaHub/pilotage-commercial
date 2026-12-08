
pipeline {
    agent any

    stages {
        stage('Versions') {
            steps {
                sh 'php -v'
                sh 'composer --version'
                sh 'docker --version'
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

        stage('Construction Docker') {
            steps {
                sh 'docker build -t pilotage-commercial .'
            }
        }

        stage('Déploiement') {
            steps {
              sh 'docker rm -f pilotage_app_test || true'
              sh 'docker rm -f pilotage_app || true'
              sh 'docker run -d --restart unless-stopped --name pilotage_app --network pilotage_commercial_default -p 8081:80 pilotage-commercial:latest'
            }
        }    

    }

    post {
        success {
            echo 'Build vert : image Docker construite avec succès !'
        }
        failure {
            echo 'Build rouge : voir la console'
        }
    }
}
