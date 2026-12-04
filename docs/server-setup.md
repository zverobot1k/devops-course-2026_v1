# Настройка сервера

## 10. Ansible

Проект Ansible находится в `ansible/`. Управляющий узел — Mac разработчика с установленными Ansible и коллекциями из `ansible/requirements.yml`. Управляемый узел — VM `192.168.128.2` под Ubuntu 26.10, архитектура ARM64 (`aarch64`).

Инвентарь `ansible/inventory/bootstrap.ini` используется для первичного запуска, а `ansible/inventory/prod.ini` — для повторных запусков. В этой VM в обоих inventory указан пользователь `devops`; подключение выполняется ключом `~/.ssh/devops_vm`. В `prod.ini` задан путь к ключу, в `bootstrap.ini` его можно передать параметром `--private-key`. Парольный SSH-вход на VM отключён.

Роли отвечают за следующие настройки:

- `base` проверяет платформу VM, устанавливает базовые пакеты и Docker Engine из официального репозитория.
- `ssh` настраивает пользователя `devops`, его публичный ключ, sudo без пароля и UFW; парольная SSH-аутентификация отключается после установки ключа.
- `nginx` настраивает reverse proxy с порта 80 на приложение и проверяет конфигурацию Nginx перед reload.
- `app` загружает и запускает контейнер приложения, затем проверяет `/health`.

Используется образ `ghcr.io/zverobot1k/devops-ci-app` с тегом полного SHA `f74fafa1b2b5d715fda7a9ce3859c666d000232b`. Контейнерный порт — `5000`; host port `5000` привязан только к `127.0.0.1`, а внешний трафик проходит через Nginx на порту `80`. Health endpoint: `/health`.

Команды выполняются на управляющем узле из каталога `ansible/`:

```bash
# Первичный запуск через bootstrap inventory
ansible-playbook -i inventory/bootstrap.ini site.yml --private-key ~/.ssh/devops_vm

# Повторный запуск через production inventory
ansible-playbook -i inventory/prod.ini site.yml

# Read-only аудит production-конфигурации
ansible-playbook -i inventory/prod.ini verify.yml
```

Аудит проверяет эффективную конфигурацию SSH, состояние контейнера и прямой health endpoint. При успешной проверке ожидается `changed=0`; `sshd -T` помечен `changed_when: false`, так как команда только читает конфигурацию и не изменяет систему.
