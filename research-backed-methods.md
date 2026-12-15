# Research-backed intellectual methods / Научно обоснованные интеллектуальные методы

Initial literature survey, not an exhaustive systematic review. Evidence concerns specific skills and tasks, not necessarily general intelligence or IQ. Human-to-AI transfer is a hypothesis unless separately tested.

| Method / Метод | Practical instruction / Практика | Evidence / Источник |
|---|---|---|
| Decomposition / Декомпозиция | Split into manageable subproblems; verify their integration. / Разбей задачу и проверь объединение решений. | Cognitive load rationale [1]; decomposition itself is a practical heuristic. |
| Cognitive load reduction / Снижение нагрузки | Remove irrelevant information and segment complex material. / Убери лишнее, раздели материал. | [1] |
| Incubation / Инкубация | Study a question, take an ordinary break, return and test ideas. / Изучи вопрос, отдохни, вернись и проверь идеи. | [2]; context-dependent, no guaranteed answer. |
| Iterative refinement / Итеративное улучшение | Draft, critique, revise, benchmark; stop when gains cease. / Черновик, критика, правка, проверка. | [3], demonstrated on LLM tasks, not unlimited improvement. |
| Feedback / Обратная связь | Compare actual and desired outcomes; correct specific errors. / Сравни результат с целью и исправь ошибки. | [4] |
| Self-explanation / Самообъяснение | Explain each step and its underlying principle. / Объясни каждый шаг и принцип. | [5,7] |
| Analogy / Аналогии | Map causal structure between problems and test the transfer. / Перенеси структуру и проверь аналогию. | [6] |
| Abstraction / Обобщение | Compare examples and extract their common mechanism. / Сравни примеры, выдели общий механизм. | [6] |
| Retrieval practice / Активное вспоминание | Recall without notes, then check. / Вспомни без подсказок и проверь. | [7,8], strong learning evidence. |
| Spaced practice / Интервальное обучение | Revisit material at intervals. / Повторяй с интервалами. | [7,8], strong learning evidence. |
| Interleaving / Чередование | Mix related problem types and select the right strategy. / Чередуй типы задач. | [7], context-dependent. |
| Elaborative interrogation / Причинные вопросы | Ask why a claim holds and verify the explanation. / Спроси почему и проверь объяснение. | [7], context-dependent. |
| Worked examples / Готовые примеры | Study solutions, then solve independently. / Изучи решения, затем решай самостоятельно. | [1,5] |

## Improvement loop / Цикл улучшения

```mermaid
flowchart TD
 A[Goal / Цель] --> B[Simplify / Упрости]
 B --> C[Draft / Черновик]
 C --> D[Test / Проверь]
 D --> E[Identify errors / Найди ошибки]
 E --> F[Improve / Улучши]
 F --> D
 D --> G[Extract reusable method / Извлеки метод]
 G --> B
```

Measure accuracy, time, retention and transfer to unfamiliar tasks. Preserve a baseline and stop or change strategy when gains plateau. Improving an artifact is not by itself proof of improved intelligence.

## Sources
1. van Gog, Paas & Sweller (2010), Cognitive Load Theory. https://doi.org/10.1007/s10648-010-9145-4
2. Sio & Ormerod (2009), Does incubation enhance problem solving? https://doi.org/10.1037/a0014212
3. Madaan et al. (2023), Self-Refine. https://arxiv.org/abs/2303.17651
4. Hattie & Timperley (2007), The Power of Feedback. https://doi.org/10.3102/003465430298487
5. Chi et al. (1989), Self-Explanations. https://doi.org/10.1207/s15516709cog1302_1
6. Gick & Holyoak (1983), Schema induction and analogical transfer. https://doi.org/10.1016/0010-0285(83)90002-6
7. Dunlosky et al. (2013), Improving Students' Learning With Effective Learning Techniques. https://doi.org/10.1177/1529100612453266
8. Donoghue & Hattie (2021), A Meta-Analysis of Ten Learning Techniques. https://doi.org/10.3389/feduc.2021.581216
