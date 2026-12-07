---
type: paper-section
title: AudioWSP — Weight Surgery (Blocks 1–2)
priority: P0
status: not-started
tags: [audiowsp, surgery, nuisance]
---

# AudioWSP — Weight Surgery

↑ [[AudioWSP — Main Paper]] · math: [[PCA and SVD]] · [[Orthogonal Projections and Subspaces]] · [[Generalized Eigenvalue Decomposition]] · [[Least Squares and Constrained Optimization]]

> [!info] Scope
> Blocks 1–2: как найти nuisance-направления и как убрать их из весов, не задев задачу.
> - Источники: HF-страница, Blocks 1–2; math doc, разделы *Block 1* и *Block 2* (2A QR Null-Space, 2B/2C GEVD)
> - **Достаточное понимание:** на доске: парные разности → SVD → task-orthogonal projection → вшивание в $W$; GEVD как отбор направлений по signal/nuisance; и где всё это может сломаться.

---

## Block 1 — Augmentation sensitivity

### Setup
| Augmentation | Что физически меняет в сигнале | Ожидаемый эффект на hidden states | Задача (deepfake / ASR) |
|---|---|---|---|
| MP3 compression | | | |
| Telephone, 8 kHz (PSTN 300–3400 Hz) | | | |
| Neural codecs (Encodec и др.) | | | |
| Reverberation | | | |
| Background noise | | | |
| Gain changes | | | |

### Paired differences
$$
\Delta h=h_{\text{aug}}-h_{\text{clean}}, \qquad \Delta H^{(l)} \in \mathbb{R}^{T\times D}
$$
- Почему **парность** (тот же speaker, те же слова, те же фреймы) критична?
- Почему большая дисперсия **сама по себе** не доказывает, что направление является nuisance?
- Авторы пишут, что *"100% of $\Delta H^{(l)}$ is pure nuisance drift"*. При каком допущении это верно? $\Delta h$ зависит от $x$: может ли сдвиг от аугментации зависеть от **контента** (фонем, класса bona fide/spoof)? Что тогда?
- Как SVD / PCA по $\Delta H$ даёт nuisance directions → [[PCA and SVD#Part III — Subtle cases]]
- Центрируют ли авторы $\Delta H$? (проверить в `extract_task_orthogonal_nuisance_subspace`, [L136](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L136-L173))
- Какой слой профилируют и почему этот?

### ASR-specific: per-utterance normalization
- Почему деление на $\sigma_{\text{utt}}(f)$ в "мёртвых" после телефонного фильтра mel-бинах усиливает шум?
- Это ещё weight-space programming или уже изменение препроцессинга?

### Key result

### My notes

---

## Block 2A — QR task-orthogonal null-space surgery

### Problem
- Почему **наивное** удаление top-k направлений $\Delta H$ может уничтожить полезную информацию?

### Method
<!-- Заполни сам. Порядок шагов: task basis → QR → проекция ΔH → eig → U_nuis → правка W -->
1. Task directions $B_{\text{task}}$: **откуда** они берутся? (readout weights? class means?)
2. $Q_{\text{task}} = \mathrm{QR}(B_{\text{task}}^T)$
3. $\Delta_\perp = \;?$
4. $U_{\text{nuis}} = \;?$
5. $W_{\text{new}} = \;?$ (input- или output-side? см. [[Orthogonal Projections and Subspaces#Embedding the projection into a linear layer]])

### Dimensions
| Object | Shape | Откуда |
|---|---|---|
| $\Delta H$ | | |
| $B_{\text{task}}$ | | |
| $Q_{\text{task}}$ | | |
| $U_{\text{nuis}}$ | | |
| $W$ | | |

### What is protected, what is not
- Защищено: ...
- **Не гарантируется:** <!-- качество всей модели; информация вне Q_task; эффект на следующие нелинейные слои; ... -->
- Утверждение *"0.0% loss of task signal"*: относительно чего измерено?

### Key result

---

## Block 2B — GEVD projection surgery

### Problem
- Residual adapter $\Delta W$: восстанавливает $H_{\text{clean}}$ из $H_{\text{pert}}$. Почему ridge "по всем $D$ измерениям" вредит?

### Method
$$
\Sigma_{\text{clean}}v_k=\lambda_k\Sigma_{\text{nuis}}v_k
$$
- Что такое $\lambda_k$ здесь? → [[Generalized Eigenvalue Decomposition]]
- Как выбран ранг $r$? Порог $\lambda_k = 1$ или подобран на dev?
- Signal-to-nuisance variance ratio: какой "signal" имеется в виду, task или просто clean speech variance?
- Linear residual adapter: $h' = h + \Delta W h$? Вшивается ли он в веса без доп. операции?
- Как $\Delta W$ решается: ridge против $(H_{\text{clean}} - H_{\text{pert}})P_r$ → [[Least Squares and Constrained Optimization]]

### 2A vs 2B
| | 2A Null-space | 2B GEVD |
|---|---|---|
| Что делает с nuisance | удаляет | |
| Что использует о задаче | $Q_{\text{task}}$ | |
| Тип операции над $W$ | проекция | |
| Требует пар clean/aug? | | |
| Риск | | |

### Key result

---

## Questions I should be able to answer
- [ ] Почему $\Delta h$ (парная разность), а не PCA по $h_{\text{aug}}$?
- [ ] Почему большая дисперсия ≠ nuisance?
- [ ] Шаги 2A по памяти, с размерностями
- [ ] Почему наивная проекция вредит задаче (2D-картинка)
- [ ] GEVD в 2B: что максимизируется и как выбран ранг
- [ ] Чего surgery **не** гарантирует

## Connections
- [[AudioWSP — One-Forward-Pass Optimizer]]: тот же nuisance subspace, но как constraint на readout, а не как правка backbone
- [[AudioWSP — Critical Analysis#Prior art: LEACE]]: closed-form linear erasure, сравнить постановку
- [[Practical Experiments]]: 2D-демо наивной vs task-orthogonal проекции
