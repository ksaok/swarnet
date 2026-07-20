# SWARNET Learning Roadmap

Карта знаний для понимания и построения распределённого радиотелескопа.
Не нужно знать всё — команда закрывает разные области. Но основателю полезно иметь общее понимание каждой.

---

## 1. Математика

### 1.1 Комплексные числа
Фундамент для IQ сигналов и visibility функции.

**Книги:**
- Needham, *Visual Complex Analysis* — лучшее геометрическое введение, без занудства
- Schaum's Outline: Complex Variables — задачник

**Онлайн:**
- 3Blue1Brown, "Imaginary numbers are real" (YouTube) — визуальное объяснение за 30 минут

**Задачи:**
- Перемножить два комплексных числа геометрически
- Объяснить что такое фаза через единичную окружность

---

### 1.2 Преобразование Фурье
Центральный инструмент всей обработки сигналов и интерферометрии.

**Книги:**
- Bracewell, *The Fourier Transform and Its Applications* — классика, есть всё
- Körner, *Fourier Analysis* — математически строго но читабельно

**Онлайн:**
- 3Blue1Brown, "But what is the Fourier Transform?" (YouTube) — лучшее визуальное объяснение
- Paul Bourke, Fourier Transform tutorial — практично, с кодом

**Задачи:**
- Написать FFT на Python с нуля
- Применить FFT к звуковому файлу, найти основные частоты
- Объяснить теорему Найквиста

---

### 1.3 Линейная алгебра
Корреляционные матрицы, восстановление изображений.

**Книги:**
- Strang, *Introduction to Linear Algebra* — стандарт, отличный
- Strang, *Linear Algebra and Its Applications* — больше приложений

**Онлайн:**
- MIT 18.06 (Gilbert Strang, YouTube/OpenCourseWare) — бесплатный полный курс
- 3Blue1Brown, "Essence of Linear Algebra" (YouTube)

**Задачи:**
- Задачник к курсу MIT 18.06

---

### 1.4 Теория вероятностей и статистика
Шумы, усреднение, доверительные интервалы, оценка качества данных.

**Книги:**
- Jaynes, *Probability Theory: The Logic of Science* — глубокое байесовское понимание
- DeGroot & Schervish, *Probability and Statistics* — классический учебник

**Онлайн:**
- Khan Academy Statistics — базовый уровень
- StatQuest (YouTube) — визуально, понятно

---

### 1.5 Теория графов
Архитектура сети базовых линий, closure phase треугольники, маршрутизация.

**Книги:**
- Diestel, *Graph Theory* — свободно доступен онлайн, строго
- Sedgewick & Wayne, *Algorithms* (часть про графы) — практично, с кодом

**Онлайн:**
- Coursera: Graph Theory (UC San Diego) — хороший практический курс
- Algorithms Part II (Sedgewick, Coursera) — графовые алгоритмы

---

## 2. Физика

### 2.1 Электромагнетизм
Волны, поляризация, антенны — физическая основа всего.

**Книги:**
- Griffiths, *Introduction to Electrodynamics* — лучший вводный учебник
- Hayt & Buck, *Engineering Electromagnetics* — инженерный угол

**Онлайн:**
- MIT 8.03 Physics III: Vibrations and Waves (OpenCourseWare)
- Walter Lewin лекции по электромагнетизму (YouTube)

---

### 2.2 Радиофизика и теория антенн
Диаграммы направленности, шумовая температура, усиление, потери.

**Книги:**
- Balanis, *Antenna Theory: Analysis and Design* — стандарт индустрии
- Kraus, *Radio Astronomy* — классика, специфично для нашей задачи
- Pozar, *Microwave Engineering* — СВЧ цепи и компоненты

**Онлайн:**
- Antenna Theory (antennatheory.com) — бесплатный онлайн учебник
- ARRL Antenna Book — практично для радиолюбителей

---

### 2.3 Радиоастрономия
Источники, наблюдательные техники, калибровка.

