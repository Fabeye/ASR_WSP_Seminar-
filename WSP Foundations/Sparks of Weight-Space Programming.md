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
<!-- Как авторы определяют WSP? Дословное определение + твоя перефразировка. -->

## Methodology
<!-- Какая LLM? Какой интерфейс: числа в ответе / Python sandbox / агент? Сколько попыток? -->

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
