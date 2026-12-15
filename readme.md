# WordPress у Docker Compose

РГР з дисципліни "Операційні системи", Львівська політехніка.

Стек із трьох контейнерів: MySQL 8.0, WordPress (php-fpm) і Nginx з HTTPS (самопідписний сертифікат).

## Запуск

1. Додати рядок `127.0.0.1 rysun.local` у файл hosts.
2. Створити ключ у каталозі nginx-conf:
   openssl genrsa -out rysun.key 2048
3. Створити файл .env (його немає в репозиторії, бо там паролі):
   MYSQL_DATABASE=wordpress
   MYSQL_ROOT_PASSWORD=...
   MYSQL_USER=...
   MYSQL_PASSWORD=...
4. Запустити: docker compose up -d
5. Відкрити https://rysun.local

Сертифікат rysun.crt підписаний ключем, який тут не зберігається. Для власного запуску згенеруйте нову пару ключ і сертифікат.