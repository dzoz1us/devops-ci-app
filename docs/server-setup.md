# Настройка сервера с помощью Ansible

## 1. Описание проекта

Проект автоматизирует настройку Ubuntu Server и развёртывание приложения `devops-ci-app` с помощью Ansible.

Управляющий узел — Ubuntu в WSL. Управляемый узел — Ubuntu Server в VirtualBox.

## 2. Архитектура

- Ansible — автоматизация конфигурации.
- Docker — запуск приложения в контейнере.
- Nginx — reverse proxy.
- SSH — удалённое управление сервером.
- UFW — настройка межсетевого экрана.
- GHCR — хранение Docker-образов.

## 3. Структура Ansible

- `ansible/roles/base` — установка системных пакетов и Docker.
- `ansible/roles/ssh` — пользователь, SSH и firewall.
- `ansible/roles/nginx` — настройка Nginx.
- `ansible/roles/app` — загрузка образа и запуск приложения.
- `ansible/site.yml` — основной playbook.
- `ansible/verify.yml` — проверка инфраструктуры.
- `ansible/inventory/prod.ini` — inventory управляемого сервера.

## 4. Установка зависимостей

```bash
ansible-galaxy collection install -r ansible/requirements.yml
```

## 5. Проверка соединения

```bash
ansible all -m ping
```

## 6. Развёртывание

Проверка синтаксиса:

```bash
ansible-playbook ansible/site.yml --syntax-check
```

Полное развёртывание:

```bash
ansible-playbook ansible/site.yml
```

## 7. Проверка идемпотентности

Повторный запуск:

```bash
ansible-playbook ansible/site.yml
```

Ожидаемый результат — `changed=0`.

## 8. Проверка инфраструктуры

```bash
ansible-playbook ansible/verify.yml
```

## 9. Проверка приложения

```bash
curl http://192.168.56.103/health
curl http://192.168.56.103/
```

Приложение доступно через Nginx на порту 80.

## 10. Проверка восстановления конфигурации

В ходе drift-теста контейнер приложения был удалён вручную. После повторного запуска `site.yml` Ansible обнаружил отсутствие контейнера и восстановил его.

## 11. Результаты

- Все четыре роли успешно выполнены.
- Повторный деплой завершился с `changed=0`.
- Drift-тест успешно пройден.
- Автоматическая проверка `verify.yml` завершилась без ошибок.
- Приложение возвращает HTTP 200 по маршрутам `/` и `/health`.
