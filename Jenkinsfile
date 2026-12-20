def smokeTest(String port) {
    def base = "http://localhost:${port}"
    def root = bat(returnStdout: true, script: "@curl.exe -s ${base}/").trim()
    if (!root.contains(env.IMAGE_TAG)) {
        error("Smoke test: version attendue ${env.IMAGE_TAG}, recu: ${root}")
    }
    def calc = bat(returnStdout: true, script: "@curl.exe -s ${base}/ttc/100/18").trim()
    if (calc != '118.00') {
        error("Smoke test: /ttc/100/18 doit donner 118.00, recu: ${calc}")
    }
    def health = bat(returnStdout: true, script: "@curl.exe -s ${base}/health").trim()
    if (health != 'OK') {
        error("Smoke test: /health doit donner OK, recu: ${health}")
    }
    echo "Smoke test OK sur le port ${port}"
}

pipeline {
    agent any

    options {
        timeout(time: 60, unit: 'MINUTES')
    }

    parameters {
        choice(
            name: 'DEPLOY_ENV',
            choices: ['staging', 'production', 'none'],
            description: 'Environnement cible pour le déploiement'
        )
        booleanParam(
            name: 'PUSH_IMAGE',
            defaultValue: true,
            description: 'Pousser l image Docker vers Docker Hub'
        )
    }

    environment {
        IMAGE_NAME = 'ckabanga/boutique-tva'
        IMAGE_TAG  = "1.0.${env.BUILD_NUMBER}"
    }

    stages {
        stage('Build') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            rm -rf build
                            mkdir -p build/classes build/test-results
                            javac -d build/classes src/*.java test/*.java
                            jar cfe build/boutique-tva.jar PrixServer -C build/classes .
                        '''
                    } else {
                        bat '''
                            if exist build rmdir /s /q build
                            mkdir build\\classes
                            mkdir build\\test-results
                            javac -d build/classes src/*.java test/*.java
                            jar cfe build/boutique-tva.jar PrixServer -C build/classes .
                        '''
                    }
                }
            }
        }

        stage('Tests') {
            parallel {
                stage('Tests Unitaires') {
                    steps {
                        script {
                            def rc = 0
                            if (isUnix()) {
                                rc = sh(returnStatus: true, script: 'java -cp build/classes PrixTest')
                            } else {
                                rc = bat(returnStatus: true, script: 'java -cp build/classes PrixTest')
                            }
                            if (rc != 0) { unstable('Tests unitaires en echec') }
                        }
                    }
                }
                stage('Tests HTTP') {
                    steps {
                        script {
                            def rc = 0
                            if (isUnix()) {
                                rc = sh(returnStatus: true, script: 'java -cp build/classes ServerTest')
                            } else {
                                rc = bat(returnStatus: true, script: 'java -cp build/classes ServerTest')
                            }
                            if (rc != 0) { unstable('Tests HTTP en echec') }
                        }
                    }
                }
            }
            post {
                always {
                    junit 'build/test-results/*.xml'
                }
            }
        }

        stage('Artefacts') {
            when {
                expression { currentBuild.currentResult == 'SUCCESS' }
            }
            steps {
                archiveArtifacts artifacts: 'build/boutique-tva.jar, build/test-results/*.xml', fingerprint: true
            }
        }

        stage('Docker Build') {
            when {
                expression { currentBuild.currentResult == 'SUCCESS' }
            }
            steps {
                script {
                    if (isUnix()) {
                        sh "docker build --build-arg APP_VERSION=${IMAGE_TAG} -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                    } else {
                        bat "docker build --build-arg APP_VERSION=${IMAGE_TAG} -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                    }
                }
            }
        }

        stage('Docker Push') {
            when {
                allOf {
                    expression { params.PUSH_IMAGE == true }
                    expression { currentBuild.currentResult == 'SUCCESS' }
                }
            }
            steps {
                retry(3) {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    script {
                        if (isUnix()) {
                            sh '''
                                echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                                docker push ${IMAGE_NAME}:${IMAGE_TAG}
                                docker logout
                            '''
                        } else {
                            bat '''
                                powershell -NoProfile -Command "$env:DOCKER_PASS | docker login -u $env:DOCKER_USER --password-stdin"
                                docker push %IMAGE_NAME%:%IMAGE_TAG%
                                docker logout
                            '''
                        }
                    }
                }
                }
            }
        }

        stage('Staging') {
            when {
                expression { currentBuild.currentResult == 'SUCCESS' && params.DEPLOY_ENV != 'none' }
            }
            steps {
                bat '''
                    docker rm -f boutique-staging 2>nul
                    docker run -d --name boutique-staging -p 8081:8080 %IMAGE_NAME%:%IMAGE_TAG%
                '''
                retry(5) {
                    sleep 3
                    script { smokeTest('8081') }
                }
            }
        }

        stage('Approbation') {
            when {
                expression { currentBuild.currentResult == 'SUCCESS' && params.DEPLOY_ENV == 'production' }
            }
            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    input message: "Deployer ${env.IMAGE_TAG} en production ?", ok: 'Deployer'
                }
            }
        }

        stage('Production') {
            when {
                expression { currentBuild.currentResult == 'SUCCESS' && params.DEPLOY_ENV == 'production' }
            }
            steps {
                bat '''
                    docker rm -f boutique-prod 2>nul
                    docker run -d --name boutique-prod -p 8082:8080 %IMAGE_NAME%:%IMAGE_TAG%
                '''
                retry(5) {
                    sleep 3
                    script { smokeTest('8082') }
                }
            }
        }
    }

    post {
        success {
            mail to: 'claude.kabanga@horizon-university.tn',
                 from: 'jenkins@boutique-tva.local',
                 subject: "Boutique TVA ${env.IMAGE_TAG} : SUCCES",
                 body: "Build ${env.BUILD_NUMBER} reussi. Image ${env.IMAGE_NAME}:${env.IMAGE_TAG}. ${env.BUILD_URL}"
        }
        failure {
            mail to: 'claude.kabanga@horizon-university.tn',
                 from: 'jenkins@boutique-tva.local',
                 subject: "Boutique TVA ${env.IMAGE_TAG} : ECHEC",
                 body: "Build ${env.BUILD_NUMBER} en echec. Voir ${env.BUILD_URL}console"
        }
        unstable {
            mail to: 'claude.kabanga@horizon-university.tn',
                 from: 'jenkins@boutique-tva.local',
                 subject: "Boutique TVA ${env.IMAGE_TAG} : INSTABLE (tests en echec)",
                 body: "Build ${env.BUILD_NUMBER} instable : aucune image construite. Voir ${env.BUILD_URL}"
        }
        always {
            cleanWs()
        }
    }
}
