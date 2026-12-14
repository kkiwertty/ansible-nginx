# Nginx и Git на Ubuntu

В inventory.ini указан учебный сервер web1. Для подключения к другой машине нужно поменять адрес, порт и пользователя. Если sudo требует пароль, к каждой команде ansible-playbook добавляем `-K`.

## Nginx

```bash
ansible-playbook -i inventory.ini playbook.yml
ansible staging -i inventory.ini -m shell -a 'nginx -v && systemctl is-active nginx && systemctl is-enabled nginx'
ansible-playbook -i inventory.ini playbook.yml
```

При первом запуске Ansible установит Nginx, если его ещё нет. Проверка должна вывести версию, active и enabled. При повторном запуске в течение часа без изменений на сервере ожидается changed=0 и failed=0.

## Git

```bash
ansible-playbook -i inventory.ini install-git.yml
ansible staging -i inventory.ini -m command -a 'git --version'
ansible-playbook -i inventory.ini remove-git.yml
ansible staging -i inventory.ini -m shell -a 'git --version'
ansible staging -i inventory.ini -m command -a 'systemctl is-active nginx'
ansible-playbook -i inventory.ini remove-git.yml
```

После установки должна появиться версия Git. После удаления ожидается ошибка git: not found, при этом Nginx остаётся active. Повторное удаление должно дать changed=0.