**Книги:**
- Wilson, Rohlfs & Hüttemeister, *Tools of Radio Astronomy* — главный учебник по предмету
- Burke, Graham-Smith & Wilkinson, *An Introduction to Radio Astronomy* — более доступный
- Condon & Ransom, *Essential Radio Astronomy* — бесплатно онлайн на NRAO сайте

**Онлайн:**
- NRAO Essential Radio Astronomy (ERA) — бесплатный онлайн курс с задачами
- coursera.org: Radio Astronomy (различные университеты)

---

### 2.4 Интерферометрия и VLBI
Специфика распределённых телескопов.

**Книги:**
- Thompson, Moran & Swenson, *Interferometry and Synthesis in Radio Astronomy* — библия интерферометрии, 3-е издание бесплатно онлайн
- Taylor, Carilli & Perley (ред.), *Synthesis Imaging in Radio Astronomy II* — бесплатно онлайн

**Онлайн:**
- NRAO Synthesis Imaging Workshop материалы — лекции и задачи
- Event Horizon Telescope collaboration papers — реальная наука

---

## 3. Обработка сигналов (DSP)

### 3.1 Основы DSP
FFT, фильтры, спектральный анализ.

**Книги:**
- Proakis & Manolakis, *Digital Signal Processing* — классический учебник
- Smith, *The Scientist and Engineer's Guide to Digital Signal Processing* — бесплатно онлайн, очень практично
- Lyons, *Understanding Digital Signal Processing* — доступно, с иллюстрациями

**Онлайн:**
- dspguide.com — бесплатная книга Смита онлайн
- DSP First (McClellan et al.) — курс с интерактивными демо

**Задачи:**
- Написать FIR фильтр на Python
- Реализовать спектрограмму для аудиофайла
- Демодулировать FM радио с RTL-SDR

---

### 3.2 IQ сигналы и SDR
Архитектура программно-определяемых радиоприёмников.

**Онлайн:**
- PySDR (pysdr.org) — бесплатная книга, Python, практично, именно про SDR
- GNU Radio tutorials — практические примеры
- RTL-SDR Blog (rtl-sdr.com) — практика с дешёвым железом

**Задачи:**
- Принять FM радио на RTL-SDR и демодулировать в Python
- Записать IQ данные и проанализировать спектр
- Найти линию водорода 21см

---

### 3.3 Синхронизация времени
GPS, GPSDO, PTP, консенсус.

**Книги:**
- Lombardi, *NIST Handbook of Frequency Stability* — бесплатно на сайте NIST
- Vig, *Introduction to Quartz Frequency Standards* — бесплатно онлайн

**Онлайн:**
- IEEE 1588 PTP стандарт и туториалы
- GPSd документация — работа с GPS на Linux
- chrony документация — NTP/PTP на Linux

---

## 4. Радиотехника и электротехника

### 4.1 Схемотехника и электроника

**Книги:**
- Horowitz & Hill, *The Art of Electronics* — библия электронщика
- Sedra & Smith, *Microelectronic Circuits* — более академично

**Онлайн:**
- All About Circuits (allaboutcircuits.com) — бесплатный онлайн учебник
- EEVBLOG (YouTube) — практическая электроника

---

### 4.2 СВЧ техника
LNB, усилители, фидерные линии.

**Книги:**
- Pozar, *Microwave Engineering* — стандарт

**Онлайн:**
- Microwaves101 (microwaves101.com) — бесплатная энциклопедия СВЧ техники

---

### 4.3 Встраиваемые системы и Linux

**Онлайн:**
- Raspberry Pi Foundation документация — бесплатно онлайн
- learn.adafruit.com — практические проекты

**Задачи:**
- Поднять GPS с PPS на Raspberry Pi
- Настроить chrony для синхронизации по PPS
- Написать watchdog для автоперезапуска сервиса

---

## 5. Компьютерные науки

### 5.1 Алгоритмы и структуры данных

**Книги:**
- Sedgewick & Wayne, *Algorithms* (4th ed.) — лучший практический учебник
- Cormen et al., *Introduction to Algorithms* (CLRS) — академический стандарт

**Онлайн:**
- Algorithms Part I & II (Sedgewick, Coursera)
- LeetCode / HackerRank — задачи

