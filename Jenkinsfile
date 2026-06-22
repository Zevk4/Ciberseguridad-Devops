pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo '--- FASE 1: COMPILANDO CÓDIGO FUENTE ---'
                sh 'python3 -m py_compile app.py'
            }
        }
        stage('Test') {
            steps {
                echo '--- FASE 2: EJECUTANDO PRUEBAS UNITARIAS ---'
                sh 'python3 test.py'
            }
        }
        stage('Deploy') {
            steps {
                echo '--- FASE 3: DESPLEGANDO EN ENTORNO DE PRUEBA ---'
                sh 'echo "Despliegue simulado de forma exitosa en servidor local."'
            }
        }
    }
}

