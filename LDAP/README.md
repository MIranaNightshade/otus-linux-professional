# LDAP
## Цель 
Научиться настраивать LDAP-сервер и подключать к нему LDAP-клиентов
### Задачи
1. Установить FreeIPA
2. Написать Ansible-playbook для конфигурации клиента

___________________________________________________________________________________________________________________________________________________
Для настройки FreeIPA нам нужно, чтобы DNS-сервер хранил запись о LDAP-сервере. В рамках лабораторной работы просто добавим запись в файл /etc/hosts
vi /etc/hosts

```
127.0.0.1   localhost localhost.localdomain 
127.0.1.1 ipa.otus.lan ipa
192.168.57.10 ipa.otus.lan ipa
```


**Установим FreeIPA сервер:** 

1. Установим модуль DL1: yum install -y @idm:DL1
2. Установим FreeIPA-сервер: yum install -y ipa-server
3. Запустим скрипт установки: ipa-server-install

*Полученная конфигурация:*

*Hostname:       ipa.otus.lan*
*IP address(es): 192.168.57.10*
*Domain name:    otus.lan*
*Realm name:     OTUS.LAN*

