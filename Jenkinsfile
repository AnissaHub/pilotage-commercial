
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

        stage('Test de la nouvelle image') {
            steps {
                sh 'docker rm -f pilotage_app_test || true'

                sh 'docker run -d --name pilotage_app_test --network pilotage_commercial_default -p 8082:80 pilotage-commercial:latest'

                sh '''
                    for i in $(seq 1 10); do
                        if curl -fsS http://localhost:8082/ > /dev/null; then
                            echo "Test réussi : application accessible"
                            exit 0
                        fi
                        sleep 3
                    done

                    echo "Échec : application inaccessible"
                    exit 1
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
