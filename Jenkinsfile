pipeline {
    agent any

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
                            if (isUnix()) {
                                sh 'java -cp build/classes PrixTest'
                            } else {
                                bat 'java -cp build/classes PrixTest'
                            }
                        }
                    }
                }
                stage('Tests HTTP') {
                    steps {
                        script {
                            if (isUnix()) {
                                sh 'java -cp build/classes ServerTest'
                            } else {
                                bat 'java -cp build/classes ServerTest'
                            }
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
                archiveArtifacts artifacts: 'build/boutique-tva.jar', fingerprint: true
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
}