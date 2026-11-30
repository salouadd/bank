pipeline {
    agent { label 'agent-1' }

    parameters {
        string(name: 'REGISTRY_URL', defaultValue: '', description: 'Registre Docker (vide pour Docker Hub)')
        string(name: 'IMAGE_NAME', defaultValue: 'identity-service', description: 'Nom Docker de l image')
        string(name: 'REGISTRY_CREDENTIALS_ID', defaultValue: 'docker-registry', description: 'Credential Jenkins Username/Password du registre')
        string(name: 'STACK_NAME', defaultValue: 'identity', description: 'Nom de la stack Docker Swarm')
        string(name: 'GATEWAY_OVERLAY_NETWORK', defaultValue: 'gateway', description: 'Nom du reseau overlay Gateway')
        string(name: 'IDENTITY_JWT_ACTIVE_KEY_ID', defaultValue: 'neobank-auth-key-1')
        string(name: 'IDENTITY_JWT_ISSUER', defaultValue: 'identity-service')
        string(name: 'IDENTITY_JWT_AUDIENCE', defaultValue: 'financial-coach-service')
        string(name: 'IDENTITY_JWT_PRIVATE_KEY_LOCATION', defaultValue: 'file:/run/secrets/identity_jwt_private_key')
        string(name: 'IDENTITY_JWT_PUBLIC_KEY_LOCATION', defaultValue: 'file:/run/secrets/identity_jwt_public_key')
    }

    options {
        disableConcurrentBuilds()
        skipStagesAfterUnstable()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Tests') {
            steps {
                script {
                    def network = "identity-test-${env.BUILD_NUMBER}"
                    def database = "identity-test-db-${env.BUILD_NUMBER}"

                    sh """
                        docker network rm ${network} >/dev/null 2>&1 || true
                        docker rm -f ${database} >/dev/null 2>&1 || true
                        docker network create ${network}
                        docker run -d --name ${database} \
                            --network ${network} \
                            --memory=256m \
                            --memory-swap=256m \
                            -e POSTGRES_DB=identity_db \
                            -e POSTGRES_USER=postgres \
                            -e POSTGRES_PASSWORD=ci-only-password \
                            postgres:16-alpine

                        for i in \$(seq 1 30); do
                            docker exec ${database} pg_isready -U postgres -d identity_db >/dev/null 2>&1 && break
                            sleep 2
                        done
                        docker exec ${database} pg_isready -U postgres -d identity_db

                        docker run --rm --network ${network} \
                            --memory=1280m \
                            --memory-swap=1280m \
                            -v \"${env.WORKSPACE}:/workspace\" \
                            -w /workspace \
                            -e 'MAVEN_OPTS=-Xms128m -Xmx256m -XX:MaxMetaspaceSize=192m' \
                            -e SPRING_PROFILES_ACTIVE=test \
                            -e SPRING_DATASOURCE_URL=jdbc:postgresql://${database}:5432/identity_db \
                            -e SPRING_DATASOURCE_USERNAME=postgres \
                            -e SPRING_DATASOURCE_PASSWORD=ci-only-password \
                            maven:3.9.9-eclipse-temurin-21-alpine \
                            mvn --batch-mode --no-transfer-progress \
                                -DargLine="-Xms128m -Xmx512m -XX:MaxMetaspaceSize=256m" \
                                clean verify
                    """
                }
            }
            post {
                always {
                    sh """
                        docker rm -f identity-test-db-${env.BUILD_NUMBER} >/dev/null 2>&1 || true
                        docker network rm identity-test-${env.BUILD_NUMBER} >/dev/null 2>&1 || true
                    """
                }
            }
        }

        stage('Dependency scan (Trivy)') {
            steps {
                sh """
                    docker run --rm \
                        -v "${env.WORKSPACE}:/src" \
                        aquasec/trivy:0.58.1 fs \
                        --scanners vuln --severity HIGH,CRITICAL --exit-code 1 /src
                """
            }
        }

        stage('Build image') {
            steps {
                script {
                    env.IDENTITY_COMMIT_IMAGE = "${params.IMAGE_NAME}:${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
                    sh "docker build --tag ${env.IDENTITY_COMMIT_IMAGE} ."
                }
            }
        }

        stage('Push image') {
            when {
                anyOf {
                    expression { env.GIT_BRANCH == 'origin/main' || env.GIT_BRANCH == 'main' }
                    expression { env.TAG_NAME }
                }
            }
            steps {
                script {
                    def registryImage = env.IDENTITY_COMMIT_IMAGE
                    if (params.REGISTRY_URL?.trim()) {
                        registryImage = "${params.REGISTRY_URL.trim().replaceFirst('/+$', '')}/${params.IMAGE_NAME}:${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
                    } else {
                        registryImage = "${params.IMAGE_NAME}:${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
                    }

                    docker.withRegistry(params.REGISTRY_URL, params.REGISTRY_CREDENTIALS_ID) {
                        def image = docker.image(env.IDENTITY_COMMIT_IMAGE)
                        image.tag("${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}")
                        sh "docker tag ${env.IDENTITY_COMMIT_IMAGE} ${registryImage}"
                        docker.image(registryImage).push()
                        docker.image(registryImage).push('latest')
                    }
                    env.IDENTITY_DEPLOY_IMAGE = registryImage
                }
            }
        }

        stage('Trigger deployment job') {
            when {
                allOf {
                    expression { env.GIT_BRANCH == 'origin/main' || env.GIT_BRANCH == 'main' }
                    expression { env.IDENTITY_DEPLOY_IMAGE }
                }
            }
            steps {
                build job: 'identity-deploy',
                    parameters: [
                        string(name: 'IDENTITY_IMAGE', value: env.IDENTITY_DEPLOY_IMAGE),
                        string(name: 'REGISTRY_URL', value: params.REGISTRY_URL),
                        string(name: 'REGISTRY_CREDENTIALS_ID', value: params.REGISTRY_CREDENTIALS_ID),
                        string(name: 'STACK_NAME', value: params.STACK_NAME),
                        string(name: 'GATEWAY_OVERLAY_NETWORK', value: params.GATEWAY_OVERLAY_NETWORK),
                        string(name: 'IDENTITY_JWT_ACTIVE_KEY_ID', value: params.IDENTITY_JWT_ACTIVE_KEY_ID),
                        string(name: 'IDENTITY_JWT_ISSUER', value: params.IDENTITY_JWT_ISSUER),
                        string(name: 'IDENTITY_JWT_AUDIENCE', value: params.IDENTITY_JWT_AUDIENCE),
                        string(name: 'IDENTITY_JWT_PRIVATE_KEY_LOCATION', value: params.IDENTITY_JWT_PRIVATE_KEY_LOCATION),
                        string(name: 'IDENTITY_JWT_PUBLIC_KEY_LOCATION', value: params.IDENTITY_JWT_PUBLIC_KEY_LOCATION)
                    ],
                    wait: true
            }
        }
    }

    post {
        success {
            echo "Pipeline terminé. Image: ${env.IDENTITY_DEPLOY_IMAGE ?: env.IDENTITY_COMMIT_IMAGE}"
        }
        failure {
            echo 'Le pipeline Identity Service a echoue.'
        }
    }
}
