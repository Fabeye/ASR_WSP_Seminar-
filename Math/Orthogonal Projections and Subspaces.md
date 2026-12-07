---
type: concept
title: Orthogonal Projections and Subspaces
priority: P0
status: not-started
tags: [math, projections, linear-algebra]
---

# Orthogonal Projections and Subspaces

↑ [[Weight-Space Programming — MOC]] · ← [[PCA and SVD]] · → [[Least Squares and Constrained Optimization]]

> [!info] Sources
> - **Main:** [Strang 18.06 Lecture 16: Projection Matrices and Least Squares](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-16-projection-matrices-and-least-squares/) (30–45 min, выборочно)
> - **Optional (P1):** [3B1B: Dot products and duality](https://www.3blue1brown.com/lessons/dot-products/) (readout vector как линейный функционал)
> - **Достаточное понимание:** на доске строю $P_\perp$ для nuisance-подпространства, показываю, как вшить его в веса, и объясняю, почему наивное удаление задевает task-сигнал.

## Definition
<!-- Ортогональная проекция: идемпотентна и симметрична. Почему оба свойства нужны? -->

## Motivation

## Geometric intuition
<!-- Картинка: вектор h, плоскость span(U), проекция Ph, остаток (I-P)h ⟂ плоскости. -->

## Formal formulation

### Projection onto a vector
$$
P_a = \;?
$$

### Projection onto a subspace (general basis $A$, columns not orthonormal)
$$
P = A(A^TA)^{-1}A^T
$$

### Orthonormal basis $U\in\mathbb{R}^{D\times k}$, $U^TU=I_k$
$$
P=UU^T \qquad P_{\perp}=I-UU^T \qquad h'=P_{\perp}h
$$

### Embedding the projection into a linear layer
Слой $y = Wh$, $W\in\mathbb{R}^{D_{out}\times D}$.

| Что проецируем | Формула | Новый вес | Комментарий |
|---|---|---|---|
| **Вход** слоя | $y = W(P_\perp h)$ | $W' = WP_{\perp}$ | |
| **Выход** слоя | $y' = P_\perp (Wh)$ | $W' = \;?$ | А bias? |

- [ ] Почему это не добавляет операций при inference?
- [ ] Что происходит с bias при проекции выхода?
- [ ] Что меняется, если в коде row-vector convention ($y = hW$, как в `torch.nn.Linear` / `x @ W.T`)?

> [!question] Сверить с AudioWSP
> В math doc (Block 2A): $W_{\text{new}} \leftarrow (I_D - \gamma\, U_{\text{nuis}}^T U_{\text{nuis}})\, W_{\text{old}}$.
> 1. Здесь $U_{\text{nuis}}$ хранит векторы **строками** или столбцами? (смотри $U^TU$ vs $UU^T$)
> 2. Это проекция входа или выхода при их конвенции?
> 3. Что делает $\gamma$? При $\gamma\neq1$ это ещё проекция?
> 4. В коде есть **оба** варианта: `SubspaceNullingSurgery.apply_layer_output_surgery` и `apply_layer_input_surgery` ([harness/audiowsp.py L175–218 @93417c4](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L175-L218)).

## Orthogonal complement & null space
- $\operatorname{null}(U^T) = \;?$
- Как связаны $\operatorname{range}(P_\perp)$ и orthogonal complement $\operatorname{span}(U)^\perp$?
- "Null-space surgery": null space **чего** имеется в виду?

## Gram–Schmidt & QR (на уровне принципа)
- Gram–Schmidt: из произвольного базиса $B$ получаем ортонормированный $Q$. Шаг алгоритма своими словами:
- $B = QR$: что хранит $R$? Почему $\operatorname{span}(Q)=\operatorname{span}(B)$?
- Зачем QR в Block 2A: $Q_{\text{task}} = \mathrm{QR}(B_{\text{task}}^T)$. Что было бы, если бы $B_{\text{task}}$ не ортонормировали?

## Step-by-step derivation
1. Вывести $P=A(A^TA)^{-1}A^T$ из условия $(h - A\hat c)\perp \operatorname{col}(A)$
2. Показать $P^2=P$, $P^T=P$
3. Показать, что при $U^TU=I$ формула сводится к $UU^T$

## Dimensions of matrices
| Object | Shape | Meaning |
|---|---|---|
| $h$ | $D\times1$ | hidden state |
| $U_{\text{nuis}}$ | $D\times k$ | |
| $Q_{\text{task}}$ | $D\times m$ | |
| $P_\perp$ | | |
| $W$ | $D_{out}\times D$ | |

## The key subtlety: naive vs task-orthogonal removal
- Наивно: убрать top-k направления $\Delta H$. Если $u_{\text{nuis}}$ не ⟂ task-подпространству, что теряется?
- Task-orthogonal: сначала $\Delta_\perp = \Delta H (I - Q_{\text{task}}Q_{\text{task}}^T)$, потом PCA. Что **гарантируется** и что **нет**?
  - гарантируется: ...
  - не гарантируется: качество всей модели, информация вне выбранного $Q_{\text{task}}$, нелинейные эффекты в следующих слоях...
- → [[AudioWSP — Weight Surgery#Block 2A — QR task-orthogonal null-space surgery]]

## Small numerical example
<!-- 2D: task = e1, nuisance под углом 30° к e2. Наивная проекция vs task-orthogonal. -->

## NumPy implementation
→ [[Practical Experiments#Mandatory — NumPy PCA / projection demo]] (пункты 5–7)

## Connection to AudioWSP
- [[AudioWSP — Weight Surgery]]: Block 2A целиком построен на $P_\perp$ и QR
- [[AudioWSP — One-Forward-Pass Optimizer]]: ограничение $C^Tw=0$ означает, что $w$ лежит в ортогональном дополнении $\operatorname{span}(C)$
- [[AudioWSP — Critical Analysis#Prior art: LEACE]]: LEACE тоже closed-form проекция, но с другой целью

## Common misconceptions
- [ ] "Обнулить направление в активациях" ≡ "удалить информацию". Нелинейный декодер может восстановить её из других направлений.
- [ ] $WP_\perp$ и $P_\perp W$ — одно и то же.
-

## Questions I should be able to answer
- [ ] Проекция на вектор и на подпространство, вывод
- [ ] Почему $I-UU^T$ тоже проектор? На что?
- [ ] Как вшить проекцию входа / выхода в веса? Что с bias?
- [ ] Зачем QR перед проекцией в Block 2A?
- [ ] Что именно защищает task-orthogonal projection и чего она **не** гарантирует?
