# 20 статей по промптингу (с акцентом на ролевых и character-ботах)
Все проверены через arXiv API 11.10.2026. Площадка указана, если её подтверждает сама запись на arXiv; иначе «arXiv».

## Базовые техники
1. [Chain-of-Thought Prompting Elicits Reasoning in LLMs](https://arxiv.org/abs/2201.11903). Wei et al., NeurIPS 2022. Если показать в примерах пошаговые рассуждения, большие модели заметно лучше решают многошаговые задачи.
2. [Large Language Models are Zero-Shot Reasoners](https://arxiv.org/abs/2205.11916). Kojima et al., NeurIPS 2022. Одна фраза «Let's think step by step» даёт рассуждение без примеров.
3. [Self-Consistency Improves CoT Reasoning](https://arxiv.org/abs/2203.11171). Wang et al., ICLR 2023. Сэмплируем несколько цепочек рассуждений и выбираем ответ большинством голосов. Это стабильнее одного жадного ответа.
4. [Rethinking the Role of Demonstrations](https://arxiv.org/abs/2202.12837). Min et al., EMNLP 2022. В few-shot главное — формат, распределение текста и пространство ответов, а правильность меток в примерах почти не важна.
5. [The Prompt Report: A Systematic Survey of Prompt Engineering Techniques](https://arxiv.org/abs/2406.06608). Schulhoff et al., 2024. Таксономия из 58 текстовых техник промптинга и словарь терминов.
6. [Principled Instructions Are All You Need…](https://arxiv.org/abs/2312.16171). Bsharat et al., 2023. 26 эмпирических принципов составления промптов, проверенных на LLaMA и GPT.
7. [LLMs Understand and Can be Enhanced by Emotional Stimuli](https://arxiv.org/abs/2307.11760). Li et al., 2023 (техотчёт). Эмоциональные добавки вроде «это очень важно для моей карьеры» дают небольшой прирост. Эффект нестабилен.

## Чувствительность к формату и системные промпты
8. [Quantifying LMs' Sensitivity to Spurious Features in Prompt Design](https://arxiv.org/abs/2310.11324). Sclar et al., ICLR 2024. Мелкие изменения формата (разделители, регистр) меняют точность на десятки пунктов.
9. [When "A Helpful Assistant" Is Not Really Helpful](https://arxiv.org/abs/2311.10054). Zheng et al., Findings of EMNLP 2024. Персона в system prompt не повышает фактическую точность.
10. [The Instruction Hierarchy](https://arxiv.org/abs/2404.13208). Wallace et al. (OpenAI), 2024. Модель обучают ставить system выше user, а user выше tool. Так она лучше сопротивляется инъекциям.
11. [Instruction-Following Evaluation (IFEval)](https://arxiv.org/abs/2311.07911). Zhou et al., 2023. Бенчмарк из проверяемых инструкций («не больше 3 абзацев», «без запятых»).

## Ролевые игры и персонажи
12. [RoleLLM](https://arxiv.org/abs/2310.00746). Wang et al., 2023. Бенчмарк на 100 ролей. Метод RoleGPT: профиль роли плюс извлечённые реплики персонажа в промпте.
13. [Character-LLM](https://arxiv.org/abs/2310.10158). Shao et al., EMNLP 2023. Модель дообучают на «опыте» персонажа. Есть «защитные сцены», чтобы персонаж не знал того, чего не может знать.
14. [CharacterEval](https://arxiv.org/abs/2401.01275). Tu et al., 2024. Китайский бенчмарк ролевых агентов: 13 метрик по четырём осям (диалог, консистентность, привлекательность, личность).
15. [InCharacter](https://arxiv.org/abs/2310.17976). Wang et al., ACL 2024. Верность личности персонажа проверяют психологическими интервью, например по Big Five.
16. [Two Tales of Persona in LLMs (обзор)](https://arxiv.org/abs/2406.01171). Tseng et al., Findings of EMNLP 2024. Обзор ролевых игр и персонализации.

## Длинный контекст и многоходовые чаты
17. [Lost in the Middle](https://arxiv.org/abs/2307.03172). Liu et al., TACL 2024. Информацию в начале и в конце контекста модель использует лучше, чем в середине.
18. [Measuring and Controlling Instruction (In)Stability in LM Dialogs](https://arxiv.org/abs/2402.10962). Li et al., COLM 2024. Персона «дрейфует» уже за 8 раундов диалога, потому что внимание к system prompt затухает. Предложен метод split-softmax.
19. [LLMs Get Lost In Multi-Turn Conversation](https://arxiv.org/abs/2505.06120). Laban et al., 2025. Когда условия задачи выдаются по частям за несколько ходов, качество падает в среднем на 39%. Модели рано делают предположения и не исправляются.
20. [LongMemEval](https://arxiv.org/abs/2410.10813). Wu et al., ICLR 2025. Бенчмарк долгой памяти чат-ассистентов. Коммерческие модели заметно теряют точность на длинной истории.

## Выводы для ролевых промптов (выводы составителя, не цитаты)
- Самые важные правила персонажа ставь в начало и дублируй коротким напоминанием в конце (17, 18). На Janitor для этого подходит chat memory или блок в конце промпта.
- Персонаж «плывёт» в длинных чатах (18, 19, 20). Периодически освежай ключевые черты в памяти, а не надейся только на карточку.
- Примеры диалогов задают формат и голос сильнее, чем описания (4, 12). Пара хороших example dialogues лучше длинного W++.
- Формат карточки влияет на результат (8). Сравнивай 2–3 варианта оформления на одних и тех же сценах.
- Ограничения пиши проверяемыми фразами («не пиши реплики за {{user}}», «до 3 абзацев») (11).
- Знания персонажа ограничивай явно: чего он не знает (13).
- Персона меняет тон, но не точность (9). Не рассчитывай, что «ты эксперт» сделает ответы умнее.
