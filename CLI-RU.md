[[🇬🇧 EN]](CLI) | [[🇷🇺 RU]](CLI-RU) · [Главная](Home-RU)

# Командная строка

Передавайте пути **от максимального приоритета к минимальному**. Пути и описания с пробелами заключайте в кавычки.

```text
packstacker-cli --type resource --target 34 --output-format zip --output merged.zip high.zip low-folder
packstacker-cli --type data --target 48 --output-format directory --output merged-data high-folder low.zip
packstacker-cli --type resource --target 34 --output-format zip --output merged.zip --rules rules.json high.zip low.zip
packstacker-cli --help
```

Если программа не в `PATH`, запускайте её по пути: например, `./bin/packstacker-cli` в Linux или `.\bin\packstacker-cli.exe` в Windows PowerShell.

| Аргумент | Назначение |
| --- | --- |
| `--type resource\|data` | Обязательный. Все входы должны быть указанного типа. |
| `--target FORMAT` | Обязательный. Точный pack format, например `34` или `65.1`. Его должен поддерживать каждый пак. |
| `--output-format zip\|directory` | Обязательный. Задаёт тип результата. |
| `--output PATH`, `-o PATH` | Обязательный. Новый путь вне исходных паков. |
| `--description TEXT` | Необязательный. По умолчанию `Combined with PackStacker`. |
| `--rules FILE` | Необязательный. [Правила объединения в JSON](Merge-Rules-RU). |
| `--` | Конец опций. Полезно перед именем входного файла, начинающимся с `-`. |

Пишите `-o path`, `-opath` или `--output=path`, а не `-o=path`. Пустое описание передавайте отдельным пустым аргументом (`--description ""`, если оболочка сохраняет пустые аргументы), а не `--description=`.

| Код | Значение |
| --- | --- |
| `0` | Успех, в том числе вывод справки. |
| `2` | Ошибка аргументов или файла правил. |
| `3` | Не удалось разрешить стек, например из-за несовместимости входов. |
| `4` | Ошибка экспорта, например если назначение уже существует. |
| `5` | Не удалось записать вывод в stdout. |

CLI не обрабатывает отмену сигналами. При принудительном завершении рядом с назначением может остаться временная папка `.packstacker-*`.
