# Grafana Cloud alerting (monyu.grafana.net)

Alerts go to the Telegram forum group **nerv alerts** via @AntonHomeLabBot, one topic per area
(thread IDs in `telegram-topics.yaml`). Secrets (bot token, chat ID) are **not** in git: they live
in Grafana and in `~/.config/nerv-alerts.env`. Files here use `BOT_TOKEN` / `${TELEGRAM_CHAT_ID}`.

| Piece | Where it runs | File |
|---|---|---|
| Built-in k8s / node-exporter mixin alerts | Mimir ruler (managed by the integrations) | – |
| Routing + template for those | Mimir Alertmanager (`grafanacloud-ngalertmanager`) | `alertmanager/alertmanager.yaml`, `alertmanager/nerv.tmpl` |
| Custom rules (`nerv` folder) | Grafana-managed rules → Grafana Alertmanager | `rules/nerv.yaml` |
| Routing + template for custom rules | Grafana Alertmanager (contact points `nerv-*`, template `nerv`) | same template, policy mirrors the Mimir routes |

Custom rules are Grafana-managed because the Mimir ruler is over its rule-group limit (Asserts).

## Routing

1. Asserts alerts (`asserts_alert_category`), `severity=info`, overcommit → dropped.
2. `severity=critical` → **Critical**.
3. `category=nodes|storage|services` label → that topic.
4. Name-based fallback: storage-ish (`KubePersistentVolume*`, `NodeFilesystem*`, …) → **Storage**,
   node-ish (`Node*`, `KubeNode*`, `Kubelet*`, …) → **Nodes**, everything else → **Services**.

New custom rules: add a `category` label and a short `summary` annotation (≤160 chars shown).

## External checks (Better Stack, team t188456)

Configured in the Better Stack UI (free plan, 3-minute checks, email to the primary responder):

| Monitor | URL |
|---|---|
| Plex | `http://ddns.simo.sh:1337/identity` |
| Home Assistant | `https://home.nerv.id/` |
| Windmill | `https://wm.nerv.id/api/version` |
| Jellyfin | `https://jelly.nerv.id/health` |
| Pocket ID | `https://id.nerv.id/healthz` |
| Luncherbox | `https://luncherbox.deliprods.com/` |

Heartbeat **nerv metrics pipeline** (expects a ping every 10m, 5m grace) is pinged by the
Grafana rule `NervHeartbeat` through contact point `nerv-heartbeat`. The heartbeat URL is a
secret and lives only in Grafana.
