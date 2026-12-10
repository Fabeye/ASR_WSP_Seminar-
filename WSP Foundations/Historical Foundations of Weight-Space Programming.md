---
type: concept-map
title: Historical Foundations of Weight-Space Programming
aliases: ["Historical Foundations of WSP"]
priority: P0 (минимум ≤ 30 min) / P2–P3 (полное чтение)
status: not-started
created: 2026-12-08
tags: [wsp, history, prior-art]
---

# Historical Foundations of Weight-Space Programming

↑ [[Weight-Space Programming — MOC]] · ← [[Sparks of Weight-Space Programming]] · → [[Research Questions|Why Can LLMs Program Weights?]]

> [!important] Главная оговорка
> Исторические предшественники показывают, что веса **можно** создавать не только градиентным спуском: их пишет обученная сеть или формальный компилятор. Но сами по себе они **не объясняют**, почему эта способность возникла у LLM общего назначения, которую никто специально не учил писать веса.
> Вопрос происхождения остаётся в [[Research Questions#Q1 — Origin|Q1]] и [[Research Questions#Q2 — Composition of skills|Q2]]. Аргумент «такое уже было» на него **не отвечает**.

> [!info] Откуда эти источники
> Все три ссылки стоят в **одном предложении введения** [[Sparks of Weight-Space Programming|Sparks]] (проверено 8 Dec 2026):
> *"Today, weights are written by optimization, by custom networks trained to write them, or by compilers from formal programs."*
> Каждой части предложения соответствует своя ссылка: Software 2.0 → 2102.11174 → 2301.05062.
> Кроме того, в *Response to Comments* Sparks приводят fast weight programmers как пример прежних работ, где модель была *"trained narrowly to read or write weights in a specific domain"*.

## Four paradigms of weight authorship

| Paradigm | Weight author | Specification |
|---|---|---|
| Software 2.0 | Optimizer | Data and objective function |
| Fast Weight Programming | Trained neural network | Input representations |
| Neural Network Compilation | Formal compiler | Formal program |
| LLM-driven WSP | General-purpose LLM | Natural-language specification |

### Differences (заполнить самостоятельно)
<!-- Объяснение различий: своими словами, после чтения минимума ниже. -->

| Axis                                                        | Software 2.0 | FWP | Compilation | LLM-driven WSP |
| ----------------------------------------------------------- | ------------ | --- | ----------- | -------------- |
| Нужен ли gradient descent, чтобы получить *эти* веса?       |              |     |             |                |
| Кто обучен и на чём?                                        |              |     |             |                |
| Обобщается ли автор весов на новые задачи без переобучения? |              |     |             |                |
| Насколько интерпретируемы полученные веса?                  |              |     |             |                |
| Гарантия корректности                                       |              |     |             |                |

**Моё объяснение:**

> [!question] Решить самому: нужна ли пятая строка?
> В разделе *Background* Sparks упоминают **AdderBoard**: агенты и люди вручную задают веса крошечного Transformer для сложения ([repo](https://github.com/anadim/AdderBoard); в Sparks ссылки нет, репозиторий нашёл поиском). Это отдельная парадигма «hand-set weights» или частный случай компиляции? → P3 в [[Research Backlog]].

---

## Reading minimum before the seminar (≤ 30 min)

| Source | Scope до семинара | Time | Полное чтение |
|---|---|---|---|
| Software 2.0 | Full article | 10 min | — |
| Linear Transformers Are Secretly FWP | Abstract | 3–5 min | P3 → [[Research Backlog]] |
| Tracr | Abstract + Introduction | 10–15 min | P2 → [[Reading Queue#P2 — если успею или если семинар перенесут на 22 Dec]] |
| **Итого** | | **23–30 min** | |

Достаточное понимание: могу своими словами заполнить строку *Weight author → Specification* для каждой парадигмы и ответить на наводящие вопросы ниже **без математических деталей**.

---

## 1. Software 2.0 (Karpathy, 2017)

> [!info] Source
> - **Link:** https://karpathy.medium.com/software-2-0-a64152b37c35
> - **Type:** essay · historical precursor (парадигма «веса = код, оптимизация = поиск программы»)
> - **Priority:** P0 · **Scope:** full article · **Time:** 10 min
> - **Goal:** понять концепцию весов нейросети как программного кода, а оптимизации как поиска программы в непрерывном пространстве.
> - ⚠ **Доступность:** Medium вернул 403 на автоматическую проверку 8 Dec 2026. URL взят напрямую из Sparks; открой в браузере. Если paywall, ищи зеркало того же текста, а не пересказ.

**Notes:**

The “classical stack” of **Software 1.0** is what we’re all familiar with — it is written in languages such as Python, C++, etc. It consists of explicit instructions to the computer written by a programmer. By writing each line of code, the programmer identifies a specific point in program space with some desirable behavior.
In contrast, **Software 2.0** is written in much more abstract, human unfriendly language, such as the weights of a neural network. No human is involved in writing this code because there are a lot of weights (typical networks might have millions), and coding directly in weights is kind of hard (I tried).

Instead, our approach is to specify some goal on the behavior of a desirable program (e.g., “satisfy a dataset of input output pairs of examples”, or “win a game of Go”), write a rough skeleton of the code (i.e. a neural net architecture) that identifies a subset of program space to search, and use the computational resources at our disposal to search this space for a program that works. In the case of neural networks, we restrict the search to a continuous subset of the program space where the search process can be made (somewhat surprisingly) efficient with backpropagation and stochastic gradient descent.

![[Pasted image 20261208222837.png]]

Software 3.0 - Revisited concept from Karpathyan, in 2025. 3.0 is 'programing' via natural language with the help of LLMs. And now he says tat 1.0, 2.0 and 3.0 can coexist, not replace each other.
![[Pasted image 20261208230041.png]]
## 2. Linear Transformers Are Secretly Fast Weight Programmers (2021)

> [!info] Source
> - **Link:** https://arxiv.org/abs/2102.11174 · Schlag, Irie, Schmidhuber · arXiv, Feb 2021 (v3: Jun 2021)
> - **Type:** historical precursor (нейросеть пишет веса другой нейросети) + математическая связь с linear attention
> - **Priority:** до семинара **Abstract, 3–5 min** · полное чтение **P3**
> - **Goal:** понять историческую концепцию сетей, программирующих веса других сетей, и связь FWP с linear attention.
> - **Не нужно до семинара:** kernel functions, delta rule, вывод эквивалентности, эксперименты.

**Наводящие вопросы**
- [ ] Что такое slow weights и fast weights?
- [ ] Как одна нейросеть может генерировать параметры другой?
- [ ] Чем специально обученный Weight Programmer отличается от универсальной LLM, выполняющей WSP?
- [ ] Как это связано с Hypernetworks, Test-Time Learning и динамическими адаптерами? → [[Research Backlog#P3 topics]]

**Notes:**
![[Pasted image 20261209162539.png]]
![[Pasted image 20261210114536.png]]
Вспомним, как работает одна attention head обычного Transformer при autoregressive inference. Keys и Values всех предыдущих токенов сохраняются. Когда приходит новый токен, его Query взаимодействует со всеми сохранёнными Keys.

$$y_t=\sum_{i=1}^{t} \underbrace{ \frac{e^{k_i^Tq_t}}{\sum_{j=1}^{t}e^{k_j^Tq_t}} }_{\text{Attention score}} v_i $$
Проблема заключается в том, что с каждым новым токеном увеличиваются и объём хранимой информации, и количество необходимых вычислений.

Авторы Linear Transformer предложили альтернативу: **вместо хранения отдельных репрезентаций всех токенов хранить их агрегированное представление фиксированного размера.**

### **Как этого добиться математически?**

Как ты уже правильно заметил, со стандартным Softmax это напрямую невозможно. Поэтому меняется сама функция attention.

Вместо:

$$\kappa(k,q)=e^{k^Tq} $$

используется функция сходства:

$$ \kappa'(k,q)=\phi(k)^T\phi(q) $$

Например:

$$ \phi(x)=\operatorname{ELU}(x)+1 $$
![[Pasted image 20261210121719.png]]

Теперь можно вынести Query за пределы суммы (раньше нельзя было):

$$ y_t= \frac{ \left(\sum_{i=1}^{t}v_i\phi(k_i)^T\right)\phi(q_t) }{ \left(\sum_{i=1}^{t}\phi(k_i)\right)^T\phi(q_t) } $$

Обозначим числитель через матрицу памяти:

$$M_t=\sum_{i=1}^{t}v_i\phi(k_i)^T $$

А часть знаменателя через вектор:

$$ z_t=\sum_{i=1}^{t}\phi(k_i) $$

Тогда получим:

$$ y_t=\frac{M_t\phi(q_t)}{z_t^T\phi(q_t)} $$

$\phi(q)$ не сокращаются потому что вектора 

Всё! Теперь вместо хранения всех предыдущих Keys и Values нам достаточно хранить $M_t$ и $z_t$.
![[Pasted image 20261210120858.png]]
Мы намеренно меняем механизм attention ради экономии вычислительных ресурсов. Потенциальная потеря качества — цена этой экономии.

**Как это концептуально интерпретировать?**

В обычном Attention мы храним историю и используем Query для поиска по этой истории.

В Linear Attention мы постоянно записываем историю в матрицу \(M_t\), а Query используем для извлечения информации из неё.

$$\underbrace{M_t}_{\text{память}} = \underbrace{M_{t-1}}_{\text{старая память}} + \underbrace{v_t\phi(k_t)^T}_{\text{запись информации}}$$

$$y_t= \frac{ \overbrace{M_t\phi(q_t)}^{\text{чтение из памяти}} }{ \underbrace{z_t^T\phi(q_t)}_{\text{нормализация}} }$$
И здесь появляется очень интересная интерпретация: $M_t$ **можно рассматривать как матрицу весов линейного слоя, которая динамически обновляется во время инференса посредством rank-1 обновлений.**

Это и есть концепция Fast Weights.

Но у такого подхода есть фундаментальная цена: мы сжимаем потенциально бесконечную историю в состояние фиксированного размера. Отдельные записи могут интерферировать друг с другом, и часть информации теряется. В отличие от обычного Attention, у нас больше нет прямого доступа к каждому предыдущему Key и Value.

**Что заметили авторы нашей статьи?**

Они посмотрели на следующую формулу:

$$M_t=M_{t-1}+v_t\phi(k_t)^T $$

И на способ использования полученной матрицы (пока без нормализации):

$$y_t=M_t\phi(q_t) $$

И поняли, что это очень похоже на обычный линейный слой:

$$ y=Wx $$

Только вместо постоянных весов $W$ используются динамически вычисляемые веса $M_t$.

Именно такая идея существовала в Fast Weight Programmers 1991 года.

![[Pasted image 20261210125400.png]]

Здесь не существует двух полноценных Transformer.

Slow Network — это обычные обучаемые проекции, которые генерируют Q, K и V.

Fast Network — это фактически один динамический линейный слой, матрица которого конструируется из этих репрезентаций.

Твой предыдущий скептицизм здесь совершенно уместен: **на этом этапе программирование весов действительно является переинтерпретацией уже существующих вычислений.**

От того, что мы назовём промежуточную матрицу весами, а не активациями, качество модели не изменится.

Но эта переинтерпретация позволяет обнаружить проблему.

**Linear Attention плохо работает как память**

![[Pasted image 20261210125659.png]]
![[Pasted image 20261210125712.png]]
![[Pasted image 20261210125758.png]]

**Delta Rule — реальное изменение архитектуры**

Авторы предлагают перед записью новой информации сначала прочитать старую.

 **Шаг 1. Узнать, что уже записано**
$$\bar v_t=M_{t-1}k_t$$

**Шаг 2. Вычислить разницу**
$$e_t=v_t-\bar v_t$$

**Шаг 3. Записать только необходимое изменение**
$$M_t=M_{t-1}+\beta_te_tk_t^T$$
Подставим всё в одну формулу:
$$\boxed{ M_t=M_{t-1}+ \beta_t(v_t-M_{t-1}k_t)k_t^T }$$

![[Pasted image 20261210130511.png]]
![[Pasted image 20261210130519.png]]
![[Pasted image 20261210130523.png]]
![[Pasted image 20261210130550.png]]
![[Pasted image 20261210130603.png]]

**Зачем нужен коэффициент β?**

Не всякая новая информация обязательно должна заменять старую. Поэтому авторы позволяют Slow Network самой предсказывать силу записи:

$$\beta_t=\operatorname{sigmoid}(W_\beta x_t)$$
Получается, модель обучается не только тому, какую информацию записывать, но и тому, насколько сильно она должна изменить содержимое памяти.
![[Pasted image 20261210131051.png]]
**То есть один шаг forward pass математически эквивалентен одному шагу градиентного спуска по маленькой локальной задаче.**

Но запускать backpropagation внутри inference не нужно. Формула градиента уже известна и встроена в архитектуру.

Более того, вход, target и learning rate этой маленькой задачи генерирует сама Slow Network.

### **Как выглядит реальное обучение архитектуры?**

Теперь соберём всё вместе.

Авторы берут практически обычную многослойную Transformer-архитектуру, но заменяют механизм Self-Attention.
![[Pasted image 20261210131212.png]]

 **Что происходит во время training?**

Допустим, передаём модели 384 токена.

В начале независимой последовательности fast weights равны нулю. Затем каждый токен формирует Q, K, V и β, обновляет память через Delta Rule и получает результат чтения. После последнего слоя вычисляется обычный next-token prediction loss.

Затем выполняется backpropagation через всю цепочку операций.
![[Pasted image 20261210131533.png]]

![[Pasted image 20261210131846.png]]
### **DPFP — второе оригинальное предложение статьи**

Помимо Delta Rule, авторы предлагают собственную функцию преобразования Keys и Queries.

Помнишь проблему с тремя ключами в двумерном пространстве?

Можно попробовать увеличить размерность пространства, чтобы ключи меньше пересекались.

Предлагаемый метод называется **Deterministic Parameter-Free Projection (DPFP)**.

Рассмотрим простейший пример из статьи.

У нас есть вектор:

$$k=(k_1,k_2)$$

Преобразуем его в четырёхмерный вектор:

$$\phi(k)= \begin{pmatrix} r(k_1)r(k_2)\\ r(-k_1)r(k_2)\\ r(k_1)r(-k_2)\\ r(-k_1)r(-k_2) \end{pmatrix}$$

где $$r(x)=\operatorname{ReLU}(x)$$
Что это нам даёт?
![[Pasted image 20261210132226.png]]
![[Pasted image 20261210132301.png]]
**DPFP увеличивает потенциальную ёмкость памяти, а Delta Rule улучшает использование имеющейся ёмкости.**


Собсна считается что медленные веса именно что ПРОГРАМИИРУЮТ быстрые веса потому что в самом начлае во время инференса эти быстрые веса нулевые и лишь с притоком инпут токенов в медленные веса и на основе их аутпута начинются формироваться эти самые быстрые веса которые грубо говоря и являются финальным линейным слоем для аутпута модели. То есть в неекотором смысле это реально интерпритирутся как то, что медленные веса генерируюи быстрые веса для какого-то своего таска, то есть одна модель генерит другую модель с нуля, а из-за схожести механизма генерации весов с бэкпропом градиентного спуска аналогия еще сильнее.


## 3. Tracr — Compiled Transformers as a Laboratory for Interpretability (2023)

> [!info] Source
> - **Link:** https://arxiv.org/abs/2301.05062 · Lindner, Kramár, Farquhar, Rahtz, McGrath, Mikulik · NeurIPS 2023 (Spotlight) · [code](https://github.com/google-deepmind/tracr)
> - **Type:** historical precursor (компиляция формальной программы в веса без gradient descent)
> - **Priority:** до семинара **Abstract + Introduction, 10–15 min** · полное чтение **P2**
> - **Goal:** понять, как формально описанный алгоритм компилируется непосредственно в веса Transformer.
> - **Prerequisite для полного чтения:** RASP (P2 в [[Reading Queue]]). Для Abstract + Intro не нужен.
> - **Связь с репликацией:** Turing replication утверждает, что frontier LLM *"compile programs into weights"* → [[WSP Replications and Limitations#§2.1 How are the models doing this?]]

**Наводящие вопросы**
- [ ] Как алгоритм может быть представлен через веса нейросети без gradient descent?
- [ ] Какую роль играет RASP?
- [ ] Чем формальный компилятор отличается от LLM, получающей задачу на естественном языке?
- [ ] Насколько гипотеза *LLM-as-a-compiler* объясняет результаты WSP? (Помни про оговорку в начале заметки.)

**Notes:**

## 4. LLM-driven WSP

→ [[Sparks of Weight-Space Programming]] (P0), проверка: [[WSP Replications and Limitations]].

---

## Connections to other notes
- [[Sparks of Weight-Space Programming]]: введение и *Response to Comments* ссылаются на все три предшественника.
- [[Research Questions|Why Can LLMs Program Weights?]]: Q1 (origin), Q2 (composition), Q4 (algorithmic functions; Tracr), Q9 (LLM as optimizer; Software 2.0).
- [[Seminar Outline#Part 1 — What is Weight-Space Programming?]]: слайд с таблицей парадигм.
- [[Seminar Outline#Part 2 — Why can LLMs do this?]]: оговорка «возможность ≠ объяснение».
- [[Research Backlog]]: полное чтение FWP, Hypernetworks, Test-Time Learning, Text-to-LoRA, AdderBoard.

## Relevance to seminar
Один слайд в Part 1: таблица четырёх парадигм. Одна фраза в Part 2: предшественники показывают, что программировать веса можно, но не объясняют, откуда эта способность у LLM.
