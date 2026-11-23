// Лабораторная работа 4. Пайплайн CI/CD для развертывания микросервисов.
// Groovy-скрипт интегрирован с Ansible-плагином Jenkins (шаг ansiblePlaybook).
// Этапы повторяют функциональность Ansible-проекта из ЛР3:
//   1. Подготовка окружения - теги install, clone (п. 3.2.1 и 3.2.2);
//   2. Запуск приложений    - тег start (п. 3.2.3).
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        // Конфигурация и роли Ansible-проекта из репозитория DevOps
        ANSIBLE_CONFIG = "${WORKSPACE}/ansible/ansible.cfg"
        ANSIBLE_ROLES_PATH = "${WORKSPACE}/ansible/roles"
    }

    stages {
        stage('Подготовка окружения') {
            steps {
                // Установка Docker и Docker Compose на ноду и клонирование
                // репозиториев (frontend, backend, DevOps) - п. 3.2.1, 3.2.2 ЛР3
                ansiblePlaybook(
                    installation: 'ansible',
                    playbook: '${WORKSPACE}/ansible/run_playbook.yml',
                    inventory: '${WORKSPACE}/ansible/hosts',
                    credentialsId: 'node-ssh-key',
                    vaultCredentialsId: 'ansible-vault-password',
                    tags: 'install,clone',
                    hostKeyChecking: false,
                    unbufferedOutput: true
                )
            }
        }
        stage('Запуск приложений') {
            steps {
                // Запуск микросервисов через docker compose на ноде - п. 3.2.3 ЛР3
                ansiblePlaybook(
                    installation: 'ansible',
                    playbook: '${WORKSPACE}/ansible/run_playbook.yml',
                    inventory: '${WORKSPACE}/ansible/hosts',
                    credentialsId: 'node-ssh-key',
                    vaultCredentialsId: 'ansible-vault-password',
                    tags: 'start',
                    hostKeyChecking: false,
                    unbufferedOutput: true
                )
            }
        }
    }

    post {
        success {
            echo 'Пайплайн выполнен: приложения развернуты и запущены - http://localhost:5000'
        }
        failure {
            echo 'Пайплайн завершился ошибкой - см. лог этапа'
        }
    }
}
