# ficus-cli

CLI-коннектор для [Focus To-Do](https://www.focustodo.cn/) (PomodoroToDo) на macOS.

Читай и создавай задачи, просматривай проекты и статистику помидоров — из терминала или агента.

> **[English documentation →](README.md)**

---

## Как работает

Focus To-Do хранит все данные локально в SQLite-базе Core Data:

```
~/Library/Group Containers/group.SuperElement.PomodoroTimer.SharedData/Pomodoro4.sqlite
```

`ficus` читает и пишет в эту базу напрямую. Официального API и поддержки AppleScript у приложения нет — это единственный способ автоматизировать его.

---

## Требования

- macOS с установленным [Focus To-Do](https://apps.apple.com/app/focus-to-do-pomodoro-tasks/id1258530160)
- Python 3.6+ (входит в macOS)

---

## Установка

```bash
curl -o ~/.local/bin/ficus https://raw.githubusercontent.com/Tarasusrus/ficus-cli/main/ficus
chmod +x ~/.local/bin/ficus
```

Убедись, что `~/.local/bin` есть в `PATH`. Добавь в `~/.zshrc` если нужно:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

---

## Команды

### `ficus projects`

Список всех проектов с внутренними ID и цветами.

```
ID     COLOR    NAME
----------------------------------------
15     #4670F6  PRJ_TASKS
35     #F4658C  Созвоны
131    #A66FF0  Техношкола
824    #EC6B66  Работа
826    #F7D550  Таска
```

---

### `ficus list [--project НАЗВАНИЕ]`

Список всех активных (незавершённых) задач.

```
ID     PRI  EST   DONE🍅    DEADLINE     PROJECT         TASK
------------------------------------------------------------------------------------------
305    0    2     0        2026-03-13   PRJ_TASKS       WBTECH-4150 — флаг show_scores
891    0    4     0        2026-03-13   PRJ_TASKS       WBTECH-4149 — флаг в потоке
296    0    17    0                     Работа          Комментарии для студентов
```

| Колонка | Значение |
|---|---|
| ID | Внутренний ID задачи (использовать в `done`) |
| PRI | Приоритет |
| EST | Оценка в помидорах |
| DONE🍅 | Завершённых помидоров |
| DEADLINE | Срок |
| PROJECT | Проект |

Фильтр по проекту:

```bash
ficus list --project Работа
ficus list -p Работа
```

---

### `ficus add НАЗВАНИЕ [--project НАЗВАНИЕ] [--pomodoros N] [--priority N]`

Добавить задачу. Появляется вверху списка в приложении.

```bash
ficus add "Починить баг в авторизации"
ficus add "Починить баг в авторизации" --project Работа --pomodoros 3
ficus add "Починить баг в авторизации" -p Работа -n 3 --priority 2
```

---

### `ficus done ID`

Закрыть задачу по её ID.

```bash
ficus done 305
```

---

### `ficus stats`

Статистика времени по проектам. Считается из реальных записей Pomodoro-сессий, а не из кешированных колонок.

```
PROJECT              TODAY        TOTAL        POMOS
------------------------------------------------------------
PRJ_TASKS            0h 30m       87h 04m      214
------------------------------------------------------------
TOTAL                0h 30m       87h 04m      214
```

---

## Использование как инструмент агента

`ficus` — обычный CLI, его может вызывать любой агент (Claude Code, shell-скрипты, CI):

```bash
# Список задач в проекте
ficus list --project Работа

# Добавить задачу после merge PR
ficus add "Написать release notes v2.1" --project Работа --pomodoros 1

# Проверить сколько сфокусировался сегодня
ficus stats
```

---

## Схема базы данных

Все сущности в одной таблице (`ZBASE4`) — стандартный Core Data полиморфизм через `Z_ENT`:

| Z_ENT | Сущность | Ключевые колонки |
|---|---|---|
| 5 | Pomodoro4 | ZTASK (FK), ZINTERVAL, ZENDDATE, ZSTATE1 |
| 6 | Project4 | ZNAME2, ZCOLOR |
| 9 | Task4 | ZNAME4, ZPROJECT (FK), ZISFINISHED1, ZORDER2 |

Завершённые помидоры имеют `ZSTATE1 = -1`. Статистика считается из Pomodoro4, соединённой с Task4 через `ZTASK`.

---

## Предупреждения

- **Безопасность записи**: запись во время работы приложения работает на практике (SQLite WAL mode), но интенсивная параллельная запись не тестировалась. Задачи, добавленные через CLI, приложение подхватывает при следующем обновлении контекста Core Data.
- **Облачная синхронизация**: если используется облачный аккаунт Focus To-Do, приложение может перезаписать локальные изменения. Задачи, добавленные через CLI, могут синхронизироваться на сервер или быть перезаписаны — это не тестировалось.
- **Системные проекты**: записи вида `PRJ_TASKS`, `PRJ_TODAY` — внутренние списки приложения, не пользовательские проекты.

---

## Лицензия

MIT
