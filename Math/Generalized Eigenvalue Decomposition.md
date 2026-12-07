---
type: concept
title: Generalized Eigenvalue Decomposition
priority: P1 (но обязателен для Block 2B)
status: not-started
tags: [math, gevd, eigendecomposition]
---

# Generalized Eigenvalue Decomposition

↑ [[Weight-Space Programming — MOC]] · ← [[PCA and SVD]] · → [[AudioWSP — Weight Surgery#Block 2B — GEVD projection surgery]]

> [!info] Sources
> - **Main:** [SciPy `scipy.linalg.eigh`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.eigh.html) (параметр `b`, generalized problem) + собственный разбор, 30–45 min
> - **Не нужно:** численные алгоритмы eigendecomposition.
> - **Достаточное понимание:** объясняю, почему GEVD максимизирует signal-to-nuisance ratio, и могу свести его к обычной eig через whitening.

> [!tip] 🎧 Знакомая территория
> Это та же математика, что у **LDA** (Fisher criterion) и **max-SNR / GEV beamformer** в multi-channel speech enhancement. Используй это как мост в докладе.

## Definition
$$
Av=\lambda v \qquad\text{vs}\qquad Av=\lambda Bv
$$

## Motivation
<!-- Почему PCA по Σ_signal недостаточно? Чего PCA "не видит"? -->

## Geometric intuition
<!-- Два эллипса (signal, noise). Направление, где signal-эллипс длинный, а noise-эллипс короткий. -->

## Formal formulation
$$
\max_v \frac{v^T\Sigma_{\text{signal}}v}{v^T\Sigma_{\text{noise}}v}
$$

## Step-by-step derivation
1. Rayleigh quotient: почему отношение инвариантно к масштабу $v$ → эквивалентная задача с ограничением $v^T\Sigma_{\text{noise}}v=1$
2. Лагранжиан → $\Sigma_{\text{signal}}v=\lambda\Sigma_{\text{noise}}v$
3. Смысл $\lambda_k$: значение отношения на $v_k$
4. **Whitening:** при $B=\Sigma_{\text{noise}}\succ0$
$$
\left(B^{-1/2}AB^{-1/2}\right)u=\lambda u,\quad v = \;?
$$
5. Ортогональность: $v_i^T B v_j = ?$. Ортогональны ли $v_i$ в обычном смысле?

## Conditions & regularization
- Почему нужна положительная определённость $B$?
- Что делать, если $\Sigma_{\text{noise}}$ вырождена (мало примеров, $N<D$)? → $B+\epsilon I$ (shrinkage). Как $\epsilon$ влияет на результат?
- `eigh(a, b)`: какие требования к `a` и `b`? В каком порядке возвращаются собственные значения?

## Dimensions of matrices
| Object | Shape | Meaning |
|---|---|---|
| $\Sigma_{\text{clean}}$ | $D\times D$ | |
| $\Sigma_{\text{nuis}}$ | $D\times D$ | |
| $V_r$ | $D\times r$ | |
| $P_r = V_rV_r^T$ | $D\times D$ | **проектор ли это**, если $V_r$ не ортонормированы? |

## Small numerical example
<!-- 2D: Σ_signal = diag(4,1), Σ_noise = [[2,1],[1,1]]. Сравнить top eigvec Σ_signal и top generalized eigvec. -->

## NumPy implementation
```python
import numpy as np
from scipy.linalg import eigh
# lam, V = eigh(S_signal, S_noise)
# проверка: S_signal @ V ≈ S_noise @ V @ diag(lam)
```

## Connection to AudioWSP
- [[AudioWSP — Weight Surgery#Block 2B — GEVD projection surgery|Block 2B]]: $\Sigma_{\text{clean}}v_k=\lambda_k\Sigma_{\text{nuis}}v_k$, оставляют $r=96$ направлений с $\lambda_k$ > 1 (по их утверждению)
  - Код: `GEVDProjectionSurgery.solve_gevd_residual_adapter` ([harness/audiowsp.py L523–582 @93417c4](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L523-L582))
  - Проверить: как именно оценивается $\Sigma_{\text{nuis}}$? Есть ли регуляризация? $V_{96}V_{96}^T$ при $B$-ортонормированных $V$ является ортогональным проектором или нет?
- [[AudioWSP — Main Paper#Block 5 — Weight Compression|Block 5]]: whitening через $\Sigma_{\text{joint}}^{1/2}$, тот же приём

## Common misconceptions
- [ ] Generalized eigenvectors ортогональны в евклидовом смысле.
- [ ] $\lambda_k>1$ значит "направление полезно для задачи". Нет, это сигнал/шум по **дисперсии**, а не по label information.
-

## Questions I should be able to answer
- [ ] Чем $Av=\lambda Bv$ отличается от $Av=\lambda v$?
- [ ] Почему GEVD максимизирует отношение дисперсий? Вывод
- [ ] Сведение к обычной eig через whitening
- [ ] Зачем PD и регуляризация $B$
- [ ] Связь с LDA / GEV beamformer
- [ ] Как это использовано в Block 2B и какой порог выбран
