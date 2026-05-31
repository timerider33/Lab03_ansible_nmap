# ansible-nmap

Ansible-проект для запуска `nmap` на удалённых хостах и проверки доступности портов у списка целевых доменов.

## Состав проекта

- `inventory.ini` - inventory с группой `hosts` и удалёнными узлами для запуска задач.
- `files/targets.txt` - список доменов для сканирования.
- `playbook-nmap-copy.yml` - устанавливает `nmap`, копирует список целей на удалённый хост и запускает сканирование через `nmap -iL`.
- `playbook-loop.yml` - устанавливает `nmap` и запускает отдельное сканирование для каждой цели из `files/targets.txt` через `loop`.
- `result-nmap_copy.txt` - пример результата запуска `playbook-nmap-copy.yml`.
- `result-loop.txt` - пример результата запуска `playbook-loop.yml`.

## Запуск

Запуск варианта с копированием файла целей:

```bash
ansible-playbook -i inventory.ini playbook-nmap-copy.yml
```

Запуск варианта с циклом по целям:

```bash
ansible-playbook -i inventory.ini playbook-loop.yml
```

## Что делает сканирование

Оба плейбука выполняются от пользователя `runner` с повышением прав через
`sudo`, устанавливают пакет `nmap` через `apt` и проверяют порт `80` у целей из
`files/targets.txt`. Результат выводится в stdout через модуль `debug`.
