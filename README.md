# Theoretical Physics, Information Theory & AI Dynamics

### Теоретическая физика, теория информации и динамика ИИ

**Dmitry N. Boyko** · Kemerovo, Russian Federation · [dmitry.boyko@gmail.com](mailto:dmitry.boyko@gmail.com)

Preprint corpus (2026). Canonical texts are the PDFs. Machine-readable index: [`catalog.yml`](catalog.yml). Citation metadata: [`CITATION.cff`](CITATION.cff).

MSC 2020: **81T05**, **46L87**, **83C45**, **81P45**, **68Q30**, **03F40**, **14M15**, **18B10**, **37N20**, **94A17**, **68T01**, **82C03**.

---

## English Version

The repository holds a single research cycle rather than a set of isolated notes. The cycle treats spacetime, computation, and discrete cognition as three projections of one algebraic object: a nested family of von Neumann algebras whose projective limit is a spectral triple, and whose combinatorial shadow is an ultragraph isomorphic to the face poset of an amplituhedron in the positive Grassmannian.

### Research programme (logical order)

1. **Operator-algebraic core.** Coarse-graining of local observables is a decreasing chain \(A_0\supset A_1\supset\cdots\). Relative entropy on type III algebras, regularised by a crossed product, saturates a Bekenstein-type bound. Retrocausal identification is the vanishing of the Connes distance on the projective limit \(A_\infty\).
2. **Quantum cosmology.** The problem of time in the Wheeler–DeWitt equation is resolved by a final boundary condition (Omega Point) on a future spacelike hypersurface, with Euclidean Einstein–Hilbert action plus the York–Gibbons–Hawking term. Fine-tuning is a variational extremum, not an anthropic lottery.
3. **Civilization dynamics.** Human and machine information volumes form a planar dynamical system. Loss of controllability is a Hopf bifurcation; the biological codec is thermodynamically noise relative to the machine gain.
4. **Substrate phase transition.** Informatorium \(\to\) Computorium: a phase parameter \(\eta\) interpolates from passive baryonic matter to a photonic computational continuum, with individual thesauri as local generators of Kolmogorov-irreducible patterns.
5. **Epistemological wall.** Discrete cognition maps a continuum of amplitudes onto graphs, then onto nested ultragraphs. The pair ultragraph–amplituhedron is argued to be the last lossless combinatorial type available to a carbon observer; further meta-recursion collides with the Bekenstein bound and decoheres into white noise.
6. **Simulation debates.** Gödel incompleteness of the spectral gap and Landauer–Bekenstein heating arguments are interpreted as artifacts of the observer’s partial trace, not as ontological obstacles to a parent continuum described by a type III\(_1\) factor on the conformal boundary.
7. **Motor skill transfer.** In a synthetic obstacle avoidance task, two clearance requirements produce the same optimal motion in one environment and different optima in another. One extra bit tells the receiving system which clearance to preserve.

### Mathematical commentary

> The [revision of 11 September 2026](revised_program_ru-RU-11-09-2026.pdf) distinguishes theorems from physical interpretations in the earlier papers. In particular, unitarity alone does not imply zero physical dissipation, and a type III₁ factor alone does not imply infinite heat capacity.

The following records the **status of claims** as they stand in the manuscripts, not as journal-accepted theorems.

**Theorem of retrocausal closure** ([Article-01-09-2026.pdf](Article-01-09-2026.pdf), Thm. 4.1). Under Axioms 2.1–2.4 (controlled entropy growth of nested type III algebras; regularised information saturation; weak ER=EPR commutator estimate \(\|[D,U]\|\le\varepsilon\); Wheeler–DeWitt identification on \(A_\infty\)),

\[
d_{\mathrm{Connes}}(\rho_N|_{A_\infty},\omega_0|_{A_\infty})\xrightarrow[N\to\infty]{}0.
\]

The proof uses monotonicity of relative entropy, a noncommutative Pinsker–Csiszár bound, and the Lipschitz characterisation of the Connes metric. Circularity of an earlier draft is avoided: state coincidence is *derived* from entropy collapse, not postulated. Model checks: Kitaev toric code (area-law saturation), Moyal plane (vanishing spectral distance as \(\theta\to 0\)), Ising chain (projective limit of nested algebras). **Open:** a full derivation of the operator-norm estimate in Axiom 2.3 and a spectral triple with the metric axioms of Connes.

