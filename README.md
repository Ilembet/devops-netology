# devops-netology

## DevOps Netology — учебный репозиторий курса

Репозиторий создан в рамках домашнего задания по теме **«Системы контроля версий»**.
Цель — подготовить репозиторий к работе и на практике отработать основные операции
Git: сохранение, просмотр изменений, удаление и перемещение файлов под контролем версий.

Задание выполнялось в **Git Bash на Windows**.

---

## Задание 1. Создание и настройка репозитория

Репозиторий создан на GitHub с готовым `README.md`, склонирован по HTTPS и настроен Git:

```bash
git clone https://github.com/Ilembet/devops-netology.git
cd devops-netology
git config user.name "Ilembet"
git config user.email "email@example.com"
```

### Состояния файла: Modified → Staged → Committed

На примере `README.md` отработан полный путь изменения через индекс:

```bash
# правим README.md → файл в состоянии Modified
git status            # README.md изменён, но не в индексе
git diff              # показывает незастейдженные изменения (рабочий каталог ↔ индекс)
git diff --staged     # пусто — в индексе ещё ничего нет

git add README.md     # README.md переходит в состояние Staged
git diff              # теперь пусто — рабочий каталог совпадает с индексом
git diff --staged     # показывает застейдженные изменения (индекс ↔ последний коммит)

git commit -m "First commit"
git status            # working tree clean
```

**Ключевой вывод:**

| Команда | Что сравнивает |
|---|---|
| `git diff` | рабочий каталог ↔ индекс (незастейдженные изменения) |
| `git diff --staged` | индекс ↔ последний коммит (застейдженные изменения) |

---

## Задание 2. Файлы .gitignore

Создан корневой `.gitignore` и отдельный `.gitignore` в каталоге `terraform`
(по стандартному примеру из [github/gitignore](https://github.com/github/gitignore)).
В `.gitignore` указываются **маски имён файлов**, которые Git перестаёт отслеживать.

Основные правила синтаксиса:

- `*` — заменяет любую последовательность символов (кроме разделителя каталогов `/`);
- `**` — любое число уровней вложенных каталогов;
- слэш `/` в конце записи — это каталог (игнорируется весь каталог целиком);
- запись без `*` — точное совпадение имени файла.

### Корневой `.gitignore`

```gitignore
.DS_Store
Thumbs.db
.idea/
.vscode/
*.swp
*.log
```

Расшифровка масок:

- `.DS_Store`, `Thumbs.db` — масок нет, совпадение точное: игнорируются файлы ровно с такими именами.
- `.idea/`, `.vscode/` — слэш в конце означает каталог: игнорируются каталоги с такими именами и всё их содержимое.
- `*.swp` — игнорируются все файлы, имя которых **заканчивается на** `.swp`.
- `*.log` — игнорируются все файлы, имя которых **заканчивается на** `.log`.

### `terraform/.gitignore`

```gitignore
**/.terraform/*
*.tfstate
*.tfstate.*
crash.log
*.tfvars
override.tf
```

Расшифровка масок:

- `**/.terraform/*` — `**/` означает «в любом каталоге на любом уровне вложенности», `.terraform/` — каталог с таким именем, `*` — всё его содержимое. Игнорируется всё, что лежит внутри любого каталога с именем `.terraform`.
- `*.tfstate` — игнорируются все файлы, имя которых **заканчивается на** `.tfstate` (например, `terraform.tfstate`).
- `*.tfstate.*` — игнорируются все файлы, в имени которых есть сочетание `.tfstate.` с любым текстом после него (например, `terraform.tfstate.backup`).
- `crash.log` — маски нет, совпадение точное: игнорируется файл ровно с именем `crash.log`.
- `*.tfvars` — игнорируются все файлы, имя которых **заканчивается на** `.tfvars`.
- `override.tf` — маски нет, совпадение точное: игнорируется файл ровно с именем `override.tf`.

---

## Задание 3. Удаление и перемещение файлов

Созданы два временных файла и зафиксированы отдельным коммитом:

```bash
echo "will_be_deleted" > will_be_deleted.txt
echo "will_be_moved"  > will_be_moved.txt
git add will_be_deleted.txt will_be_moved.txt
git commit -m "Prepare to delete and move"
```

Затем один файл удалён, второй переименован — **средствами Git**, чтобы изменения
сразу отразились и на диске, и в индексе:

```bash
git rm will_be_deleted.txt
git mv will_be_moved.txt has_been_moved.txt
git status            # deleted: will_be_deleted.txt; renamed: will_be_moved → has_been_moved
git commit -m "Moved and deleted"
```

Отличие от `rm`/`mv` операционной системы: `git rm` и `git mv` выполняют действие
и сразу помещают результат в индекс — не нужно отдельно вызывать `git add`.

---

## История коммитов

```bash
git log --oneline
```

```
946f174 Moved and deleted
fb3b277 Prepare to delete and move
1ad82bd Added gitignore
4060e47 First commit
3e76b6a Initial commit        ← создан GitHub при инициализации репозитория
```

Итоговый состав репозитория (`git ls-files`):

```
.gitignore
README.md
has_been_moved.txt
terraform/.gitignore
```

---

**Итог:** репозиторий подготовлен к работе, отработаны все основные операции
системы контроля версий — создание, изменение, просмотр, удаление и перемещение
файлов, а также настройка игнорируемых путей через `.gitignore`.
