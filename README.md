ЗАДАНИЕ 1. Установка Nginx и настройка сайта http://tms.by

1. Установка веб-сервера
 - sudo apt update
 - sudo apt install nginx -y
2.  Создание папки для нового сайта и HTML-странички
 - sudo mkdir -p /var/www/tms.by/html
 - sudo chown -R $USER:$USER /var/www/tms.by/html
 - cat << 'EOF' > /var/www/tms.by/html/index.html (Создание простой html- странички)
3. Настройка конфигурации Nginx (Virtual Host)
 - sudo vim /etc/nginx/sites-available/tms.by
4. Активация сайта и перезапуск Nginx
 - sudo ln -s /etc/nginx/sites-available/tms.by /etc/nginx/sites-enabled/ (создаем ярлык)
 - sudo nginx -t (проверка синтаксиса)
 - sudo systemctl restart nginx
 5. Подмена DNS в файле hosts (для того чтобы браухер обращался локально к tms.by)
 - sudo vim /etc/hosts
 - curl http://tms.by (проверка)
ЗАДАНИЕ 2 (Опциональное). Nginx + Apache (Reverse Proxy)

1. Установка Apache2
 - sudo apt install apache2 -y
2. Перенос Apache на другой порт (КРИТИЧЕСКИ ВАЖНО!)
 - sudo vim  /etc/apache2/ports.conf(Меняем строку Listen 80 на Listen 8080)
 - sudo vim /etc/apache2/sites-available/000-default.conf (Меняем конфиг виртуального хоста Apache по умолчанию)
 - sudo systemctl restart apache2
 3. Настройка Nginx как Reverse Proxy
 - sudo vim /etc/nginx/sites-available/default
  - proxy_pass http://127.0.0.1:8080;
 - sudo nginx -t
 - sudo systemctl restart nginx
 - curl -I http://localhost (Проверка)

