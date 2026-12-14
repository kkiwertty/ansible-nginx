# Настройка сайта через Ansible

Плейбук рассчитан на отдельный учебный сервер Ubuntu с установленным и запущенным Nginx. Он заменяет весь /etc/nginx/nginx.conf и сохраняет резервную копию при изменении. Другие сайты из sites-enabled подключаться не будут.

В inventory.ini указаны параметры SSH для локальной виртуальной машины. В playbook.yml задаются название сайта (app_name), каталог (root_dir) и порт (nginx_port).

## Первый запуск

Выполнять из каталога nginx-site. Если sudo требует пароль, добавить -K к запуску с --check и к применению плейбука.

```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check
ansible-playbook -i inventory.ini playbook.yml --check --diff
ansible-playbook -i inventory.ini playbook.yml
ssh -N -L 18080:127.0.0.1:8080 -p 22001 agent@127.0.0.1
```

Открыть http://127.0.0.1:18080/ в браузере. На странице должно быть «Мой сайт» и порт 8080. Остановить туннель через Ctrl+C.

## Смена названия и порта

```bash
ansible-playbook -i inventory.ini playbook.yml -e '{"app_name":"Хекслет","nginx_port":8081}'
ssh -N -L 18080:127.0.0.1:8081 -p 22001 agent@127.0.0.1
```

Обновить http://127.0.0.1:18080/ и проверить заголовок «Хекслет» и порт 8081. Локальный порт остался прежним. Завершить туннель через Ctrl+C.

## Повторный запуск

```bash
ansible-playbook -i inventory.ini playbook.yml -e '{"app_name":"Хекслет","nginx_port":8081}'
```

Если файлы не менялись, каталог и оба шаблона получат статус ok. Задача перечитывания конфигурации выполняется каждый раз, поэтому ожидается changed=1.