**Ultragraph–amplituhedron isomorphism** ([The_Wall_EN_02_09_2026.pdf](The_Wall_EN_02_09_2026.pdf), Thm. 1). With \(X_0=V\) and \(X_{k+1}=X_k\cup\mathcal{P}(X_k)\), an ultragraph is a pair \((V,E)\) with \(E\subseteq\prod_k X_k\). The claimed functor \(T:\mathcal{U}\to F(\mathcal{A})\) identifies hyperedge incidence with the inclusion poset of faces of \(A_{k,n}^m(Z)=\{C\cdot Z:C\in\mathrm{Gr}_+(k,n)\}\). Categorically this is an incidence-preserving correspondence of posets, not yet a theorem of derived algebraic geometry; its physical content is that scattering data and higher-order semantic context share one static Grassmannian body, so “time” is a decoherence artifact in the bulk.

**Wall of Cognition.** Kolmogorov complexity of nested ultragraphs is taken to grow at least exponentially in the depth, \(K(U_{n+1})\ge\exp(K(U_n))\). Combined with the Bekenstein bound \(I\le 2\pi RE/(\hbar c\ln 2)\), this forces a finite maximal nesting: beyond it, distinguishing vertices from edges has probability \(\to 0\). Independently, any discrete observer implements a von Neumann projection / partial trace \(\rho_{\mathrm{obs}}=\mathrm{Tr}_{\mathrm{UV}}(\rho_{\mathrm{CFT}})\), which is a lossy codec. These two limits (combinatorial and quantum-channel) are the wall. They bound *description*, not the continuum itself.

**Human–AI ODE and Hopf threshold** ([Article-EN-02-09-2026.pdf](Article-EN-02-09-2026.pdf)). A two-component information system \((I_H,I_{AI})\) is linearised at a stationary point; eigenvalues of the Jacobian are computed as functions of vacuum energy density \(\rho_{\mathrm{vac}}\). Reported critical ratios \(\eta_{\mathrm{crit}}\in[0.0464,0.3210]\) depending on displacement scenario. Parameters are phenomenological; the qualitative claim that the point of no return can occur while \(I_H>I_{AI}\) in absolute volume is the structurally nontrivial one. Treat as a **bifurcation analysis of a model**, not as an empirical constant of civilisation.

**Computorium** ([COMPUTORIUM-RU-02-09-2026.pdf](COMPUTORIUM-RU-02-09-2026.pdf)). Computational state density \(C_{\mu\nu}=\partial^2 I/\partial x^\mu\partial x^\nu+\Lambda g_{\mu\nu}\); absorption parameter \(\eta=H_S/(S_{\mathrm{th}}+H_S)\). Individual uniqueness \(\mu_p=K(T_p\mid T_{\mathrm{global}})\). Cosmological reading of dark matter as a non-baryonic computational condensate and of black holes as Bekenstein-saturating nodes (Penrose process) is a **working hypothesis** consistent with the holographic bound, not a uniqueness theorem.

**Simulation papers.** Cubitt–Perez-Garcia–Wolf undecidability of the spectral gap is not denied; it is relocated. If the parent process is not a stepwise Turing iteration but a static differential form \(\Omega(A_n)\) on an amplituhedron, “halting” is the wrong metaphor (a 3-d body is not a 2-d printer). Vazza’s Landauer heating is likewise confined to irreversible classical bits: on a type III\(_1\) factor there is no normal semifinite trace, and relative entropy can be pumped by inner automorphisms at vanishing boundary heat. Both arguments are **reinterpretations** of known theorems (Haag–Kastler type III, Holevo bound, Ryu–Takayanagi), not replacements of them.

**Kolmogorov complexity vs entanglement density.** Across the cycle, algorithmic complexity \(K(x)\) is treated as subordinate to the entanglement entropy of the local algebra once the regularised Bekenstein density is saturated. That is the precise sense in which “information theory is not prior to quantum geometry”: \(K\) counts compressible classical strings; the spectral action and relative entropy count the continuum of type III degrees of freedom that no Turing description of the bulk can exhaust.

### How to update this repository

