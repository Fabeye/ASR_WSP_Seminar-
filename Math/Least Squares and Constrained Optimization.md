---
type: concept
title: Least Squares and Constrained Optimization
priority: P0
status: not-started
tags: [math, ridge, least-squares, lagrange]
---

# Least Squares and Constrained Optimization

↑ [[Weight-Space Programming — MOC]] · ← [[Orthogonal Projections and Subspaces]] · → [[AudioWSP — One-Forward-Pass Optimizer]]

> [!info] Sources
> - **Main:** [StatQuest: Ridge (L2) Regression](https://www.youtube.com/watch?v=Q81RR3yKn30) (30–45 min, с самостоятельным выводом) · [Strang L16](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-16-projection-matrices-and-least-squares/) (normal equations)
> - **Достаточное понимание:** на доске вывожу OLS → ridge → weighted ridge → ridge с equality constraint (Lagrange) и объясняю, почему для frozen features это closed form, а для глубокой сети нет.

## Definition

## Motivation
<!-- Почему closed form возможен для линейного readout на frozen features? -->

## Geometric intuition
<!-- OLS = проекция y на column space X. Ridge = ? Constraint = ограничение w гиперплоскостью / подпространством. -->

## Formal formulation & step-by-step derivation

### 1. Ordinary least squares
$$
\min_w \|Xw-y\|^2 \;\Rightarrow\; \text{normal equations: } ?
$$

### 2. Ridge
$$
\min_w \|Xw-y\|^2+\lambda\|w\|^2 \;\Rightarrow\; W^*=(X^TX+\lambda I)^{-1}X^Ty
$$
- Почему $X^TX+\lambda I$ всегда обратима при $\lambda>0$?
- Shrinkage: что ridge делает с компонентами вдоль singular vectors $X$? (связь с [[PCA and SVD]])

### 3. Weighted least squares
$$
\min_w \|\Phi w-y\|_{\Pi}^{2}+\lambda\|w\|^{2}, \qquad \|r\|_\Pi^2 = r^T\Pi r,\; \Pi=\operatorname{diag}(\pi_i)
$$
$$
w^* = \;?
$$

### 4. Equality-constrained ridge (Lagrange multipliers)
$$
\min_w \|\Phi w-y\|_{\Pi}^{2}+\lambda\|w\|^{2} \quad \text{s.t.}\quad C^Tw=0
$$
1. Обозначь $A = \Phi^T\Pi\Phi+\lambda I$, $b = \Phi^T\Pi y$.
2. Лагранжиан $\mathcal{L}(w,\nu) = \;?$
3. KKT-система (блочная матрица):
$$
\begin{bmatrix} ? & ? \\ ? & 0\end{bmatrix}\begin{bmatrix} w\\ \nu\end{bmatrix}=\begin{bmatrix} ?\\ 0\end{bmatrix}
$$
4. Исключи $\nu$ и получи $w^* = \;?$
5. Покажи, что $w^* = w_{\text{ridge}} - (\text{поправка})$. Как выглядит поправка геометрически?

> [!question] Сверка после вывода
> Сравни свой результат с формулой $W_{\text{LCMV}}$ в [[AudioWSP — One-Forward-Pass Optimizer]]. Чем отличаются:
> - правая часть ($b$ vs $D_K$, "mean-shift vectors")?
> - $\epsilon I_J$ в $(C^TA^{-1}C+\epsilon I)^{-1}$: зачем и что ломается в точности ограничения?
> - Откуда название **LCMV** (Capon beamformer)? 🎧 Это тот же beamformer из multi-mic speech enhancement.

### 5. Woodbury identity (для высокой размерности)
$$
(\lambda I_D + R^TR)^{-1} = \tfrac{1}{\lambda}\left(I_D - R^T(\lambda I_M + RR^T)^{-1}R\right)
$$
- Когда выгодно ($M \ll D$ или $D \ll M$)? Какая матрица обращается в каждом случае?
- Проверить на числах в NumPy.

## Inverse vs solve
- Почему `np.linalg.inv(A) @ b` хуже, чем `np.linalg.solve(A, b)` / Cholesky (`scipy.linalg.cho_solve`)?
- Сложность: $O(D^3)$ факторизация один раз, потом $O(D^2)$ на правую часть.

## Why this doesn't generalize to arbitrary deep nets
<!-- Какое свойство задачи даёт closed form? (квадратичный loss + линейность по параметрам). Что ломается при нелинейных слоях? -->

## Dimensions of matrices
| Object | Shape | Meaning |
|---|---|---|
| $\Phi$ | $N\times D$ | frozen features |
| $y$ | $N$ | targets |
| $\Pi$ | $N\times N$ (diag) | sample weights |
| $w$ | $D$ | readout |
| $C$ | $D\times J$ | constraint (nuisance) directions |
| $\nu$ | $J$ | multipliers |

## Small numerical example
<!-- D=2: task = e1, nuisance = e2, y коррелирует с обоими на train. Ridge vs constrained ridge. -->

## NumPy implementation
→ [[Practical Experiments#Mandatory — NumPy PCA / projection demo]] (пункт 8)

## Connection to AudioWSP
- [[AudioWSP — One-Forward-Pass Optimizer]]: Block 4, вся математика OFP
- [[AudioWSP — Weight Surgery#Block 2B — GEVD projection surgery|Block 2B]]: residual adapter $\Delta W$ через ridge, ограниченный GEVD-подпространством
- [[AudioWSP — Main Paper#Block 3 — Temporal and Layer Context|Block 3]]: readout на lifted multi-tap features, тоже ridge-подобный

## Common misconceptions
- [ ] "Closed form = нет данных". Данные нужны для $\Phi^T\Pi\Phi$.
- [ ] "Constraint и регуляризация — одно и то же". Сравни $C^Tw=0$ с штрафом $\mu\|C^Tw\|^2$ при $\mu\to\infty$.
-

## Questions I should be able to answer
- [ ] Normal equations: вывод и геометрия
- [ ] Ridge closed form, почему всегда разрешима
- [ ] Weighted ridge: роль $\Pi$
- [ ] Constrained ridge через Lagrange: полный вывод
- [ ] Hard constraint vs penalty
- [ ] Woodbury: когда и зачем
- [ ] Почему для frozen features можно, а для всей сети нет
