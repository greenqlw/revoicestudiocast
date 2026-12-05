# RE:Voice Studio — роли и исполнители

Сайт на GitHub Pages: список фильмов, у каждого фильма — таблицы «Персонаж | Исполнитель».

## Запуск
1. Создайте репозиторий на GitHub и загрузите в него все файлы из этой папки (в корень).
2. Settings → Pages → Source: *Deploy from a branch*, ветка `main`, папка `/ (root)`.
3. Сайт будет по адресу `https://ВАШ-НИК.github.io/НАЗВАНИЕ/`, панель — `…/admin.html`.

## Вход в панель (один раз)
1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.
2. Repository access: только этот репозиторий. Permissions → Contents: **Read and write**.
3. Откройте `admin.html`, вставьте репозиторий (`ник/название`) и токен. Токен хранится только в вашем браузере.

После этого любое «Сохранить» сразу коммитится в репозиторий — ничего скачивать и загружать вручную не нужно.
Изменения появляются на сайте примерно через минуту (GitHub Pages пересобирает сайт).

## Файлы
- `index.html` — публичный сайт
- `admin.html` — панель студии
- `data/films.json` — данные (фильмы и таблицы)
- `posters/` — загруженные постеры
