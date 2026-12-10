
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

        /*
 * Étape de construction Docker
 * Création de l'image de l'application
 */

        stage('Construction Docker') {
            steps {
                sh 'docker build -t pilotage-commercial .'
            }
        }

        stage('Test de la nouvelle image') {
            steps {
                sh 'docker rm -f pilotage_app_test || true'

                sh 'docker run -d --name pilotage_app_test --network pilotage_commercial_default -p 8082:80 pilotage-commercial:latest'

                sh '''
                    docker run --rm \
                        --network pilotage_commercial_default \
                        curlimages/curl:8.14.1 \
                        --retry 10 \
                        --retry-delay 3 \
                        --retry-connrefused \
                        -fsS http://pilotage_app_test/

                    echo "Test réussi : application accessible"
                '''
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
            echo 'Déploiement réussi : nouvelle application opérationnelle !'
        }
        failure {
            echo 'Échec du pipeline : consulter la console Jenkins.'
        }
    }
}
