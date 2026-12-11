pipeline {
    agent any
    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
    }
    environment {
        ANSIBLE_CONFIG = "${WORKSPACE}/ansible/ansible.cfg"
        ANSIBLE_ROLES_PATH = "${WORKSPACE}/ansible/roles"
    }
    stages {
        stage('Подготовка окружения') {
            steps {
                ansiblePlaybook(
                    installation: 'ansible',
                    playbook: '${WORKSPACE}/ansible/run_playbook.yml',
                    inventory: '${WORKSPACE}/ansible/hosts',
                    credentialsId: 'node-ssh-key',
                    vaultCredentialsId: 'ansible-vault-password',
                    tags: 'install,clone',
                    hostKeyChecking: false
                )
            }
        }
        stage('Запуск приложений') {
            steps {
                ansiblePlaybook(
                    installation: 'ansible',
                    playbook: '${WORKSPACE}/ansible/run_playbook.yml',
                    inventory: '${WORKSPACE}/ansible/hosts',
                    credentialsId: 'node-ssh-key',
                    vaultCredentialsId: 'ansible-vault-password',
                    tags: 'start',
                    hostKeyChecking: false
                )
            }
        }
    }
    post {
        success {
            echo 'Пайплайн выполнен: приложения развернуты и запущены на http://localhost:5000'
        }
        failure {
            echo 'Пайплайн завершился ошибкой (см. логи этапа)'
        }
    }
}
