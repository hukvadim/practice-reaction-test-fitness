# AGENTS.md — Тест реакції для фітнес-клубу

Завдання DevGuide: https://devguide.com.ua/practice/reaction-test-fitness · starter v1.1.0 · категорія: games

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `single-file-launch` — index.html запускається без бібліотек та мережевих залежностей; верстка не ламається на телефоні й ПК.
- `random-signal-timing` — Пауза 1000–4000 мс, початок реакції фіксується через performance.now() у тому самому оновленні, коли встановлено зелений стан; реакція в мс.
- `false-start-guard` — Раннє, подвійне натискання й приховування вкладки не додають недійсних спроб.
- `five-round-result` — Рівно п’ять вимірювань, правильні сума, середнє, ранг і повторний запуск.
- `share-fallback` — Поширення або копіювання коректного тексту; відмова/недоступність оброблена без вигаданої успішності.
- `controls-and-visual` — Миша, дотик і пробіл; текстові сигнали, контраст, видимий фокус, без прокручування/дублів під час гри.

Паспорт: `task.slug` = `reaction-test-fitness`, `task.version` = `1.1.0`.
