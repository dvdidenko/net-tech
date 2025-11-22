---
## Front matter
lang: ru-RU
title: Сетевые технологии
subtitle: Адресация IPv4 и IPv6. Двойной стек (Лабораторная работа №6)
author:
  - Диденко Дмитрий
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 10 ноября 2025

## i18n babel
babel-lang: russian
babel-otherlangs: english

## Formatting pdf
toc: false
toc-title: Содержание
slide_level: 2
aspectratio: 169
section-titles: true
theme: metropolis
header-includes:
 - \metroset{progressbar=frametitle,sectionpage=progressbar,numbering=fraction}
---


# Цель работы

## Цель

Исследовать особенности адресации IPv4 и IPv6,  
а также настройку сети с **двойным стеком (Dual Stack)** в среде **GNS3**
с использованием маршрутизаторов **FRR** и **VyOS**.

# Теоретические сведения

## IPv4

- 32-битный адрес
- Запись: `192.168.1.10`
- Подсеть определяется маской или префиксом `/24`
- Возможна разбивка сети на подсети (VLSM)

## IPv6

- 128-битный адрес
- Запись: `2001:db8:1:4::a`
- Структура:
  - Global Routing Prefix (префикс сети)
  - Subnet ID (ID подсети)
  - Interface ID (идентификатор интерфейса — 64 бита)
- Нет broadcast, вместо него **multicast + NDP**

## Dual Stack

Устройство работает одновременно в двух стек-сетях:

- IPv4 и IPv6 независимы
- Разные таблицы маршрутизации
- Сервер Dual Stack обеспечивает взаимодействие между подсетями

# Выполнение лабораторной работы

## Топология сети

![Топология сети](Screenshot_1.png){ width=70% }

## Настройка IPv4 (PC1, PC2, Server)

![Конфигурация PC1](Screenshot_2.png){ width=55% }

## Настройка маршрутизатора FRR

![Настройка FRR](Screenshot_5.png){ width=65% }

## Проверка сети IPv4

![Проверка ping/trace](Screenshot_8.png){ width=70% }

## Настройка IPv6 на PC3, PC4 и Dual Stack сервере

![Настройка PC3](Screenshot_10.png){ width=55% }

## Настройка VyOS

![Настройка VyOS](Screenshot_13.png){ width=70% }

## Проверка связности IPv6

![Ping IPv6](Screenshot_15.png){ width=70% }

## ARP / ICMP / ICMPv6 в Wireshark

![ARP пакет](Screenshot_17.png){ width=80% }

# Самостоятельная часть

## Две подсети IPv4/IPv6 + Dual Stack

![Топология](Screenshot_20.png){ width=70% }

## Проверка связности

![Ping](Screenshot_25.png){ width=80% }

# Итоги

## Результаты

- Изучены принципы адресации **IPv4 / IPv6**
- Реализована сеть с **двойным стеком Dual Stack**
- Выполнено разбиение сетей **VLSM (IPv4)** и **Subnet ID / Interface ID (IPv6)**
- Настроены FRR и VyOS, проверена связность и проанализирован трафик в Wireshark