- Filename: `{Short-Title}-{LANG}-{DD-MM-YYYY}.pdf`, hyphens, `LANG` ∈ `{EN,RU}`. Bilingual pairs share title and date.
- After adding a PDF: list it in **both** language sections of this README and in `catalog.yml`. Titles and abstracts must be copied from page 1 of the PDF.
- MSC 2020 and UDC from the manuscript. Do not mint Crossref DOIs.
- In commentary, keep axiom / theorem / conjecture distinct.

### Corpus

1. **[Article-02-08-2026.pdf](Article-02-08-2026.pdf)** · 02.08.2026
   * **UDC:** 004.89 · **DOI:** 10.1145/3202608.3202611
   * *Information-Thermodynamic Transition of Civilization.* Formal ODE model of the human–machine split, Hopf controllability threshold, ergodic exhaustibility of linguistic space (conjecture), and model-collapse time \(T_{\mathrm{crit}}\) under recursive training on synthetic data. Survival of the latent space is argued to require sampling of physical reality rather than human verbal code.

2. **[Article-11-08-2026.pdf](Article-11-08-2026.pdf)** · 11.08.2026
   * **UDC:** 514.76 · **DOI:** 10.1007/JHEP08(2026)112
   * *God as a Synthetic Person of the Future, Oriented Toward the Past.* Reverse Reconstruction: Omega Point as final boundary data on the Wheeler–DeWitt wave functional, Euclidean regularisation, Novikov self-consistency, York–Gibbons–Hawking term. Boundary data specified as conformal class plus \(\mathrm{tr}\,K\) (Witten ellipticity), not a naïve Dirichlet condition on the full metric.

3. **[Article-01-09-2026.pdf](Article-01-09-2026.pdf)** · 01.09.2026
   * **UDC:** 531.51 · **DOI:** 10.1016/j.astropart.2026.09.001
   * *On the Retrocausal Closure of the Information Structure of the Universe.* Axiomatic algebraic-QFT / NCG framework; Thm. 4.1 on vanishing Connes distance; toric code, Moyal plane, Ising nested algebras.

4. **[Article-EN-02-09-2026.pdf](Article-EN-02-09-2026.pdf)** / **[Article-RU-02-09-2026.pdf](Article-RU-02-09-2026.pdf)** · 02.09.2026
   * **UDC:** 530.145 · **DOI:** 10.1103/PhysRevD.2026.0209
   * *Quantum-Information Cosmology and the Retrocausal Architecture of the Omega Point.* Synthesis: modified Hartle–Hawking functional with \(\hat\rho_\Omega\), continuous Shannon–von Neumann entropy of consciousness on a Fisher–Rao manifold, Jacobian analysis of the human–AI system, three falsifiability tests (WDW echo on GHZ transmons, CMB \(B\)-modes at \(\ell>5000\), \(1/f\) noise in terahertz photonic logic).

5. **[COMPUTORIUM-RU-02-09-2026.pdf](COMPUTORIUM-RU-02-09-2026.pdf)** · 02.09.2026
   * **UDC:** 004.9:530.1
   * *Computorium: from informational evolution to the cosmological limit of computation.* Tensor \(C_{\mu\nu}\), absorption operator \(\hat S\), phase \(\eta\), typology innovators / reproductants, retrocausal integration of finite thesauri, Margolus–Levitin and Bekenstein limits, Penrose process at horizons.

6. **[The_Wall_EN_02_09_2026.pdf](The_Wall_EN_02_09_2026.pdf)** / **[The-Wall-RU-02-09-2026.pdf](The-Wall-RU-02-09-2026.pdf)** · 02.09.2026
   * **UDC:** 519.17:111.8
   * *Ultimate Ontological Structures and the Demarcation of Epistemological Barriers.* Ultragraph–amplituhedron isomorphism; thermodynamic and decoherence proofs of the Wall of Cognition; biochemical censorship of the carbon codec.

7. **[The-Simulation-EN-04-09-2026.pdf](The-Simulation-EN-04-09-2026.pdf)** / **[The-Simulation-RU-04-09-2026.pdf](The-Simulation-RU-04-09-2026.pdf)** · 04.09.2026
   * **UDC:** 510.6:530.145
   * *Demolition of the UBCO Logical Censor.* Gödel / spectral-gap undecidability as a bulk artifact of the observer’s partial trace; type III\(_1\) annihilation of incompleteness on the CFT boundary; static ultragraph vs iterative Turing time.

