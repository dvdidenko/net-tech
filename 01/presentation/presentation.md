---
## Front matter
lang: ru-RU
title: Администрирование сетевых подсистем
subtitle: Подготовка лабораторного стенда с использованием Vagrant
author:
  - Диденко Дмитрий
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 11 сентября 2025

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

# Цели и задачи

## Цель работы

Изучить методы анализа сигналов в среде Octave:  
- построение сложных сигналов,  
- спектральное разложение,  
- амплитудная модуляция,  
- кодирование и самосинхронизация.

# Практическая часть

## Построение функций

Пример построения синусоиды и косинусоиды, сложенных с гармониками:

![Графики синуса и косинуса](work/plot-sin2.png)

## Разложение меандра

Разложение импульсного сигнала в ряд Фурье:  
- использованы нечётные гармоники,  
- при увеличении числа членов форма приближается к прямоугольному сигналу.

![Меандры с разным числом гармоник](work/meandr.png)
![Меандры с разным числом гармоник](work/meandr2.png)
## Спектры сигналов

Сравнение сигналов с частотами 10 и 40 Гц и их сумма:

![Спектры сигналов](work\spectre1\signal\spectre.png)
![Спектры сигналов](work\spectre1\spectre\spectre.png)
![Спектры сигналов](work\spectre1\spectre\spectre_fix.png)
## Cумма сигналов
![Спектры сигналов](work\spectr_sum\signal\spectre_sum.png)
## Cпектр суммы сигналов
![Спектры сигналов](work\spectr_sum\spectre\spectre_sum.png)


## Амплитудная модуляция
![АМ-сигнал](work\modulation\signal\am.png)
![АМ-сигнал](work\modulation\spectre\am.png)


## Кодирование сигнала
![АМ-сигнал](work\coding\signal\unipolar.png)
![АМ-сигнал](work\coding\signal\ami.png)
![АМ-сигнал](work\coding\signal\bipolarnrz.png)
![АМ-сигнал](work\coding\signal\bipolarrz.png)
![АМ-сигнал](work\coding\signal\manchester.png)
![АМ-сигнал](work\coding\signal\diffmanc.png)

# Синхронизированые
![АМ-сигнал](work\coding\sync\unipolar.png)
![АМ-сигнал](work\coding\sync\ami.png)
![АМ-сигнал](work\coding\sync\bipolarnrz.png)
![АМ-сигнал](work\coding\sync\bipolarrz.png)
![АМ-сигнал](work\coding\sync\manchester.png)
![АМ-сигнал](work\coding\sync\diffmanc.png)

## Спектры закодированных сигналов

Сравнение различных методов кодирования по спектральным свойствам:

![Спектр Манчестер](work/coding/spectre/unipolar.png)
![Спектр Манчестер](work/coding/spectre/ami.png)
![Спектр Манчестер](work/coding/spectre/bipolarnrz.png)
![Спектр Манчестер](work/coding/spectre/bipolarrz.png)
![Спектр Манчестер](work/coding/spectre/manchester.png)
![Спектр Манчестер](work/coding/spectre/diffmanc.png)

# Выводы

## Итог

- Реализованы методы построения и анализа сигналов.  
- Получены спектры для отдельных и составных сигналов.  
- Продемонстрирована амплитудная модуляция.  
- Исследованы методы кодирования и их самосинхронизация.  