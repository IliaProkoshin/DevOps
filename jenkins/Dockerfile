# Образ Jenkins для лабораторной работы 4.
# Основа - официальный образ Jenkins LTS; дополнительно установлены
# Ansible (для Ansible-плагина), Git (для чекаута репозитория)
# и SSH-клиент (для подключения к ноде host01).
FROM jenkins/jenkins:lts-jdk17

USER root

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        python3 \
        python3-pip \
        openssh-client \
        git \
    && rm -rf /var/lib/apt/lists/*

# Ansible 9.2.0 (ansible-core 2.16.3) - та же версия, что на контроллере
# в ЛР3; пакет включает коллекцию community.docker с модулем
# docker_compose_v2, необходимым роли deploy
RUN pip3 install --break-system-packages ansible==9.2.0

# Разрешаем git работать с репозиторием, смонтированным из хоста
RUN git config --system --add safe.directory '*'

USER jenkins

# Плагины Jenkins: Ansible, Pipeline, Git, Configuration as Code, Job DSL
COPY --chown=jenkins:jenkins jenkins/plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt
