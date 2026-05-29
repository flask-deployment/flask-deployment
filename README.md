<p align="center">
  <a href="https://flask-deployment.com">
    <img src="https://raw.githubusercontent.com/flask-deployment/flask-deployment/main/assets/logo.png" alt="Flask Deployment" width="640">
  </a>
</p>

<p align="center">
  <b>Practical, production-focused guides and tooling for deploying Flask apps.</b><br>
  Gunicorn · Nginx · systemd · Docker · HTTPS · PostgreSQL · scaling · monitoring
</p>

<p align="center">
  <a href="https://flask-deployment.com"><img alt="Website" src="https://img.shields.io/badge/Website-flask--deployment.com-0ea5e9?style=flat-square"></a>
  <img alt="License" src="https://img.shields.io/badge/License-MIT-1e293b?style=flat-square">
</p>

---

Everything here is the open-source companion to **[flask-deployment.com](https://flask-deployment.com)** —
step-by-step guides for getting a Flask app served reliably and securely in
production, plus the configs and checklists to back them up.

## 🚀 Projects

| Repository | What it is |
| --- | --- |
| **[flask-production-starter](https://github.com/flask-deployment/flask-production-starter)** | A runnable, production-shaped baseline: Gunicorn + Nginx + systemd + Docker, with every config cross-linked to its guide. |
| **[awesome-flask-deployment](https://github.com/flask-deployment/awesome-flask-deployment)** | A curated list of Flask deployment resources — servers, proxies, containers, HTTPS, scaling, monitoring. |
| **[flask-deployment-checklist](https://github.com/flask-deployment/flask-deployment-checklist)** | A copy-pasteable go-live checklist covering the things that cause production incidents. |

## 📖 The guides

- **[Deploy](https://flask-deployment.com/deploy)** — Nginx + Gunicorn, Docker, systemd, PostgreSQL, HTTPS, env & secrets.
- **[Fix Issues](https://flask-deployment.com/fix-issues)** — 502s, connection-refused, static 404s, migrations, certbot, and more.
- **[Optimize](https://flask-deployment.com/optimize)** — Gunicorn/Nginx tuning, caching, logging, monitoring, zero-downtime deploys.
- **[Reference](https://flask-deployment.com/reference)** — config environments, reverse proxies, systemd, Gunicorn vs Waitress.
- **[Production Checklist](https://flask-deployment.com/checklist/flask-production-checklist-everything-you-must-do)** — everything you must do before going live.

## 🧪 What this is about

Most Flask tutorials stop at `flask run`. These projects are about everything
*after* that — taking an app from your laptop to a server that stays up,
serves HTTPS, survives reboots, and is debuggable when something breaks.

---

<p align="center">
  <sub>Built alongside <a href="https://flask-deployment.com">flask-deployment.com</a> · MIT licensed</sub>
</p>
