# 🌱 DreamSeed

> **Production infrastructure powering a global social experiment — [dreamseed.online](https://dreamseed.online)**

---

## 📖 About

DreamSeed is a live global social experiment — *"The Dreamers"*. Participants take a **Wheel of Life** self-assessment, choose a virtual bonsai tree symbolising their dream, and pay $1.99 as a personal pledge to pursue it. Trees are placed on a live world map, building a global dataset.

**This wiki documents the infrastructure** behind a production website serving real users with real payments, real accounts, and real data.

---

## 📚 Documentation

| Page | Description |
|------|-------------|
| [Architecture](architecture) | Multi-cloud design, Terraform + Ansible orchestration |
| [Operations Guide](operations-guide) | Deploy, destroy, monitoring, backup, restore procedures |
| [Runbook](runbook) | Incident response, alert handling, recovery |
| [Prerequisites](prerequisites) | Local environment setup (tools, secrets) |
| [Environment Guide](env-guide) | Environment variables reference |
| [Secrets Reference](secrets-reference) | Secret inventory and where they're used |
| [Linters](linters) | Local linting setup and CI integration |

---

## 📊 By the Numbers

| Metric | Value |
|--------|-------|
| Deploy time | ~8–10 min (zero to live, either cloud) |
| Recovery time (RTO) | <5 min |
| Backup frequency (RPO) | ≤1 hour |
| CI checks per push | 9 parallel jobs |
| Uptime coverage | 23 Grafana alerts + 3 Better Stack monitors + 6 heartbeats |

---

## ⚡ Quick Links

- [Repository](https://github.com/W1ckedS1ck/DreamSeed)
- [CI Status](https://github.com/W1ckedS1ck/DreamSeed/actions)
- [Live Site](https://dreamseed.online)
- [Status Page](https://status.dreamseed.online)
- [Issues](https://github.com/W1ckedS1ck/DreamSeed/issues)

---

*Infrastructure engineered by [Vitali Kuts](https://github.com/W1ckedS1ck)*
