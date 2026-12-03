# FARM-UY-capture-data

Captura automática del reporte de Meltwater **"Benchmark - Farmacias UY"** para el
Monitor **Sector Farmacias · Uruguay** (línea NSGroup).

```
cron-job.org ──(workflow_dispatch)──> GitHub Actions (capture_meltwater.py)
   └─ Playwright abre el reporte, espera y valida el snapshot .json.gz
   └─ POST JSON completo ──> https://monitorfarmacia.reports-dca.workers.dev/ingest
                                (header x-sync-token)
                                └─> KV FARMMONITOR · key latest_farm_uy
                                └─> Dashboard /monitor-farm
```

## Estructura

```
FARM-UY-capture-data/
├── .github/workflows/meltwater.yml   # workflow (solo workflow_dispatch)
├── capture_meltwater.py              # captura + POST directo al worker
├── .gitignore
└── README.md
```

## 1. Repository secrets (Settings → Secrets and variables → Actions)

| Secret | Valor |
|---|---|
| `MELTWATER_URL` | URL pública del snapshot del reporte (`https://app.meltwater.com/report/public/<id>/insight-pages/snapshot?snapshot_token=...`) |
| `MELTWATER_PASSWORD` | passcode del reporte público (ej. `NSG`; vacío si no tiene) |
| `SYNC_TOKEN` | `MAKE2026UY` (o el valor del secret `SYNC_TOKEN` del worker; deben coincidir) |
| `WORKER_INGEST_URL` | opcional. Default: `https://monitorfarmacia.reports-dca.workers.dev/ingest` |

## 2. Worker (Cloudflare) — checklist

- Worker `monitorfarmacia` con `worker_farm_uy.js` (ES module).
- Binding KV **`FARMMONITOR`** (obligatorio) y **`TEMASTRACK`** (trazabilidad compartida).
- Secrets: `SYNC_TOKEN`, `DASH_PASSWORD` (default `NSGFARM`), `SLACK_WEBHOOK_URL` (opcional).
- Cron trigger `*/15 * * * *` (watchdog). Si el cron de captura es más espaciado que 30 min,
  el watchdog alertará; activar `SLACK_WEBHOOK_URL` solo cuando la cadencia esté definida.

## 3. cron-job.org (cada 30 min)

- **POST** `https://api.github.com/repos/Eyewatch4U/FARM-UY-capture-data/actions/workflows/meltwater.yml/dispatches`
- Headers: `Authorization: Bearer <PAT fine-grained: Actions RW sobre este repo>`,
  `Accept: application/vnd.github+json`, `Content-Type: application/json`
- Body: `{"ref":"main"}`

## 4. Verificación

1. Actions → *Meltwater Auto-Capture · Farmacias UY* → **Run workflow** (primera corrida manual).
2. Log esperado: `✓ Snapshot CON datos` → `✓ Worker respondió 200: {"ok":true,...,"periods":["d7","d30"]}`.
3. `GET https://monitorfarmacia.reports-dca.workers.dev/health` → `kv_bound:true, has_latest:true`.
4. `GET /whoami` → `report_title: "Benchmark - Farmacias UY"`, marcas Farmashop / San Roque / Farmacity.
5. Tablero: `https://monitorfarmacia.reports-dca.workers.dev/monitor-farm`.

## Diagnóstico rápido

| Síntoma en el log | Causa / acción |
|---|---|
| `401` | `SYNC_TOKEN` distinto entre repo y worker |
| `403` (Cloudflare 1010) | Bot/Browser Integrity Check; el script ya manda UA de navegador. Si persiste: `curl_cffi` impersonate chrome |
| `422` | Snapshot sin datos; el worker no pisa `latest` |
| `500 KV not bound` | Falta el binding `FARMMONITOR` en el worker |
| `502` persistente en `/snapshot` | Meltwater bloqueando la IP de salida; reintentar o usar runner self-hosted |
| Run falla | Ver `latest_failure/` en el repo (log + responses, sin tokens) |
