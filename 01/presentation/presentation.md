---
## Front matter
lang: ru-RU
title: Сетевые технологии
subtitle: Изучение методов анализа сигналов в среде Octave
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

Изучить методы анализа сигналов в среде Octave  

- построение сложных сигналов

- спектральное разложение

- амплитудная модуляция

- кодирование и самосинхронизация

# Практическая часть

## Построение функций

Пример построения синусоиды и косинусоиды, сложенных с гармониками

![Графики синуса и косинуса](work/plot-sin2.png)

## Разложение меандра

Разложение импульсного сигнала в ряд Фурье 
- использованы нечётные гармоники,  
- при увеличении числа членов форма приближается к прямоугольному сигналу.

![Меандры с разным числом гармоник](work/meandr.png)

## Разложение меандра

![Меандры с разным числом гармоник](work/meandr2.png)

## Спектры сигналов

Сравнение сигналов с частотами 10 и 40 Гц и их сумма

![Спектры сигналов](work/spectre1/signal/spectre.png)

## Разложение меандра

![Спектры сигналов](work/spectre1/spectre/spectre.png)

## Разложение меандра

![Спектры сигналов](work/spectre1/spectre/spectre_fix.png)

## Cумма сигналов

![Спектры сигналов](work/spectr_sum/signal/spectre_sum.png)

## Cпектр суммы сигналов

![Спектры сигналов](work/spectr_sum/spectre/spectre_sum.png)

## Амплитудная модуляция

![АМ-сигнал](work/modulation/signal/am.png)

## Амплитудная модуляция

![АМ-сигнал](work/modulation/spectre/am.png)

## Кодирование сигнала

![АМ-сигнал](work/coding/signal/unipolar.png)

## Кодирование сигнала

![АМ-сигнал](work/coding/signal/ami.png)

## Кодирование сигнала

![АМ-сигнал](work/coding/signal/bipolarnrz.png)

## Кодирование сигнала

![АМ-сигнал](work/coding/signal/bipolarrz.png)

## Кодирование сигнала

![АМ-сигнал](work/coding/signal/manchester.png)

## Кодирование сигнала

![АМ-сигнал](work/coding/signal/diffmanc.png)

## Синхронизированые

![АМ-сигнал](work/coding/sync/unipolar.png)

## Синхронизированые

![АМ-сигнал](work/coding/sync/ami.png)

## Синхронизированые

![АМ-сигнал](work/coding/sync/bipolarnrz.png)

## Синхронизированые

![АМ-сигнал](work/coding/sync/bipolarrz.png)

##Синхронизированые

![АМ-сигнал](work/coding/sync/manchester.png)

## Синхронизированые

![АМ-сигнал](work/coding/sync/diffmanc.png)

## Спектры закодированных сигналов

Сравнение различных методов кодирования по спектральным свойствам

![Спектр Манчестер](work/coding/spectre/unipolar.png)

## Спектры закодированных сигналов

![Спектр Манчестер](work/coding/spectre/ami.png)

## Спектры закодированных сигналов

![Спектр Манчестер](work/coding/spectre/bipolarnrz.png)

## Спектры закодированных сигналов

![Спектр Манчестер](work/coding/spectre/bipolarrz.png)

## Спектры закодированных сигналов

![Спектр Манчестер](work/coding/spectre/manchester.png)

## Спектры закодированных сигналов

![Спектр Манчестер](work/coding/spectre/diffmanc.png)

# Выводы

## Итог

- Реализованы методы построения и анализа сигналов.  
- Получены спектры для отдельных и составных сигналов.  
- Продемонстрирована амплитудная модуляция.  
- Исследованы методы кодирования и их самосинхронизация.  
