# Домашнее задание
## iBGP

### Цель
Настроить iBGP в офисе Москва и в сети провайдера Триада для обеспечения полной IP-связности всех сетей.

### Описание / Пошаговая инструкция выполнения домашнего задания
В этой самостоятельной работе мы ожидаем, что вы самостоятельно:

- Настроите iBGP в офисе Москва между маршрутизаторами R14 и R15.
- Настроите iBGP в провайдере Триада с использованием RR.
- Настроите офис Москва так, чтобы приоритетным провайдером стал Ламас.
- Настроите офис С.-Петербург так, чтобы трафик до любого офиса распределялся по двум линкам одновременно.
- Все сети в лабораторной работе должны иметь IP-связность.
- План работы и изменения зафиксированы в документации.

### Конфигурация iBGP в офисе Москва
```
R14(config)#router bgp 1001
R14(config-router)#bgp router-id 172.31.255.14
R14(config-router)#neighbor 10.0.8.2 remote-as 1001
R14(config-router)#neighbor 10.0.8.2 next-hop-self
```

```
R15(config)#router bgp 1001
R15(config-router)#bgp router-id 172.31.255.15
R15(config-router)#neighbor 10.0.8.1 remote-as 1001
R15(config-router)#neighbor 10.0.8.1 next-hop-self
```

## Конфигурация чтобы приоритеным провайдером стал Ламас для исходящего траффика и входящего. 

### Проверка лучшего маршрута на **R14**
### Траффик идет в сторону Киторн **R22**
```
R14>en
R14#sh ip bgp 172.31.255.21
BGP routing table entry for 172.31.255.21/32, version 5
Paths: (2 available, best #1, table default)
  Advertised to update-groups:
     1
  Refresh Epoch 1
  101 301
    10.0.11.2 from 10.0.11.2 (172.31.255.22)
      Origin IGP, localpref 100, valid, external, best
      rx pathid: 0, tx pathid: 0x0
  Refresh Epoch 1
  301
    10.0.12.2 (inaccessible) from 10.0.8.2 (172.31.255.15)
      Origin IGP, metric 0, localpref 100, valid, internal
      rx pathid: 0, tx pathid: 0
R14#
```
### Проверка лучшего маршрута на **R15**
### Траффик идет в сторону Ламас **R21**
```
R15#sh ip bgp 172.31.255.21
BGP routing table entry for 172.31.255.21/32, version 4
Paths: (2 available, best #2, table default)
  Advertised to update-groups:
     1
  Refresh Epoch 1
  101 301
    10.0.11.2 (inaccessible) from 10.0.8.1 (172.31.255.14)
      Origin IGP, metric 0, localpref 100, valid, internal
      rx pathid: 0, tx pathid: 0
  Refresh Epoch 1
  301
    10.0.12.2 from 10.0.12.2 (172.31.255.21)
      Origin IGP, metric 0, localpref 100, valid, external, best
      rx pathid: 0, tx pathid: 0x0
R15#
```

### Делаю приоритеным путь с **R14** до **R21** увеличиваю local preference
```
R15(config)# route-map FROM-LAMAS permit 10
R15(config-route-map)#set local-preference 200

R15(config)#router bgp 1001
R15(config-router)#neighbor 10.0.12.2 route-map FROM-LAMAS in
```

### Проверка изменений исходящего траффика на **R14** , теперь лучший маршрут идет через **R15**

```
R14#sh ip bgp 172.31.255.21
BGP routing table entry for 172.31.255.21/32, version 4
Paths: (2 available, best #1, table default)
  Advertised to update-groups:
     8
  Refresh Epoch 1
  301
    10.0.8.2 from 10.0.8.2 (172.31.255.15)
      Origin IGP, metric 0, localpref 200, valid, internal, best
      rx pathid: 0, tx pathid: 0x0
  Refresh Epoch 2
  101 301
    10.0.11.2 from 10.0.11.2 (172.31.255.22)
      Origin IGP, localpref 100, valid, external
      rx pathid: 0, tx pathid: 0
```

```
R14#sh ip bgp

     Network          Next Hop            Metric LocPrf Weight Path
 *>  172.31.255.14/32 0.0.0.0                  0         32768 i
 r>i 172.31.255.15/32 10.0.8.2                 0    100      0 i
 *>i 172.31.255.21/32 10.0.8.2                 0    200      0 301 i
 *                    10.0.11.2                              0 101 301 i
 *>i 172.31.255.22/32 10.0.8.2                 0    200      0 301 101 i
 *                    10.0.11.2                0             0 101 i
 *>i 172.31.255.24/32 10.0.8.2                 0    200      0 301 520 i
 *                    10.0.11.2                              0 101 301 520 i
R14#

```

## Перенаправление входящего траффика через Ламас 

### Проверка исходящего траффика на **R22**, лучший маршрут через **R14**
```
R22#sh ip bgp 172.31.255.14
BGP routing table entry for 172.31.255.14/32, version 27
Paths: (2 available, best #2, table default)
  Advertised to update-groups:
     3
  Refresh Epoch 1
  301 1001
    10.0.13.1 from 10.0.13.1 (172.31.255.21)
      Origin IGP, localpref 100, valid, external
      rx pathid: 0, tx pathid: 0
  Refresh Epoch 1
  1001
    10.0.11.1 from 10.0.11.1 (172.31.255.14)
      Origin IGP, metric 0, localpref 100, valid, external, best
      rx pathid: 0, tx pathid: 0x0
```
### Увеличил AS-Path в сторону Киторна на **R14**

