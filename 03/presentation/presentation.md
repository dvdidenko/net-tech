---
## Front matter
lang: ru-RU
title: Сетевые технологии
subtitle: Анализ трафика в Wireshark (Лабораторная работа №3)
author:
  - Диденко Дмитрий
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 05 октября 2025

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

Изучение посредством Wireshark кадров Ethernet, а также анализ протоколов транспортного и прикладного уровней стека TCP/IP.

# Теоретические сведения

## Основные протоколы

- **Ethernet, ARP** — канальный уровень  
- **IP, ICMP** — сетевой уровень  
- **TCP, UDP** — транспортный уровень  
- **HTTP, DNS, QUIC** — прикладной уровень  

Wireshark позволяет исследовать структуру кадров и пакетов, процессы установления соединений, диагностику доступности и маршрутизацию.

# Выполнение работы

## Анализ кадров канального уровня

![ICMP-запрос](Screenshot_4.png){ #fig:004 width=70% }  

## Анализ кадров канального уровня

![ICMP-ответ](Screenshot_5.png){ #fig:005 width=70% }

## Анализ ARP

![ARP-запрос](Screenshot_6.png){ #fig:006 width=70% }  

## Анализ ARP

![ARP-ответ](Screenshot_7.png){ #fig:007 width=70% }

## Анализ транспортного уровня (HTTP)

![HTTP-трафик](Screenshot_9.png){ #fig:009 width=70% }

## Анализ транспортного уровня (DNS)

![DNS-запрос и ответ](Screenshot_10.png){ #fig:010 width=70% }

## Анализ транспортного уровня (QUIC)

![QUIC-трафик](Screenshot_11.png){ #fig:011 width=70% }

## Анализ TCP handshake

![TCP соединение](Screenshot_12.png){ #fig:012 width=70% }  

## Анализ TCP handshake

![График TCP-потока](Screenshot_13.png){ #fig:013 width=70% }

# Выводы по проделанной работе

## Вывод

В результате лабораторной работы были проанализированы:  
- кадры Ethernet и ARP-запросы,  
- ICMP-эхо-запросы и ответы,  
- HTTP, DNS и QUIC-трафик,  
- процесс установления TCP-соединения (handshake).  

Работа позволила закрепить практические навыки анализа сетевого трафика и изучить механизмы взаимодействия протоколов стека TCP/IP.
