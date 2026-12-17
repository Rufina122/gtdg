# Ритм — планировщик задач на день

Небольшой русскоязычный планировщик: расписание, задачи, статистика и заметки к каждому делу. Интерфейс собран на HTML, CSS и JavaScript, для запуска и сборки используется Vite.

## Запуск локально

Установите Node.js, затем в папке проекта выполните:

```sh
npm install
npm run dev
```

Откройте адрес, который Vite покажет в терминале (обычно http://localhost:5173).

Для production-сборки выполните `npm run build`; результат появится в папке `dist`.

## Публикация через GitHub

Создайте пустой репозиторий на GitHub, затем в терминале проекта выполните команды, подставив URL своего репозитория:

```sh
git init
git add .
git commit -m "Create daily task tracker"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

Для GitHub Pages Vite-проекту обычно нужен deploy workflow, который публикует папку `dist`. Настройка Pages описана в документации Vite: https://vite.dev/guide/static-deploy.html

## Хранение

Задачи, заметки, тема и акцентный цвет сохраняются в localStorage этого браузера. Чтобы перенести их на другое устройство, потребуется отдельная синхронизация или экспорт данных.