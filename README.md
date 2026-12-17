# gpt

Проект находится на начальном этапе. В репозитории пока есть только документация.

## Как получить локальную копию

Установите [Git](https://git-scm.com/downloads) и выполните в терминале следующие команды.

```sh
git clone https://github.com/podolyak172-ctrl/gpt.git
cd gpt
git status
```

Если репозиторий уже клонирован, откройте его папку и обновите основную ветку.

```sh
git switch main
git pull --ff-only origin main
```

## Как предложить изменения

1. Создайте ветку от актуальной `main`, например `git switch -c docs/quickstart`.
2. Внесите изменения и проверьте их с помощью `git diff` и `git diff --check`.
3. Добавьте нужные файлы в коммит и отправьте ветку на GitHub. Для правок README команды выглядят так.

   ```sh
   git add README.md
   git commit -m "Уточнить инструкцию по настройке"
   git push -u origin docs/quickstart
   ```

4. [Откройте Pull Request](https://github.com/podolyak172-ctrl/gpt/compare) в `main`. Укажите, что изменилось и как вы это проверили.
