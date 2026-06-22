pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo '--- FASE 1: COMPILANDO CÓDIGO FUENTE ---'
                sh 'echo "Simulando compilacion de app.py..."'
            }
        }
        stage('Test') {
            steps {
                echo '--- FASE 2: EJECUTANDO PRUEBAS UNITARIAS ---'
                sh 'echo "Simulando ejecucion de pruebas de test.py... 0 errores."'
            }
        }
        stage('Deploy') {
            steps {
                echo '--- FASE 3: DESPLEGANDO EN ENTORNO DE PRUEBA ---'
                sh 'echo "Aplicacion desplegada exitosamente."'
            }
        }
    }
}

