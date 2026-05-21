# Берём готовый nginx — это веб-сервер,
# который умеет отдавать статические файлы
FROM nginx:alpine

# Кастомный конфиг: SPA-подобный try_files + отключение кеша HTML
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Копируем index.html, css, js, pages, images
# в папку, откуда nginx раздаёт файлы
COPY . /usr/share/nginx/html

# Порт 80 — стандартный для http внутри контейнера
EXPOSE 80
