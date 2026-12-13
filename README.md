# Prompt Engineering and Agentic Software Development

[English](https://o2eg.github.io/prompt-and-agent-engineering/en/book.html) · [Русский](https://o2eg.github.io/prompt-and-agent-engineering/ru/book.html) · [Español](https://o2eg.github.io/prompt-and-agent-engineering/es/book.html) · [简体中文](https://o2eg.github.io/prompt-and-agent-engineering/zh/book.html) · [Offline editions](dist/)

**How can a team deliver features with coding agents without spending the time it saves on rework?**

This practical textbook and reference follows a feature from the first request through implementation, independent review and acceptance. Developers can adapt the book’s project rules, agent skills, test scenarios and review prompts to their own codebase.

## Working effectively with coding agents

| Engineering question | Techniques and examples |
| --- | --- |
| What belongs in project rules, a skill or a harness? | [`AGENTS.md`](book/en/chapters/agent-development/06-project-harness.md) records conventions and module boundaries. A [skill](book/en/chapters/agent-development/05-skills.md) tells the agent when to run a check and what evidence to report. The [harness example](book/en/chapters/agent-development/growing-the-harness.md) turns one-off scripts into reusable API and UI checks. |
| How much work should I delegate at once? | A [one-page specification](book/en/chapters/agent-development/03-spec-driven.md) ties each requirement to an observable result. A [feature split into increments](book/en/chapters/agent-development/multi-session-changes.md) shows what a user can verify after each change. |
| When should feature work pause for review? | [Warning signs](book/en/chapters/agent-development/10-code-entropy.md) include a screen bypassing a service or a second copy of a business rule. [Independent reviewers](book/en/chapters/agent-development/11-cross-agent-review.md) examine the same revision for architectural issues, regressions and gaps in test coverage. |
| Can I trust the tests the agent wrote? | In a [Python exercise](book/en/chapters/agent-development/09-acceptance.md), four tests pass even with a known bug. A fifth reproduces the failed order lookup and verifies the fix against an independent record. |
| How can another agent resume an interrupted task? | A [session handoff](book/en/chapters/agent-development/08-execution-patterns.md) captures the revision, commands, observed results and open question. The next agent can reproduce the last check without the original chat. |

**Did the new skill or harness actually help?** The book describes a way to compare the same tasks in fresh sessions. The team tracks the acceptance rate, how often a developer has to intervene and the total cost of all attempts, including failed ones.

## Prompting and evaluating LLM applications

- **Prompt design.** [Few-shot examples and ReAct](book/en/chapters/fundamentals/prompting.md) show how examples and tool results guide a model. A [classification template](book/en/chapters/prompt-order/prompt-template.md) covers missing information and decisions that belong in code.
- **Regression testing.** A [controlled experiment](book/en/chapters/prompt-order/case-study.md) isolates the effect of instruction order. In a separate [worked comparison](book/en/chapters/fundamentals/production.md), a prompt fixes 15 errors in 100 cases and introduces five new ones. The average score hides which cases broke.
- **Diagnosing wrong answers.** A [document retrieval example](book/en/chapters/fundamentals/quality-and-safety.md) traces a correct quote and a wrong answer back to the passage selection step. The [decoding reference](book/en/chapters/decoding/parameter-reference.md) helps investigate inconsistent output, repetition and early stopping.

All four editions include full-text search, topic maps, runnable Python exercises and knowledge checks with explanations. The introductory path assumes no prior ML experience.

---

<details>
<summary><strong>Об учебнике на русском</strong></summary>

**Как команде быстрее выпускать функции с помощью агентов и не тратить выигранное время на переделки?**

В этом учебнике и справочнике разобран путь от первой заявки до реализации, независимого ревью и приёмки. Разработчик может адаптировать для своего проекта правила работы агентов, навыки, сценарии проверок и промпты для ревьюеров.

## Эффективная работа с агентами

| Инженерный вопрос | Техники и примеры |
| --- | --- |
| Когда нужны правила проекта, навык или harness? | В [`AGENTS.md`](book/ru/chapters/agent-development/06-project-harness.md) закреплены соглашения и границы модулей. [Навык (skill)](book/ru/chapters/agent-development/05-skills.md) подсказывает агенту, когда запускать проверку и чем подтвердить результат. В [примере с harness](book/ru/chapters/agent-development/growing-the-harness.md) разовые скрипты превращаются в проверки API и UI, которые агент может использовать в следующих задачах. |
| Какой объём работы поручить агенту за один раз? | В [ТЗ на одну страницу](book/ru/chapters/agent-development/03-spec-driven.md) каждое требование связано с наблюдаемым результатом. На примере [разбиения функции на инкременты](book/ru/chapters/agent-development/multi-session-changes.md) видно, что пользователь может проверить после каждой правки. |
| Когда пора приостановить разработку и провести ревью? | [Повод остановиться](book/ru/chapters/agent-development/10-code-entropy.md) возникает, когда экран обходит сервис или в коде появляется вторая реализация бизнес-правила. [Независимые ревьюеры](book/ru/chapters/agent-development/11-cross-agent-review.md) проверяют одну ревизию с разных сторон, выявляя нарушения архитектуры, регрессии и пробелы в тестах. |
| Можно ли доверять тестам, которые написал агент? | В [упражнении на Python](book/ru/chapters/agent-development/09-acceptance.md) четыре теста проходят даже с известным дефектом. Пятый воспроизводит сбой при поиске заказа и проверяет исправление по независимому эталону. |
| Как передать незавершённую задачу другому агенту? | В [протоколе сеанса](book/ru/chapters/agent-development/08-execution-patterns.md) остаются ревизия, команды, фактические результаты и открытый вопрос. Следующий агент может повторить последнюю проверку без доступа к прежней переписке. |

**Действительно ли новый навык или harness экономит усилия команды?** В книге разобрано сравнение одинаковых задач в новых сеансах. Учитываются доля работ, прошедших приёмку, число вмешательств разработчика и стоимость всех попыток, включая неудачные.

## Промпты и оценка качества приложений на базе LLM

- **Построение промпта.** На примерах [few-shot и ReAct](book/ru/chapters/fundamentals/prompting.md) видно, как образцы ответов и результаты вызова инструментов направляют модель. В [шаблоне классификации](book/ru/chapters/prompt-order/prompt-template.md) разобраны неполные данные и решения, которые можно перенести в код.
- **Поиск регрессий.** [Контрольный эксперимент](book/ru/chapters/prompt-order/case-study.md) позволяет выделить влияние порядка инструкций. В другом [учебном примере](book/ru/chapters/fundamentals/production.md) промпт исправляет 15 ошибок на 100 обращениях и добавляет пять новых. По среднему баллу не видно, какие случаи перестали работать.
- **Диагностика неверных ответов.** В [примере поиска по документам](book/ru/chapters/fundamentals/quality-and-safety.md) модель точно процитировала источник и всё же ошиблась. Причину удалось найти на этапе отбора фрагментов. [Справочник по декодированию](book/ru/chapters/decoding/parameter-reference.md) помогает разобраться с нестабильными ответами, повторами и преждевременной остановкой генерации.

Во всех четырёх версиях есть полнотекстовый поиск, карты тем, упражнения на Python и проверки знаний с объяснениями ответов. Вводный маршрут рассчитан на инженера без опыта в машинном обучении.

</details>
