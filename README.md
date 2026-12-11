# DevOps

Репозиторий оркестрации микросервисов frontend и backend версий 2.0
Остановка и запуск через Docker Compose описаны в ЛР2
развертывание на удаленной ноде через Ansible в ЛР3
CI/CD-пайплайн на Jenkins - в ЛР4

## Состав

```
DevOps/
├── docker-compose.yml   # описание сборки и запуска микросервисов
├── backend/             # git-подмодуль → IliaProkoshin/backend (v2.0)
└── frontend/            # git-подмодуль → IliaProkoshin/frontend (v2.0)
```

Микросервисы подключены как git-подмодули, Dockerfile лежит в каждом из
репозиториев микросервисов. Compose собирает образы из этих Dockerfile

## Требования

Docker Desktop (Docker Engine + Docker Compose v2)

## Запуск

```bash
git clone --recurse-submodules https://github.com/IliaProkoshin/DevOps.git
cd DevOps
docker compose up --build -d
```

После запуска приложение доступно в браузере: <http://127.0.0.1:5000>

Остановка:

```bash
docker compose down
```

Остановка с удалением тома с данными:

```bash
docker compose down -v
```

## Проверка взаимодействия

```bash
curl -X POST http://127.0.0.1:5000/api/data -H "Content-Type: application/json" -d "{\"text\": \"Привет из Docker\"}"

curl http://127.0.0.1:5000/api/data
```

## ЛР3 Ansible

В каталоге `ansible/` находится Ansible-проект, который устанавливает Docker
и Docker Compose на удаленную ноду, клонирует туда  репозиторий вместе
с микросервисами (подмодули frontend и backend), запускает/останавливает
сервисы через Docker Compose

### Стенд

Контроллер ansible WSL2 Ubuntu-24.04, удаленная нода WSL2 Ubuntu-22.04,
связь по ssh (пользователь ansible, ключ авторизации)

```bash
wsl -d Ubuntu-22.04 --exec sleep infinity
```

### Запуск

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml

ansible-playbook run_playbook.yml --ask-vault-pass --tags deploy

ansible-playbook run_playbook.yml --ask-vault-pass --tags start

ansible-playbook run_playbook.yml --ask-vault-pass --tags stop
```

Теги `install`, `clone`, `start`, `stop`, `deploy`

Пароль для расшифровки vault-файлов `devops123`

## ЛР4 Jenkins (CI/CD)

Развертывание и запуск микросервисов выполняется Jenkins-джобой:
groovy-скрипт пайплайна лежит в корне репозитория (`Jenkinsfile`),
инфраструктура Jenkins - в каталоге `jenkins/`.

### Состав

```
DevOps/
├── Jenkinsfile              # groovy-скрипт пайплайна (2 этапа, Ansible-плагин)
├── ansible/                 # Ansible-проект из ЛР3 (роли docker и deploy)
└── jenkins/
    ├── Dockerfile           # образ Jenkins LTS + ansible + git + ssh
    ├── plugins.txt          # плагины Jenkins (ansible, git, pipeline, casc)
    ├── docker-compose.yml   # запуск контейнера Jenkins
    ├── jenkins.yaml         # конфигурация Jenkins как код (CASC)
    └── secrets/             # SSH-ключ Jenkins (в .gitignore, не публикуется)
```

### Развертывание Jenkins

```bash
mkdir -p jenkins/secrets
ssh-keygen -t ed25519 -N "" -f jenkins/secrets/id_ed25519 -C jenkins@lab4

cat /mnt/d/DevOps_PROKOSHIN/Лабораторная\ работа\ 4/DevOps/jenkins/secrets/id_ed25519.pub \
  >> ~/.ssh/authorized_keys

docker compose -f jenkins/docker-compose.yml up -d --build
```

Веб-интерфейс: <http://localhost:8080>, вход `admin` / `admin123`
(учетная запись и все настройки заданы в `jenkins/jenkins.yaml`).

### Запуск пайплайна

Джоба `deploy-microservices` создается автоматически при старте Jenkins
и читает `Jenkinsfile` из репозитория (Pipeline script from SCM).
Запуск - кнопкой **Build Now** в веб-интерфейсе или командой:

```bash
curl -u admin:admin123 -X POST \
  http://localhost:8080/job/deploy-microservices/build
```

Этапы пайплайна:

1. **Подготовка окружения** - `ansible-playbook --tags install,clone`;
2. **Запуск приложений** - `ansible-playbook --tags start`.

### Проверка работоспособности

```bash
wsl -d Ubuntu-22.04 --exec bash -c "cd /opt/devops && docker compose ps"

curl -X POST http://localhost:5000/api/data \
  -H "Content-Type: application/json" -d '{"text": "Jenkins lab 4"}'
curl http://localhost:5000/api/data
```
Страница приложения <http://localhost:5000>
