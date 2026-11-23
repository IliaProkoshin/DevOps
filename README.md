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
# Клонировать репозиторий вместе с подмодулями
git clone --recurse-submodules https://github.com/IliaProkoshin/DevOps.git
cd DevOps

# Собрать образы и запустить контейнеры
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
# Отправить данные через API фронтенда
curl -X POST http://127.0.0.1:5000/api/data -H "Content-Type: application/json" -d "{\"text\": \"Привет из Docker\"}"

# Прочитать сохраненные данные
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

# docker + clone + запуск сервисов
ansible-playbook run_playbook.yml --ask-vault-pass --tags deploy

# Только запуск сервисов
ansible-playbook run_playbook.yml --ask-vault-pass --tags start

# Только остановка сервисов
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
# 1. SSH-ключ, которым Jenkins будет подключаться к ноде host01
mkdir -p jenkins/secrets
ssh-keygen -t ed25519 -N "" -f jenkins/secrets/id_ed25519 -C jenkins@lab4

# 2. На ноде (WSL Ubuntu-22.04, пользователь ansible) - разрешить доступ:
cat /mnt/d/DevOps_PROKOSHIN/Лабораторная\ работа\ 4/DevOps/jenkins/secrets/id_ed25519.pub \
  >> ~/.ssh/authorized_keys

# 3. Сборка образа и запуск контейнера (в корне репозитория)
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

1. **Подготовка окружения** - `ansible-playbook --tags install,clone`
   (п. 3.2.1 и 3.2.2 ЛР3: Docker/Compose на ноде, клонирование репозиториев);
2. **Запуск приложений** - `ansible-playbook --tags start`
   (п. 3.2.3 ЛР3: `docker compose up` на ноде).

SSH-ключ и пароль ansible-vault Jenkins берет из хранилища учетных данных
(заданы в `jenkins/jenkins.yaml`), поэтому пароль вводить не нужно.

### Проверка работоспособности

```bash
# Состояние контейнеров на ноде
wsl -d Ubuntu-22.04 --exec bash -c "cd /opt/devops && docker compose ps"

# Отправить и прочитать данные через API фронтенда
curl -X POST http://localhost:5000/api/data \
  -H "Content-Type: application/json" -d '{"text": "Jenkins lab 4"}'
curl http://localhost:5000/api/data
```

Страница приложения: <http://localhost:5000>

