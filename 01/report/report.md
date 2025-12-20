---
## Front matter
title: "Отчёт по лабораторной работе 1"
subtitle: "Методы кодирования и модуляция сигналов"
author: "Диденко Дмитрий"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Закрепить навыки анализа сигналов с использованием среды Octave. Рассмотреть методы построения и спектрального анализа сигналов, реализовать амплитудную модуляцию и изучить различные способы кодирования с проверкой их самосинхронизации.

# Теоретические сведения

1. **Сигналы и спектры.**  
   Любой сигнал может быть представлен как сумма гармоник. Для этого используется разложение Фурье. Спектральный анализ позволяет определить распределение энергии по частотам.

2. **Модуляция.**  
   Процесс изменения параметров несущей (амплитуды, частоты или фазы) под действием информационного сигнала. В работе исследуется амплитудная модуляция.

3. **Кодирование сигналов.**  
   Преобразование битовой последовательности в электрические импульсы. Применяются методы NRZ, RZ, AMI, Манчестер и дифференциальный Манчестер. Некоторые схемы кодирования обеспечивают встроенную синхронизацию.

# Выполнение лабораторной работы

## 1. Построение графиков в Octave

- Написан скрипт `plot_sin.m` для построения функции:

  $$y = \sin x + \frac{1}{3}\sin 3x + \frac{1}{5}\sin 5x$$

- Дополнительно построена функция:

  $$y = \cos x + \frac{1}{3}\cos 3x + \frac{1}{5}\cos 5x$$

![График функции синуса](work/plot-sin.png){ #fig:001 width=80% }

![Графики синуса и косинуса](work/plot-sin2.png){ #fig:002 width=80% }

## 2. Разложение импульсного сигнала в ряд Фурье

- Использован скрипт `meandr.m` для построения меандра.  
- Построены сигналы с различным количеством гармоник (N=2,4,6,8).  
- Продемонстрировано приближение формы сигнала к прямоугольному при увеличении числа гармоник.

![Меандры с разным числом гармоник](work/meandr.png){ #fig:003 width=80% }

![Меандры (вариант 2)](work/meandr2.png){ #fig:004 width=80% }

## 3. Спектральный анализ сигналов

- Сгенерированы два синусоидальных сигнала с частотами 10 Гц и 40 Гц.  
- Построены их спектры.  
- Вычислен спектр суммы сигналов.

![Сигналы 10 и 40 Гц](work/coding/signal/ami.png){ #fig:005 width=70% }

![Спектры отдельных сигналов](work/coding/spectre/ami.png){ #fig:006 width=70% }

![Спектр суммы сигналов](work/coding/spectre/bipolarrz.png){ #fig:007 width=70% }

## 4. Амплитудная модуляция

- Сгенерирован АМ-сигнал: несущая частота 50 Гц, модулирующий сигнал 5 Гц.  
- Построена огибающая, рассчитан спектр.

![Амплитудная модуляция](work/coding/signal/manchester.png){ #fig:008 width=70% }

![Спектр АМ-сигнала](work/coding/spectre/manchester.png){ #fig:009 width=70% }

## 5. Кодирование сигналов и проверка самосинхронизации

- Реализованы методы кодирования: Unipolar, AMI, NRZ, RZ, Манчестер, Дифференциальный Манчестер.  
- Получены временные диаграммы и рассчитаны спектры.  
- Проверена способность кодов к самосинхронизации.

### Примеры кодирования

![Unipolar](work/coding/signal/unipolar.png){ #fig:010 width=70% }  
![AMI](work/coding/signal/ami.png){ #fig:011 width=70% }  
![Bipolar NRZ](work/coding/signal/bipolarnrz.png){ #fig:012 width=70% }  
![Bipolar RZ](work/coding/signal/bipolarrz.png){ #fig:013 width=70% }  
![Manchester](work/coding/signal/manchester.png){ #fig:014 width=70% }  
![Дифференциальный Манчестер](work/coding/signal/diffmanc.png){ #fig:015 width=70% }  

### Спектры закодированных сигналов

![Unipolar spectre](work/coding/spectre/unipolar.png){ #fig:016 width=70% }  
![AMI spectre](work/coding/spectre/ami.png){ #fig:017 width=70% }  
![Bipolar NRZ spectre](work/coding/spectre/bipolarnrz.png){ #fig:018 width=70% }  
![Bipolar RZ spectre](work/coding/spectre/bipolarrz.png){ #fig:019 width=70% }  
![Manchester spectre](work/coding/spectre/manchester.png){ #fig:020 width=70% }  
![Дифференциальный Манчестер spectre](work/coding/spectre/diffmanc.png){ #fig:021 width=70% }  

# Вывод

В процессе работы были реализованы методы построения и анализа сигналов в Octave:  
- построение тригонометрических функций,  
- разложение импульсного сигнала в ряд Фурье,  
- спектральный анализ простых и составных сигналов,  
- моделирование амплитудной модуляции,  
- исследование различных методов кодирования и проверка их самосинхронизации.  

Полученные результаты подтвердили теоретические положения о спектрах, модуляции и свойствах кодов. Работа позволила закрепить как математические основы, так и практические навыки моделирования сигналов.


# Список литературы

1. Королькова А. В., Кулябов Д. С. *Сетевые технологии. Лабораторный практикум*. — М.: РУДН, 2020.
2. Oppenheim A. V., Schafer R. W. *Discrete-Time Signal Processing*. — Prentice Hall, 2010.
3. Proakis J. G. *Digital Communications*. — McGraw-Hill, 2001.
