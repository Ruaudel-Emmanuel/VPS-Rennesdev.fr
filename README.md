# VPS-Rennesdev.fr

Plateforme d'automatisation **auto-hébergée** : n8n en production, agents IA via
API Mistral, supervision temps réel et sauvegardes chiffrées — le tout sur un
seul VPS, piloté et surveillé depuis Telegram.

Ce dépôt est le **journal de bord automatisé** du VPS : un fichier Markdown par
jour, poussé automatiquement chaque soir. L'infrastructure elle-même est
décrite ci-dessous (anonymisée : aucun domaine, IP ou secret dans ce repo).

## Architecture

```mermaid
flowchart TB
    Internet((Internet)) -->|80/443| Caddy["Caddy (hôte)\nreverse proxy HTTPS, certificats auto, basic auth"]
    Caddy --> N8N["n8n (Docker, port local)\nworkflows : webhooks, crons, alertes"]
    Caddy --> Umami["Umami (Docker)\nanalytics auto-hébergé RGPD"]
    Caddy --> Netdata["Netdata (Docker)\nsupervision temps réel (basic auth)"]
    N8N --> PG["PostgreSQL 17 (Docker)\nworkflows, credentials, historique"]
    N8N --> Mistral["API Mistral (externe)\nagents IA"]
    N8N --> TG["API Telegram (externe)\nalertes + bot de contrôle"]
    N8N --> Ollama["Ollama (Docker)\nLLM local 3b/7b"]
    Umami --> PG2["PostgreSQL 16 (Docker)"]

    subgraph Hôte["Hôte VPS (Ubuntu)"]
        Caddy
        UFW["UFW : 22/80/443 uniquement"]
        F2B["fail2ban (sshd + recidive)"]
        SSH["SSH par clé uniquement"]
        TS["Tailscale (VPN mesh)"]
        WD["vps-watchdog.sh (toutes les 15 min)\nalertes Telegram"]
        JR["vps-daily-journal.sh (23h)\nce dépôt, commit auto"]
        BK["kopia-backup.sh (dim 19h30)\nsnapshot chiffré vers PC"]
        BOT["vps-tgbot.service\nbot Telegram de contrôle"]
    end
```

## Stack et dépendances

| Composant | Rôle | Notes |
|---|---|---|
| **Caddy** (hôte) | Frontal HTTPS | reverse proxy, certificats automatiques, basic auth supervision |
| **Docker + compose** | Conteneurisation | stack principale (n8n, Umami, Ollama, Netdata + leurs bases) |
| **n8n** | Moteur de workflows | webhooks, crons, alertes Telegram/GitHub/Discord, agents IA |
| **PostgreSQL 17 / 16** | Bases de données | n8n et Umami |
| **Ollama** | IA locale | modèles 3b/7b pour le bot et les descriptions auto |
| **Umami** | Analytics | statistiques RGPD-friendly |
| **Netdata** | Supervision | métriques système + conteneurs |
| **Kopia** | Sauvegardes | snapshots chiffrés (volumes Docker, home, configs) vers un PC via Tailscale |
| **UFW / fail2ban** | Sécurité réseau | ports 22/80/443 ; bannissement auto SSH |
| **Tailscale** | VPN mesh | accès privé VPS ↔ PC (sauvegardes) |
| **systemd timers** | Planification | watchdog 15 min, rapport 8h, journal 23h, backup hebdo |

Détail complet : [`docs/applications.md`](docs/applications.md).

## Reproduire l'environnement (vue d'ensemble)

1. **VPS Ubuntu 24.04** avec SSH par clé uniquement, UFW (22/80/443), fail2ban.
2. **Docker** + un `docker-compose.yml` par application (n8n + PostgreSQL,
   Umami + PostgreSQL, Ollama, Netdata) — ports exposés en local uniquement.
3. **Caddy** en frontal : HTTPS automatique, basic auth sur les interfaces de
   supervision.
4. **Secrets dans un `.env` à la racine** (voir `.env.example`) — **jamais
   commité** (`.env` est dans le `.gitignore`).
5. **Services systemd** pour le watchdog, le rapport quotidien, le journal
   automatique et les sauvegardes Kopia.

> Ce dépôt documente une infrastructure réelle mais anonymisée : adaptez les
> noms de domaine, ports et chemins à votre contexte.

## Secrets

Toutes les clés (Mistral, Telegram, Kopia, bases) vivent dans `.env` sur le
VPS, jamais dans git. Le gabarit des variables attendues est dans
[`.env.example`](.env.example).

## Contenu de ce dépôt

- `jours/YYYY-MM-DD.md` — journal du jour (état général, CPU, RAM, disque,
  conteneurs Docker, horodaté en UTC), poussé automatiquement.
- `docs/applications.md` — inventaire des applications et de leur utilité.
- `.github/` — templates d'issues et de PR.

## Fréquence du commit automatique

D'après l'historique git, un commit « Journal YYYY-MM-DD (auto) » est poussé
chaque jour à 22:00 UTC (23h00 Europe/Paris).
