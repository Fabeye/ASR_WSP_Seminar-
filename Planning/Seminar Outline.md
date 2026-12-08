---
type: outline
seminar_date: 2026-12-15
duration_min: # уточнить
status: draft
tags: [seminar, outline]
---

# Seminar Outline

↑ [[Weight-Space Programming — MOC]] · [[Seminar Preparation Tracker]]

> [!note] Длительность не указана в брифе
> Тайминг ниже рассчитан на **60 min** (≈45 min доклад + 15 min обсуждение). Пересчитай, когда узнаешь формат.
> Принцип: глубина на Blocks 1, 2, 4 и математике; Blocks 3, 5, 6 обзорно.

## Storyline (одной фразой)
<!-- Сформулируй после чтения P0. Шаблон: "LLM-агенты начали ___; AudioWSP показывает ___ на аудио; математически это ___; открытый вопрос: ___". -->

## Part 0 — Hook
*⏱ 2 min*
- [ ] Аудио-пример: clean / MP3 / telephone (в репо есть `docs/audio/*.wav`)
- [ ] Вопрос к аудитории:

## Part 1 — What is Weight-Space Programming?
*⏱ 6 min*
Source: [[Sparks of Weight-Space Programming]], [[Historical Foundations of Weight-Space Programming]]
- [ ] Исторический контекст: таблица четырёх парадигм «кто пишет веса» (1 слайд, ~1 min, уложить в 6 min части)
- [ ] Определение
- [ ] Reading / writing / editing: по одному примеру
- [ ] WSP vs gradient descent (таблица)
- [ ] Факт vs интерпретация

## Part 2 — Why can LLMs do this?
*⏱ 6 min*
Source: [[WSP Replications and Limitations]], [[Research Questions]] Q1–Q5
- [ ] "Compile programs into weights": разреженность, декомпиляция
- [ ] "Reading = reading the input layer"
- [ ] Гипотезы происхождения: таблица *established / hypothesis / open*
- [ ] Оговорка: FWP и Tracr показывают, что программировать веса можно, но не объясняют, откуда это у LLM ([[Historical Foundations of Weight-Space Programming]])
- [ ] Где WSP ломается (MNIST, data-dependent tasks)

## Part 3 — Math toolkit
*⏱ 10 min, на доске*
- [ ] PCA: центрирование → $\max v^T\Sigma v$ → $\Sigma v = \lambda v$ → explained variance → SVD ([[PCA and SVD]])
- [ ] Projections: $UU^T$, $I-UU^T$, вшивание в $W$ ([[Orthogonal Projections and Subspaces]])
- [ ] GEVD: Rayleigh quotient для двух ковариаций ([[Generalized Eigenvalue Decomposition]])
- [ ] Constrained ridge: Lagrange → KKT → $w^*$ ([[Least Squares and Constrained Optimization]])
- [ ] Картинки из [[Practical Experiments]]

## Part 4 — AudioWSP
*⏱ 15 min*
Source: [[AudioWSP — Main Paper]]
- [ ] Setup: две задачи, LLM-агент + sandbox, six building blocks (1 min)
- [ ] Block 1: paired differences → nuisance directions (3 min) [[AudioWSP — Weight Surgery]]
- [ ] Block 2: naive vs task-orthogonal; GEVD (4 min)
- [ ] Block 3: multi-layer, temporal differences (1 min)
- [ ] Block 4: OFP, вывод + сравнение с AdamW (4 min) [[AudioWSP — One-Forward-Pass Optimizer]]
- [ ] Block 5: activation-aware compression (1 min)
- [ ] Block 6: pathways / consensus (1 min)

## Part 5 — Critical assessment
*⏱ 4 min*
Source: [[AudioWSP — Critical Analysis]]
- [ ] Novelty matrix: что классика, что ново
- [ ] Methodology concerns (топ-3)
- [ ] Роль LLM: [[Research Questions#Q6 — WSP vs classical linear algebra|Q6]] / [[Research Questions#Q7 — What needs an LLM|Q7]]

## Part 6 — Implications for my research
*⏱ 2 min*
- [ ] Speaker ID / diarization: channel robustness через nuisance subspace ([[Practical Experiments#Optional — audio experiment (speaker ID)]])
- [ ] ASR: telephone / codec robustness без fine-tuning?
- [ ] WSP как дополнение к gradient descent ([[Research Questions#Q8 — Complement to gradient descent|Q8]])

## Part 7 — Discussion
*⏱ 15 min*
Вопросы для обсуждения:
1.
2.
3.

---

## Anticipated questions from audience
| Question | Short answer | Где подробнее |
|---|---|---|
| Чем это отличается от обычной data augmentation? | | [[AudioWSP — One-Forward-Pass Optimizer#Comparison with data augmentation]] |
| Зачем здесь LLM, если это линейная алгебра? | | [[AudioWSP — Critical Analysis#Novelty matrix]] |
| Это не просто LEACE / INLP? | | [[AudioWSP — Critical Analysis#Prior art: LEACE]] |
| Честно ли сравнение с AdamW? | | [[AudioWSP — One-Forward-Pass Optimizer#Fairness of AdamW comparison]] |
| Почему удаление направления не ломает модель? | | [[AudioWSP — Weight Surgery#What is protected, what is not]] |
| LLM правда "понимает" веса? | | [[Research Questions#Q3 — Understanding vs recognition|Q3]] |
| PCA vs SVD разностей: в чём разница? | | [[PCA and SVD#Part III — Subtle cases]] |
| Это не то же самое, что hypernetworks / fast weights / Tracr? | | [[Historical Foundations of Weight-Space Programming]] |
| Делал ли кто-то WSP для аудио, кроме Ishiki? | | Magenta blog, P2 в [[Reading Queue#P2 — если успею или если семинар перенесут на 22 Dec]] |

## Slides checklist
- [ ] Слайды сделаны
- [ ] Формулы проверены на размерности
- [ ] Каждый числовой результат имеет ссылку на источник
- [ ] Факты и интерпретации визуально различаются
- [ ] Репетиция 1 (время: ___)
- [ ] Репетиция 2 (время: ___)
