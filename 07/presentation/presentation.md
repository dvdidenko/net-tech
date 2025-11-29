---
lang: ru-RU
title: Сетевые технологии
subtitle: DHCPv4 и DHCPv6 в GNS3 (Лабораторная работа №7)
author:
  - Диденко Дмитрий
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 28 ноября 2025

slide_level: 2
aspectratio: 169
section-titles: true
theme: metropolis

header-includes:
 - \metroset{progressbar=frametitle,sectionpage=progressbar,numbering=fraction}
---

# Цель работы

## Основная цель

Изучение и настройка механизмов автоматической конфигурации узлов в сетях IPv4 и IPv6 с использованием  
**DHCPv4**, **DHCPv6 Stateless**, **DHCPv6 Stateful** в среде **GNS3**.

---

# Теоретические сведения

## DHCPv4

- Автоматическое назначение IPv4-адресов.  
- Работа через широковещательные сообщения.  
- Основные этапы: Discover → Offer → Request → Ack.  
- Передаёт маску, шлюз, DNS, срок аренды.

## DHCPv6

- Работает через multicast, без broadcast.  
- Порты: клиент — 546, сервер — 547.  
- Может выдавать только параметры (**Stateless**) или и адреса (**Stateful**).  
- Взаимодействует с SLAAC.

## Stateless DHCPv6

- Адрес формируется через SLAAC.  
- DHCPv6 предоставляет только: DNS, домен, NTP.  
- Активируется флагом **O (Other-config)** в RA.

## Stateful DHCPv6

- Полная выдача IPv6-адреса сервером.  
- Хранение состояния арен (IA_NA).  
- Управление диапазонами IPv6-адресов.  
- Активируется флагом **M (Managed)** в RA.

# Построение топологии

## Общая схема сети IPv4/IPv6

![Топология IPv6](Screenshot_8.png){#fig:002 width=70%}

## Конфигурация маршрутизатора

![Настройка DHCPv4](Screenshot_3.png){#fig:003 width=70%}

## Получение адреса на PC1

![Выдача IPv4-адреса](Screenshot_4.png){#fig:004 width=70%}

## Параметры на PC1

![Параметры IPv4](Screenshot_5.png){#fig:005 width=70%}

## DHCP-аренды на маршрутизаторе

![DHCP leases IPv4](Screenshot_6.png){#fig:006 width=70%}

## Настройка RA и DHCPv6

![Stateless настройки](Screenshot_10.png){#fig:007 width=70%}

## Получение параметров на PC2

![IPv6 SLAAC](Screenshot_12.png){#fig:008 width=70%}

## Анализ Wireshark

![DHCPv6 Stateless трафик](Screenshot_15.png){#fig:009 width=70%}

## Конфигурация маршрутизатора

![Stateful настройки](Screenshot_16.png){#fig:010 width=70%}

## Получение IPv6-адреса PC3

![Stateful выдача адреса](Screenshot_19.png){#fig:011 width=70%}

## Параметры интерфейса PC3

![Настройки PC3](Screenshot_20.png){#fig:012 width=70%}

## DHCP-аренды

![DHCPv6 leases](Screenshot_21.png){#fig:013 width=70%}

# Выводы

## Итоги лабораторной работы

- Настроены механизмы автоматической конфигурации узлов в IPv4 и IPv6.  
- Реализованы и протестированы **DHCPv4**, **Stateless DHCPv6**, **Stateful DHCPv6**.  
- С помощью Wireshark проанализированы все этапы обмена DHCP-сообщениями.  
- Получены практические навыки работы с сетевыми сервисами и диагностикой трафика.  
