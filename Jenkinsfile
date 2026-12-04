
pipeline {
    // Indique à Jenkins qu'il peut utiliser n'importe quel agent disponible
    agent any

    // Définition des différentes étapes du pipeline
    stages {

        // Étape 1 : Vérification des versions des outils
        stage('Versions') {
            steps {
                // Affiche la version de PHP installée dans Jenkins
                sh 'php -v'

                // Affiche la version de Composer installée dans Jenkins
                sh 'composer --version'
            }
        }

        // Étape 2 : Installation des dépendances du projet
        stage('Dépendances') {
            steps {
                // Installe les dépendances définies dans composer.json
                // en respectant les versions enregistrées dans composer.lock
                // --no-interaction : évite les questions interactives
                // --prefer-dist : privilégie le téléchargement des archives
                sh 'composer install --no-interaction --prefer-dist'
            }
        }

        // Étape 3 : Vérification de la syntaxe des fichiers PHP
        stage('Syntaxe PHP') {
            steps {
                // Recherche tous les fichiers PHP dans le dossier application
                // -print0 : sépare les noms de fichiers avec un caractère nul
                // xargs -0 : récupère correctement les noms de fichiers
                // -n1 : exécute la commande pour chaque fichier
                // php -l : vérifie la syntaxe PHP sans exécuter le fichier
                sh 'find application -name "*.php" -print0 | xargs -0 -n1 php -l'
            }
        }
    }

    // Actions exécutées après la fin du pipeline
    post {

        // Exécuté si toutes les étapes se terminent correctement
        success {
            echo 'Build vert'
        }

        // Exécuté si une étape échoue
        failure {
            echo 'Build rouge : voir la console'
        }
    }
}
