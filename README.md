# Работа с Git и GitHub

Я создал простой проект и выполнил задание через CMD. В публичном репозитории сохранены файлы проекта, коммиты, ветки, теги и PR.

## Шаг 1. Локальные файлы

Создал папку my-project и внутри неё папки logs, assets и public.

- public/index.html — простая страница.
- assets/style.css — стили страницы.
- README.md — описание работы.
- .gitignore — список исключений для Git.
- logs/app.log — пробный лог, который остался только на компьютере.

В .gitignore добавил такие правила:

- logs/ — папка логов часто меняется и не нужна для хранения кода.
- *.log — логи, которые могут появиться вне папки logs.
- .env — в этом файле могут быть пароли и личные настройки.
- *.tmp — временные файлы, которые не нужны проекту.
- Thumbs.db — служебный файл Windows с миниатюрами изображений.

Из этих файлов сейчас есть только logs/app.log. Остальные правила добавлены на случай появления таких файлов. Проверил исключение командой git check-ignore -v logs\app.log: сработало правило logs/.

## Шаг 2. Git

1. Командой git init -b main создал локальный репозиторий и сделал первый коммит cfb1d28.
2. Добавил строку Test line в README.md и сохранил её коммитом 39bbf24. Командой git revert --no-edit HEAD отменил изменение. Коммит отмены — 52cb594, строка удалена, история сохранена.
3. Командой git switch --detach start перешёл к первой версии, посмотрел файл и вернулся командой git switch main.
4. Создал ветку feature-title командой git switch -c feature-title. В ней и в main по-разному изменил первую строку README.md.
5. При git merge feature-title получил конфликт. Выбрал общий заголовок, убрал знаки конфликта и сохранил решение коммитом 0ec9dcc. Ветки объединились.
6. Тегом start отметил первую версию, а тегом v1.0 — версию после слияния PR. Отправил теги командой git push origin --tags.

История работы доступна в [коммитах](https://github.com/monk91i/my-project/commits/main/), а результат решения конфликта — в [коммите 0ec9dcc](https://github.com/monk91i/my-project/commit/0ec9dcc).

## Шаг 3. GitHub

Создал этот публичный репозиторий командой gh repo create my-project --public --source . --remote origin --push. Она связала локальную папку с GitHub через origin и отправила main со всей историей. Ветку feature-title также отправил на GitHub.

Затем создал ветку update-style, добавил светло-серый фон и тёмно-синий заголовок в assets/style.css. Сделал коммит 629cb7d и отправил ветку командой git push -u origin update-style.

Создал [PR №1](https://github.com/monk91i/my-project/pull/1) из update-style в main. Проверил изменения командой gh pr diff, объединил PR командой gh pr merge 1 --merge. Коммит слияния — 67546d8. Получил изменения обратно на компьютер через git switch main и git pull --ff-only.

После этого записал в README.md описание работы на русском и отправил его в main.

## Проверка

Проверил git status, git log --oneline --graph --all, git branch -a, git tag и git ls-files. На GitHub есть ветки main, feature-title и update-style, теги start и v1.0. PR №1 объединён с main. Логи в репозиторий не попали.
