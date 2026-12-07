---
type: paper-cluster
title: WSP Replications and Limitations
priority: P0 (§1) / P1 (§2–3)
status: not-started
tags: [wsp, paper, replication, critique]
---

# WSP Replications and Limitations

↑ [[Weight-Space Programming — MOC]] · ← [[Sparks of Weight-Space Programming]] · → [[Research Questions]]

Три работы, которые проверяют [[Sparks of Weight-Space Programming|Sparks]]: независимая репликация (P0), систематический бенчмарк (P1), критика (P1).

| # | Work | Type | Priority | Главный вопрос |
|---|---|---|---|---|
| 1 | Turing Institute replication | replication | **P0** | Компиляция или угадывание? Откуда способность? |
| 2 | Generalization, Explainability and Limitation of WSP | primary + benchmark | P1 | Обобщение или знакомые шаблоны? |
| 3 | Reason or memorization on steroids? | critique | P1 | Интерпретация или правдоподобная догадка? |

---

## 1. Turing Institute replication (P0)

> [!info] Source
> - **Title:** Replicating and Extending Weight-Space Programming: Frontier LLMs Compile Programs into Weights and Read Input Layers
> - **Link:** https://arxiv.org/html/2611.21449v1 · Alan Turing Institute, 16 Nov 2026
> - **Type:** independent replication · **Time:** 45–60 min
> - **Читать только:** §2.1, §2.1.1, §2.2, §3.1, §3.2, §7
> - **Достаточное понимание:** см. [[Reading Queue#WSP origin]]

> [!warning] Не считать происхождение способности WSP окончательно объяснённым.

### Research question

### Core idea
<!-- Тезис из заголовка: "compile programs into weights" и "read input layers". Что это значит своими словами? -->

### §2.1 How are the models doing this?
- LLM **угадывает** веса или **компилирует алгоритм** в веса? Какое наблюдение это различает?
-

### §2.1.1 Decompiling network weights back into code
- Почему сгенерированные сети такие **разреженные**?
- Почему их можно **декомпилировать** обратно в Python? Что это говорит о процессе генерации?
-

### §2.2 Where this ability might come from
| Hypothesis | Аргумент авторов | Подтверждено экспериментом? | Мой комментарий |
|---|---|---|---|
| Pretraining (код, математика, статьи с весами) | | | |
| Coding capabilities | | | |
| Reasoning | | | |
| RL post-training | | | |
| *другое:* | | | |

→ перенести итог в [[Research Questions#Q1 — Origin|Q1]]

### §3.1 Writing weights works best when there is a program to compile
- Почему MNIST-классификация значительно сложнее для WSP?
- Где граница "есть программа / нет программы"? → [[Research Questions#Q4 — Algorithmic functions|Q4]], [[Research Questions#Q5 — Algorithm vs data|Q5]]

### §3.2 Reading weights is mostly reading the input layer
- Какая статистика первого слоя выдаёт информацию о тренировочных данных?
- Если LLM "читает" в основном первый слой, что это говорит про заявления Sparks о чтении весов?
- 🎧 Аналогия для аудио: что видно в первом слое wav2vec2 / XLS-R (CNN feature encoder)?

### §7 Limitations
- **Заявлено авторами:**
- **Замечено мной:**

### Facts vs. interpretation
| Утверждение | Факт / гипотеза авторов / моя гипотеза | Где |
|---|---|---|
| | | |

### My understanding

---

## 2. Generalization, Explainability and Limitation of WSP (P1)

> [!info] Source
> - **Link:** https://arxiv.org/abs/2611.37841 · 27 Nov 2026 · benchmark: https://github.com/StanfordBioinformatics/WEBench
> - **Type:** primary + benchmark · **Time:** 40–60 min, выборочно
> - **Главный вопрос:** WSP обобщается или опирается на знакомство LLM с типичными архитектурами и математическими шаблонами?

- **Generalization на непривычные архитектуры:**
- **Аналитически разрешимые vs data-dependent задачи:**
- **Когда WSP ошибается:**
- **Роль ошибочных предположений:**
- **Агентный WSP vs генерация весов в одном ответе:**
- **Ограничения methodology бенчмарка:**
- **Граница reasoning ↔ знание из данных:** → [[Research Questions#Q5 — Algorithm vs data|Q5]]

---

## 3. Reasoning or memorization? (P1)

> [!info] Source
> - **Title:** Can an LLM Actually Reason and Program about Neural Network's Weights or is it just memorization on steroids?
> - **Link:** https://arxiv.org/abs/2611.08070 · 5 Nov 2026
> - **Type:** critique · **Time:** 25–40 min

> [!caution] Scope
> Работа в основном про **Claude Opus 5.5** и **чтение** весов. Не переносить выводы автоматически на другие модели и на writing / editing.

- **Weight-flow reasoning vs local arithmetic:**
- **Dataset priors:**
- **Memorization:**
- **Ошибки интерпретации знакомых архитектур:**
- **Label permutation experiments:** что они показывают? (это ключевой контроль, разобрать подробно)
- **Как отличить интерпретацию от правдоподобного предположения?** Какой контроль я бы предложил сам?

→ [[Research Questions#Q3 — Understanding vs recognition|Q3]]

---

## Synthesis: три работы вместе
<!-- Заполнить после всех трёх. Где они согласны? Где противоречат? Что осталось непроверенным? -->

| Вопрос | Sparks | Turing | Generalization | Critique |
|---|---|---|---|---|
| WSP = компиляция алгоритмов? | | | | |
| Чтение весов = чтение input layer? | | | | |
| Работает на data-dependent задачах? | | | | |
| Обобщается на новые архитектуры? | | | | |

## Relevance to seminar
→ [[Seminar Outline#Part 2 — Why can LLMs do this?]]
