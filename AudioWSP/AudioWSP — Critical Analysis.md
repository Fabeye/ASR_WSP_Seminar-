---
type: analysis
title: AudioWSP — Critical Analysis
priority: P0 (+ LEACE P1)
status: not-started
tags: [audiowsp, critique]
---

# AudioWSP — Critical Analysis

↑ [[AudioWSP — Main Paper]] · [[Research Questions]] (Q6–Q10)

> [!info] Цель
> Отделить три вещи: (1) **что нового** математически, (2) **что нового** в процессе (LLM-агент), (3) **насколько убедительны** эксперименты.
> **Достаточное понимание:** могу за 5 минут дать сбалансированную оценку с конкретными аргументами "за" и "против".

## Headline claims to verify
*Цифры взяты из math doc @93417c4 как утверждения авторов, не как факты.* Дополни из HF-страницы.

| Claim | Block | Сравнивается с | Что нужно проверить | Verdict |
|---|---|---|---|---|
| Naive nuisance removal стирает ~22% task signal, task-orthogonal: 0.0% | 2A | naive projection | Как измерен "task signal"? Только в $Q_{\text{task}}$? | |
| Noisy ASR WER 8.09% → 6.87% (GEVD r=96), full ridge 7.81% | 2B | baseline, full ridge | Какие 4 бенчмарка? Где выбран r? | |
| OFP: 4.12% unseen macro EER за 0.19 s vs AdamW 25 epochs (6.95%) | 4 | AdamW, SGD | Та же objective? constraints? tuning? | |
| OT-SVD: Wav2Vec2-Large 2.23× compression, WER 5.04% vs ASVD 6.45%, Wanda 11.25% | 5 | SVD, ASVD, Wanda | Без fine-tuning? Одинаковая compression ratio? | |
| ASR 13.31B checkpoint: 3.75% mean WER на 10 datasets | 6 | Open ASR Leaderboard | Сколько от WSP, сколько от ансамбля backbones? | |

## Methodology checklist
- [ ] **Data split:** откуда practice / calibration данные, пересекаются ли они с test (speakers, generators, codecs)?
- [ ] **Hyperparameter selection:** ранги (16, 96, 384), $\lambda$, $\epsilon$, $\gamma$: выбраны на dev или на test?
- [ ] **Baselines:** сильные ли? Есть ли baseline "обычная data augmentation + fine-tuning"? → [[AudioWSP — One-Forward-Pass Optimizer#Fairness of AdamW comparison]]
- [ ] **Variance:** seeds, доверительные интервалы?
- [ ] **Ablations:** вклад каждого блока отдельно?
- [ ] **Reproducibility:** признаки грузятся из `/dev/shm`; можно ли воспроизвести без них? `reproduce_all_figures.py` воспроизводит **цифры** или **иллюстрации** на синтетике?
- [ ] **LLM-агент:** документирован ли процесс? Сколько итераций, сколько неудачных попыток? (логи: `exp1_unseen_generators/runs/`)
- [ ] **Unseen conditions:** насколько тестовые аугментации отличаются от тех, по которым строили nuisance subspace?

## Novelty matrix
| Компонент | Классический аналог / prior art | Что нового в AudioWSP? | Нужен ли LLM? |
|---|---|---|---|
| Paired-difference nuisance profiling | | | |
| Task-orthogonal null-space projection | LEACE, INLP, ... | | |
| GEVD signal/nuisance | LDA, GEV beamformer | | |
| Multi-tap + lifting | Δ/ΔΔ features, kernel features | | |
| OFP (constrained weighted ridge) | LCMV / Capon, constrained LS | | |
| Activation-aware low-rank compression | ASVD, SVD-LLM, ... | | |
| Consensus decoding | ROVER, MBR | | |
| **Процесс:** LLM-агент нашёл эти блоки | — | | |

→ итог в [[Research Questions#Q6 — WSP vs classical linear algebra|Q6]], [[Research Questions#Q7 — What needs an LLM|Q7]]

## Prior art: LEACE

> [!info] Source
> - **LEACE: Perfect Linear Concept Erasure in Closed Form** (NeurIPS 2023), https://arxiv.org/abs/2306.03819
> - **Type:** prior-art, peer-reviewed · **Priority:** P1 · **Time:** 30–45 min
> - **Читать:** abstract, introduction, method, основные иллюстрации
> - **Цель:** понять, какие идеи существовали до WSP и какую новую роль играет LLM

- **Linear concept erasure: определение** (что значит "линейно невозможно предсказать концепт"?):
- **Closed-form projection:** вид преобразования:
- **Минимизация повреждения representations:** в какой норме?
- **Ограничения линейного определения "отсутствия информации":**

| | LEACE | AudioWSP 2A null-space | AudioWSP 4 OFP |
|---|---|---|---|
| Что удаляется | концепт $z$ (labels) | nuisance drift directions | использование nuisance readout'ом |
| Нужны labels концепта? | | | |
| Нужны парные примеры? | | | |
| Гарантия | | | |
| Где применяется | representation | веса backbone | readout |

## Arguments: for / against
### Сильные стороны
-
### Слабые стороны
-
### Что я бы попросил авторов показать
-

## My overall verdict
<!-- 3–5 предложений для финального слайда. -->

## Relevance to seminar
→ [[Seminar Outline#Part 5 — Critical assessment]]
