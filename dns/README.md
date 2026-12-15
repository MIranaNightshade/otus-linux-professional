# Настройка dns-сервера на основе bind9
## Цель:
Создать домашнюю сетевую лабораторию. Изучить основы DNS, научиться работать с технологией Split-DNS в Linux-based системах

### Задачи:
1. **Создать стенд из 4 VM (ns01 ns02 client client2)**
2. **Создать зону dns.lab**
3. **В зоне dns.lab имена:**
   - web1 - смотрит на клиент1
   - web2  смотрит на клиент2
4.  **завести еще одну зону newdns.lab:**   
      - www - смотрит на обоих клиентов
6. **настроить split-dns:**
   - клиент1 - видит обе зоны, но в зоне dns.lab только web1
   - клиент2 - видит только dns.lab
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
#### Настроим master ( ns01 )

**1. Установим bind9**
**2. Зададим основные настройки для bind9:**

*Настроим интерфейс на котором слушает bind9
recursion yes - разрешить рекурсивные запросы
allow-query { any; } - разрешить отвечать всем на dns запросы
allow-transfer { any; } - разрешить всем скачивать зоны
forwarders - перенаправлять рекурсивные запросы (к чужим доменам) на указанные вышестоящие DNS-серверы (для лабораторной не используем)*

vim /etc/bind/named.conf.options

```
options {
        directory "/var/cache/bind";
        
                
        // network
        listen-on port 53 { 127.0.0.1; 192.168.50.10; };
         
        listen-on-v6 port 53 { ::1; };
        
         
        // server
        recursion yes;
        allow-query     { any; };
        allow-transfer { any; };


        // If there is a firewall between you and nameservers you want
        // to talk to, you may need to fix the firewall to allow multiple
        // ports to talk.  See http://www.kb.cert.org/vuls/id/800113

        // If your ISP provided one or more IP addresses for stable 
        // nameservers, you probably want to use them as forwarders.  
        // Uncomment the following block, and insert the addresses replacing 
        // the all-0's placeholder.

        // forwarders {
        //      0.0.0.0;
        // };

        //========================================================================
        // If BIND logs error messages about the root key being expired,
        // you will need to update your keys.  See https://www.isc.org/bind-keys
        //========================================================================
        dnssec-validation no;

        listen-on-v6 { any; };
};
```
**3. Заведем зоны dns.lab и newdns.lab и настроим split-dns согласно заданию**

*/etc/bind/client01-zone.key и /etc/bind/client02-zone.key tsig ключи для авторизации slave сервера при запросе информации о зонах*

vim /etc/bind/named.conf.local

```
//
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
//include "/etc/bind/zones.rfc1918";

include "/etc/bind/client01-zone.key";
include "/etc/bind/client02-zone.key";


acl "client01" {192.168.50.15/32; }; 
acl "client02" {192.168.50.16/32; }; 

view "client01" { 
    match-clients { key "client01-zone.key"; "client01"; };
    include "/etc/bind/named.conf.default-zones";
    zone "dns.lab" { 
        type master; 
//        allow-transfer { key "zonetransfer.key"; }; 
        file "/etc/bind/db.dns.lab.01"; 
    };
 
    zone "newdns.lab" { 
        type master; 
//        allow-transfer { key "zonetransfer.key"; }; 
        file "/etc/bind/db.newdns.lab"; 
    };  
};


view "client02" { 
    match-clients { key "client02-zone.key"; "client02"; }; 
    include "/etc/bind/named.conf.default-zones";
    zone "dns.lab" { 
        type master; 
//        allow-transfer { key "zonetransfer.key"; }; 
        file "/etc/bind/db.dns.lab.02"; 
   };
};
```
**4. Создадим описания зон (ns записи, а записи и т.д)**

2711201407 ; serial - ***при изменении зоны менять serial чтобы slave подхватил изменения!!!***
3600       ; refresh (1 hour) - TTL resolver/клиент хранит записи из зоны в течении часа
600        ; retry (10 minutes) - При недоступности master, slave пробует забрать данные зоны каждые 10 минут 
86400      ; expire (1 day) - При падении мастера slave хранит инфу о зоне еще 1 сутки 
600        ; minimum (10 minutes) negative caching TTL — TTL для отрицательных ответов (NXDOMAIN, NODATA). Время в течении которого resolver/клиент может кэшировать ответ "такой записи нет" — 600 секунд (10 минут).


