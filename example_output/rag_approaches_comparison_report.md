# Порівняння підходів до RAG: naive, sentence-window та parent-child

> **Статус звіту:** сформовано після 2 раундів дослідження та 2 раундів критики.
>
> **Важливий caveat щодо freshness (станом на 2026-04-08):** зовнішня веб-верифікація в цьому середовищі була недоступна, тому частина висновків нижче є **expert synthesis / practitioner heuristics**, а не повністю зовнішньо підтвердженими findings. Framework-specific згадки слід читати обережно.

---

## 1) Коротке визначення RAG

**Retrieval-Augmented Generation (RAG)** — це підхід, у якому LLM перед генерацією відповіді отримує зовнішній контекст із документів або knowledge store. Типовий пайплайн:
1. документи розбиваються на фрагменти;
2. фрагменти індексуються;
3. retriever знаходить релевантні фрагменти за запитом;
4. вони додаються в prompt;
5. модель генерує відповідь на основі запиту + retrieved context.

**Сourced:** загальне визначення RAG.  
**Джерела:** `retrieval-augmented-generation.pdf` p.0–2, `large-language-model.pdf` p.7.

---

## 2) Уточнення термінів

### 2.1. Що означає “naive RAG”
Термін **“naive RAG”** варто трактувати як **неформальний baseline-термін**, а не як строго стандартизовану академічну категорію. Зазвичай він означає найпростішу конфігурацію, де:
- документ ділиться на chunks,
- chunks індексуються,
- top-k chunks повертаються напряму в LLM.

**Статус твердження:** heuristic / practitioner usage.

### 2.2. Це не взаємовиключні типи систем
**Naive / sentence-window / parent-child** краще розуміти як **патерни chunking/retrieval design**, а не як жорстко взаємовиключні класи. Їх можна комбінувати з:
- reranking,
- hybrid retrieval,
- metadata filtering,
- contextual compression,
- iterative retrieval.

**Статус твердження:** heuristic / architectural synthesis.

---

## 3) Опис підходів

### 3.1. Naive / baseline chunk retrieval

#### Суть
Документ розбивається на chunks фіксованого або напівфіксованого розміру. Retriever знаходить top-k chunks, які безпосередньо подаються в prompt.

#### Ключова властивість
Одиниця індексації, retrieval і повернення в контекст зазвичай збігається.

#### Переваги
- проста реалізація;
- зручний baseline;
- легко запускати як MVP.

#### Недоліки
- компроміс між точністю retrieval і повнотою контексту;
- chunk boundary effects;
- великі chunks додають шум, малі — рвуть контекст.

#### Де працює добре
- FAQ;
- короткі/середні prose-документи;
- простий semantic lookup.

#### Heuristic expectation
- latency/cost часто нижчі за складніші схеми;
- quality достатня для локальних запитів, але гірша на multi-hop і складно структурованих даних.

---

### 3.2. Sentence-window retrieval

#### Суть
Пошук виконується по дрібних одиницях (часто на рівні речення або дуже малого фрагмента), але в prompt повертається **локальне вікно контексту** навколо знайденого елемента.

#### Ключова властивість
Одиниця пошуку менша за одиницю поверненого контексту.

#### Переваги
- краща локальна точність;
- менше semantic dilution, ніж у великих chunks;
- допомагає, коли відповідь сидить у реченні, але потребує сусідніх речень для інтерпретації.

#### Недоліки
- не вирішує long-range dependencies;
- погано узгоджується з tables і code;
- якщо потрібна інформація з інших секцій, локального window недостатньо.

#### Де працює добре
- prose-документи;
- policy / explanatory docs;
- кейси, де відповідь локально зосереджена.

#### Heuristic expectation
- часто покращує quality порівняно з грубим fixed-chunk baseline для локально-чутливих задач;
- latency/cost залежать від granularності індексу та розміру window.

---

### 3.3. Parent-child / hierarchical retrieval

#### Суть
Пошук відбувається по дрібних **child** units, а після знаходження система повертає ширший **parent** фрагмент — наприклад, секцію або більший chunk.

#### Ключова властивість
Пошук — дрібний, повернення контексту — ширше та структурно цілісніше.

#### Переваги
- хороший баланс між precision і context completeness;
- краще зберігає зміст секцій;
- зменшує ризик вирваного з контексту уривка.

#### Недоліки
- вища інженерна складність;
- parent expansion може додавати шум;
- не вирішує multi-document reasoning сам по собі.

#### Де працює добре
- manuals;
- legal/policy;
- довгі структуровані документи;
- технічна документація з секціями.

#### Heuristic expectation
- quality часто краща за plain small-chunk retrieval на довгих структурованих документах;
- latency/cost часто вищі через більший returned context.

---

## 4) Порівняльна таблиця

| Критерій | Naive / baseline | Sentence-window | Parent-child |
|---|---|---|---|
| Одиниця індексації | Фіксований chunk | Речення / дуже малий фрагмент | Малий child chunk |
| Одиниця повернення в контекст | Той самий chunk | Локальне вікно навколо знайденого елемента | Parent chunk / секція |
| Точність пошуку | Середня, залежить від chunk size | Часто вища локально | Часто висока завдяки child-level search |
| Повнота контексту | Нестабільна | Добра локально | Часто вища на секційному рівні |
| Latency / cost | Часто нижчі | Часто низькі-середні | Часто середні-вищі |
| Складність реалізації | Низька | Середня | Середня-висока |
| Ризик втрати контексту | Високий при дрібних chunks | Нижчий локально | Нижчий для секційного контексту |
| Ризик шуму | Високий при великих chunks | Контрольований | Може бути високим, якщо parent завеликий |
| Найкращі use cases | FAQ, MVP, прості lookup-задачі | Prose, policy, локальні відповіді | Legal, manuals, довгі структуровані документи |
| Статус доказовості | heuristic | heuristic | heuristic |

