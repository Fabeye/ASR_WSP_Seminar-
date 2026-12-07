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

> [!info] Source
> - **Main (interactive):** [HF Space](https://huggingface.co/spaces/ishiki-labs/weight-space-programming-for-audio-models) · [direct page](https://ishiki-labs-weight-space-programming-for-audio-models.static.hf.space/index.html)
> - **Math reference:** [AUDIOWSP_UNIFIED_ARCHITECTURE_AND_MATHEMATICS.md](https://github.com/ishikilabsinc/audiowsp/blob/93417c4efd15eb9ee724ce24ca106006a1cce251/AUDIOWSP_UNIFIED_ARCHITECTURE_AND_MATHEMATICS.md)
> - **Code:** [ishikilabsinc/audiowsp @93417c4](https://github.com/ishikilabsinc/audiowsp/tree/93417c4efd15eb9ee724ce24ca106006a1cce251)
> - **Type:** primary research, industry lab, interactive web article. *Peer review: не указано, проверить.*
> - **Time:** 2.5–3.5 h + 60–90 min math doc параллельно
> - **Достаточное понимание:** для каждого блока: задача, инструмент, главный результат, одно слабое место. Blocks 2 и 4: вывод на доске.

> [!note] Что проверено при создании заметки (7 Dec 2026)
> - Авторы, дата (18 Nov 2026) и названия блоков взяты со страницы HF.
> - Две задачи: **Audio Deepfake Detection** и **ASR**.
> - TL;DR (факт со страницы): LLM-агенту дали Python sandbox, он итеративно смотрел на ошибки модели на practice clips, писал код редактирования весов и проверял результат; агент *"converged on six reusable weight-space building blocks"*. Это важно для [[Research Questions#Q6 — WSP vs classical linear algebra|Q6]] / [[Research Questions#Q7 — What needs an LLM|Q7]].
> - Содержание блоков **не пересказано**, его заполняешь ты.

> [!warning] Расхождения между брифом, HF-страницей и math doc
> | Block | Название в брифе | Название на HF-странице | Название в math doc |
> |---|---|---|---|
> | 1 | Augmentation Sensitivity | Benchmarking Weight Sensitivity to Audio Augmentations | Acoustic Nuisance Profiler |
> | 2 | Weight Surgery | Removing Augmentation Sensitivity Without Drop in Performance | Null-Space Surgery & GEVD Projection Surgery |
> | 3 | Multi-layer and Temporal Context | Increasing Context Across Layers | Multi-Tap & One-Sided Rectified Quadratic RKHS Lifting |
> | 4 | One-Forward-Pass Optimization | Finding the Optimal Weights in One Forward Pass | OFP / FPO-1 |
> | 5 | Weight Compression | Compressing Audio Model Weights | **Velocity-Preserving Compression (OT-SVD)** |
> | 6 | Speech Pathways | Consolidating Orthogonal Speech Pathways Into a Single 13.31B Checkpoint | **Dual-Head 40ms CTC Loop Guard & 4-Backbone Neural Span Consensus** |
>
> Block 5 в math doc сфокусирован на сохранении *frame-to-frame velocity*, а не на generic low-rank. Block 6 в math doc описывает CTC loop guard и multi-backbone rescoring. Model merging там не главное. Сверь фокус блоков 5–6 с HF-страницей, прежде чем строить слайды.

---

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

## Block 3 — Temporal and Layer Context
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
