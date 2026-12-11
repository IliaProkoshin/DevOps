FROM jenkins/jenkins:lts-jdk17

USER root

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        python3 \
        python3-pip \
        openssh-client \
        git \
    && rm -rf /var/lib/apt/lists/*

RUN pip3 install --break-system-packages ansible==9.2.0

RUN git config --system --add safe.directory '*'

USER jenkins

COPY --chown=jenkins:jenkins jenkins/plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt
