# Prompt Engineering and Agentic Software Development

[English edition](https://o2eg.github.io/prompt-and-agent-engineering/en/book.html) · [Учебник на русском](https://o2eg.github.io/prompt-and-agent-engineering/ru/book.html) · [Offline editions](dist/)

A practical textbook and reference for developers building LLM applications and working with coding agents. It covers how models generate answers, how to measure the effect of a prompt change, and how to verify the code an agent delivers.

In one worked example, a revised prompt fixes 15 errors in 100 cases and introduces five new ones. Accuracy rises from 75% to 85%. **Would you ship it if the five new errors were false approvals?** The book shows what to measure alongside the average and how those measurements inform a release decision.

## Questions the book helps you answer

| Engineering question | What you can learn |
| --- | --- |
| Why did the model choose this token? | [Numerical examples](book/en/chapters/fundamentals/architecture.md) explain attention and the KV cache. A [four-token experiment](book/en/chapters/decoding/parameter-interactions.md) shows why the order of sampling filters matters. |
| How should I structure a prompt? | [Few-shot prompting and ReAct](book/en/chapters/fundamentals/prompting.md) illustrate how examples and tool results guide a model. A [classification template](book/en/chapters/prompt-order/prompt-template.md) makes the decision explicit when required data is missing. |
| Did moving the instructions help? | A [four-way comparison](book/en/chapters/prompt-order/case-study.md) separates the effect of block order from that of an extra sentence. [Measured log probabilities](book/en/chapters/prompt-order/mechanics.md) show where two answers diverge. |
| Can the application trust the result? | [Paired evaluations](book/en/chapters/fundamentals/production.md) reveal regressions. A [citation check](book/en/chapters/fundamentals/quality-and-safety.md) explains how a model quoted a real document accurately and still gave the customer the wrong answer. |
| Would the tests catch the bug? | In the [Python exercise](book/en/chapters/agent-development/09-acceptance.md), four tests pass while an operator still cannot find an order. A fifth test exposes a bug triggered by extra spaces in the order number at just one store. |

## Project rules for coding agents

The agent chapters follow an order lookup feature from [specification](book/en/chapters/agent-development/03-spec-driven.md) to acceptance. They give teams concrete material to adapt for their own [`AGENTS.md`](book/en/chapters/agent-development/06-project-harness.md), review checklists and [session handoffs](book/en/chapters/agent-development/08-execution-patterns.md).

- **Architecture.** The service selects the order, the screen displays it, and the test checks the result against an independent record. This division makes it easier to spot a second, slightly different implementation of the same business rule.
- **Development pace.** Each increment delivers one observable behavior. A duplicated rule or a test that passes with a known defect signals [when to pause](book/en/chapters/agent-development/10-code-entropy.md). [Independent reviewers](book/en/chapters/agent-development/11-cross-agent-review.md) examine the same revision for different risks.
- **Reusable checks.** The [project harness](book/en/chapters/agent-development/growing-the-harness.md) grows from one-off scripts into shared API and UI checks. A worked calculation shows when the tokens saved across tasks cover the cost of building those checks.

Both editions include full-text search, topic maps, runnable Python exercises and knowledge checks with explanations. The introductory path assumes no prior ML experience.

---

<details>
<summary><strong>Об учебнике на русском</strong></summary>

Учебник и справочник для разработчиков, которые встраивают языковые модели в приложения и поручают задачи агентам. В книге разобрано, как модель формирует ответ, как измерить эффект от изменения промпта и как проверить код, написанный агентом.

В одном из учебных примеров новый промпт исправляет 15 ошибок на 100 обращениях и добавляет пять новых. Доля правильных ответов растёт с 75% до 85%. **Стоит ли выпускать новую версию, если все пять новых ошибок — ложные разрешения?** На этом примере видно, какие показатели нужны помимо среднего и как они влияют на решение о выпуске.

## На какие вопросы отвечает учебник

| Инженерный вопрос | Что можно узнать |
| --- | --- |
| Почему модель выбрала этот токен? | [Числовые примеры](book/ru/chapters/fundamentals/architecture.md) объясняют работу внимания и KV-кэша. [Опыт с четырьмя токенами](book/ru/chapters/decoding/parameter-interactions.md) показывает, почему важен порядок фильтров сэмплирования. |
| Как построить промпт? | На примерах [few-shot и ReAct](book/ru/chapters/fundamentals/prompting.md) видно, как образцы ответов и результаты вызова инструментов направляют модель. В [шаблоне классификации](book/ru/chapters/prompt-order/prompt-template.md) задано решение на случай, когда не хватает обязательных данных. |
| Помогла ли перестановка инструкций? | [Сравнение четырёх вариантов](book/ru/chapters/prompt-order/case-study.md) разделяет влияние порядка блоков и дополнительной фразы. [Измеренные logprobs](book/ru/chapters/prompt-order/mechanics.md) показывают, где разошлись ответы. |
| Можно ли доверять результату? | [Парное сравнение](book/ru/chapters/fundamentals/production.md) выявляет регрессии. [Проверка цитаты](book/ru/chapters/fundamentals/quality-and-safety.md) объясняет, как модель точно процитировала существующий документ и всё же дала покупателю неверный ответ. |
| Заметят ли тесты ошибку? | В [упражнении на Python](book/ru/chapters/agent-development/09-acceptance.md) четыре теста проходят, а оператор по-прежнему не находит заказ. Пятый тест показывает, что лишние пробелы в номере ломают поиск только в одном магазине. |

## Источник правил для агентной разработки

На примере поиска заказа разобран путь от [спецификации](book/ru/chapters/agent-development/03-spec-driven.md) до приёмки. Команда может взять из книги правила для своего [`AGENTS.md`](book/ru/chapters/agent-development/06-project-harness.md), критерии ревью и [образцы передачи работы между сеансами](book/ru/chapters/agent-development/08-execution-patterns.md).

- **Архитектура.** Сервис выбирает заказ, экран отображает его, а тест сверяет результат с независимой записью. Такое разделение помогает заметить, что в новом модуле появилась чуть изменённая копия бизнес-правила.
- **Темп разработки.** Каждый инкремент даёт один наблюдаемый результат. Копия правила или тест, который проходит с известным дефектом, — повод [приостановить добавление функций](book/ru/chapters/agent-development/10-code-entropy.md). При [независимом ревью](book/ru/chapters/agent-development/11-cross-agent-review.md) агенты проверяют одну ревизию с разных сторон.
- **Повторное использование проверок.** [Проектный harness](book/ru/chapters/agent-development/growing-the-harness.md) вырастает из разовых скриптов в набор общих проверок API и UI. На числовом примере видно, когда экономия токенов на нескольких задачах покрывает затраты на создание проверок.

В обеих версиях есть полнотекстовый поиск, карты тем, упражнения на Python и проверки знаний с объяснениями ответов. Вводный маршрут рассчитан на инженера без опыта в машинном обучении.

</details>