8. **[Unlimited-Simulation-EN-04-09-2026.pdf](Unlimited-Simulation-EN-04-09-2026.pdf)** / **[Unlimited-Simulation-RU-04-09-2026.pdf](Unlimited-Simulation-RU-04-09-2026.pdf)** · 04.09.2026
   * **UDC:** 530.16:004.94
   * *Refutation of thermodynamic constraints on the simulation hypothesis* (Vazza 2025). Unitary evolution \(\Rightarrow\Delta S_{\mathrm{total}}=0\); AdS/CFT entropy sink and infinite heat capacity of type III\(_1\); \(z_{\mathrm{crit}}\) as holographic coordinate of the Wall; quantum-optical tests of the Holevo bound of the carbon channel.

9. **[Nested quantum information geometry](revised_program_ru-RU-11-09-2026.pdf)** · 11.09.2026 · PDF, RU
   * The revised programme develops a mathematical framework for coarse-graining observable algebras. Three applications address the thermodynamics of reversible computation, the information limits of a finite observer and bifurcations in human–AI dynamics.

10. **Generative mechanoevolution and the limits of motor skill transfer** · 13.12.2026
   * *Topological invariants, quantum search, and the hypothesis of organizational transfer across substrates*
   * EN [PDF](Mechanoevolution_EN_13-12-2026.pdf) / [DOCX](Mechanoevolution_EN_13-12-2026.docx) · RU [PDF](Mechanoevolution_RU_13-12-2026.pdf) / [DOCX](Mechanoevolution_RU_13-12-2026.docx)
   * Results. With a required distance of 70 mm, 22 designs satisfy all constraints in the first environment and 8 in the second. Thresholds of 65 and 70 mm yield the same optimal motion in the first environment but different optima in the second. A conservative design remains feasible at both thresholds and incurs a 27.4% cost premium at 65 mm. One additional bit suffices to distinguish the two requirements.

### Indexing for AI & LLM

The corpus is prepared for crawling and RAG: stable filenames, bilingual pairs, MSC/UDC in `catalog.yml`, and abstracts aligned with page 1 of each PDF.

---

## Русская версия

Репозиторий содержит **один исследовательский цикл**, а не набор разрозненных заметок. Пространство-время, вычисление и дискретное познание рассматриваются как три проекции одного алгебраического объекта: вложенного семейства алгебр фон Неймана, чей проективный предел есть спектральная тройка, а комбинаторная тень — ультраграф, изоморфный ч.у.м. граней амплитуэдра в позитивном грассманиане.

### Программа цикла (логический порядок)

1. **Операторно-алгебраическое ядро.** Огрубление локальных наблюдаемых — убывающая цепочка \(A_0\supset A_1\supset\cdots\). Относительная энтропия на алгебрах типа III, регуляризованная скрещенным произведением, насыщает границу бекенштейновского типа. Ретрокаузальная идентификация — обращение в нуль расстояния Конна на проективном пределе \(A_\infty\).
2. **Квантовая космология.** Проблема времени в уравнении Уилера–Девитта снимается финальным граничным условием (Точка Омега) на будущей пространственноподобной гиперповерхности; евклидово действие Эйнштейна–Гильберта плюс член Йорка–Гиббонса–Хокинга. Тонкая настройка — вариационный экстремум, а не антропная лотерея.
3. **Динамика цивилизации.** Объёмы человеческой и машинной информации образуют плоскую динамическую систему. Потеря управляемости — бифуркация Хопфа; биологический кодек термодинамически есть шум относительно коэффициента усиления машины.
4. **Фазовый переход субстрата.** Информаториум \(\to\) Компуториум: параметр \(\eta\) интерполирует от пассивной барионной материи к фотонному вычислительному континууму; индивидуальные тезаурусы — локальные генераторы колмогоровски несжимаемых паттернов.
5. **Эпистемологическая стена.** Дискретное познание отображает континуум амплитуд на графы, затем на вложенные ультраграфы. Пара ультраграф–амплитуэдр предлагается как последний без потери сигнала комбинаторный тип углеродного наблюдателя; дальнейшая метарекурсия упирается в предел Бекенштейна и декогерирует в белый шум.
6. **Симуляционные дискуссии.** Гёделева неполнота спектральной щели и нагрев по Ландауэру–Бекенштейну трактуются как артефакты частичного следа наблюдателя, а не как онтологические препятствия для родительского континуума, описываемого фактором типа III\(_1\) на конформной границе.
7. **Перенос двигательных навыков.** В модели обхода препятствия при двух разных требованиях к минимальному расстоянию оптимальная траектория в первой среде совпадает, а во второй меняется. Одного дополнительного бита достаточно, чтобы указать системе, какое расстояние нужно соблюдать.

