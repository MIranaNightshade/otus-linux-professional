# VLAN LACP 
## Цель:
Научиться настраивать VLAN и LACP. 

#### Задачи:
в internal сети testLAN: 
- testClient1 - 10.10.10.254
- testClient2 - 10.10.10.254
- testServer1- 10.10.10.1 
- testServer2- 10.10.10.1

Равести вланами:
- testClient1 <-> testServer1
- testClient2 <-> testServer2

Между centralRouter и inetRouter "пробросить" 2 линка (общая inernal сеть) и объединить их в бонд, проверить работу c отключением интерфейсов

#### Схема сети:

![net](https://github.com/MIranaNightshade/otus-linux-professional/blob/main/vlan-lacp/png/vlanlacp.png)