```
R14(config)#route-map TO-KITORN permit 10
R14(config-route-map)#set as-path prepend 1001 1001 1001
R14(config-router)#neighbor 10.0.11.2 route-map TO-KITORN out
```
#### Проверка входящего траффика из Киторна до Москвы после добавления AS-path, лучший маршурт идет через Ламас

```
R22#sh ip bgp 172.31.255.14
BGP routing table entry for 172.31.255.14/32, version 32
Paths: (2 available, best #1, table default)
  Advertised to update-groups:
     3
  Refresh Epoch 1
  301 1001
    10.0.13.1 from 10.0.13.1 (172.31.255.21)
      Origin IGP, localpref 100, valid, external, best
      rx pathid: 0, tx pathid: 0x0
  Refresh Epoch 1
  1001 1001 1001 1001
    10.0.11.1 from 10.0.11.1 (172.31.255.14)
      Origin IGP, metric 0, localpref 100, valid, external
      rx pathid: 0, tx pathid: 0

```
### Конфигурация iBGP и Route reflector в офисе Триада на **R24**, **R26**, **R23**, **R25** 

```
R24(config)#router bgp 520

R24(config-router)#bgp router-id 172.31.255.24
R24(config-router)#neighbor 172.31.255.26 remote-as 520
R24(config-router)#neighbor 172.31.255.26 update-source loopback 0
R24(config-router)#neighbor 172.31.255.26 route-reflector-client

R24(config-router)#neighbor 172.31.255.25 remote-as 520
R24(config-router)#neighbor 172.31.255.25 update-source loopback 0
R24(config-router)#neighbor 172.31.255.25 route-reflector-client

R24(config-router)#neighbor 172.31.255.22 remote-as 520
R24(config-router)#neighbor 172.31.255.23 remote-as 520
R24(config-router)#neighbor 172.31.255.23 update-source loopback 0
R24(config-router)#neighbor 172.31.255.23 route-reflector-client

```
```
R26(config)#router bgp 520
R26(config-router)#bgp router-id 172.31.255.26
R26(config-router)#neighbor 172.31.255.24 remote-as 520
R26(config-router)#neighbor 172.31.255.24 update-source loopback 0
R26(config-router)#neighbor 172.31.255.24 activate
```
```
R23(config)#router bgp 520
R23(config-router)#bgp router-id 172.31.255.23
R23(config-router)#neighbor 172.31.255.24 remote-as 520
R23(config-router)#neighbor 172.31.255.24 update-source loopback 0
R23(config-router)#neighbor 172.31.255.24 activate
```
```
R25(config)#router bgp 520
R25(config-router)#bgp router-id 172.31.255.25
R25(config-router)#neighbor 172.31.255.24 remote-as 520
R25(config-router)#neighbor 172.31.255.24 update-source loopback 0
R25(config-router)#neighbor 172.31.255.24 activate

```
### Проверка установления соседства

```
R24#sh ip bgp summary
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State                                                                                                                                                             /PfxRcd
10.0.15.1       4          301     369     365       38    0    0 05:26:53                                                                                                                                                                     4
10.0.20.2       4         2042     149     151       38    0    0 01:59:48                                                                                                                                                                     1
172.31.255.23   4          520       9      16       38    0    0 00:04:52                                                                                                                                                                     0
172.31.255.25   4          520       6      13       38    0    0 00:02:38                                                                                                                                                                     0
172.31.255.26   4          520      44      49       38    0    0 00:35:40                                                                                                                                                                     2
R24#
```
## Конфигурация балансировки траффика в офисе Санкт - Петербург

### Проверяю какой лучший маршурт сейчас с **R18** 

```
R18#sh ip bgp
     Network          Next Hop            Metric LocPrf Weight Path
 *>  172.31.255.14/32 10.0.20.1                              0 520 301 1001 i
 *>  172.31.255.15/32 10.0.20.1                              0 520 301 1001 i
 *>  172.31.255.18/32 0.0.0.0                  0         32768 i
 *>  172.31.255.21/32 10.0.20.1                              0 520 301 i
 *>  172.31.255.22/32 10.0.20.1                              0 520 301 101 i
 *>  172.31.255.24/32 10.0.20.1                0             0 520 i
 *>  172.31.255.26/32 10.0.21.1                0             0 520 i
```
### Включаю балансировку на **R18**
```
R18(config)#router bgp 2042
R18(config-router)# maximum-paths 2
```
R18(config)#router bgp 2042
R18(config-router)# maximum-paths 2


### В таблице маршрутизации должно быть два next hop до **R24** и **R26**
```
R18#sh ip bgp
     Network          Next Hop            Metric LocPrf Weight Path
 *>  172.31.255.14/32 10.0.20.1                              0 520 301 1001 i
 *>  172.31.255.15/32 10.0.20.1                              0 520 301 1001 i
 *>  172.31.255.18/32 0.0.0.0                  0         32768 i
 *>  172.31.255.21/32 10.0.20.1                              0 520 301 i
 *>  172.31.255.22/32 10.0.20.1                              0 520 301 101 i
 *m  172.31.255.24/32 10.0.21.1                              0 520 i
 *>                   10.0.20.1                0             0 520 i
 *m  172.31.255.26/32 10.0.20.1                              0 520 i
 *>                   10.0.21.1                0             0 520 i
```


