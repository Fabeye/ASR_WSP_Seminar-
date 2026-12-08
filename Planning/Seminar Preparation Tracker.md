---
type: plan
tags: [wsp, tracker]
start: 2026-12-07
deadline: 2026-12-15
fallback_deadline: 2026-12-22
time_budget_h: 14-16
---

# Seminar Preparation Tracker

↑ [[Weight-Space Programming — MOC]] · [[Reading Queue]] · [[Seminar Outline]]

## Time budget check

Сумма оценок из брифа:

| Блок | Min | Max |
|---|---|---|
| P0 reading (Sparks, Turing, 4 math videos, HF page, math doc) | 7.0 h | 10.2 h |
| P0 historical minimum (Software 2.0, FWP abstract, Tracr abstract + intro), *добавлено 8 Dec* | 0.4 h | 0.5 h |
| P0 experiment (NumPy) | 1.0 h | 1.5 h |
| P1 (3B1B ×2, GEVD, 2 WSP papers, LEACE) | 2.6 h | 3.7 h |
| Слайды + репетиция *(моя оценка, в брифе нет)* | 3.0 h | 4.0 h |
| **Итого** | **14.0 h** | **19.9 h** |

> [!warning] При верхних оценках бюджет 14–16 h превышен на ~4 h
> Что резать первым, если отстаю:
> 1. P1 WSP-статьи (2611.37841, 2611.08070): читать только abstract + limitations, ~20 min вместо ~1.5 h.
> 2. 3B1B: только если геометрия реально неясна.
> 3. Эксперимент: только пункты 1–6.
> 4. **Не резать:** GEVD (нужен для Block 2B) и вывод OFP.

## Daily plan

### Sun 7 Dec: WSP origin
- [ ] [[Sparks of Weight-Space Programming]]
- [ ] [[WSP Replications and Limitations#1. Turing Institute replication (P0)|Turing replication]] (§2.1, 2.1.1, 2.2, 3.1, 3.2, 7)
- [ ] Первый проход по [[Research Questions]] Q1–Q5: записать *my hypotheses* до чтения P1
- [ ] *(добавлено 8 Dec, можно сделать в ближайший день)* [[Historical Foundations of Weight-Space Programming]]: минимум ≤ 30 min, сразу после Sparks

### Mon 8 Dec: PCA, SVD, eigenvectors
- [ ] [[PCA and SVD]]: StatQuest + Brunton
- [ ] Вывод $\max_{\|v\|=1} v^T\Sigma v \Rightarrow \Sigma v = \lambda v$ на бумаге
- [ ] PCA, SVD, uncentered second moment: в чём разница?

### Tue 9 Dec: Projections, QR, Ridge
- [ ] [[Orthogonal Projections and Subspaces]]: Strang L16
- [ ] [[Least Squares and Constrained Optimization]]: StatQuest Ridge + вывод normal equations

### Wed 10 Dec: AudioWSP Blocks 1–2
- [ ] [[AudioWSP — Weight Surgery]]
- [ ] [[Generalized Eigenvalue Decomposition]] (нужно для 2B)

### Thu 11 Dec: AudioWSP Blocks 3–4, constrained optimization
- [ ] [[AudioWSP — Main Paper#Block 3 — Temporal and Layer Context|Block 3]]
- [ ] [[AudioWSP — One-Forward-Pass Optimizer]]: вывод через Lagrange multipliers
- [ ] Сверка с `solve_fpo1_woodbury_lcmv` и бенчмарком vs AdamW

### Fri 12 Dec: AudioWSP Blocks 5–6, critique
- [ ] [[AudioWSP — Main Paper#Block 5 — Weight Compression|Block 5]], [[AudioWSP — Main Paper#Block 6 — Speech Pathways|Block 6]]
- [ ] [[AudioWSP — Critical Analysis]]

### Sat 13 Dec: эксперимент + P1
- [ ] [[Practical Experiments]] пункты 1–6 (7–8, если успею)
- [ ] P1: LEACE, затем остальное по остатку времени

### Sun 14 Dec: слайды, репетиция
- [ ] [[Seminar Outline]] → слайды
- [ ] Репетиция с таймером
- [ ] Ответы на *Anticipated questions*

### Mon 15 Dec: 🎤 семинар

> [!note] Если перенос на 22 Dec
> Дополнительная неделя уходит на: завершение P1 → выборочно P2 → проверку benchmark methodology → аудиоэксперимент → полировку слайдов.
> **Обязательный объём не увеличивать.**

## Time log

| Date | Planned | Actual (h) | Done | Блокеры |
|---|---|---|---|---|
| 2026-12-07 | | | | |
| 2026-12-08 | | | | |
| 2026-12-09 | | | | |
| 2026-12-10 | | | | |
| 2026-12-11 | | | | |
| 2026-12-12 | | | | |
| 2026-12-13 | | | | |
| 2026-12-14 | | | | |

## Readiness checklist (критерий завершения)

Пункт отмечается, только если могу сделать это **вслух / на доске без заметок**.

- [ ] Объяснить, что такое WSP и почему оно вызвало интерес → [[Sparks of Weight-Space Programming]]
- [ ] Рассказать существующие гипотезы происхождения WSP, отделив подтверждённые от предположений → [[Research Questions]], [[WSP Replications and Limitations]]
- [ ] Объяснить PCA и связь с SVD на доске → [[PCA and SVD]]
- [ ] Математически объяснить nuisance direction removal → [[Orthogonal Projections and Subspaces]], [[AudioWSP — Weight Surgery]]
- [ ] Объяснить task-orthogonal weight surgery → [[AudioWSP — Weight Surgery#Block 2A — QR task-orthogonal null-space surgery]]
- [ ] Объяснить GEVD и его применение в AudioWSP → [[Generalized Eigenvalue Decomposition]]
- [ ] Вывести constrained ridge regression для OFP → [[Least Squares and Constrained Optimization]], [[AudioWSP — One-Forward-Pass Optimizer]]
- [ ] Рассказать результаты всех шести блоков → [[AudioWSP — Main Paper]]
- [ ] Критически оценить новизну, ограничения и методологию → [[AudioWSP — Critical Analysis]]
- [ ] Предложить применение к своим исследованиям (ASR / speaker ID / diarization) → [[Practical Experiments]], [[Seminar Outline#Part 6 — Implications for my research]]
