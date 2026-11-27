# Домашнее задание
## EIGRP

### Цель
Настроить EIGRP named-mode для IPv4 в офисе С.-Петербург.

### Описание / Пошаговая инструкция выполнения домашнего задания
- В офисе С.-Петербург настроить EIGRP.
- R32 получает только маршрут по умолчанию.
- R16–17 анонсируют только суммарные префиксы.
- Использовать EIGRP named-mode для настройки сети.

### Схема:

![alt text](image.png)

### Конфигурация EIGRP на **R18**

```
R18(config)#router eigrp NG
R18(config-router)#no shutdown
R18(config-router)#address-family ipv4 unicast autonomous-system 1
R18(config-router-af)#eigrp router-id 172.31.255.18
R18(config-router-af)#network 10.0.22.0 255.255.255.252
R18(config-router-af)#network 10.0.23.0 255.255.255.252
```
### Конфигурация EIGRP на **R17**
```
R17(config)#router eigrp NG
R17(config-router)#no shutdown
R17(config-router)#address-family ipv4 unicast autonomous-system 1
R17(config-router-af)#eigrp router-id 172.31.255.17
R17(config-router-af)#network 10.0.22.0 255.255.255.252
R17(config-router-af)#network 192.168.44.0 255.255.255.0
R17(config-router-af)#network 192.168.45.0 255.255.255.0

```
### Конфигурация EIGRP на **R16**
```
R16#
R16(config)#router eigrp NG
RR16(config-router)#no shutdown
R16(config-router)#address-family ipv4 unicast autonomous-system 1
R16(config-router-af)#eigrp router-id 172.31.255.16
R16(config-router-af)#network 10.0.23.0 255.255.255.252
R16(config-router-af)#network 10.0.32.0 255.255.255.252
R16(config-router-af)#network 192.168.44.0 255.255.255.0
R16(config-router-af)#network 192.168.45.0 255.255.255.0

```
### Конфигурация EIGRP на **R32**
```
R32(config)#router eigrp NG
R32(config-router)#no shutdown
R32(config-router)#address-family ipv4 unicast autonomous-system 1
R32(config-router-af)#eigrp router-id 172.31.255.32
R32(config-router-af)#network 10.0.32.0 255.255.255.252

```

## Конфигурация и проверка таблицы маршрутизации для анонсирования суммарных префиксов на **R16-17** 

### Проверка таблицы маршрутизации на **R18** до суммаризации

```
R18#sh ip route
      10.0.0.0/8 is variably subnetted, 9 subnets, 2 masks
C        10.0.22.0/30 is directly connected, Ethernet0/1
L        10.0.22.1/32 is directly connected, Ethernet0/1
C        10.0.23.0/30 is directly connected, Ethernet0/0
L        10.0.23.1/32 is directly connected, Ethernet0/0
D        10.0.32.0/30 [90/1536000] via 10.0.23.2, 00:00:43, Ethernet0/0
C        10.10.20.0/30 is directly connected, Ethernet0/2
L        10.10.20.2/32 is directly connected, Ethernet0/2
C        10.10.21.0/30 is directly connected, Ethernet0/3
L        10.10.21.2/32 is directly connected, Ethernet0/3
      172.31.0.0/32 is subnetted, 1 subnets
C        172.31.255.16 is directly connected, Loopback0
D     192.168.44.0/24 [90/1536000] via 10.0.23.2, 00:00:45, Ethernet0/0
                      [90/1536000] via 10.0.22.2, 00:00:45, Ethernet0/1
D     192.168.45.0/24 [90/1536000] via 10.0.23.2, 00:00:39, Ethernet0/0
                      [90/1536000] via 10.0.22.2, 00:00:39, Ethernet0/1

```
### Выполняю конфигурацию для суммаризацию сетей на **R18**

```
R18(config)#router eigrp NG
R18(config-router)#address-family ipv4 unicast autonomous-system 1
R18(config-router-af)#af-interface ethernet 0/1
R18(config-router-af-interface)#summary-address 192.168.44.0 255.255.254.0
R18(config-router-af)#af-interface ethernet 0/0
R18(config-router-af-interface)#summary-address 192.168.44.0 255.255.254.0
```

### Проверка таблицы маршрутизации на **R18** после суммаризации

```
R18#sh ip route
      10.0.0.0/8 is variably subnetted, 9 subnets, 2 masks
C        10.0.22.0/30 is directly connected, Ethernet0/1
L        10.0.22.1/32 is directly connected, Ethernet0/1
C        10.0.23.0/30 is directly connected, Ethernet0/0
L        10.0.23.1/32 is directly connected, Ethernet0/0
D        10.0.32.0/30 [90/1536000] via 10.0.23.2, 00:13:42, Ethernet0/0
C        10.10.20.0/30 is directly connected, Ethernet0/2
L        10.10.20.2/32 is directly connected, Ethernet0/2
C        10.10.21.0/30 is directly connected, Ethernet0/3
L        10.10.21.2/32 is directly connected, Ethernet0/3
      172.31.0.0/32 is subnetted, 1 subnets
C        172.31.255.16 is directly connected, Loopback0
D     192.168.44.0/23 is a summary, 00:02:29, Null0
D     192.168.44.0/24 [90/1536000] via 10.0.23.2, 00:13:44, Ethernet0/0
                      [90/1536000] via 10.0.22.2, 00:13:44, Ethernet0/1
D     192.168.45.0/24 [90/1536000] via 10.0.23.2, 00:13:38, Ethernet0/0
                      [90/1536000] via 10.0.22.2, 00:13:38, Ethernet0/1


```
## Конфгурация и проверка таблицы маршрутизации для получения маршрута по умаолчанию на **R32** 

### Проверка таблицы маршрутизации на **R32** до применения конфигурации дефолтного маршрута на **R16**

```
R32#sh ip route
      10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
D        10.0.22.0/30 [90/2048000] via 10.0.32.1, 00:01:21, Ethernet0/0
D        10.0.23.0/30 [90/1536000] via 10.0.32.1, 00:01:21, Ethernet0/0
C        10.0.32.0/30 is directly connected, Ethernet0/0
L        10.0.32.2/32 is directly connected, Ethernet0/0
      172.31.0.0/32 is subnetted, 1 subnets
C        172.31.255.32 is directly connected, Loopback0
D     192.168.44.0/23 [90/2560000] via 10.0.32.1, 00:01:21, Ethernet0/0
D     192.168.44.0/24 [90/1536000] via 10.0.32.1, 00:01:21, Ethernet0/0
D     192.168.45.0/24 [90/1536000] via 10.0.32.1, 00:01:21, Ethernet0/0
R32#


```
### Настройка редистрибьюции статического дефолта на **R16**
```
R16(config)#router eigrp NG
R16(config-router)#address-family ipv4 unicast autonomous-system 1
R16(config-router-af)#af-interface e0/3
R16(config-router-af-interface)#summary-address 0.0.0.0 0.0.0.0

R16(config)#ip route 0.0.0.0 0.0.0.0 10.0.32.2
```



### Проверка таблицы маршрутизации на **R32**

```
R32#sh ip route
D*    0.0.0.0/0 [90/1536000] via 10.0.32.1, 00:00:26, Ethernet0/0
      10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        10.0.32.0/30 is directly connected, Ethernet0/0
L        10.0.32.2/32 is directly connected, Ethernet0/0
      172.31.0.0/32 is subnetted, 1 subnets
C        172.31.255.32 is directly connected, Loopback0

```



