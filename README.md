# VPN Server

Ansible-роль для развёртывания VPN-сервера с 3x-ui.

## Требования

- Ubuntu 22/24 или Debian 12/13
- Доступ по SSH с правами sudo/root

## Быстрый старт

1. Скопировать примеры:

```bash
cp inventory/hosts.ini.example inventory/hosts.ini
cp vault/secrets.yml.example vault/secrets.yml
```

2. Заполнить `inventory/hosts.ini` — адрес сервера и пользователь

3. Заполнить `vault/secrets.yml` — публичные SSH-ключи

4. Зашифровать секреты:

```bash
ansible-vault encrypt vault/secrets.yml
```

5. Запустить:

```bash
# Если входите под root:
ansible-playbook playbooks/vpn-server.yml --ask-pass --ask-vault-pass

# Если входите под пользователем с sudo:
ansible-playbook playbooks/vpn-server.yml --ask-pass --ask-become-pass --ask-vault-pass
```

## Что делает роль

- Обновляет систему
- Устанавливает 3x-ui
- Настраивает SSH на нестандартный порт с доступом только по ключам
- Настраивает iptables с автоматическим откатом при потере доступа
- Отключает IPv6 (опционально)
- Сохраняет учётные данные 3x-ui в `./secrets/<hostname>/3x-ui.env`

## Переменные

Основные переменные в `roles/vpn_server/defaults/main.yml`:

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `vpn_server_ssh_port` | 2222 | SSH-порт |
| `vpn_server_firewall_allow_http` | true | Разрешить HTTP (80) |
| `vpn_server_firewall_allow_https` | true | Разрешить HTTPS (443) |
| `vpn_server_firewall_rollback_seconds` | 180 | Таймер отката файрвола |

Учётные данные задаются в `vault/secrets.yml`:

```yaml
vpn_ssh_authorized_keys:
  - "ssh-ed25519 AAAA... admin@workstation"
```
