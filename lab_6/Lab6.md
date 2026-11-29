# Домашнее задание
## BGP. Основы

### Цель
Настроить BGP между автономными системами и организовать доступность между офисами Москва и С.-Петербург.

### Описание / Пошаговая инструкция выполнения домашнего задания
В этой самостоятельной работе мы ожидаем, что вы самостоятельно:

- Настроите eBGP между офисом Москва и двумя провайдерами — Киторн и Ламас.
- Настроите eBGP между провайдерами Киторн и Ламас.
- Настроите eBGP между Ламас и Триада.
- Настроите eBGP между офисом С.-Петербург и провайдером Триада.
- Организуете IP доступность между пограничными роутерами офисов Москва и С.-Петербург.
- План работы и изменения зафиксированы в документации.

### Схема подключения офиса Москва
![alt text](image.png)


### Конфигурация eBGP офиса Москва между провайдерами Киторн и Ламас. И конфигурация между провайдерами Киторн-Ламас. Вывод секции BGP на роутерах R14, R15, R22, R21.


```
R14#sh run | section bgp
router bgp 1001
 bgp log-neighbor-changes
 neighbor 10.0.11.2 remote-as 101
 !
 address-family ipv4
  network 172.31.255.14 mask 255.255.255.255
  neighbor 10.0.11.2 activate
 exit-address-family
```

```
R15#sh run | section bgp
router bgp 1001
 bgp log-neighbor-changes
 neighbor 10.0.12.2 remote-as 301
 !
 address-family ipv4
  network 172.31.255.15 mask 255.255.255.255
  neighbor 10.0.12.2 activate
 exit-address-family
```

```
R22#sh run | section bgp
router bgp 101
 bgp log-neighbor-changes
 neighbor 10.0.11.1 remote-as 1001
 neighbor 10.0.13.1 remote-as 301
 !
 address-family ipv4
  network 172.31.255.22 mask 255.255.255.255
  neighbor 10.0.11.1 activate
  neighbor 10.0.13.1 activate
 exit-address-family
```

```
R21#sh run | section bgp
router bgp 301
 bgp log-neighbor-changes
 neighbor 10.0.12.1 remote-as 1001
 neighbor 10.0.13.2 remote-as 101
 neighbor 10.0.15.2 remote-as 520
 !
 address-family ipv4
  network 172.31.255.21 mask 255.255.255.255
  neighbor 10.0.12.1 activate
  neighbor 10.0.13.2 activate
  neighbor 10.0.15.2 activate
 exit-address-family
R21#

```
### Схема подключения офиса Санкт - Петербург

![alt text](image-1.png)

### Конфигурация eBGP офиса Санкт-Петербург между провайдером Триада. Вывод секции BGP на роутерах R18, R24, R26.

```
R18#sh run | section bgp
router bgp 2042
 bgp log-neighbor-changes
 neighbor 10.0.20.1 remote-as 520
 neighbor 10.0.21.1 remote-as 520
 !
 address-family ipv4
  network 172.31.255.18 mask 255.255.255.255
  neighbor 10.0.20.1 activate
  neighbor 10.0.21.1 activate
 exit-address-family
```
```
R24#sh run | section bgp
router bgp 520
 bgp log-neighbor-changes
 neighbor 10.0.15.1 remote-as 301
 neighbor 10.0.20.2 remote-as 2042
 !
 address-family ipv4
  network 172.31.255.24 mask 255.255.255.255
  neighbor 10.0.15.1 activate
  neighbor 10.0.20.2 activate
 exit-address-family

```
```
R26#sh run | section bgp
router bgp 520
 bgp log-neighbor-changes
 neighbor 10.0.21.2 remote-as 2042
 !
 address-family ipv4
  network 172.31.255.26 mask 255.255.255.255
  neighbor 10.0.21.2 activate
 exit-address-family

```

### Проверка доступности loopback роутера Санкт-Петербург **R18** с **R14** Москва.

```
R14#ping 172.31.255.18 source 172.31.255.14
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 172.31.255.18, timeout is 2 seconds:
Packet sent with a source address of 172.31.255.14
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 2/2/3 ms

R14#traceroute 172.31.255.18 s
R14#traceroute 172.31.255.18 source 172.31.255.14
Type escape sequence to abort.
Tracing the route to 172.31.255.18
VRF info: (vrf in name/id, vrf out name/id)
  1 10.0.11.2 3 msec 1 msec 1 msec
  2 10.0.13.1 1 msec 3 msec 1 msec
  3 10.0.15.2 1 msec 2 msec 2 msec
  4 10.0.20.2 3 msec 3 msec *
```


