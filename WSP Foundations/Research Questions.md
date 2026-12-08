---
type: questions
aliases: ["Why Can LLMs Program Weights?"]
status: open
tags: [wsp, research-questions]
---

# Research Questions

*alias: Why Can LLMs Program Weights?*

↑ [[Weight-Space Programming — MOC]] · источники: [[Sparks of Weight-Space Programming]], [[WSP Replications and Limitations]], [[AudioWSP — Critical Analysis]] · история: [[Historical Foundations of Weight-Space Programming]]

> [!warning] Возможность ≠ объяснение
> Software 2.0, fast weight programmers и Tracr показывают, что программировать веса **можно**. Но объяснить, почему это умеет LLM общего назначения, они **не могут**: каждого из этих авторов весов строили или обучали именно для этой задачи. Не использовать их как ответ на Q1 / Q2. → [[Historical Foundations of Weight-Space Programming]]

> [!important] Правила
> - Возвращаться сюда после каждого источника.
> - Для каждого вопроса разделять шесть полей. Не смешивать *established* и *hypotheses*.
> - Вопрос не закрыт только потому, что найдено правдоподобное объяснение. Закрывать (`status: closed`) только при наличии evidence.
> - Каждое утверждение помечать источником: `[Sparks]`, `[Turing §x]`, `[Gen]`, `[Crit]`, `[AudioWSP Bx]`, `[me]`.

## Summary board
| # | Question | Status | Главный источник | Уверенность (0–3) |
|---|---|---|---|---|
| Q1 | Origin: pretraining / post-training | open | Turing §2.2 | |
| Q2 | Composition of skills | open | Turing §2.1 | |
| Q3 | Understanding vs recognition | open | Crit, Turing §3.2 | |
| Q4 | Algorithmic functions | open | Turing §3.1, Gen | |
| Q5 | Algorithm vs data | open | Gen, Turing §3.1 | |
| Q6 | AudioWSP vs classical linear algebra | open | AudioWSP, LEACE | |
| Q7 | What needs an LLM | open | AudioWSP | |
| Q8 | Complement to gradient descent | open | AudioWSP B4 | |
| Q9 | LLM as reasoning-based optimizer | open | Sparks, AudioWSP | |
| Q10 | Transferability of edits | open | AudioWSP B2, B6 | |

---

# Part A: Why can LLMs program weights?

## Q1 — Origin
**Почему next-token prediction и post-training приводят к появлению WSP?**
- **Established findings:**
- **Authors' hypotheses:**
- **My hypotheses:** <!-- записать ДО чтения Turing §2.2, потом сравнить -->
- **Counterarguments:**
- **Open questions:**
- **Evidence needed:** <!-- какой эксперимент различил бы гипотезы? напр. base vs post-trained checkpoint одной модели -->

## Q2 — Composition of skills
**Является ли WSP результатом композиции математических и программистских навыков?**
- **Established findings:**
- **Authors' hypotheses:**
- **My hypotheses:**
- **Counterarguments:**
- **Open questions:**
- **Evidence needed:**

## Q3 — Understanding vs recognition
**Может ли LLM действительно понимать распределённые representations или только распознавать знакомые структуры?**
- **Established findings:**
- **Authors' hypotheses:**
- **My hypotheses:**
- **Counterarguments:**
- **Open questions:**
- **Evidence needed:** <!-- что дают label permutation experiments? -->
<!-- ориентир: Sparks Exp. 3, где Astra находит метод Elhage et al. «без подсказки». Как отличить переоткрытие от припоминания из pretraining? -->


## Q4 — Algorithmic functions
**Насколько применим WSP, когда функцию можно выразить алгоритмически?**
<!-- ориентир: Tracr как формальный эталон «программа → веса» → [[Historical Foundations of Weight-Space Programming#3. Tracr — Compiled Transformers as a Laboratory for Interpretability (2023)|Tracr]] -->
- **Established findings:**
- **Authors' hypotheses:**
- **My hypotheses:**
- **Counterarguments:**
- **Open questions:**
- **Evidence needed:**

## Q5 — Algorithm vs data
**Где проходит граница между знанием алгоритма и знанием, которое можно получить только через опыт и данные?**
- **Established findings:**
- **Authors' hypotheses:**
- **My hypotheses:** <!-- подсказка: в AudioWSP LLM не "знает" nuisance-направления, они берутся из статистики парных примеров. Где здесь алгоритм, а где данные? -->
- **Counterarguments:**
- **Open questions:**
- **Evidence needed:**

---

# Part B: AudioWSP and beyond

## Q6 — WSP vs classical linear algebra
**Насколько WSP в AudioWSP отличается от LLM-assisted application of classical linear algebra?**
- **Established findings:** <!-- [AudioWSP TL;DR]: LLM-агент с Python sandbox итеративно смотрел на ошибки, писал код редактирования весов и проверял результат, после чего "converged on six reusable building blocks". Сами блоки: QR, eig, GEVD, ridge, LCMV, SVD. -->
- **Authors' hypotheses:**
- **My hypotheses:**
- **Counterarguments:**
- **Open questions:** насколько агентный процесс документирован? есть ли логи агента? (в репо есть `exp1_unseen_generators/runs/`, стоит заглянуть)
- **Evidence needed:**

## Q7 — What needs an LLM
**Какие части AudioWSP принципиально невозможны без LLM?**
- **Established findings:**
- **Authors' hypotheses:**
- **My hypotheses:**
- **Counterarguments:**
- **Open questions:**
- **Evidence needed:** <!-- ablation: человек-исследователь + тот же sandbox без LLM? -->

## Q8 — Complement to gradient descent
**Может ли WSP дополнять gradient descent вместо его замены?**
- **Established findings:**
- **Authors' hypotheses:**
- **My hypotheses:**
- **Counterarguments:**
- **Open questions:**
- **Evidence needed:**

## Q9 — LLM as optimizer
**Может ли LLM выступать в качестве reasoning-based optimizer?**
<!-- ориентир: в Software 2.0 автор весов — оптимизатор, в FWP — обученная сеть → [[Historical Foundations of Weight-Space Programming]] -->
- **Established findings:**
- **Authors' hypotheses:**
- **My hypotheses:**
- **Counterarguments:**
- **Open questions:**
- **Evidence needed:**

## Q10 — Transferability
**Насколько переносимы найденные weight edits между моделями, задачами и доменами?**
- **Established findings:**
- **Authors' hypotheses:**
- **My hypotheses:**
- **Counterarguments:**
- **Open questions:** 🎧 перенос на speaker ID / diarization → [[Practical Experiments#Optional — audio experiment (speaker ID)]]
- **Evidence needed:**
