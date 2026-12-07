
pipeline {
    agent any

    options {
        timestamps()
    }

    // Revisar cambios en GitHub aproximadamente cada cinco minutos
    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Verificar Docker') {
            steps {
                sh 'docker version'
            }
        }

        stage('Validar estructura del proyecto') {
            steps {
                sh '''
                    test -f app/Dockerfile
                    test -f app/requirements.txt
                    test -f app/tests/conftest.py
                    test -f database/init.sql
                    echo "Estructura del proyecto validada"
                '''
            }
        }

        stage('Construir imagen de pruebas') {
            steps {
                sh '''
                    docker build \
                        -t proyecto-integracion-continua-test:${BUILD_NUMBER} \
                        ./app
                '''
            }
        }

        stage('Ejecutar pruebas automatizadas') {
            steps {
                sh '''
                    docker run --rm \
                        proyecto-integracion-continua-test:${BUILD_NUMBER} \
                        pytest /app/tests -v
                '''
            }
        }

        stage('Prueba de integracion Flask y PostgreSQL') {
            steps {
                sh '''
                    set -eu

                    NETWORK="ci-network-${BUILD_NUMBER}"
                    DB_CONTAINER="ci-db-${BUILD_NUMBER}"
                    APP_CONTAINER="ci-app-${BUILD_NUMBER}"
                    TEST_IMAGE="proyecto-integracion-continua-test:${BUILD_NUMBER}"
                    DESCRIPTION="Jenkins integration test ${BUILD_NUMBER}"

                    # Crear red temporal
                    docker network create "$NETWORK"

                    # Eliminar recursos temporales al finalizar
                    trap '
                        docker rm -f "$APP_CONTAINER" "$DB_CONTAINER" >/dev/null 2>&1 || true
                        docker network rm "$NETWORK" >/dev/null 2>&1 || true
                    ' EXIT

                    # Iniciar PostgreSQL
                    docker run -d \
                        --name "$DB_CONTAINER" \
                        --network "$NETWORK" \
                        -e POSTGRES_DB=ci_db \
                        -e POSTGRES_USER=ci_user \
                        -e POSTGRES_PASSWORD=ci_test_password \
                        --health-cmd="pg_isready -U ci_user -d ci_db" \
                        --health-interval=5s \
                        --health-timeout=5s \
                        --health-retries=12 \
                        postgres:16-alpine

                    # Esperar a que PostgreSQL esté saludable
                    STATUS="starting"

                    for i in $(seq 1 30); do
                        STATUS=$(docker inspect \
                            --format='{{.State.Health.Status}}' \
                            "$DB_CONTAINER")

                        if [ "$STATUS" = "healthy" ]; then
                            break
                        fi

                        sleep 2
                    done

                    if [ "$STATUS" != "healthy" ]; then
                        echo "PostgreSQL no alcanzo estado saludable"
                        docker logs "$DB_CONTAINER"
                        exit 1
                    fi

                    echo "PostgreSQL disponible"

                    # Inicializar la tabla de pruebas
                    docker exec -i "$DB_CONTAINER" \
                        psql -U ci_user -d ci_db < database/init.sql

                    # Iniciar Flask conectado a PostgreSQL
                    docker run -d \
                        --name "$APP_CONTAINER" \
                        --network "$NETWORK" \
                        -e DB_HOST="$DB_CONTAINER" \
                        -e DB_NAME=ci_db \
                        -e DB_USER=ci_user \
                        -e DB_PASSWORD=ci_test_password \
                        -e DB_PORT=5432 \
                        -e ENABLE_DIAGNOSTIC_ENDPOINT=true \
                        -e SECRET_KEY=ci_test_secret \
                        "$TEST_IMAGE"

                    # Descargar cliente HTTP
                    docker pull curlimages/curl:8.12.1

                    # Esperar disponibilidad de Flask
                    READY=false

                    for i in $(seq 1 30); do
                        if docker run --rm \
                            --network "$NETWORK" \
                            curlimages/curl:8.12.1 \
                            -fsS "http://${APP_CONTAINER}:5000/login" \
                            >/dev/null 2>&1; then
                            READY=true
                            break
                        fi

                        sleep 2
                    done

                    if [ "$READY" != "true" ]; then
                        echo "Flask no esta disponible"
                        docker logs "$APP_CONTAINER"
                        exit 1
                    fi

                    echo "Flask disponible"

                    # Enviar petición POST a Flask
                    RESPONSE=$(docker run --rm \
                        --network "$NETWORK" \
                        curlimages/curl:8.12.1 \
                        -fsS \
                        -X POST \
                        "http://${APP_CONTAINER}:5000/api/pruebas" \
                        -H "Content-Type: application/json" \
                        -d '{"descripcion":"'"$DESCRIPTION"'"}')

                    echo "Respuesta de Flask:"
                    echo "$RESPONSE"

                    # Comprobar respuesta de la aplicación
                    echo "$RESPONSE" | grep -q '"estado"[[:space:]]*:[[:space:]]*"correcto"'

                    # Consultar directamente PostgreSQL
                    RESULT=$(docker exec "$DB_CONTAINER" \
                        psql -U ci_user -d ci_db -tAc \
                        "SELECT descripcion FROM pruebas WHERE descripcion = '${DESCRIPTION}' LIMIT 1")

                    if [ "$RESULT" != "$DESCRIPTION" ]; then
                        echo "No se encontro el registro en PostgreSQL"
                        exit 1
                    fi

                    echo "Registro verificado directamente en PostgreSQL"
                    echo "Prueba de integracion Flask-PostgreSQL aprobada"
                '''
            }
        }

        stage('Construir imagen Flask') {
            steps {
                sh '''
                    docker build \
                        -t proyecto-integracion-continua-app:${BUILD_NUMBER} \
                        ./app
                '''
            }
        }


        stage('Publicar imagen en GHCR') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'ghcr-credentials',
                        usernameVariable: 'GHCR_USER',
                        passwordVariable: 'GHCR_TOKEN'
                    )
                ]) {
                    sh '''
                        set -eu
                        set +x

                        IMAGE="ghcr.io/prototipo-0/proyecto-integracion-continua"

                        # Usar configuracion temporal para las credenciales
                        export DOCKER_CONFIG=$(mktemp -d)

                        cleanup() {
                            docker logout ghcr.io >/dev/null 2>&1 || true
                            rm -rf "$DOCKER_CONFIG"
                        }

                        trap cleanup EXIT

                        # Autenticacion en GitHub Container Registry
                        echo "$GHCR_TOKEN" | docker login ghcr.io \
                            -u "$GHCR_USER" \
                            --password-stdin

                        # Etiquetar la imagen construida
                        docker tag \
                            proyecto-integracion-continua-app:${BUILD_NUMBER} \
                            "$IMAGE:${BUILD_NUMBER}"

                        docker tag \
                            proyecto-integracion-continua-app:${BUILD_NUMBER} \
                            "$IMAGE:latest"

                        # Publicar ambas etiquetas
                        docker push "$IMAGE:${BUILD_NUMBER}"
                        docker push "$IMAGE:latest"

                        echo "Imagen publicada correctamente en GHCR"
                    '''
                }
            }
        }

    }

    post {
        success {
            echo 'Pipeline ejecutado correctamente. Todas las pruebas y la integracion fueron aprobadas.'
        }

        failure {
            echo 'El Pipeline presento un error. Revisar Console Output.'
        }
    }
}
