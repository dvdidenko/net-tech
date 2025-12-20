---
## Front matter
lang: ru-RU
title: Сетевые технологии
subtitle: Простые сети в GNS3. Анализ трафика (Лабораторная работа №5)
author:
  - Диденко Дмитрий
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 30 октября 2025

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

## Цель лабораторной работы

Построение простейших моделей сети на базе коммутатора и маршрутизаторов **FRR** и **VyOS** в GNS3,  
а также анализ сетевого трафика с помощью **Wireshark**.

# Теоретические сведения

## Основные протоколы

- **ARP (Address Resolution Protocol)** — сопоставляет IP-адреса с MAC-адресами.  
- **ICMP (Internet Control Message Protocol)** — диагностический протокол, используется для проверки связи.  
- **UDP (User Datagram Protocol)** — передача данных без установления соединения.  
- **TCP (Transmission Control Protocol)** — передача данных с подтверждением и контролем целостности.

## Используемые программные компоненты

- **FRRouting (FRR)** — платформа маршрутизации с поддержкой OSPF, BGP, RIP и др.  
- **VyOS** — маршрутизатор на базе Linux, совмещающий функции VPN и брандмауэра.  
- **VPCS** — лёгкий эмулятор конечных устройств.  
- **Wireshark** — инструмент анализа сетевого трафика.

# Выполнение лабораторной работы

## Моделирование сети на базе коммутатора

![Топология сети в GNS3](Screenshot_1.png){ #fig:001 width=70% }

## Анализ трафика в Wireshark

![Захват ARP и ICMP пакетов](Screenshot_6.png){ #fig:002 width=70% }

# Моделирование сети с маршрутизатором FRR

![Настройка маршрутизатора FRR](Screenshot_13.png){ #fig:003 width=70% }

## Анализ ICMP-трафика FRR

![ICMP-пакеты между ПК и FRR](Screenshot_16.png){ #fig:004 width=70% }

# Моделирование сети с маршрутизатором VyOS

![Топология сети VyOS](Screenshot_17.png){ #fig:005 width=70% }


## Анализ ICMP-трафика VyOS

![Анализ ICMP-пакетов VyOS](Screenshot_21.png){ #fig:006 width=70% }

# Выводы по проделанной работе

## Итоги

- Созданы и протестированы сетевые топологии с коммутатором и маршрутизаторами **FRR** и **VyOS**.  
- Настроены IP-параметры, проверена связность и проведён анализ сетевого трафика.  
- Все устройства функционируют корректно.  
- Получены практические навыки работы с GNS3, Wireshark и базовыми сетевыми протоколами.
