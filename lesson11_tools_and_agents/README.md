# 11. От tool call до агента: function calling, agent loop, MCP и Skills

**Что разбираем.** Как модель, которая умеет только продолжать текст, вызывает функции: tool schema, формат вызова, разбор ответа. Исполнение инструментов: проверка аргументов, ошибки как результат, таймауты и идемпотентность, разделение решения модели и исполнения действия. Agent loop: observe → decide → act, условия остановки, workflow против агента, когда агент не нужен. Права доступа, подтверждения для действий, которые меняют данные, prompt injection. Agent Skills и MCP: что задаётся протоколом, что описанием инструмента, что инструкцией для агента. Что добавляет harness.

## Материалы

[Слайды (pdf)](tools_and_agents_slides.pdf) · [pptx](tools_and_agents_slides.pptx)

* Формат вызова инструмента на открытой модели, исполнение и проверка аргументов, агентный цикл в тридцать строк, сравнение с фиксированным конвейером, лимиты и подтверждения, минимальная реализация skill и учебная модель протокола MCP:
  [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Dustin-RS/LLM_MIPT/blob/mipt_26f/lesson11_tools_and_agents/tools_and_agents.ipynb)

API-ключи не нужны. Ноутбук скачивает открытую модель `Qwen3-4B-Instruct-2507` (Apache-2.0, около 8 ГБ) и запускает её локально; в Colab выберите `Runtime → Change runtime type → T4 GPU`. Без GPU берётся маленькая `Qwen2.5-1.5B-Instruct`. Если веса скачать нельзя, поставьте `USE_MODEL = False`: вместо модели будут записанные ответы, а весь код цикла выполнится по-настоящему.

## Дополнительное чтение

**Инструменты и агенты**

1. Building effective agents: https://www.anthropic.com/engineering/building-effective-agents
2. Writing effective tools for agents: https://www.anthropic.com/engineering/writing-tools-for-agents
3. ReAct: https://arxiv.org/abs/2210.03629
4. Qwen3 Technical Report (формат вызова инструментов): https://arxiv.org/abs/2505.09388, карточка модели: https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507

**MCP**

5. Спецификация 2026-07-28: https://modelcontextprotocol.io/specification/2026-07-28
6. Раздел Tools: https://modelcontextprotocol.io/specification/2026-07-28/server/tools
7. Список изменений (stateless-протокол): https://modelcontextprotocol.io/specification/2026-07-28/changelog

**Skills**

8. Спецификация Agent Skills: https://agentskills.io/specification
9. Пример skill, humanizer: https://github.com/blader/humanizer

**Harness и безопасность**

10. DeepSeek Harness: https://deepseek.com/harness/en/, разбор архитектуры: https://thenewstack.io/deepseek-harness-open-source-plugins/
11. OWASP Top 10 for LLM Applications (prompt injection): https://owasp.org/www-project-top-10-for-large-language-model-applications/