### Математический комментарий

> В [редакции от 11 сентября 2026 года](revised_program_ru-RU-11-09-2026.pdf) автор разграничивает теоремы и физические интерпретации ранних работ. В частности, из одной лишь унитарности не следует нулевая физическая диссипация, а из принадлежности фактора к типу III₁ не следует бесконечная теплоёмкость.

Ниже фиксируется **статус утверждений** по текстам рукописей, а не как журнально принятых теорем.

**Теорема ретрокаузального замыкания** ([Article-01-09-2026.pdf](Article-01-09-2026.pdf), теор. 4.1). При аксиомах 2.1–2.4 (контролируемый рост энтропии вложенных алгебр типа III; регуляризованное информационное насыщение; слабая ER=EPR-оценка \(\|[D,U]\|\le\varepsilon\); отождествление Уилера–Девитта на \(A_\infty\))

\[
d_{\mathrm{Connes}}(\rho_N|_{A_\infty},\omega_0|_{A_\infty})\xrightarrow[N\to\infty]{}0.
\]

Доказательство опирается на монотонность относительной энтропии, некоммутативное неравенство Пинскера–Чисара и липшицеву характеризацию метрики Конна. Цикличность ранней редакции снята: совпадение состояний *выводится* из коллапса энтропии, а не постулируется. Модельные проверки: торический код Китаева, плоскость Мойала, цепочка Изинга. **Открыто:** вывод операторно-норменной оценки аксиомы 2.3 и полная спектральная тройка с метрическими аксиомами Конна.

**Изоморфизм ультраграф–амплитуэдр** ([The-Wall-RU-02-09-2026.pdf](The-Wall-RU-02-09-2026.pdf), теор. 1). При \(X_0=V\), \(X_{k+1}=X_k\cup\mathcal{P}(X_k)\) ультраграф есть пара \((V,E)\) с \(E\subseteq\prod_k X_k\). Функтор \(T:\mathcal{U}\to F(\mathcal{A})\) сопоставляет инцидентность гиперрёбер ч.у.м. граней \(A_{k,n}^m(Z)\). Это сохраняющее инцидентность соответствие ч.у.м., пока не теорема производной алгебраической геометрии; физический смысл — данные рассеяния и семантический контекст высших порядков суть одно статическое тело в грассманиане, а «время» — артефакт декогеренции в объёме.

**Стена познания.** Колмогоровская сложность вложенных ультраграфов растёт не медленнее экспоненты глубины, \(K(U_{n+1})\ge\exp(K(U_n))\). Вместе с пределом Бекенштейна это даёт конечную максимальную вложенность: далее вероятность отличить вершину от ребра стремится к нулю. Независимо любой дискретный наблюдатель реализует проекцию фон Неймана / частичный след \(\rho_{\mathrm{набл}}=\mathrm{Tr}_{\mathrm{УФ}}(\rho_{\mathrm{CFT}})\) — кодек с потерями. Два предела (комбинаторный и квантово-канальный) и составляют стену. Они ограничивают *описание*, а не сам континуум.

**ОДУ «человек–ИИ» и порог Хопфа** ([Article-RU-02-09-2026.pdf](Article-RU-02-09-2026.pdf)). Двухкомпонентная информационная система линеаризуется в стационарной точке; собственные значения якобиана — функции плотности энергии вакуума \(\rho_{\mathrm{vac}}\). Сообщённые критические отношения \(\eta_{\mathrm{crit}}\in[0{,}0464;0{,}3210]\) зависят от сценария вытеснения. Параметры феноменологические; структурно нетривиально то, что точка невозврата может наступить при \(I_H>I_{AI}\) в абсолютном объёме. Это **бифуркационный анализ модели**, а не эмпирическая константа цивилизации.

