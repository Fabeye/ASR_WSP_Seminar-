---
type: backlog
priority: P3
status: parked
tags: [backlog]
---

# Research Backlog

↑ [[Weight-Space Programming — MOC]]

> [!caution] Не открывать до семинара
> Здесь темы, которые интересны, но **не являются prerequisite** для AudioWSP. Если во время чтения возник соблазн углубиться, допиши строку сюда и вернись к P0.
> Правило: тема переходит в активную работу только после 15 Dec (или 22 Dec), и только если связана с конкретным вопросом из [[Research Questions]].

## Parking lot: идеи во время чтения
| Date | Idea / term | Где встретил | Связанный вопрос | Почему не сейчас |
|---|---|---|---|---|
| | | | | |

## P2 deferred (если семинар перенесут)
См. [[Reading Queue#P2 — если успею или если семинар перенесут на 22 Dec]]: Tracr (полное чтение), RASP, Transformer Circuits, RepE, ROME, Magenta blog, EEG/ECG WSP.

## Historical foundations: полное чтение (после семинара)
Минимум до семинара (≤ 30 min) и таблица парадигм: [[Historical Foundations of Weight-Space Programming]]. Ниже только то, что **сверх** минимума.

Кластер «сеть / система пишет веса»: FWP → Hypernetworks → Text-to-LoRA (динамические адаптеры) → Test-Time Learning. Общий вопрос кластера: **чем специально обученный weight programmer отличается от универсальной LLM, выполняющей WSP?**

## P3 topics
| Topic | Связь с WSP / AudioWSP | Related question | Starting source |
|---|---|---|---|
| Fast Weight Programmers / linear attention | slow net программирует fast weights; исторический «специализированный» weight programmer | Q1, Q9 | [Linear Transformers Are Secretly FWP (2021)](https://arxiv.org/abs/2102.11174), full; до семинара только abstract |
| Hypernetworks | сеть, генерирующая веса, ср. LLM как генератор весов; ср. FWP | Q9 | [HyperNetworks (2016)](https://arxiv.org/abs/1609.09106) |
| Text-to-LoRA | генерация адаптеров по описанию (динамические адаптеры), альтернатива fine-tuning; ближе всего к «NL spec → веса», но генератор обучен | Q8, Q9 | [Text-to-LoRA (2025)](https://arxiv.org/abs/2506.06105) |
| Hand-set weights (AdderBoard) | люди и агенты вручную задают веса крошечного Transformer; упомянут в Sparks *Background* без ссылки | Q4 | [AdderBoard repo](https://github.com/anadim/AdderBoard), найден поиском, не проверял детально |
| WSP applications (other domains) | medical imaging без данных ([2611.12066](https://arxiv.org/abs/2611.12066)), квантовые схемы: работает при интерпретируемой структуре ([2611.11537](https://arxiv.org/abs/2611.11537)); бенчмарк редактирования IWIBench ([2611.08647](https://arxiv.org/abs/2611.08647), пересекается с WEBench) | Q4, Q5, Q10 | только abstracts |
| Learned optimizers | оптимизатор как обучаемая функция | Q9 | |
| Meta-learning | | Q9 | |
| Test-Time Training / Learning | адаптация без полного fine-tuning, ср. OFP; ср. fast weights как обновление во время inference | Q8 | |
| Neural weight-space representations | веса как входные данные | Q3 | |
| Permutation symmetries in weight space | почему "читать" веса трудно | Q3 | |
| Mechanistic interpretability | | Q3 | |
| Superposition | ограничения линейных направлений | Q3, Q6 | |
| Sparse Autoencoders | альтернативный способ найти направления | Q6 | |
| Activation steering | ср. Block 1–2 | Q6 | |
| Model merging | ср. Block 6 | Q10 | |
| Task arithmetic | edits как векторы в weight space | Q10 | |
| LLM-driven NAS | | Q9 | |
| Self-modifying neural networks | | Q1 | |
| Recursive self-improvement | | Q1 | |

## After the seminar
- [ ] Ретроспектива: какие вопросы аудитории застали врасплох?
- [ ] Какие из [[Research Questions]] остались открытыми и что из backlog может их закрыть?
- [ ] Аудиоэксперимент, если не сделан → [[Practical Experiments#Optional — audio experiment (speaker ID)]]
