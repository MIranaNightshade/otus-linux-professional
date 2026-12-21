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

1. Установим модуль DL1: yum install -y @idm:DL1 *В последних версиях red hat like дистрибутивов этот модуль ставить не нужно
2. Установим FreeIPA-сервер: yum install -y ipa-server
3. Запустим скрипт установки: ipa-server-install

*Полученная конфигурация:*

*Hostname:       ipa.otus.lan*
*IP address(es): 192.168.57.10*
*Domain name:    otus.lan*
*Realm name:     OTUS.LAN*

web интерфейс будет доступен по адресу https://ipa.otus.lan

![web](https://github.com/MIranaNightshade/otus-linux-professional/blob/main/LDAP/png/freeipa.png)

**Настройка клиента**

устанавливаем клиентскую часть:

yum install freeipa-client


Добавим хост к серверу:

echo -e "yes\nyes" | ipa-client-install --mkhomedir --domain=OTUS.LAN --server=ipa.otus.lan --no-ntp -p admin -w otusadmin

!!! На клиенте и сервере обязательно настроить NTP для стабильнойработы
