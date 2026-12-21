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


> [!Вроде очевидно но все же]
> Авторы обнаружили, что разные слои Wav2Vec2 сохраняют разные типы информации:
> - Относительная скорость изменения активаций между соседними фреймами снижается с 0.441 на Layer 8 до 0.305 на Layer 22.
> - Точность линейного классификатора фонем возрастает с 49.9% на Layer 0 до 99.4% на Layer 24.
> 
> То есть по мере прохождения через слои модели быстрые акустические изменения сглаживаются, но фонетическая информация становится более доступной для классификации.
> 
> Для детекции дипфейков быстрые акустические изменения потенциально полезны, поскольку могут содержать признаки синтетической речи.
> 
> **Поэтому авторы предлагают подавать на выходной слой активации не только последнего, но и промежуточных слоёв.**
> 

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

#### **Как это связано с Block 2B?**

Там мы нашли матрицу коррекции $\Delta W$, которая получает несколько соседних фреймов (это было в более сложной кодово имплементации а не в пояснении которая была написана)?

Теперь понятно, зачем авторы это сделали. Адаптер получает больше информации о локальной динамике сигнала.

В частности, в [реализации deep-stack bridge](https://github.com/ishikilabsinc/audiowsp/blob/main/harness/audiowsp.py?utm_source=chatgpt.com#L490-L520) авторы конкатенируют:
- активации последнего слоя;
- нормализованные активации двух промежуточных слоёв;
- первую конечную разность активаций последнего слоя.

Для Nemotron это даёт:

$$ 4\cdot1280=5120 $$

входных признаков адаптера. 

### **3. One-Sided Rectified Quadratic Lifting**
#### **Постановка задачи**

Авторы хотят улучшить детекцию синтетической речи, предоставив классификатору дополнительные признаки, характеризующие отклонение активаций от типичных активаций реальных голосов.

При этом их интересует не любое отклонение, а именно отклонение в сторону значений, характерных для синтетической речи.

#### **Шаг 1. Определяем, что характерно для реальной и синтетической речи**

На размеченных калибровочных данных для каждого признака $j$ вычисляем:
- $\mu_{\text{real},j}$ — среднее значение у реальных голосов;
- $\mu_{\text{fake},j}$ — среднее значение у синтетических голосов;
- $\sigma_{\text{real},j}$ — стандартное отклонение у реальных голосов.

Это позволяет определить, в какую сторону изменение признака характерно для синтетической речи:

$$ s_j=\operatorname{sign}(\mu_{\text{fake},j}-\mu_{\text{real},j}) $$

- $s_j=+1$ — синтетическим голосам свойственны большие значения признака.
- $s_j=-1$ — синтетическим голосам свойственны меньшие значения признака.

Полученные статистики сохраняются для дальнейшего инференса.
![[Pasted image 20261221161459.png]]
#### **Шаг 2. Измеряем величину отклонения**

При инференсе получаем значение признака $x_j$ неизвестной аудиозаписи.

Стандартизируем его относительно распределения реальных голосов:

$$ z_j=\frac{x_j-\mu_{\text{real},j}} {\sigma_{\text{real},j}} $$

Зачем делить на стандартное отклонение? Потому что одинаковое абсолютное отклонение может быть значительным для одного признака и совершенно обычным для другого.

Затем ориентируем отклонение относительно синтетического класса:

$$ a_j=s_jz_j $$

Теперь независимо от исходного направления:
- $a_j>0$ — отклонение в сторону среднего синтетического класса;
- $a_j<0$ — отклонение в противоположную сторону.
Т.е. если $a_j > 0$ то мы его уже рассматрвиаем как признак подозрительностиии 
##### На пальцах для самых неумных (я)
Допустим, у реальных голосов некоторый признак обычно равен 10.
Приходит неизвестное аудио, у которого этот признак равен 16.
**Насколько оно отличается от типичного реального голоса?**
$$ 16-10=6 $$

Но много ли это — 6? Зависит от того, насколько сильно этот признак обычно колеблется у реальных голосов.

- Если стандартное отклонение равно 2, то отклонение составляет $6/2=3$.
- Если стандартное отклонение равно 20, то отклонение составляет $6/20=0.3$.

Вот и весь смысл стандартизации. **Мы измеряем необычность значения относительно реальных голосов.**

Дальше отдельный вопрос: характерно ли такое отклонение для синтетических голосов?

Если среднее fake равно 15, то увеличение признака характерно для fake. Поэтому положительное отклонение сохраняем, отрицательное обнуляем.

Именно для определения этой стороны нам и понадобился sign.

То есть мы последовательно задаём два вопроса:
1. **Насколько необычен признак для реального голоса?** — стандартизация.
2. **Направлено ли отклонение в сторону синтетических голосов?** — sign и ReLU.

![[Pasted image 20261221165538.png]]
 **Сначала определяем направление fake**

$$ s=\operatorname{sign}(15-10)=+1 $$

Fake находится справа от real.

 **Затем определяем отклонение input**

$$ z=\frac{16-10}{20}=0.3 $$

Input тоже находится справа от real. При этом его отклонение относительно обычного разброса реальных голосов довольно маленькое.

 **Теперь сравниваем стороны**

Для этого перемножаем \(s\) и \(z\):

$$ sz=(+1)\cdot0.3=0.3 $$

Результат положительный — **значит, оба отклонения направлены в одну сторону**.

А теперь представь, что среднее fake было бы не 15, а 5. Тогда:

$$ s=-1 $$

Хотя input остался тем же самым:

$$ sz=(-1)\cdot0.3=-0.3 $$

Теперь направления противоположны, поэтому ReLU обнулит результат.

**!!!!ПРИ ЭТОМ** само по себе совпадение направлений $s$ и $z$ **не доказывает, что аудио синтетическое**. Оно лишь показывает, что входной признак изменился относительно типичного реального голоса **так же**, как в среднем изменяется этот признак у синтетических голосов.

| Направления    | Интерпретация авторов                                                      |
| -------------- | ------------------------------------------------------------------------ |
| Совпадают      | Потенциальный признак синтетической                                        |
| Противопол Нет свидетельства в пользу fake **по данной эвристике** => ReLU обнуляет LU  **  |

Но принципиально новой информации мы здесь не получаем. Вся эта информация уже содержалась в исходном признаке.

**Мы просто заранее конструируем нелинейный признак, который реагирует на определённый тип отклонений, чтобы облегчить работу линейному классификатору.**

##### Конец пальцев

#### **Шаг 3. Создаём односторонний признак подозрительности**

Авторы **предполагают**, что отклонения в сторону синтетического класса информативнее для детекции дипфейков, чем отклонения в противоположную сторону.

Поэтому используют ReLU:

$$r_j=\max(0,a_j) $$

Таким образом, противоположные отклонения не учитываются **в новом признаке**.
![[Pasted image 20261221170204.png]]
Важно: это **эвристика**. Отклонение в противоположную сторону тоже потенциально может быть полезным для классификации.

#### **Шаг 4. Нелинейно преобразуем величину отклонения**

Вместо того чтобы непосредственно использовать $r_j$, авторы применяют квадрат:

$$ r_j^2 $$

Это меняет зависимость признака от величины отклонения: небольшие отклонения подавляются, а большие получают относительно больший вес, чем при линейном преобразовании.

Однако квадрат очень быстро растёт. Чтобы экстремальные значения не становились чрезмерно большими, применяют логарифм:

$$ \boxed{q_j=\log(1+r_j^2)} $$

В итоге:

$$ \boxed{ q_j=\log\left( 1+\operatorname{ReLU}(s_jz_j)^2 \right) } $$

|Операция|Назначение|
|---|---|
|Sign|Ориентирует признак в сторону синтетического класса|
|ReLU|Обнуляет противоположные отклонения|
|Квадрат|Нелинейно учитывает величину отклонения|
|Логарифм|Замедляет рост больших значений|

**Почему именно квадрат и логарифм?** Так можно интерпретировать математическое поведение выбранного преобразования. Но авторы **не предоставляют** отдельного экспериментального обоснования, почему эта комбинация оптимальнее других нелинейных функций.

#### **Шаг 5. Используем новые признаки для классификации**

Преобразование применяется отдельно к каждому из $D$ исходных признаков аудиозаписи:

$$ x\in\mathbb R^D \quad\longrightarrow\quad q(x)\in\mathbb R^D $$

Исходные признаки сохраняются. Для преобразованных признаков создаётся дополнительная ветка классификатора.
![[Pasted image 20261221170406.png]]
Веса обеих веток ($w^T_{lin}$,  $b_{lin}$, $w^T_{q}$, $b_{q}$) вычисляются аналитически с помощью **OFP**, который рассматривается в **Block 4.** 

При этом важно понять, эти веса новых веток применяются к ВЕКТОРАМ то есть их результ аты - скаляры, логиты.

$$ \underbrace{w_{\text{lin}}^Tx}_{\text{скаляр}}+b_{\text{lin}} =s_{\text{lin}} $$

$$ \underbrace{w_q^Tq(x)}_{\text{скаляр}}+b_q =s_q $$

После чего складываем два скаляра:

$$ s_{\text{final}}=s_{\text{lin}}+\alpha s_q $$
Где $\alpha=0.25$

**Обе ветки выдают по одному логиту на аудиозапись.**

**Итог:** авторы расширяют возможности линейного классификатора, предоставляя ему нелинейные признаки, специально сконструированные для обнаружения отклонений в сторону синтетической речи.
### Результаты Block 3

Авторы последовательно расширяют набор входных признаков выходного слоя и оценивают качество моделей после адаптации весов.

| Конфигурация                  | ASVspoof 2021 DF EER ↓ | In-The-Wild EER ↓ | Noisy ASR WER ↓ |
| ----------------------------- | ---------------------- | ----------------- | --------------- |
| Baseline                      | 8.32%                  | 11.22%            | 8.09%           |
| + Multi-Layer Readout         | 5.04%                  | 6.47%             | 7.42%           |
| + Multi-Tap Temporal Lifter   | 3.09%                  | 4.18%             | **6.87%**       |
| + One-Sided Quadratic Lifting | **1.98%**              | **2.51%**         | **6.87%**       |

Последнее преобразование применяется к детекции дипфейков, поэтому ASR WER не изменяется.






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