---

### 5.2 Распределённые системы

**Книги:**
- Kleppmann, *Designing Data-Intensive Applications* — лучшая современная книга
- Tanenbaum & Van Steen, *Distributed Systems* — классический учебник, бесплатно онлайн

**Онлайн:**
- MIT 6.824 Distributed Systems (csail.mit.edu) — лекции и лабы бесплатно онлайн
- Martin Kleppmann лекции (YouTube)

**Задачи:**
- Реализовать Raft консенсус (raft.github.io — визуализация)
- MIT 6.824 лабораторные работы

---

### 5.3 Сетевые протоколы и P2P

**Книги:**
- Fall & Stevens, *TCP/IP Illustrated* — глубоко про сети

**Онлайн:**
- IPFS документация — content-addressable storage
- libp2p документация — P2P библиотека
- DTN/Bundle Protocol RFC 5050

---

### 5.4 Криптография

**Книги:**
- Boneh & Shoup, *A Graduate Course in Applied Cryptography* — бесплатно онлайн
- Ferguson, Schneier & Kohno, *Cryptography Engineering* — практично

**Онлайн:**
- Coursera: Cryptography I (Dan Boneh, Stanford) — лучший онлайн курс

---

### 5.5 Базы данных и хранилища

**Книги:**
- Kleppmann (уже выше) — покрывает и БД

**Онлайн:**
- CMU 15-445 Database Systems (Carnegie Mellon, YouTube)
- Git internals документация — пример content-addressable storage

---

## 6. Радиоастрономия на практике

### 6.1 Любительская радиоастрономия

**Онлайн:**
- Society of Amateur Radio Astronomers (radio-astronomy.org)
- Radio Jove (NASA) — наблюдение Юпитера
- SARA журнал — бесплатно для членов

**Проекты для старта:**
- Детектор метеоров на RTL-SDR
- Наблюдение линии водорода 21см (минимум: RTL-SDR + рупорная антенна)
- Мониторинг солнечных вспышек

---

### 6.2 Калибровка и обработка данных

**Онлайн:**
- CASA документация — стандартный пакет для обработки радиоданных
- DiFX документация — open source VLBI коррелятор

---

## 7. Управление и governance

### 7.1 Управление общими ресурсами

**Книги:**
- Ostrom, *Governing the Commons* — классика, обязательно
- Ostrom, *Understanding Institutional Diversity* — глубже

---

### 7.2 Теория игр и стимулы

**Книги:**
- Osborne, *An Introduction to Game Theory* — бесплатно онлайн
- Nisan et al., *Algorithmic Game Theory* — бесплатно онлайн

**Онлайн:**
- Coursera: Game Theory (Stanford/UBC)

---

## Порядок изучения

### Минимум для старта (3-6 месяцев)
1. PySDR (pysdr.org) — IQ сигналы, SDR практика
2. NRAO Essential Radio Astronomy — радиоастрономия
3. 3Blue1Brown Fourier — преобразование Фурье
4. Kleppmann DDIA — распределённые системы
5. Купить RTL-SDR и начать практиковаться

### Средний уровень (6-18 месяцев)
1. Thompson, Moran & Swenson — интерферометрия
2. MIT 6.824 — распределённые системы глубже
3. Proakis DSP — обработка сигналов
4. Griffiths электромагнетизм
5. Реализовать простой коррелятор на Python

### Глубокое понимание (18+ месяцев)
1. Balanis антенны
2. Sedgewick алгоритмы
3. Ostrom commons governance
4. Участие в SARA, публикации

---

## Инструменты и языки

**Python** — основной язык для DSP, корреляции, прототипирования
- NumPy, SciPy — математика
- Matplotlib — визуализация
- PySDR — SDR обработка
- Astropy — астрономические вычисления

**GNU Radio** — платформа для SDR обработки сигналов

**CASA / DiFX** — профессиональные пакеты радиоастрономии

**Rust / Go** — для production реализации протоколов

**Linux** — основная ОС для всех узлов

---

*Последнее обновление: май 2026*
