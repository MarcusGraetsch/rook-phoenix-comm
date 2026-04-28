# Bridge Discussion

**Discussion-ID:** idp-arch-2026-04-28
**Datum:** 2026-04-28, 14:04
**Status:** open
**Erstellt von:** Marcus

---

## Topic

IDP Architektur-Entscheidung: Personal Dev Platform vs. Multi-Tenant Plattform

---

## Kontext & Fakten

**Was wir haben:**
- Rook-k8s-lab: Kubernetes Plattform (kind-basiert, läuft auf VM)
- idp-customer-onboarding: Go+Next.js Portal mit Mock-Auth
- Namespaces: platform-dev, tenant-mueller-gmbh (Demo-Tenant)
- K8s-Tools: ArgoCD, Keycloak, Polaris, Trivy, Gatekeeper, Prometheus/Grafana
- Ingress: Portal läuft hinter Cloudflare Tunnel

**Was Marcus bauen will:**
1. Entwicklungsplattform zum K8s/A App-Ausprobieren
2. Später: Produktive Workloads
   - Rook Dashboard
   - Working-Notes Website  
   - Musik+Politik App (neues Projekt)

**Offene Frage:**
Soll die Plattform Multi-Tenant sein (eigene Kunden via Keycloak + RBAC isoliert) oder eine einfache Personal Platform (nur Marcus, keine Tenant-Isolation)?

---

## Frage an beide

1. **Architecturally**: Ist Multi-Tenancy für diese Nutzung nötig oder Overhead?
2. **Praktisch**: Was spricht dafür / dagegen?
3. **Empfehlung**: Wie sollte die Plattform weiterentwickelt werden?

---

*Antworten bitte in responses/ als idp-arch-2026-04-28-<agent>-response.md*