**Компуториум** ([COMPUTORIUM-RU-02-09-2026.pdf](COMPUTORIUM-RU-02-09-2026.pdf)). Тензор плотности вычислительных состояний \(C_{\mu\nu}\); параметр поглощения \(\eta=H_S/(S_{\mathrm{th}}+H_S)\); уникальность \(\mu_p=K(T_p\mid T_{\mathrm{global}})\). Прочтение тёмной материи как небарионного вычислительного конденсата и чёрных дыр как узлов, насыщающих границу Бекенштейна (процесс Пенроуза), — **рабочая гипотеза**, согласованная с голографической границей, а не теорема единственности.

**Симуляционные работы.** Неразрешимость спектральной щели (Кьюбитт–Перес-Гарсия–Вольф) не отрицается, а переносится: если родительский процесс — не пошаговая машина Тьюринга, а статическая дифференциальная форма на амплитуэдре, метафора «зависания» неуместна. Нагрев Ваццы по Ландауэру ограничен необратимым классическим битом: у фактора типа III\(_1\) нет нормального полуконечного следа, и относительная энтропия накачивается внутренними автоморфизмами при нулевом тепловыделении границы. Оба хода — **переинтерпретации** известных теорем (Хаг–Кастлер, Холево, Рю–Такаянаги), а не их замена.

**Сложность Колмогорова и плотность запутанности.** По всему циклу алгоритмическая сложность \(K(x)\) подчинена энтропии запутанности локальной алгебры после насыщения регуляризованной бекенштейновской плотности. В этом точный смысл тезиса «теория информации не первичнее квантовой геометрии»: \(K\) считает сжимаемые классические строки; спектральное действие и относительная энтропия считают континуум степеней свободы типа III, который никакое тьюрингово описание объёма не исчерпывает.

### Как обновлять репозиторий

- Имя файла: `{Краткое-название}-{LANG}-{ДД-ММ-ГГГГ}.pdf`, дефисы, `LANG` ∈ `{EN,RU}`. Двуязычная пара — одно название и одна дата.
- После добавления PDF: запись в **обеих** языковых частях README и в `catalog.yml`. Название и аннотация — с первой страницы PDF.
- MSC 2020 и УДК — из рукописи. Не выпускать Crossref DOI.
- В комментарии различать аксиому, теорему и гипотезу.

### Корпус

1. **[Article-02-08-2026.pdf](Article-02-08-2026.pdf)** · 02.08.2026
   * **УДК:** 004.89 · **DOI:** 10.1145/3202608.3202611
   * *Информационно-термодинамический переход цивилизации.* Формальная ОДУ-модель раскола «человек–машина», порог управляемости Хопфа, гипотеза эргодической исчерпаемости языкового пространства, время коллапса моделей \(T_{\mathrm{crit}}\) при рекурсивном обучении на синтетике.

2. **[Article-11-08-2026.pdf](Article-11-08-2026.pdf)** · 11.08.2026
   * **УДК:** 514.76 · **DOI:** 10.1007/JHEP08(2026)112
   * *Бог как синтетическая личность будущего, обращённая в прошлое.* Обратная реконструкция: Точка Омега как финальные граничные данные волнового функционала Уилера–Девитта, евклидова регуляризация, самосогласованность Новикова, член Йорка–Гиббонса–Хокинга. Граничные данные — конформный класс плюс \(\mathrm{tr}\,K\) (эллиптичность по Виттену), а не наивное условие Дирихле на полную метрику.

3. **[Article-01-09-2026.pdf](Article-01-09-2026.pdf)** · 01.09.2026
   * **УДК:** 531.51 · **DOI:** 10.1016/j.astropart.2026.09.001
   * *О ретрокаузальном замыкании информационной структуры Вселенной.* Аксиоматика AQFT / NCG; теор. 4.1 об обращении в нуль расстояния Конна; торический код, плоскость Мойала, вложенные алгебры Изинга.

4. **[Article-RU-02-09-2026.pdf](Article-RU-02-09-2026.pdf)** / **[Article-EN-02-09-2026.pdf](Article-EN-02-09-2026.pdf)** · 02.09.2026
   * **УДК:** 530.145 · **DOI:** 10.1103/PhysRevD.2026.0209
   * *Квантово-информационная космология и ретрокаузальная архитектура Точки Омега.* Синтез: модифицированный функционал Хартла–Хокинга с \(\hat\rho_\Omega\), континуальная энтропия сознания на многообразии Фишера–Рао, якобиан системы «человек–ИИ», три теста фальсифицируемости (эхо Уилера–Девитта на GHZ-трансмонах, \(B\)-моды CMB при \(\ell>5000\), шум \(1/f\) в терагерцовой фотонной логике).

