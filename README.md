echo "## DevOps Netology — учебный репозиторий курса" >> README.md
git status            # README.md изменён (Modified, не в индексе)
git diff              # показывает незастейдженные изменения
git diff --staged     # пусто — в индексе ничего нет

git add README.md     # README.md → Staged
git diff              # теперь пусто
git diff --staged     # показывает застейдженные изменения

git commit -m "First commit"
git status            # working tree clean## DevOps Netology — учебный репозиторий курса

## Что игнорирует .gitignore

Служебные файлы ОС, IDE и логи; в terraform — каталоги .terraform, файлы состояния *.tfstate, файлы переменных *.tfvars (в них часто секреты), crash-логи и override-файлы.
