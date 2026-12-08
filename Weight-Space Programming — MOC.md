---
type: moc
tags: [wsp, moc]
created: 2026-12-07
seminar_date: 2026-12-15
fallback_date: 2026-12-22
---

# Weight-Space Programming — MOC

> [!abstract] Цель
> Семинар по **Weight-Space Programming for Audio Models** (Ishiki Labs).
> Плюс личный вопрос: *почему LLM вообще умеют читать, писать и редактировать веса?*
> Главный принцип: пять методов и три статьи понять до конца, двадцать работ по верхам не читать.

## 🧭 Planning
- [[Seminar Preparation Tracker]]: план по дням, бюджет времени, чек-лист готовности
- [[Reading Queue]]: все источники с приоритетами P0–P3 и критериями достаточного понимания
- [[Seminar Outline]]: структура доклада
- [[Research Backlog]]: темы, которые **не** нужны до семинара

## 🧪 WSP: origin and why it works
- [[Sparks of Weight-Space Programming]]: P0, первичная работа
- [[Historical Foundations of Weight-Space Programming]]: P0-минимум ≤ 30 min; Software 2.0, FWP, Tracr; кто пишет веса
- [[WSP Replications and Limitations]]: P0 (Turing replication) + P1 (generalization, critique)
- [[Research Questions]] (alias: *Why Can LLMs Program Weights?*): 10 центральных вопросов

## 📐 Math foundations
- [[PCA and SVD]]: P0
- [[Orthogonal Projections and Subspaces]]: P0
- [[Least Squares and Constrained Optimization]]: P0 (ridge, Lagrange, Woodbury)
- [[Generalized Eigenvalue Decomposition]]: P1, но нужно для Block 2

## 🎧 AudioWSP
- [[AudioWSP — Main Paper]]: обзор, все 6 блоков, карта источников и кода
- [[AudioWSP — Weight Surgery]]: Blocks 1–2 (nuisance profiling, null-space и GEVD surgery)
- [[AudioWSP — One-Forward-Pass Optimizer]]: Block 4
- [[AudioWSP — Critical Analysis]]: новизна, методология, prior art (LEACE)

## 🔬 Hands-on
- [[Practical Experiments]]: NumPy-демо + опциональный эксперимент на speaker embeddings

---

## Concept → AudioWSP block map

Какое математическое понятие нужно для какого блока. ● = обязательно, ○ = полезно.

| Concept | B1 Sensitivity | B2 Surgery | B3 Context | B4 OFP | B5 Compression | B6 Pathways |
|---|---|---|---|---|---|---|
| [[PCA and SVD]] | ● | ● | | | ● | |
| [[Orthogonal Projections and Subspaces]] | ○ | ● | | ● | | |
| [[Generalized Eigenvalue Decomposition]] | | ● | | | ○ | |
| [[Least Squares and Constrained Optimization]] | | ● | ● | ● | | |

Пути обучения (читать сверху вниз):

```mermaid
graph LR
  PCA[PCA and SVD] --> B1[Block 1: Sensitivity]
  PROJ[Orthogonal Projections] --> B2[Block 2: Surgery]
  PCA --> B2
  GEVD[GEVD] --> B2
  LSQ[Least Squares & Constraints] --> B4[Block 4: OFP]
  PROJ --> B4
  PCA --> B5[Block 5: Compression]
  LSQ --> B2
  B1 --> B2 --> B4
```

## Legend
- `source_type`: **primary** (оригинальное исследование) · **replication** · **critique** · **prior-art** · **secondary** (обзоры, видео-пересказы) · **tutorial** (учебные материалы)
- `status`: `not-started` → `reading` / `learning` → `done` / `can-explain`
- Шаблоны: [[Paper Note Template]], [[Concept Note Template]]