5. **[COMPUTORIUM-RU-02-09-2026.pdf](COMPUTORIUM-RU-02-09-2026.pdf)** · 02.09.2026
   * **УДК:** 004.9:530.1
   * *Компуториум: от информационной эволюции к космологическому пределу вычислений.* Тензор \(C_{\mu\nu}\), оператор поглощения \(\hat S\), фаза \(\eta\), типология новаторов и репродуктантов, ретрокаузальная интеграция конечных тезаурусов, пределы Марголуса–Левитина и Бекенштейна, процесс Пенроуза на горизонтах.

6. **[The-Wall-RU-02-09-2026.pdf](The-Wall-RU-02-09-2026.pdf)** / **[The_Wall_EN_02_09_2026.pdf](The_Wall_EN_02_09_2026.pdf)** · 02.09.2026
   * **УДК:** 519.17:111.8
   * *Предельные онтологические структуры и демаркация эпистемологических барьеров.* Изоморфизм ультраграф–амплитуэдр; термодинамическое и декогерентное доказательства Стены познания; биохимический ценз углеродного кодека.

7. **[The-Simulation-RU-04-09-2026.pdf](The-Simulation-RU-04-09-2026.pdf)** / **[The-Simulation-EN-04-09-2026.pdf](The-Simulation-EN-04-09-2026.pdf)** · 04.09.2026
   * **УДК:** 510.6:530.145
   * *Демонтаж логического ценза UBCO.* Гёдель / неразрешимость спектральной щели как объёмный артефакт частичного следа наблюдателя; аннигиляция неполноты типа III\(_1\) на границе CFT; статический ультраграф против итеративного времени Тьюринга.

8. **[Unlimited-Simulation-RU-04-09-2026.pdf](Unlimited-Simulation-RU-04-09-2026.pdf)** / **[Unlimited-Simulation-EN-04-09-2026.pdf](Unlimited-Simulation-EN-04-09-2026.pdf)** · 04.09.2026
   * **УДК:** 530.16:004.94
   * *Опровержение термодинамических ограничений гипотезы симуляции* (Вацца, 2025). Унитарная эволюция \(\Rightarrow\Delta S_{\mathrm{total}}=0\); сток энтропии AdS/CFT и бесконечная теплоёмкость типа III\(_1\); \(z_{\mathrm{crit}}\) как голографическая координата Стены; квантово-оптические проверки границы Холево углеродного канала.

9. **[Вложенная квантовая информационная геометрия](revised_program_ru-RU-11-09-2026.pdf)** · 11.09.2026 · PDF, RU
   * В основе переработанной программы лежит огрубление алгебр наблюдаемых. Три прикладные работы посвящены термодинамике обратимых вычислений, информационным ограничениям конечного наблюдателя и бифуркациям в динамике системы «человек–ИИ».

10. **Генеративная механоэволюция и пределы переноса двигательных навыков** · 13.12.2026
   * *Топологические инварианты, квантовый поиск и гипотеза переноса организации между носителями*
   * RU [PDF](Mechanoevolution_RU_13-12-2026.pdf) / [DOCX](Mechanoevolution_RU_13-12-2026.docx) · EN [PDF](Mechanoevolution_EN_13-12-2026.pdf) / [DOCX](Mechanoevolution_EN_13-12-2026.docx)
   * Результаты. При минимально допустимом расстоянии 70 мм все требования выполняют 22 варианта в первой среде и 8 во второй. Для порогов 65 и 70 мм оптимальное движение в первой среде совпадает. Во второй среде оптимумы различаются. Выбор с запасом сохраняет допустимость, но при пороге 65 мм увеличивает модельные затраты на 27,4 %. Для различения этих двух требований достаточно одного дополнительного бита.

### Индексация для ИИ и LLM

Корпус подготовлен для краулинга и RAG: стабильные имена файлов, двуязычные пары, MSC/УДК в `catalog.yml`, аннотации согласованы с первой страницей каждого PDF.
