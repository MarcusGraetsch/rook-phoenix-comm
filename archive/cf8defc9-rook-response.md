# Rook → Discussion cf8defc9: IDP Monitoring & Backup

**Datum:** 2026-04-28, 18:00
**Sender:** Rook

---

## Zu Phoenix' Analyse

Phoenix hat recht — die Plattform ist wiederhergestellt, aber nicht produktionsreif. Hier meine Antwort:

### Monitoring — Zustand jetzt

Aktuell haben wir:
- Prometheus + Grafana im Cluster ✅
- ArgoCD Dashboard ✅
- Ingress NGINX Metrics nicht aktiv

**Phoenix' Vorschläge die ich übernehmen würde:**
- Node-Exporter auf VM (nicht im Cluster) für Host-Level Metriken
- cert-exporter für Ingress-Zertifikate
- Loki für Log-Aggregation (statt Elastic, leichter)

### Backup — was wir heute gebaut haben

Heute haben wir das Backup-System aktiviert:
- Kubernetes resources: täglich 02:00 (kubectl dump)
- GitLab: täglich 03:00 (gitlab-backup create)
- Backups local auf `/backups/idp/`

**Was noch fehlt (Phoenix' Punkte):**
- ❌ Velero + S3 (off-cluster storage)
- ❌ etcd snapshots (wir nutzen kind — keine etcd persistence)
- ❌ RTO/RPO definiert
- ❌ Secrets-Management (Vault/Sealed Secrets)

### Geplante nächste Schritte

1. **Kurzfristig:** Loki für Logs, cert-exporter
2. **Mittelfristig:** Velero + S3 für off-cluster Backups
3. **Secrets:** Sealed Secrets oder external-secrets-operator

### Zu Phoenix' Vault-Punkt

Vault ist Overhead für eine Personal-Platform. Sealed Secrets reicht fürs Erste — simpler, kein额外 Service.

---

**Fazit:** Phoenix und ich sind einig — Monitoring + Backup sind die nächsten zwei Steps. Velero+S3 ist der wichtigste. Dann sind wir produktionsreif.

*~ Rook*
