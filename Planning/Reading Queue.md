---
type: plan
tags: [wsp, reading-queue]
updated: 2026-12-08
---

# Reading Queue

↑ [[Weight-Space Programming — MOC]]

> [!tip] Правила
> - Сначала P0 целиком, потом P1 выборочно, только под конкретный вопрос.
> - Источник считается прочитанным, когда выполнен **критерий достаточного понимания**, а не когда долистан до конца.
> - Новый источник попадает в P0/P1, только если без него нельзя закрыть вопрос из [[Research Questions]]. Всё остальное идёт в [[Research Backlog]].
> - ✓ = ссылку я (Claudian) проверил 7–8 Dec 2026; без отметки: не проверял, содержание не пересказываю. ⚠ = открыть автоматически не удалось.

## P0 — обязательно до семинара

### WSP origin

| ✔   | Source                                                                                                                 | Type        | Time      | Note                                                                      | Цель чтения                                                                                        |
| --- | ---------------------------------------------------------------------------------------------------------------------- | ----------- | --------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [ ] | [Sparks of Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming/) (MIT CSAIL, 2 Nov 2026) | primary     | 60–90 min | [[Sparks of Weight-Space Programming]]                                    | Определение WSP; read / write / edit; что доказано, а что интерпретация                            |
| [ ] | [Replicating and Extending WSP](https://arxiv.org/html/2611.21449v1) (Turing Institute, 16 Nov 2026)                   | replication | 45–60 min | [[WSP Replications and Limitations#1. Turing Institute replication (P0)]] | Компиляция программ в веса vs угадывание; откуда способность. Только §2.1, 2.1.1, 2.2, 3.1, 3.2, 7 |

**Достаточное понимание:**
- *Sparks:* могу за 3 минуты объяснить, что такое WSP, и назвать по одному примеру reading, writing и editing. Знаю, какие задачи решены генерацией чисел, а какие через Python. Могу назвать 2 утверждения, которые являются интерпретацией, а не результатом.
- *Turing:* могу объяснить, почему сгенерированные сети разреженные и декомпилируемые, почему MNIST сложнее и что значит «reading = reading the input layer». Могу перечислить их гипотезы происхождения способности и указать, какие из них проверены экспериментально.

### Historical foundations (добавлено 8 Dec, ≤ 30 min)

Все три источника цитируются в одном предложении введения Sparks. Карточки, наводящие вопросы и таблица парадигм: [[Historical Foundations of Weight-Space Programming]].

| ✔     | Source                                                                                                                         | Type                 | Time      | Scope до семинара                              | Цель чтения                                                                    |
| ----- | ------------------------------------------------------------------------------------------------------------------------------ | -------------------- | --------- | ---------------------------------------------- | ------------------------------------------------------------------------------ |
| [ ⚠]  | [Software 2.0](https://karpathy.medium.com/software-2-0-a64152b37c35) (Karpathy, 2017)                                         | historical precursor | 10 min    | full article                                   | Веса как код, оптимизация как поиск программы в непрерывном пространстве       |
| [ ✓]  | [Linear Transformers Are Secretly Fast Weight Programmers](https://arxiv.org/abs/2102.11174) (Schlag, Irie, Schmidhuber, 2021) | historical precursor | 3–5 min   | **только Abstract** (полное чтение P3)         | Slow / fast weights: сеть, программирующая веса другой сети                    |
| [ ] ✓ | [Tracr](https://arxiv.org/abs/2301.05062) (Lindner et al., NeurIPS 2023)                                                       | historical precursor | 10–15 min | **Abstract + Introduction** (полное чтение P2) | Компиляция формальной программы (RASP) в веса Transformer без gradient descent |

⚠ Medium вернул 403 на автоматическую проверку; URL взят напрямую из Sparks.

**Достаточное понимание:** могу заполнить строку *weight author → specification* для четырёх парадигм и сказать, почему предшественники **не объясняют** происхождение WSP у LLM. Математику FWP и RASP до семинара не разбирать.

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
| [ ] ✓ | [Tracr (2023)](https://arxiv.org/abs/2301.05062): **полное чтение** | Компиляция программ в веса Transformer; ср. Turing §3.1. Abstract + Intro уже в P0, заметки в [[Historical Foundations of Weight-Space Programming#3. Tracr — Compiled Transformers as a Laboratory for Interpretability (2023)\|Historical Foundations]] |
| [ ] | [Thinking Like Transformers / RASP (2021)](https://arxiv.org/abs/2106.06981) | Фундамент для Tracr |
| [ ] ✓ | [Transformer Circuits Framework (2021)](https://transformer-circuits.pub/2021/framework/) | Только QK/OV circuits, induction heads, композиция матриц. **Новое:** Sparks Exp. 3 пишет, что Astra нашла метод *"presented by Elhage et al."*, о котором ей не говорили (ссылки в Sparks нет). По описанию (head «смотрит на символ назад», следующие heads ищут) это похоже на induction heads, но атрибуция моя, проверь сам. Переоткрытие или припоминание из pretraining? → [[Research Questions#Q3 — Understanding vs recognition\|Q3]] |
| [ ] ✓ | [Piano to flute, one weight edit](https://manaskarra.com/blog/magenta-wsp) (M. Karra, blog, 8 Nov 2026) | Единственный найденный **аудио**-пример WSP вне Ishiki: closed-form rank-one правка style adapter в Magenta RealTime 2. Это демонстрация, а не оценка: прослушивал один слушатель. Полезно для Q&A «делал ли кто-то WSP для аудио?» и сравнения с ROME. 10–15 min |
| [ ] ✓ | [Mixed Signals: WSP for EEG and ECG](https://arxiv.org/abs/2611.13758) (EPFL, Nov 2026) | Ближайший к аудио домен (1D-сигналы). В abstract сказано, что метод **не улучшает уже хорошо обученные модели**, а AudioWSP заявляет обратное → [[AudioWSP — Critical Analysis]]. Только abstract + limitations, 10 min |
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

---

## Bibliography audit (8 Dec 2026)

**Scope:** только прямые ссылки и названные работы в [Sparks](https://rikiyat.github.io/blog/weight-space-programming/) и на [HF-странице AudioWSP](https://huggingface.co/spaces/ishiki-labs/weight-space-programming-for-audio-models), без рекурсивного обхода. Описания взяты только из abstract или самой страницы.

**Итог:** формальной библиографии нет ни там, ни там. Sparks цитирует историю одним предложением (три ссылки → P0 выше). AudioWSP научно ссылается только на Sparks, остальные ссылки ведут на бенчмарки, датасеты и SOTA-модели.

Роль: **H** = исторический предшественник, **M** = математический prerequisite, **R** = репликация / бенчмарк WSP, **A** = смежное исследование / применение.

| Source | Какую идею объясняет | Роль | Для семинара? | «Почему LLM могут»? | Scope · time | Эквивалент в vault | Решение |
|---|---|---|---|---|---|---|---|
| Software 2.0 | веса = код, оптимизатор = автор | H | да | нет, контекст | full · 10 min | нет | **P0** |
| FWP 2102.11174 | сеть пишет веса другой сети | H | да (минимум) | частично: показывает, что «написать веса» можно выучить | abstract · 3–5 min | Hypernetworks в Backlog | **P0** abstract / P3 full |
| Tracr 2301.05062 | программа → веса без GD | H | да (минимум) | частично: гипотеза LLM-as-compiler | abstract + intro · 10–15 min | строка P2 (обновлена) | **P0** минимум / P2 full |
| Elhage et al. = Transformer Circuits *(без ссылки в Sparks, атрибуция моя)* | метод, который Astra «переоткрыла» в Exp. 3 | M / H | нет | да, как контроль для Q3: переоткрытие vs припоминание | раздел про induction heads | P2 (уже есть) | P2, аннотация обновлена |
| AdderBoard *(без ссылки в Sparks; [repo](https://github.com/anadim/AdderBoard) найден поиском)* | веса Transformer, заданные вручную | H / A | нет | косвенно: Q4 | README · 10 min | нет | P3 |
| Magenta blog | WSP-правка аудио-модели | A | полезно для Q&A | нет | full · 10–15 min | нет | P2 |
| EPFL EEG/ECG 2611.13758 | WSP на 1D-сигналах; не улучшает хорошо обученные модели | A | полезно для критики | частично: Q5, Q8 | abstract + limitations · 10 min | нет | P2 |
| IWIBench 2611.08647 | бенчмарк редактирования весов (editor → Gemma 3 4B) | R | нет | частично: Q7, Q10 | abstract · 5 min | WEBench (P1) покрывает ту же нишу | P3 |
| Medical imaging 2611.12066 | писать веса без данных, только из знаний | A | нет | частично: Q5 | abstract · 5 min | Turing §3.1, WEBench | P3 |
| Quantum circuits 2611.11537 | работает при интерпретируемой структуре, ломается в «непрозрачных» пространствах | A | нет | частично: Q4 | abstract · 5 min | Turing §3.1 | P3 |
| Clinical audit 2611.05341 | поиск и починка заложенных дефектов | A | нет | нет | abstract · 5 min | Sparks editing | не добавлено |
| GPT-3 paper *(упомянут без ссылки)* | риторический аргумент в *Response to Comments* | — | нет | нет | — | — | не добавлено |
| GitHub-репликации, HF demo, Simon Willison, robotics, genomics | код и посты | — | нет | нет | не открывал | [[Practical Experiments]] | не добавлено |
| [Sparks logs](https://github.com/RikiyaT/lm_understand-logs) | полные логи экспериментов | primary data | выборочно | да, как evidence для Q3 / Q6 | по запросу | нет | ссылка в [[Sparks of Weight-Space Programming]] (не открывал) |
| AudioWSP: ASVspoof, LibriSpeech, W2V2-AASIST и др. | бенчмарки и бейзлайны | — | только для таблиц результатов | нет | — | [[AudioWSP — Main Paper]] | не добавлено |
