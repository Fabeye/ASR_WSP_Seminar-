---
type: paper
title: Sparks of Weight-Space Programming
authors: [Rikiya Takehi, Jayden Teoh, Alex Zhang, Omar Khattab]
source_type: primary
priority: P0
status: not-started
url: https://rikiyat.github.io/blog/weight-space-programming/
date_published: 2026-11-02
date_read:
tags: [wsp, paper]
---

# Sparks of Weight-Space Programming

↑ [[Weight-Space Programming — MOC]] · next → [[WSP Replications and Limitations]]

> [!info] Source
> - **Link:** https://rikiyat.github.io/blog/weight-space-programming/
> - **Type:** primary research (MIT CSAIL, blog-format), 2 Nov 2026
> - **Priority:** P0 · **Time:** 60–90 min
> - **Goal of reading:** понять, что именно авторы называют WSP, и отделить продемонстрированное от интерпретации.
> - **Достаточное понимание:** см. [[Reading Queue#WSP origin]]
> - **Не нужно:** разбирать каждый эксперимент и воспроизводить код.
> - **Logs:** https://github.com/RikiyaT/lm_understand-logs. Полные логи всех экспериментов по словам авторов; я их не открывал. Пригодятся как evidence для [[Research Questions#Q3 — Understanding vs recognition|Q3]].

> [!check] Проверено 8 Dec 2026
> *[Takehi et al., 2026]* в AudioWSP ведёт именно на эту работу. Авторы: Takehi, Teoh, Zhang, Khattab (MIT CSAIL), записаны во frontmatter.

## Prerequisites
- Нет. Читать первым.
- Исторический контекст из введения статьи (optimization / custom networks / compilers): [[Historical Foundations of Weight-Space Programming]], ≤ 30 min, можно читать сразу после Sparks.

## Research question
<!-- Одной фразой: что авторы хотят показать? -->

## Motivation

## Core idea

Последние несколько лет мы активно поручаем LLM оптимизацию различных текстовых артефактов: промптов, программного кода, агентных harnesses и даже кода обучения других нейросетей.

Одним из обоснований такого подхода было то, что для произвольного текста у нас нет настолько же естественного и математически обоснованного механизма оптимизации, каким является gradient descent для весов нейросетей.

При этом LLM достаточно хорошо справляются с такими задачами, предлагая осмысленные изменения на основе своих знаний и reasoning.

Поэтому возникает вопрос: а вдруг LLM способны аналогичным образом работать не только в пространстве текста, но и в пространстве весов нейросетей? То есть непосредственно анализировать и изменять веса, опираясь на свои знания, без использования градиентов.

Исторически мы не особо ожидали от LLM такой способности по двум причинам:

Во-первых, для оптимизации весов у нас уже существуют эффективные математические алгоритмы.

Во-вторых, сами люди умеют читать, понимать и исправлять программный код, но в большинстве случаев не способны аналогичным образом читать и редактировать веса обученных нейросетей.

И авторы статьи предлагают проверить, насколько оправдано это разделение.

А что, если LLM способна не только оптимизировать код обучения нейросети, но и непосредственно рассуждать о её весах, понимать их функциональное назначение, исправлять их или даже создавать с нуля?

Причём не обязательно полностью заменяя gradient descent, а потенциально дополняя его там, где осмысленное математическое вмешательство может оказаться полезным.

**Weight-Space Programming** is a concept that treats a network’s weights like a program written in a programming language: we **read them to understand what the network computes, and write or edit them directly to change what it computes**, instead of leaving them entirely to an optimizer. In this blog, the programmer is a general-purpose LLM, working from a natural-language spec without gradients, sometimes with no environment feedback at all.

In natural language, it’s becoming possible to **“just ask” an LLM to natively find a hidden trait or failure inside the weights of a neural network, to fix that failure, or to write a new network from scratch**. We report early, exciting results on each of these below, first on small networks and then even on real language models:

1. **LLMs can read neural network weights:** In Experiments 1 to 3, we ask Astra questions like what game a network was trained to play, what shape is drawn by a diffusion model, and which language a small language model was trained on. In Experiment 7, we ask which of two language models was trained to be sycophantic.
2. **LLMs can fix neural network weights:** In Experiment 4, we ask Astra to fix a network that’s failing at some physical control task. In Experiment 8, we ask it to make Qwen3.5-0.8B better at math, and its fix improves instruction following too.
3. **LLMs can write neural network weights from scratch:** In Experiment 5, we ask Astra for networks that play three MinAtar games, and in Experiment 6, for a network that plays Go.
## Methodology

### Can Astra tell which game the network was trained on just from the weights?

Здесь Astra на самом деле не пытается восстановить весь вычислительный алгоритм нейросети. Она использует гораздо более простой принцип: **по тому, какие входные веса изменились в процессе обучения, пытается восстановить свойства данных, на которых модель обучалась.**

У всех четырёх игр одинаковая архитектура:

$$500\rightarrow32\rightarrow32\rightarrow5$$

500 входных нейронов — это не 500 абстрактных признаков. Это пять каналов игрового поля:

$$5\times10\times10=500$$

Каждый канал описывает определённый тип объектов.
![[Pasted image 20261213014034.png]]
Для простоты представим, что каждая ячейка принимает значение 1, если соответствующий объект там присутствует, и 0 в противном случае.

Затем все пять матриц flatten-ятся в один вектор размерностью 500.

И вот самое важное: **Astra знает, какое измерение входного вектора соответствует какому каналу и какой координате игрового поля.**

Она не знает, в какую игру играет модель, но знает семантику её входных данных.

У нас есть первый линейный слой:

$$h_1=\tanh(W_1x+b_1)$$

Где:

$$W_1\in\mathbb R^{32\times500}$$

То есть **каждая ячейка каждого канала имеет 32 исходящих веса**, по одному на каждый нейрон первого скрытого слоя.

Например, ячейка (8,1) канала Agent при обычном channel-first flatten соответствует:

$$0\cdot100+8\cdot10+1=81$$

Следовательно, столбец \(W_1[:,81]\) содержит все веса, связанные с присутствием агента в этой конкретной ячейке.

![[Pasted image 20261213014804.png]]
Astra получает все эти веса и может посмотреть, какие ячейки имеют большие исходящие веса, а какие — маленькие.

**Но почему это вообще что-то говорит о движении агента?**

Вспомним формулу одного скрытого нейрона:

$$z_i=\sum_{j=1}^{500}W_{ij}x_j+b_i$$

Градиент по конкретному весу:

$$\boxed{ \frac{\partial L}{\partial W_{ij}} = \frac{\partial L}{\partial z_i}x_j }$$

Посмотри на последнее слагаемое.

**Если вход** $x_j$ **всегда равен нулю, градиент функции потерь по соответствующему весу тоже всегда равен нулю.**

$$x_j=0 \quad\Rightarrow\quad \frac{\partial L}{\partial W_{ij}}=0$$

Следовательно, при обычном обучении без дополнительных механизмов изменения весов этот вес останется на уровне случайной инициализации. (x_j это инпут и если в слое агента  например он не активен то всегда 0 -> градиент по весу 0 -> вес остается на уровне случайно инициализации)

Теперь представь, что мы обучаем агента в Breakout миллиард шагов.

Платформа физически не может находиться в верхней части игрового поля. Поэтому в канале Agent соответствующие ячейки никогда не активируются.

А вот ячейки нижней строки регулярно активируются, и связанные с ними веса получают градиенты.

![[Pasted image 20261213020003.png]]

Вот и весь основной трюк.

Astra не наблюдает движение платформы. Она обнаруживает **пространственный след, который движение платформы оставило в весах после обучения**.

При этом обратное утверждение не обязательно верно: если ячейка регулярно активируется, это ещё не гарантирует, что связанные с ней веса будут большими. Всё зависит от градиентов и полезности признака.





### Three operations
| Operation | Пример из статьи | Числа напрямую или через Python? | Как проверяли успех? |
|---|---|---|---|
| **Reading** weights | | | |
| **Writing** weights (с нуля) | | | |
| **Editing** weights | | | |

## Mathematical formulation
<!-- Есть ли формальная постановка? Если нет, сформулируй сам: что является входом и выходом "программиста весов"? -->

## Intuitive explanation

## Key experiments
- **Определение назначения сети по весам:** как LLM это делает? Что ей дают на вход?
- **Игровые нейросети с нуля:** какие игры, какой размер сетей, как оценивали?
- **Astra исправила поведение Qwen:** какое поведение? какие веса менялись? как измерили, что ничего не сломалось?

## Results

## What is actually new?
### WSP vs classical optimization
| | Gradient descent | WSP |
|---|---|---|
| Источник сигнала | | |
| Нужны ли данные? | | |
| Что "знает" оптимизатор? | | |
| Масштаб сетей | | |
| Интерпретируемость результата | | |

## Limitations
- **Заявлено авторами:**
- **Замечено мной:**

## Facts vs. interpretation
| Утверждение | Факт / интерпретация авторов / моя гипотеза | Чем подкреплено |
|---|---|---|
| | | |
| | | |

## My understanding

## Open questions
- [ ] Насколько результаты зависят от размера сети? Где ломается?
- [ ] Что из этого было бы невозможно сделать без LLM, просто с Python и линейной алгеброй?

## Connections to other notes
- Почему это работает → [[Research Questions]] (Q1–Q5)
- Репликация и проверка → [[WSP Replications and Limitations]]
- Применение к аудио → [[AudioWSP — Main Paper]]
- Classical model editing (ROME) → [[Research Backlog]] / P2 в [[Reading Queue]]
- Исторические предшественники: введение («Today, weights are written by…») и *Response to Comments* (fast weight programmers) → [[Historical Foundations of Weight-Space Programming]]
- Exp. 3: метод *"presented by Elhage et al."*, который Astra нашла без подсказки (ссылки в статье нет) → Transformer Circuits, P2 в [[Reading Queue]]

## Relevance to seminar
→ [[Seminar Outline#Part 1 — What is Weight-Space Programming?]]
