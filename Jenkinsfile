pipeline {
    agent any

    parameters {
        string(name: 'STUDENT_NAME', defaultValue: 'Иванов Иван', description: 'ФИО студента для отображения')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'production'], description: 'Среда развертывания')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Запускать тесты')
    }

    environment {
        DOCKER_REGISTRY = 'docker.io'
        DOCKER_IMAGE = "yourdockerhub/student-app:${BUILD_NUMBER}"
        CONTAINER_NAME = "student-app-${params.ENVIRONMENT}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Клонирование репозитория...'
                git branch: 'main', 
                    credentialsId: 'github-credentials', 
                    url: 'https://github.com/yourusername/simple-python-app.git'
            }
        }

        stage('Tests') {
            when { expression { params.RUN_TESTS } }
            steps {
                echo 'Запуск Unit-тестов...'
                sh """
                python3 -m venv venv
                . venv/bin/activate
                pip install -r requirements.txt
                python -m unittest test_app.py -v
                """
            }
        }

        stage('Build & Push') {
            steps {
                echo 'Сборка и отправка Docker-образа...'
                script {
                    docker.build("${DOCKER_IMAGE}")
                    docker.withRegistry('', 'docker-hub-credentials') {
                        docker.image("${DOCKER_IMAGE}").push()
                        docker.image("${DOCKER_IMAGE}").push('latest')
                    }
                }
            }
        }

        stage('Deploy to Dev/Staging') {
            when { 
                expression { params.ENVIRONMENT == 'dev' || params.ENVIRONMENT == 'staging' } 
            }
            steps {
                script {
                    // Условие для выбора порта: dev - 8081, staging - 8082
                    def targetPort = (params.ENVIRONMENT == 'dev') ? '8081' : '8082'
                    sh "docker rm -f ${CONTAINER_NAME} || true"
                    sh """
                    docker run -d --name ${CONTAINER_NAME} \
                    -p ${targetPort}:5000 \
                    -e STUDENT_NAME='${params.STUDENT_NAME}' \
                    ${DOCKER_IMAGE}
                    """
                    echo "Приложение доступно по адресу: http://\$(hostname -I | awk '{print \$1}'):${targetPort}"
                }
            }
        }

        stage('Approve Production') {
            when { expression { params.ENVIRONMENT == 'production' } }
            input {
                message "Подтвердите развертывание в PRODUCTION?"
                ok "Да, развернуть"
                parameters {
                    string(name: 'PRODUCTION_VERSION', defaultValue: 'latest', description: 'Версия для релиза')
                }
            }
            steps {
                echo "Развертывание в PRODUCTION одобрено"
            }
        }

        stage('Deploy to Production') {
            when { expression { params.ENVIRONMENT == 'production' } }
            steps {
                script {
                    sh "docker rm -f ${CONTAINER_NAME} || true"
                    sh """
                    docker pull ${DOCKER_IMAGE}
                    docker run -d --name ${CONTAINER_NAME} -p 80:5000 \
                    -e STUDENT_NAME='${params.STUDENT_NAME}' \
                    ${DOCKER_IMAGE}
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Пайплайн успешно выполнен для ${params.ENVIRONMENT}"
            // Пример уведомления через email (требует настройки SMTP в Jenkins)
            // mail to: 'student@example.com', subject: "Успех: ${env.JOB_NAME}", body: "Сборка #${env.BUILD_NUMBER} прошла успешно."
        }
        failure {
            echo "Пайплайн завершился с ошибкой"
            emailext(
                to: 'admin@example.com',
                subject: "Сбой Pipeline: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
                body: "Ошибка в сборке. Логи доступны по адресу: ${env.BUILD_URL}",
                attachLog: true
            )
        }
        always {
            echo 'Очистка рабочего пространства...'
            cleanWs()
        }
    }
}