vim /etc/bind/db.dns.lab.01

```
$TTL 3600
$ORIGIN dns.lab.
@               IN      SOA     ns01.dns.lab. root.dns.lab. (
                            2711201407 ; serial
                            3600       ; refresh (1 hour)
                            600        ; retry (10 minutes)
                            86400      ; expire (1 day)
                            600        ; minimum (10 minutes)
                        )

                IN      NS      ns01.dns.lab.
                IN      NS      ns02.dns.lab.

; DNS Servers
ns01            IN      A       192.168.50.10
ns02            IN      A       192.168.50.11

; Web

web1            IN      A       192.168.50.15
```
vim /etc/bind/db.dns.lab.01

```
$TTL 3600
$ORIGIN dns.lab.
@               IN      SOA     ns01.dns.lab. root.dns.lab. (
                            2711201407 ; serial
                            3600       ; refresh (1 hour)
                            600        ; retry (10 minutes)
                            86400      ; expire (1 day)
                            600        ; minimum (10 minutes)
                        )

                IN      NS      ns01.dns.lab.
                IN      NS      ns02.dns.lab.

; DNS Servers
ns01            IN      A       192.168.50.10
ns02            IN      A       192.168.50.11

; Web

web1            IN      A       192.168.50.15
web2            IN      A       192.168.50.16
```

vim /etc/bind/db.newdns.lab

```
$TTL 3600
$ORIGIN newdns.lab.
@               IN      SOA     ns01.dns.lab. root.dns.lab. (
                            2711201407 ; serial
                            3600       ; refresh (1 hour)
                            600        ; retry (10 minutes)
                            86400      ; expire (1 day)
                            600        ; minimum (10 minutes)
                        )

                IN      NS      ns01.dns.lab.
                IN      NS      ns02.dns.lab.

; DNS Servers
ns01            IN      A       192.168.50.10
ns02            IN      A       192.168.50.11

; www

www             IN      A       192.168.50.15
www             IN      A       192.168.50.16
```

#### Настроим slave ( ns02 )

**1. Установим bind9**
**2. Зададим основные настройки для bind9:**

vim /etc/bind/named.conf.options

```
options {
        directory "/var/cache/bind";
        
                
        // network
                listen-on port 53 { 127.0.0.1; 192.168.50.11; };
                 
        listen-on-v6 port 53 { ::1; };
        
         
        // server
        recursion yes;
        allow-query     { any; };
        allow-transfer { any; };


        // If there is a firewall between you and nameservers you want
        // to talk to, you may need to fix the firewall to allow multiple
        // ports to talk.  See http://www.kb.cert.org/vuls/id/800113

        // If your ISP provided one or more IP addresses for stable 
        // nameservers, you probably want to use them as forwarders.  
        // Uncomment the following block, and insert the addresses replacing 
        // the all-0's placeholder.

        // forwarders {
        //      0.0.0.0;
        // };

        //========================================================================
        // If BIND logs error messages about the root key being expired,
        // you will need to update your keys.  See https://www.isc.org/bind-keys
        //========================================================================
        dnssec-validation no;

        listen-on-v6 { any; };
};
```
**3. Укажем брать информацию о  dns.lab и newdns.lab с master сервера**

vim /etc/bind/named.conf.local

```
//
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
//include "/etc/bind/zones.rfc1918";

include "/etc/bind/client01-zone.key";
include "/etc/bind/client02-zone.key";

acl "client01" {192.168.50.15/32; }; 
acl "client02" {192.168.50.16/32; }; 

view "client01" {
    match-clients { "client01"; };

    
    zone "dns.lab" {
        type slave;
        file "/var/lib/bind/db.dns.lab01.slave";
        masters { 192.168.50.10 key "client01-zone.key"; }; 

        transfer-source 192.168.50.11; 
    };

    zone "newdns.lab" { 
        type slave; 
        file "/var/lib/bind/db.newdns.lab.slave";
        masters { 192.168.50.10 key "client01-zone.key"; }; 
        transfer-source 192.168.50.11; 
    };  
};



view "client02" {
    match-clients { "client02"; };    
    zone "dns.lab" {
        type slave;
        file "/var/lib/bind/db.dns.lab02.slave";
        masters { 192.168.50.10 key "client02-zone.key"; };
        transfer-source 192.168.50.11; 
    };
};
```

