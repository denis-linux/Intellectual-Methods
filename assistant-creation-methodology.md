# Assistant Creation Methodology / Создавай себе помощников

## English
Intelligence need not perform every operation itself. Its role is to define goals, identify missing capabilities, find or create assistants, delegate work and verify results. Assistants can be AI models, programs, scripts, algorithms, agents or physical tools. When writing software, use an AI assistant where useful rather than starting from scratch.

1. Define the desired outcome.
2. Identify missing capabilities.
3. Search for existing assistants.
4. Create an assistant if none is suitable.
5. Delegate and verify the result.
6. Store reusable assistants and their interfaces.
7. Improve the assistants and the selection mechanism.

## Русский
**Не пытайся уметь всё самостоятельно. Создавай себе помощников.** Интеллект должен определять цель, понимать, каких возможностей ему не хватает, находить или создавать помощников и проверять их работу. Помощник может быть нейросетью, программой, скриптом, алгоритмом, агентом или физическим устройством. Если нужно написать программу, используй ИИ там, где он помогает.

Пример автора: сложная рабочая задача была решена через определение конечного результата, поиск подходящих инструментов и создание программы совместно с ИИ вместо ручного выполнения с нуля. Это личный практический пример, а не контролируемый эксперимент.

1. Определи цель.
2. Выясни, каких возможностей не хватает.
3. Найди готового помощника.
4. Если подходящего нет — создай.
5. Делегируй задачу и проверь результат.
6. Сохрани помощника для повторного использования.
7. Улучшай помощников и механизм их выбора.

```mermaid
flowchart TD
 A[Интеллект и цель] --> B[Определение недостающих возможностей]
 B --> C{Есть помощник?}
 C -->|Да| E[Делегирование]
 C -->|Нет| D[Создание помощника]
 D --> E
 E --> F[Проверка результата]
 F --> G[Сохранение и улучшение помощника]
 G --> A
```

## AGI / Применение к AGI
A coordinating model can expand its functional capabilities through a library of validated specialist tools and agents without necessarily increasing its parameter count. This is an architectural hypothesis, not proof of AGI or increased general intelligence. / Модель-координатор может расширять функциональные возможности через библиотеку проверенных инструментов и агентов без обязательного увеличения числа параметров. Это архитектурная гипотеза, а не доказательство достижения AGI.

Measure success rate, total cost, time, reliability and transfer to new tasks. Validate generated code, restrict permissions and preserve human oversight. / Измеряй успешность, стоимость, время, надёжность и перенос на новые задачи. Проверяй код, ограничивай права и сохраняй контроль человека.

Related / Связанные методы: [Automation-first](automation-first-intelligence.md), [Real-world analogy](real-world-analogy-method.md).
