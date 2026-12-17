# Мониторинг (ПР14)
Стек Prometheus + Grafana + Node Exporter + cAdvisor на Docker Compose.

## Запуск
1. Скопировать файлы на VM в `~/monitoring`.
2. `sudo docker compose up -d`
3. SSH-туннель: `ssh -N -L 9090:127.0.0.1:9090 -L 3000:127.0.0.1:3000 devops@192.168.64.2`
4. Prometheus: http://localhost:9090, Grafana: http://localhost:3000
5. Импорт дашборда: Dashboards -> New -> Import -> `dashboard.json`
