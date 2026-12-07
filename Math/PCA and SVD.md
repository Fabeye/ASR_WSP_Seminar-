---
type: concept
title: PCA and SVD
priority: P0
status: not-started
tags: [math, pca, svd]
---

# PCA and SVD

↑ [[Weight-Space Programming — MOC]] · → [[Orthogonal Projections and Subspaces]] · → [[Generalized Eigenvalue Decomposition]]

> [!info] Sources
> - **Main:** [StatQuest: PCA Step-by-Step](https://www.youtube.com/watch?v=FgakZw6K1QQ) (25–40 min) · [Brunton: SVD Overview](https://www.youtube.com/watch?v=gXbThCXjZFM) (20–30 min)
> - **Optional (P1):** [3B1B: Eigenvectors and eigenvalues](https://www.youtube.com/watch?v=PFDu9oVAE-g) (только если геометрия eig неясна)
> - **Достаточное понимание:** объясняю PCA на доске **без подглядывания в формулы**: от центрирования до explained variance и связи с SVD.

> [!note] На семинаре PCA объясняется заново
> Этот раздел станет отдельным куском доклада → [[Seminar Outline#Part 3 — Math toolkit]]

---

# Part I — PCA

## Definition

## Motivation
<!-- Зачем нужен PCA? Какой вопрос он отвечает про облако точек? -->

## Geometric intuition
<!-- Нарисуй: облако точек, центр, направление max дисперсии, проекции на него. -->

## Formal formulation
Данные $X \in \mathbb{R}^{N \times D}$ (строки = примеры).

**Центрирование:**
$$
\bar X = X - \mathbf{1}\mu^T, \qquad \mu = \tfrac{1}{N}X^T\mathbf{1}
$$

**Дисперсия вдоль единичного направления $v$:**
$$
\operatorname{Var}(\bar X v) = \;?
$$

**Covariance matrix:**
$$
\Sigma = \;?
$$

## Step-by-step derivation
### (a) Variance maximization
$$
\max_{\|v\|=1} v^T\Sigma v
$$
1. Лагранжиан:
2. Условие стационарности:
3. Получаем $\Sigma v = \lambda v$. Почему максимум достигается на **наибольшем** $\lambda$?
4. Второе направление: какое ограничение добавляется? Почему из него следует ортогональность?

### (b) Reconstruction error minimization
$$
\min_{U^TU=I_k} \|\bar X - \bar X U U^T\|_F^2
$$
- Покажи, что это эквивалентно (a). Подсказка: Pythagoras для $\bar X = \bar X UU^T + \bar X(I-UU^T)$ → [[Orthogonal Projections and Subspaces]]

### (c) Explained variance ratio
$$
\text{EVR}_k = \;?
$$

## Why principal components are orthogonal
<!-- Два аргумента: (1) симметричность Σ → spectral theorem; (2) последовательная максимизация с ограничением. -->

---

# Part II — SVD

## Definition
$$
X = U S V^T
$$
<!-- Brunton обозначает Σ; здесь S, чтобы не путать с ковариацией -->

## Dimensions of matrices
| Object | Shape (full) | Shape (economy, $N>D$) | Meaning |
|---|---|---|---|
| $X$ | $N\times D$ | | |
| $U$ | | | left singular vectors |
| $S$ | | | singular values |
| $V$ | | | right singular vectors |
| $\Sigma = \frac{1}{N}\bar X^T\bar X$ | | | covariance |

## Geometric intuition
<!-- rotate → scale → rotate. Что делает каждая из трёх матриц с единичной сферой? -->

## Why SVD works for rectangular matrices
<!-- в отличие от eig -->

## Connection to eigendecomposition
$$
X^TX = \;? \qquad XX^T = \;?
$$

## Connection to PCA
- Principal directions = ?
- Eigenvalues ковариации через singular values: $\lambda_i = \;?$
- Почему на практике PCA считают через SVD, а не через $\operatorname{eig}(\Sigma)$? (численная устойчивость, condition number)

## Truncated SVD / low-rank approximation
$$
X_k = U_k S_k V_k^T
$$
- Eckart–Young: в каком смысле $X_k$ оптимальна?
- → [[AudioWSP — Main Paper#Block 5 — Weight Compression|Block 5]]: почему для весов важна не только $\|W - W_k\|$, но и $\|(W - W_k)Z\|$ на реальных активациях $Z$?

---

# Part III — Subtle cases

## PCA of activations vs analysis of activation differences
Парные примеры: $\Delta h_i = h_{\text{aug}}(x_i) - h_{\text{clean}}(x_i)$, $\Delta H \in \mathbb{R}^{N\times D}$.

| | PCA of $H$ | SVD of $\Delta H$ (uncentered) | PCA of $\Delta H$ (centered) |
|---|---|---|---|
| Матрица, которую разлагаем | $\frac1N \bar H^T\bar H$ | $\frac1N \Delta H^T \Delta H$ | |
| Что измеряет | | second moment сдвига | |
| Учитывает средний сдвиг $\mathbb{E}[\Delta h]$? | | | |
| Когда это **не** стандартный PCA? | | | |

- Если аугментация даёт почти постоянный сдвиг (например, gain или фильтр), куда он попадает в uncentered и centered вариантах?
- В [[AudioWSP — Weight Surgery#Block 1 — Augmentation sensitivity|Block 1–2]] авторы используют $\frac1N \Delta_\perp^T\Delta_\perp$. Центрировано или нет? Проверь в `extract_task_orthogonal_nuisance_subspace`.

## Why top singular vectors of $\Delta H$ ≈ directions of sensitivity
<!-- Сформулируй, при каких допущениях это верно. Почему большая дисперсия ≠ nuisance без парной постановки? -->

---

## Small numerical example
<!-- 2D, 5 точек, руками: центрирование → Σ → eig → проекция -->

## NumPy implementation
→ [[Practical Experiments#Mandatory — NumPy PCA / projection demo]] (пункты 2–4)
```python
import numpy as np
# PCA via eig

# PCA via SVD

# assert: совпадают до знака
```

## Connection to AudioWSP
- [[AudioWSP — Weight Surgery#Block 1 — Augmentation sensitivity|Block 1]]: SVD парных разностей → nuisance directions
- [[AudioWSP — Weight Surgery#Block 2A — QR task-orthogonal null-space surgery|Block 2A]]: top-k eigvecs of $\frac1N\Delta_\perp^T\Delta_\perp$
- [[AudioWSP — Main Paper#Block 5 — Weight Compression|Block 5]]: truncated SVD весов, взвешенный ковариацией активаций

## Common misconceptions
- [ ] "PCA находит важные признаки." Нет: только направления большой дисперсии. Важны ли они для задачи, PCA не знает.
- [ ] Знак собственного вектора что-то значит.
-

## Questions I should be able to answer
- [ ] Зачем центрировать? Что будет без центрирования?
- [ ] Вывести $\Sigma v=\lambda v$ из максимизации дисперсии.
- [ ] Почему компоненты ортогональны?
- [ ] Почему max variance ⇔ min reconstruction error?
- [ ] Как получить PCA из SVD? Как связаны $\lambda_i$ и $s_i$?
- [ ] Когда SVD нецентрированных разностей ≠ PCA?
- [ ] Почему PCA по $H$ и SVD по $\Delta H$ отвечают на разные вопросы?