---

## 5) Typical failure modes

### 5.1. Multi-hop reasoning
Потрібно з’єднати кілька фрагментів із різних секцій або документів.  
**Проблема:** baseline retrieval часто приносить локально релевантні, але неповні докази.

### 5.2. Tables
Таблиці погано вкладаються у plain text chunking.  
**Проблема:** губляться row/column relations і header-value alignment.

### 5.3. Code
Код має AST, символи, імпорти та залежності між файлами.  
**Проблема:** sentence-level або звичайне text chunking часто неприродне.

### 5.4. Cross-section links
У legal/manuals важливі посилання між секціями.  
**Проблема:** retriever може знайти речення з посиланням, але не цільову секцію.

### 5.5. Long-range dependencies
Ключова умова може бути визначена далеко від місця відповіді.  
**Проблема:** навіть sentence-window не рятує, якщо залежність не локальна.

**Статус блоку:** heuristic / practitioner consensus.

---

## 6) Decision matrix за типом даних

| Тип даних | Рекомендований старт | Що часто краще далі | Коли не вистачає | Evidence strength |
|---|---|---|---|---|
| Prose / knowledge base | Naive baseline | Sentence-window або parent-child | Якщо є long-range links або multi-hop | Heuristic |
| Legal | Parent-child / section-aware | + sentence-window для precision | Якщо багато cross-references і exceptions | Heuristic |
| Manuals / technical docs | Parent-child | + section metadata, reranking | Якщо потрібні міжсекційні переходи | Heuristic |
| Tables | Не покладатись лише на ці 3 патерни | Table-aware retrieval | Майже завжди потрібен спецпайплайн | Heuristic |
| Code | Code-aware retrieval | Parent-child на рівні symbol/module | Plain text chunking швидко ламається | Heuristic |
| FAQ | Naive baseline | + reranking | Якщо є багато схожих питань | Heuristic |
| Multi-document QA | Не лише naive | Iterative retrieval, evidence aggregation | Якщо треба multi-hop reasoning | Heuristic |

---

## 7) Сильні та слабкі сторони

### Naive / baseline
**Сильні:** простота, швидкий старт, добрий baseline.  
**Слабкі:** погано тримає складний контекст, чутливий до chunk size.

### Sentence-window
**Сильні:** добра локальна precision, менше шуму, краще працює на boundary-sensitive prose.  
**Слабкі:** не вирішує long-range reasoning, не natural default для tables/code.

### Parent-child
**Сильні:** добре працює на довгих структурованих документах, дає ширший змістовний контекст.  
**Слабкі:** складніший ingestion pipeline, може роздувати context cost.

---

## 8) Практичні рекомендації

1. **Починайте з baseline chunk retrieval** як контрольної точки.
2. Якщо проблема в тому, що модель знаходить правильний факт, але втрачає сусідній зміст — спробуйте **sentence-window**.
3. Якщо проблема в тому, що відповідь потребує секції або ширшого фрагмента документа — спробуйте **parent-child**.
4. Для **legal/manuals** частіше виграє **hierarchical / section-aware** дизайн.
5. Для **tables** і **code** потрібен **structure-aware retrieval**, а не лише інший chunk size.
6. Для **multi-hop / multi-document QA** одного chunking-патерну зазвичай недостатньо — потрібна краща orchestration-логіка retrieval.

---

## 9) What is sourced vs. what is heuristic

| Теза | Статус |
|---|---|
| Загальне визначення RAG та ідея retrieval + generation | Sourced |
| Твердження, що naive = baseline chunk retrieval | Heuristic / practitioner term |
| Порівняння naive vs sentence-window vs parent-child | Переважно heuristic synthesis |
| Твердження про legal/manuals/tables/code use cases | Heuristic |
| Твердження про latency/cost/quality | Heuristic unless benchmarked |
| Framework-specific згадки про LlamaIndex / LangChain | Неповністю верифіковані в цьому середовищі |

---

## 10) Підсумковий висновок

- **Naive / baseline retrieval** — найкраща стартова точка, але не найкраща універсальна production-стратегія.
- **Sentence-window** корисний, коли потрібен **локальний контекст навколо точно знайденого фрагмента**.
- **Parent-child** корисний, коли потрібно **шукати дрібно, а відповідати ширшим секційним контекстом**.
- Для **tables, code, multi-hop, cross-section links** ці три патерни самі по собі часто недостатні.
- Найкраще сприймати їх як **компоновані retrieval design patterns**, а не як взаємовиключні типи систем.

---

## Джерела

### Підтверджені в цьому середовищі
1. `retrieval-augmented-generation.pdf`, p.0–2  
2. `large-language-model.pdf`, p.7  
3. `langchain.pdf`, p.0 — лише загальна згадка про фреймворк, без підтвердження конкретних API.

### Caveat щодо freshness
- Зовнішня веб-верифікація через search-інструмент у цьому сеансі була недоступна.
- Тому **framework-specific деталі не слід вважати повністю підтвердженими станом на 2026-04-08**.
- Більшість прикладних рекомендацій у звіті — **expert synthesis / heuristic guidance**.