# PXE
## Цель:
Отработать навыки установки и настройки DHCP, TFTP, PXE загрузчика и автоматической загрузки
### Задачи:
1. Настроить загрузку по сети дистрибутива Ubuntu 24
2. Настроить установку из HTTP-репозитория.
3. Настроить автоматическую установку c помощью файла user-data
___________________________________________________________________________________________________

**Настройка PXE сервер:**
1) Отключить ufw
2) Установить dnsmasq
3) Создать конфигурационный файл для pxe:
*Указываем интерфейс скоротого будет происходить загрузка и с которого будет работать DHCP сервер, указываем диапазон IP для выдачи DHCP сервером, включаем tftp и указываем каталог tftp сервера*

```
interface=eth1
bind-interfaces
dhcp-range=eth1,10.0.0.100,10.0.0.120
#Имя файла, с которого надо начинать загрузку для Legacy boot
dhcp-boot=pxelinux.0
#Имена файлов, для UEFI-загрузки (опционально)
dhcp-match=set:efi-x86_64,option:client-arch,7
dhcp-boot=tag:efi-x86_64,bootx64.efi
#Включаем TFTP-сервер
enable-tftp
#Каталог для TFTP-сервера
tftp-root=/srv/tftp/amd64
```
4) Скачиваем файлы для сетевой установки Ubuntu и распаковываем в директорию для tftp:

```
wget http://cdimage.ubuntu.com/ubuntu-server/noble/daily-live/current/noble-netboot-amd64.tar.gz
tar -xzvf noble-netboot-amd64.tar.gz -C /srv/tftp
```

5) Перезапускаем dnsmasq

**Настраиваем вебсервер apache2:**
*нужен для того чтобы отдавать файлы по http*

1) устанавливаем Web-сервер apache2
2) скачиваем iso-образ ubuntu 24.04 в созданный каталог /srv/images

```
cd /srv/images
wget http://cdimage.ubuntu.com/ubuntu-server/daily-live/current/noble-live-server-amd64.iso
```
3)  создаём файл /etc/apache2/sites-available/ks-server.conf и указываем в нем пути к каталогам для скачивания по сети:

```
<VirtualHost 10.0.0.20:80>
    DocumentRoot /srv

    <Directory /srv>
        Options Indexes MultiViews
        AllowOverride All
        Require all granted
    </Directory>

    <Directory /srv/ks>
        Options Indexes MultiViews
        AllowOverride All
        Require all granted
    </Directory>

    <Directory /srv/images>
        Options Indexes MultiViews
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

4) активируем конфигурацию ks-server в apache *sudo a2ensite ks-server.conf*
5) Редактируем /srv/tftp/amd64/pxelinux.cfg/default
*Здесь указываем что будет забираться по tftp, а что по http*
*Относительный путь к файлам iso-url=http://10.0.0.20/images/noble-live-server-amd64.iso и s=http://10.0.0.20/ks/, т.к выше мы указали   DocumentRoot /srv*
*/srv/ks для автоматической установки* 

```
DEFAULT install
LABEL install
KERNEL linux
INITRD initrd
APPEND root=/dev/ram0 ramdisk_size=6000000 ip=dhcp iso-url=http://10.0.0.20/images/noble-live-server-amd64.iso autoinstall ds=nocloud-net;s=http://10.0.0.20/ks/
```

6) Перезагружаем web-сервер apache *systemctl restart apache2*

7) Создаём файл /srv/ks/user-data для автоматической установки

```
#cloud-config
autoinstall:
  version: 1
  apt:
    disable_components: []
    geoip: true
    preserve_sources_list: false
    primary:
      - arches: [amd64, i386]
        uri: http://us.archive.ubuntu.com/ubuntu
      - arches: [default]
        uri: http://ports.ubuntu.com/ubuntu-ports
  drivers:
    install: false
  identity:
    hostname: linux
    password: $6$sJgo6Hg5zXBwkkI8$btrEoWAb5FxKhajagWR49XM4EAOfO/Dr5bMrLOkGe3KkMYdsh7T3MU5mYwY2TIMJpVKckAwnZFs2ltUJ1abOZ.
    realname: otus
    username: otus
  kernel:
    package: linux-generic
  keyboard:
    layout: us
    toggle: null
    variant: ''
  locale: en_US.UTF-8
  network:
    version: 2
    ethernets:
      enp0s3:
        dhcp4: true
      enp0s8:
        dhcp4: true
  ssh:
    allow-pw: true
    authorized-keys: []
    install-server: true
  updates: security
```

8) создаём файл с метаданными /srv/ks/meta-data (можно пустой)

9) перезапускаем службы dnsmasq и apache2







   

