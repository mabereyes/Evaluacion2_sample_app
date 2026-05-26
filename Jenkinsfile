pipeline {
    agent any
    stages {
        stage('Clonar Repositorio') {
            steps {
                echo 'Clonando repositorio...'
                checkout scm
            }
        }
        stage('Limpiar contenedor anterior') {
            steps {
                sh '''
                    docker stop samplerunning 2>/dev/null || true
                    docker rm samplerunning 2>/dev/null || true
                    docker rmi sampleapp 2>/dev/null || true
                '''
            }
        }
        stage('Construir y Ejecutar Docker') {
            steps {
                sh 'chmod +x sample-app.sh'
                sh 'bash sample-app.sh'
            }
        }
        stage('Verificar Aplicacion') {
            steps {
                sh 'sleep 3'
                sh 'curl -s http://localhost:9999 || true'
            }
        }
    }
    post {
        success {
            echo 'Aplicacion disponible en http://localhost:9999'
        }
        failure {
            echo 'Pipeline fallo. Revisar logs.'
        }
    }
}
