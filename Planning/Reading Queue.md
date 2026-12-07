---
type: plan
tags: [wsp, reading-queue]
updated: 2026-12-07
---

# Reading Queue

↑ [[Weight-Space Programming — MOC]]

> [!tip] Правила
> - Сначала P0 целиком, потом P1 выборочно, только под конкретный вопрос.
> - Источник считается прочитанным, когда выполнен **критерий достаточного понимания**, а не когда долистан до конца.
> - Новый источник попадает в P0/P1, только если без него нельзя закрыть вопрос из [[Research Questions]]. Всё остальное идёт в [[Research Backlog]].
> - ✓ = ссылку я (Claudian) проверил 7 Dec 2026; без отметки: не проверял, содержание не пересказываю.

## P0 — обязательно до семинара

### WSP origin

| ✔ | Source | Type | Time | Note | Цель чтения |
|---|---|---|---|---|---|
| [ ] | [Sparks of Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming/) (MIT CSAIL, 2 Nov 2026) | primary | 60–90 min | [[Sparks of Weight-Space Programming]] | Определение WSP; read / write / edit; что доказано, а что интерпретация |
| [ ] | [Replicating and Extending WSP](https://arxiv.org/html/2611.21449v1) (Turing Institute, 16 Nov 2026) | replication | 45–60 min | [[WSP Replications and Limitations#1. Turing Institute replication (P0)]] | Компиляция программ в веса vs угадывание; откуда способность. Только §2.1, 2.1.1, 2.2, 3.1, 3.2, 7 |

**Достаточное понимание:**
- *Sparks:* могу за 3 минуты объяснить, что такое WSP, и назвать по одному примеру reading, writing и editing. Знаю, какие задачи решены генерацией чисел, а какие через Python. Могу назвать 2 утверждения, которые являются интерпретацией, а не результатом.
- *Turing:* могу объяснить, почему сгенерированные сети разреженные и декомпилируемые, почему MNIST сложнее и что значит «reading = reading the input layer». Могу перечислить их гипотезы происхождения способности и указать, какие из них проверены экспериментально.

### Math

| ✔ | Source | Type | Time | Note | Цель |
|---|---|---|---|---|---|
| [ ] | [StatQuest: PCA Step-by-Step](https://www.youtube.com/watch?v=FgakZw6K1QQ) | tutorial | 25–40 min | [[PCA and SVD]] | PCA на доске без подсказок |
| [ ] | [Brunton: SVD Overview](https://www.youtube.com/watch?v=gXbThCXjZFM) | tutorial | 20–30 min | [[PCA and SVD]] | SVD ↔ eig ↔ PCA; truncated SVD |
| [ ] | [Strang 18.06 L16: Projections & Least Squares](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-16-projection-matrices-and-least-squares/) | tutorial | 30–45 min | [[Orthogonal Projections and Subspaces]] | $P=UU^T$, $I-UU^T$, normal equations |
| [ ] | [StatQuest: Ridge Regression](https://www.youtube.com/watch?v=Q81RR3yKn30) | tutorial | 30–45 min | [[Least Squares and Constrained Optimization]] | Closed-form ridge и затем constrained ridge |

**Достаточное понимание:** все вопросы в разделе *Questions I should be able to answer* соответствующей заметки закрываются письменно, без подглядывания.

### AudioWSP

| ✔ | Source | Type | Time | Note | Цель |
|---|---|---|---|---|---|
| [ ] ✓ | [HF Space: Weight-Space Programming for Audio Models](https://huggingface.co/spaces/ishiki-labs/weight-space-programming-for-audio-models) · [direct](https://ishiki-labs-weight-space-programming-for-audio-models.static.hf.space/index.html) (Yadav & Xu, Ishiki Labs, 18 Nov 2026) | primary | 2.5–3.5 h | [[AudioWSP — Main Paper]] | Все 6 блоков, глубина по приоритетам |
| [ ] ✓ | [AUDIOWSP_UNIFIED_ARCHITECTURE_AND_MATHEMATICS.md](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/AUDIOWSP_UNIFIED_ARCHITECTURE_AND_MATHEMATICS.md) | primary (math reference) | 60–90 min | [[AudioWSP — Weight Surgery]], [[AudioWSP — One-Forward-Pass Optimizer]] | Формулы, обозначения, размерности |
| [ ] ✓ | [audiowsp repo](https://github.com/ishikilabsinc/audiowsp/tree/93417c4efd15eb9ee724ce24ca106006a1cce251) | code | выборочно | [[AudioWSP — Main Paper#Source & code map]] | Проверка ключевых заявлений, без полного code review |

**Достаточное понимание:** для каждого блока могу назвать (1) задачу, (2) математический инструмент, (3) главный численный результат, (4) одно слабое место методологии. Для Blocks 2 и 4 могу вывести формулу на доске.

> [!warning] Репозиторий активно меняется (коммиты 20–22 Nov 2026)
> Ссылки на код в заметках закреплены на коммите `93417c4` (22 Nov 2026), чтобы номера строк не уезжали.

## P1 — очень желательно (выборочно, под вопрос)

| ✔ | Source | Type | Time | Note | Цель / какой вопрос закрывает |
|---|---|---|---|---|---|
| [ ] | [3B1B: Eigenvectors & eigenvalues](https://www.youtube.com/watch?v=PFDu9oVAE-g) | tutorial | 17 min | [[PCA and SVD]] | Только если геометрия eig неясна |
| [ ] | [3B1B: Dot products & duality](https://www.3blue1brown.com/lessons/dot-products/) | tutorial | 14 min | [[Orthogonal Projections and Subspaces]] | Readout vector как линейный функционал |
| [ ] | [SciPy `eigh` (generalized)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.eigh.html) | reference | 30–45 min | [[Generalized Eigenvalue Decomposition]] | $Av=\lambda Bv$; нужно для Block 2B |
| [ ] | [Generalization, Explainability and Limitation of WSP](https://arxiv.org/abs/2611.37841) + [WEBench](https://github.com/StanfordBioinformatics/WEBench) (27 Nov 2026) | primary + benchmark | 40–60 min | [[WSP Replications and Limitations#2. Generalization, Explainability and Limitation of WSP (P1)]] | Q3–Q5: обобщение или знакомые шаблоны? |
| [ ] | [Can an LLM Actually Reason… or memorization on steroids?](https://arxiv.org/abs/2611.08070) (5 Nov 2026) | critique | 25–40 min | [[WSP Replications and Limitations#3. Reasoning or memorization? (P1)]] | Q3: интерпретация или правдоподобная догадка |
| [ ] | [LEACE (NeurIPS 2023)](https://arxiv.org/abs/2306.03819) | prior-art | 30–45 min | [[AudioWSP — Critical Analysis#Prior art: LEACE]] | Q6: что было до WSP? Только abstract, intro, method, figures |

## P2 — если успею или если семинар перенесут на 22 Dec

Отдельные заметки **не** создаются. Если источник понадобится, заведи заметку из [[Paper Note Template]].

| ✔ | Source | Зачем |
|---|---|---|
| [ ] | [Tracr (2023)](https://arxiv.org/abs/2301.05062) | Компиляция программ в веса Transformer; ср. Turing §3.1 |
| [ ] | [Thinking Like Transformers / RASP (2021)](https://arxiv.org/abs/2106.06981) | Фундамент для Tracr |
| [ ] | [Transformer Circuits Framework (2021)](https://transformer-circuits.pub/2021/framework/) | Только QK/OV circuits, induction heads, композиция матриц |
| [ ] | [Representation Engineering (2023)](https://arxiv.org/abs/2310.01405) | Semantic directions, steering; ср. Block 1 |
| [ ] | [ROME (NeurIPS 2022)](https://arxiv.org/abs/2202.05262) · [project](https://rome.baulab.info/) · [video](https://www.youtube.com/watch?v=_NMQyOu2HTo) | Rank-one editing; classical vs LLM-driven editing |

### Secondary (обзоры, не научные источники)
Использовать только для визуализаций и интуиции, **сверять с оригиналом**.
- [WSP explained in 10 min](https://www.youtube.com/watch?v=77hHgDkbtLI): пропустить, если Sparks прочитан
- [AI Is Now Rewriting Other AI Models](https://www.youtube.com/watch?v=wXJDtImT_-0): разбор Qwen edit
- [Interactive tutorial: From Neural Programs to Qwen Repair](https://az9713.github.io/weight-space-programming/weight-space-programming-tutorial.html)
- [DataCamp: How WSP Works](https://www.datacamp.com/tutorial/how-weight-space-programming-works)

## P3
→ [[Research Backlog]]. До семинара не открывать.
