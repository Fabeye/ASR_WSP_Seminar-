---
type: paper-section
title: AudioWSP — One-Forward-Pass Optimizer (Block 4)
priority: P0
status: not-started
tags: [audiowsp, ofp, optimization]
---

# AudioWSP — One-Forward-Pass Optimizer

↑ [[AudioWSP — Main Paper]] · math: [[Least Squares and Constrained Optimization]] · [[Orthogonal Projections and Subspaces]] · ← [[AudioWSP — Weight Surgery]]

> [!info] Scope
> Один из центральных блоков семинара.
> - Источники: HF-страница, Block 4 + подраздел *"How Is This Different From Standard Data Augmentation?"*; math doc, *Block 4*
> - Код: `solve_fpo1_woodbury_lcmv` ([one_pass_frontier_optimizer.py L190](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/one_pass_frontier_optimizer.py#L190)), бенчмарк [benchmark_fpo1_vs_backprop.py](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/benchmarks/benchmark_fpo1_vs_backprop.py)
> - **Достаточное понимание:** вывожу constrained ridge через Lagrange **сам**, сопоставляю с формулой авторов и могу ответить на вопрос "это честное сравнение с AdamW?"

## Concepts
- **Shortcut learning:**
- **Spurious correlations** (🎧 пример: codec/channel ↔ label в deepfake-датасетах):
- **Frozen feature extraction:** что именно заморожено?
- Почему ограничение $C_{\text{aug}}^Tw=0$ **гарантирует**, что readout не использует nuisance directions (линейно)?

## Target problem
$$
\min_w \|\Phi w-y\|_{\Pi}^{2}+\lambda\|w\|^{2} \quad\text{s.t.}\quad C_{\text{aug}}^Tw=0
$$

## My derivation
<!-- Сделай в [[Least Squares and Constrained Optimization#4. Equality-constrained ridge (Lagrange multipliers)]], сюда перенеси только итог. -->
$$
w^* = \;?
$$

## Authors' formulation (math doc, Block 4), для сверки
$$
A = R^TR+\lambda I_D,\qquad
W_{\text{LCMV}} = A^{-1}D_K - A^{-1}C_J\left(C_J^TA^{-1}C_J+\epsilon I_J\right)^{-1}C_J^TA^{-1}D_K
$$
плюс Woodbury для $A^{-1}V$.

| Символ | Shape | Что это | Аналог в моём выводе |
|---|---|---|---|
| $R$ | $M\times D$ | low-rank covariance factor | |
| $D_K$ | $D\times K$ | task / generator mean-shift vectors | |
| $C_J$ | $D\times J$ | nuisance drift constraints | $C_{\text{aug}}$ |
| $\pi_i$ | scalar | "Boltzmann-focal" sample weights | $\Pi$ |
| $\epsilon$ | scalar | | |

- [ ] Совпадает ли мой $w^*$ с $W_{\text{LCMV}}$? Если нет, чем отличается правая часть?
- [ ] При $\epsilon>0$ ограничение выполняется точно?
- [ ] Откуда $C_J$: тот же $U_{\text{nuis}}$ из [[AudioWSP — Weight Surgery|Block 1]]?

## Verification checklist (по коду и тексту)

### "One forward pass": что это значит
- [ ] Что считается за "1 pass"? Только накопление статистик $\Phi^T\Pi\Phi$, $D_K$, $C_J$? А извлечение признаков?
- [ ] Веса $\pi_i$ зависят от margin $m_i$, а margin от чего? Нужен ли для этого предварительный классификатор / ещё один проход?
- [ ] Парные nuisance-примеры для $C_J$: входят ли их forward passes в "один проход"?

### Data
- [ ] Сколько train / calibration examples? (в бенчмарке видны: train 12,371; V3_DEV 3,199; ASV5_MC 2,400; Tel 960; held-out 1,200; **проверить**, что из этого используется для fit, а что для eval)
- [ ] Не пересекаются ли данные для $C_J$ с evaluation? ("EvalFirewall" в harness: что он проверяет?)
- [ ] Признаки грузятся из `/dev/shm/...npy`, в репозитории их нет. Воспроизводимо ли без них?

### Fairness of AdamW comparison
- [ ] `run_backprop_experiment` ([L88](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/benchmarks/benchmark_fpo1_vs_backprop.py#L88-L126)): какая loss? Есть ли там constraint / nuisance-информация / те же sample weights?
- [ ] В том же скрипте есть 1-pass baselines (*Diagonal Fisher LDA*, *Woodbury Ridge / Full LDA*). Сравни OFP с **ними**. Это отделяет эффект closed form от эффекта constraint.
- [ ] Время: 0.19 s (OFP) vs N эпох AdamW. Что включено в замер, что нет?
- [ ] Подбор гиперпараметров (lr, wd, epochs) для AdamW vs для OFP ($\lambda$, $\epsilon$, focal params): одинаково ли тщательно?

### Как выглядело бы честное сравнение?
<!-- Подсказка для размышления (не вывод): что если запустить AdamW на ТОЙ ЖЕ objective (weighted ridge) + ТОТ ЖЕ constraint (через проекцию градиента на null(C^T) или через репараметризацию w = P_⊥ v). Сойдётся ли он к тому же w*? Если да, что тогда остаётся от заявленного выигрыша по качеству? -->

### Высокая размерность
- [ ] При $D$ = (сколько? multi-tap + lifting) как решается система? Woodbury: какая матрица фактически обращается?
- [ ] Cholesky / solve или явная inverse в коде?

## Comparison with data augmentation
| | Data augmentation + SGD | OFP constraint |
|---|---|---|
| Как nuisance входит в обучение | | |
| Гарантия инвариантности | | |
| Линейная / нелинейная | | |
| Стоимость | | |

## Key result

## Weak spots / my critique
→ перенести главное в [[AudioWSP — Critical Analysis#Methodology checklist]]

## Questions I should be able to answer
- [ ] Вывести $w^*$ через Lagrange multipliers на доске
- [ ] Почему constraint, а не penalty?
- [ ] Что значит "one forward pass" у авторов (точно)
- [ ] Что заморожено, сколько данных
- [ ] Почему сравнение с AdamW (не)честное и как сделать честное
- [ ] Связь с LCMV beamformer
