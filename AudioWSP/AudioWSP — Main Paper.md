---
type: paper
title: Weight-Space Programming for Audio Models
authors: [Amit Kumar Singh Yadav, Robert Xu]
affiliation: Ishiki Labs Inc
source_type: primary
priority: P0
status: not-started
url: https://huggingface.co/spaces/ishiki-labs/weight-space-programming-for-audio-models
date_published: 2026-11-18
code_commit: 93417c4efd15eb9ee724ce24ca106006a1cce251
tags: [wsp, audiowsp, paper]
---

# AudioWSP — Main Paper

↑ [[Weight-Space Programming — MOC]] · deep dives: [[AudioWSP — Weight Surgery]] · [[AudioWSP — One-Forward-Pass Optimizer]] · [[AudioWSP — Critical Analysis]]

## TL;DR

Inspired by Weight-Space Programming (**WSP**) [[Takehi et al., 2026](https://rikiyat.github.io/blog/weight-space-programming/)], we gave an LLM agent a Python sandbox to iteratively inspect audio model errors on practice clips, write direct weight-editing code, and verify the result in a single forward pass. Across both Audio Deepfake Detection and Speech Recognition, the agent converged on **six reusable weight-space building blocks** packaged in our open-source [`audiowsp`](https://github.com/ishikilabsinc/audiowsp) harness:

## Research question

## Motivation

## Core idea
<!-- Как авторы переносят WSP на аудио? Что делает LLM-агент, а что является готовым алгоритмом? -->

## Methodology
- Модели (backbones):
- Задачи и датасеты:
- Practice / calibration vs locked test, как разделены?
- Что значит "verify the result in a single forward pass"?

---

## Block 1 — Augmentation Sensitivity
Priority: **максимальный** → подробно в [[AudioWSP — Weight Surgery#Block 1 — Augmentation sensitivity]]
- Key result:
- Weak spot:

## Block 2 — Weight Surgery
Priority: **максимальный** → подробно в [[AudioWSP — Weight Surgery#Block 2A — QR task-orthogonal null-space surgery|2A]], [[AudioWSP — Weight Surgery#Block 2B — GEVD projection surgery|2B]]
- Key result:
- Weak spot:

## Block 3 
### **Постановка задачи**
В этом блоке авторы работают с двумя задачами:
- **Deepfake detection** — Wav2Vec2-XLS-R.
- **ASR** — Nemotron-3.5.

Веса основных энкодеров остаются замороженными. Авторы хотят улучшить качество моделей, предоставив выходному слою дополнительные признаки, которые недостаточно хорошо сохраняются в последних слоях энкодера.

Здесь три относительно независимых изменения.

### **1. Multi-Layer Readout — использование промежуточных слоёв**

### **В чём проблема?**

Обычно выходной слой получает представления последнего слоя энкодера.
![[Pasted image 20261221123042.png]]
![[Pasted image 20261221123101.png]]
Но последние слои не обязательно сохраняют всю информацию, которая присутствовала в промежуточных.

Например:
- Для ASR важно понимать, какие звуки и слова произносит человек.
- Для детекции дипфейков могут быть важнее мелкие акустические особенности, возникающие при синтезе речи.

Авторы утверждают, что по мере прохождения через Transformer теряется часть информации о быстрых акустических изменениях.

#### **Почему авторы связывают это с self-attention?**

Вспоминаем обычную операцию attention:

$$ h_t^{\text{attn}}=\sum_\tau\alpha_{t,\tau}Vh_\tau $$

Поскольку коэффициенты $\alpha$ после softmax неотрицательны и в сумме равны единице, отдельная голова вычисляет взвешенное среднее преобразованных представлений.

Такое усреднение может сглаживать резкие изменения между соседними фреймами.

**Оговорка:** это не доказывает, что Transformer обязательно сглаживает сигнал. Value-проекции, output-проекция, несколько голов и residual connections позволяют реализовывать более сложные операции. Объяснение авторов здесь упрощённое.

#### **Что делают?**

Напрямую передают выходному слою активации промежуточных слоёв.

Например:

$$ \phi_t= \begin{bmatrix} h_t^{(8)}\\ h_t^{(16)}\\ h_t^{(24)} \end{bmatrix} $$

То есть просто конкатенируют три вектора.

Если каждый имеет размерность 1024, выходной слой теперь получает 3072 признака вместо 1024.
Соответственно дообученте этого нового слоя. Но вместо дообучения посредством backpropagation авторы вычисляют новые веса аналитически на калибровочных данных, оставляя энкодер замороженным. (В **Block 4**)

### **2. Multi-Tap Temporal Lifter — использование соседних фреймов**

Предыдущее изменение касается **глубины сети**. Это изменение касается **времени**.

Вместо одного текущего фрейма берут также предыдущий и следующий:
$$ \phi_t=[h_{t-1},h_t,h_{t+1}] $$
![[Pasted image 20261221124446.png]]
#### **Зачем нужны соседние фреймы?**

Потому что теперь можно явно вычислять, насколько сильно активации изменяются во времени.

**Первая конечная разность (velocity):**

$$ d_{1,t}=\frac{h_{t+1}-h_{t-1}}{2} $$

Если активации почти не изменились, результат будет близок к нулю. Если они резко изменились, величина разности будет большой.

**Вторая конечная разность (curvature):**

$$ d_{2,t}=h_{t+1}-2h_t+h_{t-1} $$
##### Интерлюдия: Быстро разностные схемы
Это стандартные **конечно-разностные схемы** (finite difference schemes) — способы приближённого вычисления производных для дискретных данных.

У нас нет непрерывной функции активаций. Есть только отдельные аудиофреймы:
$$ \ldots,h_{t-1},\quad h_t,\quad h_{t+1},\ldots $$
###### **1. Первая конечная разность**

Можно измерить изменение относительно предыдущего фрейма:

$$ d_{\text{left}}=h_t-h_{t-1} $$

И относительно следующего:

$$ d_{\text{right}}=h_{t+1}-h_t $$

Но мы хотим оценить среднюю скорость изменения **в момент** $t$, учитывая обе стороны. Поэтому усредняем эти две разности:

$$ d_{1,t}=\frac{d_{\text{left}}+d_{\text{right}}}{2} $$

Подставляем:

$$ d_{1,t}= \frac{h_t-h_{t-1}+h_{t+1}-h_t}{2} $$

Сокращаем $h_t$:

$$ \boxed{d_{1,t}=\frac{h_{t+1}-h_{t-1}}{2}} $$

Это называется **центральной конечной разностью** первого порядка.

###### **2. Вторая конечная разность**

Теперь нас интересует не сама скорость изменения, а то, **как эта скорость меняется**.

Поэтому вместо сложения двух предыдущих разностей вычисляем их разницу:

$$ d_{2,t}=d_{\text{right}}-d_{\text{left}} $$

Подставляем:

$$ d_{2,t}=(h_{t+1}-h_t)-(h_t-h_{t-1}) $$

Раскрываем скобки:

$$ \boxed{d_{2,t}=h_{t+1}-2h_t+h_{t-1}} $$

И получаем центральную конечную разность второго порядка.
![[Pasted image 20261221135436.png]]![[Pasted image 20261221135439.png]]![[Pasted image 20261221135442.png]]
Обрати внимание на третий случай: первая разность равна нулю, поскольку изменения слева и справа компенсируют друг друга (слева скорость 4 справа скорость -4 дада минусовая скорость - условность в рамках этих схем). Но вторая разность обнаруживает резкий скачок. А число -8 говорит насколько скорость уменьшилась в течение периода - от 4 до -4, то есть изменилась в отрицательную сторону то есть -8.

Именно поэтому полезно использовать обе характеристики.

##### Конец интерлюдии

Она ($d_2$) показывает изменение самой скорости изменения активаций.
![[Pasted image 20261221124744.png]]


То есть краткой по характеристикам:
- $d_1$ **(velocity)** — показывает, насколько быстро и в какую сторону изменяется признак. Полезно для ASR, поскольку резкие изменения могут соответствовать границам фонем и произнесению согласных /p/, /t/, /k/.
- $d_2$ **(curvature)** — показывает, насколько резко меняется скорость изменения признака. Потенциально полезно для детекции дипфейков, поскольку синтез речи может создавать кратковременные акустические артефакты.

Это и есть **_temporal finite differences_.**














Priority: **средний**. Концептуально, без RKHS-теории.
Math: [[Least Squares and Constrained Optimization]]
- Почему разные слои encoder несут разную информацию? 🎧 (ср. layer-wise probing wav2vec2 / WavLM)
- **Multi-layer readout / multi-tap features:** что такое "tap"?
- **Temporal finite differences:** $d_1 Z_t = Z_t - Z_{t-1}$ (velocity), $d_2$ (curvature). Аналогия с Δ/ΔΔ-MFCC?
- **One-sided rectified quadratic lifting:** что это за нелинейность, зачем она перед линейным readout?
- Код: `MultiTapTemporalLifter` ([L492–522](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L492-L522)), `lift_rectified_quadratic_rkhs` ([one_pass_frontier_optimizer.py L173](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/one_pass_frontier_optimizer.py#L173))
- Key result:
- Weak spot:

## Block 4 — One-Forward-Pass Optimization
Priority: **максимальный** → [[AudioWSP — One-Forward-Pass Optimizer]]
- Key result:
- Weak spot:

## Block 5 — Weight Compression
Priority: **высокий**. Math: [[PCA and SVD#Truncated SVD / low-rank approximation]], [[Generalized Eigenvalue Decomposition#Conditions & regularization|whitening]]
- Low-rank approximation: $W \approx U_rS_rV_r^T$, сколько параметров экономится?
- **Activation-aware:** почему минимизировать $\|(W-\hat W)Z\|$ лучше, чем $\|W-\hat W\|$?
- Важность **веса** vs важность **направления в пространстве активаций**: в чём разница? (сравни baselines Wanda / magnitude vs SVD / ASVD)
- Почему авторы считают, что static covariance недостаточно для аудио? Что такое "velocity" здесь?
- Trade-off compression ratio ↔ WER / EER: какая кривая?
- Код: `OTVelocityCompressor` ([L367–491](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L367-L491)): `compress_ot_svd`, `compress_standard_svd`, `compress_asvd`, `compress_wanda`, `compress_magnitude`
- Key result:
- Weak spot:

## Block 6 — Speech Pathways
Priority: **средний**, концептуально, без инженерных деталей.
- Model merging / task specialization / acoustic routing: что объединяется в один checkpoint?
- Utterance-level model selection: по какому критерию?
- Confusion networks / MBR / consensus: почему объединение нескольких систем улучшает WER? (🎧 ср. ROVER)
- Какая часть выигрыша от WSP, а какая от ансамблирования нескольких больших моделей? → [[AudioWSP — Critical Analysis]]
- Код: `CTCAwareConsensusDecoder.select_condorcet_mbr` ([L626–671](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L626-L671))
- Key result:
- Weak spot:

---

## Results
<!-- Только главные цифры, на которые будешь ссылаться в докладе. Table 1 (deepfake, 15 benchmarks) и Table 2 (ASR, 10 datasets + noisy suite) на HF-странице. -->

| Task | Metric | Baseline | AudioWSP | Где в источнике |
|---|---|---|---|---|
| Deepfake | EER | | | |
| ASR | WER | | | |
| ASR noisy | WER | | | |

## What is actually new?
→ [[AudioWSP — Critical Analysis#Novelty matrix]]

## Limitations
- **Заявлено авторами:**
- **Замечено мной:** → [[AudioWSP — Critical Analysis]]

## My understanding

## Open questions
- [ ]

---

## Source & code map
Все ссылки закреплены на коммите `93417c4` (22 Nov 2026). Основной модуль: `harness/audiowsp.py` (778 строк).

| Block | Class / function | Location |
|---|---|---|
| 1 | `AcousticNuisanceProfiler`: `generate_paired_probes`, `extract_task_orthogonal_nuisance_subspace` | [audiowsp.py L47–174](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L47-L174) |
| 2A | `SubspaceNullingSurgery`: `apply_layer_output_surgery`, `apply_layer_input_surgery` | [audiowsp.py L175–218](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L175-L218) |
| 2B | `GEVDProjectionSurgery.solve_gevd_residual_adapter` | [audiowsp.py L523–582](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L523-L582) |
| 3 | `MultiTapTemporalLifter`; `lift_rectified_quadratic_rkhs` | [audiowsp.py L492–522](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L492-L522); [ofp.py L173](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/one_pass_frontier_optimizer.py#L173) |
| 4 | `solve_fpo1_woodbury_lcmv`, `OnePassFrontierOptimizer` | [ofp.py L190, L406](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/one_pass_frontier_optimizer.py#L190) |
| 4 (ASR) | `solve_ofp_ctc_readout`, baselines `solve_ridge_ctc_baseline`, `solve_ranpac_ctc_baseline` | [audiowsp.py L219–366](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L219-L366) |
| 4 bench | OFP vs SGD/AdamW | [benchmark_fpo1_vs_backprop.py](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/benchmarks/benchmark_fpo1_vs_backprop.py) |
| 5 | `OTVelocityCompressor` (+ baselines SVD/ASVD/Wanda/magnitude); `MoEReLU2Compactor` | [audiowsp.py L367–491](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L367-L491), [L583–625](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L583-L625) |
| 6 | `CTCAwareConsensusDecoder` | [audiowsp.py L626–671](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L626-L671) |
| all | `AudioWSPPipeline` | [audiowsp.py L672–778](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/harness/audiowsp.py#L672-L778) |
| figs | `reproduce_figure_1` … `_8` | [scripts/reproduce_all_figures.py](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/scripts/reproduce_all_figures.py) |
| tests | OFP unit tests | [tests/test_one_pass_optimizer.py](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/tests/test_one_pass_optimizer.py) |

Мелочи навигации: `harness/one_pass_frontier_optimizer.py` и `benchmarks/one_pass_frontier_optimizer.py` побайтно идентичны. Логи агентных прогонов: `exp1_unseen_generators/runs/`.

## Relevance to seminar
→ [[Seminar Outline#Part 4 — AudioWSP]]
