---
type: experiments
priority: P0 (NumPy demo) / optional (audio)
status: not-started
tags: [experiments, numpy]
code_dir: Experiments/code
---

# Practical Experiments

↑ [[Weight-Space Programming — MOC]] · math: [[PCA and SVD]] · [[Orthogonal Projections and Subspaces]] · [[Least Squares and Constrained Optimization]]

> [!tip] Код класть в `Experiments/code/`, картинки в `Experiments/figures/`, сюда вставлять `![[...png]]` и выводы.
> Цель: **иллюстрации для семинара**, а не библиотека. Каждая картинка должна отвечать на один вопрос.

## Mandatory — NumPy PCA / projection demo
**Бюджет:** 60–90 min. При нехватке времени только пункты 1–6.

| # | Step | Что проверить (sanity check) | Слайд? | ✔ |
|---|---|---|---|---|
| 1 | 2D данные с коррелированными признаками | $\hat\Sigma$ ≈ заданная $\Sigma$ | | [ ] |
| 2 | PCA через `eigh` ковариации | собственные значения отсортированы, $V^TV=I$ | | [ ] |
| 3 | PCA через SVD центрированных данных | совпадение с п.2 **до знака**; $\lambda_i = s_i^2/(N-1)$ или $/N$? | | [ ] |
| 4 | Визуализация principal directions | стрелки длиной $\propto\sqrt{\lambda_i}$ | ✔ | [ ] |
| 5 | Projection onto a nuisance direction | $P^2=P$, $P^T=P$ численно | | [ ] |
| 6 | Orthogonal removal: $h' = (I-uu^T)h$ | $u^Th' \approx 0$ | ✔ | [ ] |
| 7 | Наивная проекция теряет task info | task direction $t$ не ⟂ $u$; сравнить accuracy линейного классификатора до/после наивной и task-orthogonal проекции | ✔✔ | [ ] |
| 8 | Constrained ridge на synthetic data | train: label коррелирует с nuisance; test: корреляция сломана. Ridge vs constrained ridge на test | ✔✔ | [ ] |

### Synthetic setup для 7–8 (предложение)
- $h = a\,t + b\,u + \text{noise}$, где $y$ зависит от $a$; на **train** $b$ коррелирует с $y$ (shortcut), на **test** нет.
- Угол между $t$ и $u$: параметр (0°…90°). Хорошая картинка: accuracy vs угол для naive / task-orthogonal.

### Results
<!-- ![[Experiments/figures/...png]] -->

### Takeaways для доклада
-

---

## Optional — audio experiment (speaker ID)
**Только если останется время** (или после переноса на 22 Dec). Цель: не обязательно улучшить EER, а проверить, **переносится ли идея** AudioWSP на speaker ID и потенциально на diarization. → [[Research Questions#Q10 — Transferability|Q10]]

### Protocol
1. [ ] 100–200 записей с speaker labels. Датасет: ______
2. [ ] Split: **calibration** (для nuisance subspace) ⟂ **evaluation**, без пересечения по файлам. Пересечение по спикерам: решить и записать.
3. [ ] Аугментация: telephone filter 300–3400 Hz + resample 8 kHz (→ 16 kHz обратно для модели)
4. [ ] Speaker embeddings: модель ______ (ECAPA / WavLM-SV / pyannote embedding), слой ______
5. [ ] $\Delta e_i = e_{\text{tel}}(x_i) - e_{\text{clean}}(x_i)$ **только на calibration**
6. [ ] SVD → top-k nuisance directions; график explained variance
7. [ ] Удаление: naive vs task-orthogonal (task basis = ? напр. LDA-направления по спикерам на calibration)
8. [ ] Метрики: intra- / inter-speaker cosine similarity (clean–clean, clean–tel, tel–tel); EER до/после
9. [ ] Абляция по $k$

> [!warning] Не использовать evaluation-примеры для вычисления nuisance subspace.

### Results table
| Condition | k | Intra cos | Inter cos | EER clean–tel | EER tel–tel |
|---|---|---|---|---|---|
| Baseline | – | | | | |
| Naive removal | | | | | |
| Task-orthogonal | | | | | |

### Interpretation
- Работает / не работает, почему:
- Что это говорит о diarization (mixed-channel meetings)?
