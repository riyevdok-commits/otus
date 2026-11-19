# Домашнее задание
## IS-IS

### Цель
Настроить протокол IS-IS для IPv4 в ISP Триада.

### Описание / Пошаговая инструкция выполнения домашнего задания
- Настройте IS-IS в ISP Триада.
- R23 и R25 находятся в зоне 2222.
- R24 находится в зоне 24.
- R26 находится в зоне 26.

### Схема:
![alt text](image.png)

### Конфигурация на **R23**

```
R23(config)#router isis TRIADA
R23(config-router)#net 49.2222.0000.0000.0023.00
R23(config-router)#is-type level-1-2
R23(config-router)#passive-interface loopback 0
R23(config-router)#no passive-interface e0/1
R23(config-router)#no passive-interface e0/2

R23(config)#interface ethernet 0/1
R23(config-if)#ip router isis TRIADA
R23(config-if)#isis network point-to-point
R23(config-if)#description LINK TO R25

R23(config)#interface ethernet 0/2
R23(config-if)#ip router isis TRIADA
R23(config-if)#isis network point-to-point
R23(config-if)#isis circuit-type level-2-only
R23(config-if)#description LINK TO R24

R23(config)#interface loopback 0
R23(config-if)#ip router isis TRIADA

```

### Конфигурация на **R25**

```
R25(config)#router isis TRIADA
R25(config-router)#net 49.2222.0000.0000.0025.00
R25(config-router)#is-type level-1-2
R25(config-router)#passive-interface loopback 0
R25(config-router)#no passive-interface e0/0
R25(config-router)#no passive-interface e0/2

R25(config)#interface e0/0
R25(config-if)#ip router isis TRIADA
R25(config-if)#isis network point-to-point

R25(config-if)#interface e0/2
R25(config-if)#ip router isis TRIADA
R25(config-if)#isis network point-to-point
R25(config-if)#isis circuit-type level-2-only
R25(config-if)#description LINK TO R26

R25(config)#int loopback 0
R25(config-if)#ip router isis TRIADA
```

### Конфигурация на **R24**

```
R24(config)#router isis TRIADA
R24(config-router)#net 49.0024.0000.0000.0024.00
R24(config-router)#is-type level-2
R24(config-router)#passive-interface loopback 0
R24(config-router)#no passive-interface e0/2
R24(config-router)#no passive-interface e0/1

R24(config-if)#interface e0/1
R24(config-if)#ip router isis TRIADA
R24(config-if)#isis network point-to-point
R24(config-if)#description LINK TO R26

R24(config-if)#interface e0/2
R24(config-if)#ip router isis TRIADA
R24(config-if)#isis network point-to-point
R24(config-if)#description LINK TO R23

R24(config)#int loopback 0
R24(config-if)#ip router isis TRIADA

R24(config)#int loopback 0
R24(config-if)#ip router isis TRIADA
```

### Конфигурация на **R26**

```
R26(config)#router isis TRIADA
R26(config-router)#net 49.0026.0000.0000.0026.00
R26(config-router)#is-type level-2
R26(config-router)#passive-interface loopback 0
R26(config-router)#no passive-interface e0/2
R26(config-router)#no passive-interface e0/0

R26(config)#interface e0/0
R26(config-if)#ip router isis TRIADA
R26(config-if)#isis network point-to-point
R26(config-if)#description LINK TO R24

R26(config)#interface e0/2
R26(config-if)#ip router isis TRIADA
R26(config-if)#isis network point-to-point
R26(config-if)#description LINK TO R25
 
R26(config-if)#int loopback 0
R26(config-if)#ip router isis TRIADA

```
### Проверка соседства:

```
R23#sh isis neighbors

Tag TRIADA:
System Id      Type Interface   IP Address      State Holdtime Circuit Id
R24            L2   Et0/2       10.0.17.2       UP    20       01
R25            L1L2 Et0/1       10.0.16.2       UP    26       00
```
```
R24#sh isis neighbors

Tag TRIADA:
System Id      Type Interface   IP Address      State Holdtime Circuit Id
R23            L2   Et0/2       10.0.17.1       UP    25       01
R26            L2   Et0/1       10.0.19.2       UP    24       02

```
```
R25#sh isis neighbors

Tag TRIADA:
System Id      Type Interface   IP Address      State Holdtime Circuit Id
R23            L1L2 Et0/0       10.0.16.1       UP    27       00
R26            L2   Et0/2       10.0.18.2       UP    29       01

```
```
R26#sh isis neighbors

Tag TRIADA:
System Id      Type Interface   IP Address      State Holdtime Circuit Id
R24            L2   Et0/0       10.0.19.1       UP    27       00
R25            L2   Et0/2       10.0.18.1       UP    27       01
```
