pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Iniciando container de BUILD...'
                sh 'docker compose -f docker-compose.build.yml up --build --exit-code-from build'
            }
            post {
                always {
                    sh 'docker compose -f docker-compose.build.yml down --remove-orphans 2>/dev/null || true'
                }
            }
        }

        stage('Test') {
            steps {
                echo 'Iniciando container de TESTE...'
                sh 'docker compose -f docker-compose.test.yml up --build --exit-code-from test'
            }
            post {
                always {
                    sh 'docker compose -f docker-compose.test.yml down --remove-orphans 2>/dev/null || true'
                }
            }
        }

    }

    post {
        success {
            echo 'Pipeline finalizado com SUCESSO! Build e testes passaram nos containers isolados.'
        }
        failure {
            echo 'Pipeline FALHOU. Verifique o log do container correspondente.'
        }
    }
}