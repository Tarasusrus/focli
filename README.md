# ficus-cli

CLI connector for [Focus To-Do](https://www.focustodo.cn/) (PomodoroToDo) on macOS.

Read and write tasks, list projects, and view pomodoro stats — all from the terminal or agent.

> **[Русская документация →](README.ru.md)**

---

## How it works

Focus To-Do stores all data locally in a Core Data SQLite database:

```
~/Library/Group Containers/group.SuperElement.PomodoroTimer.SharedData/Pomodoro4.sqlite
```

`ficus` reads and writes that database directly. No official API or AppleScript support exists — this is the only way to automate the app.

---

## Requirements

- macOS with [Focus To-Do](https://apps.apple.com/app/focus-to-do-pomodoro-tasks/id1258530160) installed
- Python 3.6+ (ships with macOS)

---

## Installation

```bash
curl -o ~/.local/bin/ficus https://raw.githubusercontent.com/Tarasusrus/ficus-cli/main/ficus
chmod +x ~/.local/bin/ficus
```

Make sure `~/.local/bin` is in your `PATH`. Add to `~/.zshrc` if needed:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

---

## Commands

### `ficus projects`

List all projects with their internal IDs and colors.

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

### `ficus list [--project NAME]`

List all active (unfinished) tasks.

```
ID     PRI  EST   DONE🍅    DEADLINE     PROJECT         TASK
------------------------------------------------------------------------------------------
305    0    2     0        2026-03-13   PRJ_TASKS       WBTECH-4150 — fix show_scores
891    0    4     0        2026-03-13   PRJ_TASKS       WBTECH-4149 — stream flag
296    0    17    0                     Работа          Comments for students
```

| Column | Meaning |
|---|---|
| ID | Internal task ID (use with `done`) |
| PRI | Priority |
| EST | Estimated pomodoros |
| DONE🍅 | Completed pomodoros |
| DEADLINE | Due date |
| PROJECT | Project name |

Filter by project:

```bash
ficus list --project Работа
ficus list -p Работа
```

---

### `ficus add NAME [--project NAME] [--pomodoros N] [--priority N]`

Add a new task. Task appears at the top of the list in the app.

```bash
ficus add "Fix auth bug"
ficus add "Fix auth bug" --project Работа --pomodoros 3
ficus add "Fix auth bug" -p Работа -n 3 --priority 2
```

---

### `ficus done ID`

Mark a task as finished by its ID.

```bash
ficus done 305
```

---

### `ficus stats`

Pomodoro time statistics grouped by project. Reads from actual Pomodoro session records (not the cached summary columns).

```
PROJECT              TODAY        TOTAL        POMOS
------------------------------------------------------------
PRJ_TASKS            0h 30m       87h 04m      214
------------------------------------------------------------
TOTAL                0h 30m       87h 04m      214
```

---

## Use as an agent tool

Because `ficus` is a standard CLI, any agent (Claude Code, shell scripts, CI) can call it directly:

```bash
# List tasks in a project
ficus list --project Работа

# Add a task after a PR is merged
ficus add "Write release notes for v2.1" --project Работа --pomodoros 1

# Check today's focus time
ficus stats
```

---

## Database schema overview

All entities share one table (`ZBASE4`) — standard Core Data polymorphism via `Z_ENT`:

| Z_ENT | Entity | Key columns |
|---|---|---|
| 5 | Pomodoro4 | ZTASK (FK), ZINTERVAL, ZENDDATE, ZSTATE1 |
| 6 | Project4 | ZNAME2, ZCOLOR |
| 9 | Task4 | ZNAME4, ZPROJECT (FK), ZISFINISHED1, ZORDER2 |

Completed pomodoros have `ZSTATE1 = -1`. Stats are computed from Pomodoro4 records joined to Task4 via `ZTASK`.

---

## Caveats

- **Write safety**: writing while the app is running works in practice (SQLite WAL mode), but heavy concurrent writes are not tested. For `add` / `done`, the app picks up changes on next context refresh.
- **Cloud sync**: if your account uses Focus To-Do cloud sync, the app will eventually overwrite local-only changes. Tasks added via CLI may sync to the server or may be overwritten — this is untested.
- **System projects**: entries like `PRJ_TASKS`, `PRJ_TODAY` are internal app lists, not user-created projects.

---

## License

MIT
