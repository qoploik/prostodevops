
## ПРАКТИКА
клиент → nginx ──→ сайт (proxy_pass) ──→ /run/app/app.sock ──→ приложение
         │             │                       │                     │
   nginx.conf    shrtlink.conf        создаётся юнитом        server.py читает
                                      app.service из          APP_LISTEN
                                      app.env
Слой	Вопрос слоя	Что правим (конфиг)	Где видно симптом	Проверка:
1. nginx	сам жив, конфиг валиден?	/etc/nginx/nginx.conf (и подключённые файлы)	сайт не открывается вообще или reload падает	nginx -t, systemctl status nginx
2. адрес апстрима	куда nginx стучится?	/etc/nginx/sites-available/shrtlink.conf (директива proxy_pass; в sites-enabled лежит ссылка на него)	error.log: 111 или 2: No such file	grep proxy_pass, сравнить с APP_LISTEN в /etc/app/app.env
3. состояние юнита	приложение запущено и слушает?	/etc/systemd/system/app.service (EnvironmentFile=), /etc/app/app.env	journalctl -u app.service, FATAL в журнале	systemctl status app.service, ss -lx
4. права сокета	nginx может подключиться?	app.service (Group=, UMask=) и /etc/nginx/nginx.conf (user)	error.log: 13: Permission denied	ls -l /run/app/, ps -o user= -C nginx
