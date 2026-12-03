# AppDown
**Что значит:** таргет lab14-app недоступен (up==0) или его нет вообще.
**Влияние:** сервис полностью недоступен. HighErrorRate/HighLatencyP95 подавляются (inhibition).
**Проверить:**
1. Prometheus → Status → Target health.
2. `docker compose ps lab14-app`
3. `docker compose logs --tail 50 lab14-app`
4. `curl -s localhost:8000/healthz`
**Исправить:** `docker compose start lab14-app` (или `up -d --build lab14-app`).
**Эскалация:** владелец сервиса → преподаватель/дежурный.
