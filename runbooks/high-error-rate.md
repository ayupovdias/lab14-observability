# HighErrorRate
**Что значит:** доля 5xx у lab14-app > 2% в течение 1 мин.
**Влияние:** часть запросов /api/orders падает с 503.
**Проверить:**
1. Grafana → lab14 — RED → "Errors — 5xx ratio".
2. PromQL: `sum by (route,status) (rate(http_requests_total{job="lab14-app",status=~"5.."}[1m]))`
3. Loki: `{service="lab14-app"} | json | status >= 500`, взять request_id → `{service="lab14-app"} |= "<id>"`
4. `docker compose logs --tail 50 lab14-app`
**Исправить:** откатить последнее изменение / `curl -X POST "localhost:8000/chaos?error_rate=0"`.
**Эскалация:** владелец сервиса → преподаватель/дежурный.
