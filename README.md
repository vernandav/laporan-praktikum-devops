<p align="center">
  <img src="assets/logo-pens.png" alt="Logo PENS" width="150">
</p>

<h1 align="center">Laporan Praktikum DevOps</h1>

<p align="center">
  <strong>Politeknik Elektronika Negeri Surabaya (PENS)</strong><br>
  Dokumentasi laporan praktikum DevOps
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="NGINX">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Fluent_Bit-4053D6?style=for-the-badge&logo=fluentbit&logoColor=white" alt="Fluent Bit">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Trivy-1B365D?style=for-the-badge&logo=trivy&logoColor=white" alt="Trivy">
  <img src="https://img.shields.io/badge/Keycloak-ECEFF1?style=for-the-badge&logo=keycloak&logoColor=000000" alt="Keycloak">
  <img src="https://img.shields.io/badge/Gitea-609926?style=for-the-badge&logo=gitea&logoColor=white" alt="Gitea">
  <img src="https://img.shields.io/badge/Drone_CI-212121?style=for-the-badge&logo=drone&logoColor=white" alt="Drone CI">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white" alt="YAML">
</p>

---

## 📋 Daftar Laporan

| No. | Materi | Dokumentasi |
|-----|--------|-------------|
| 1 | Fondasi Teoretis dan Kerangka Kerja DevSecOps | [📄 Buka Laporan](laporan/bab-01-fondasi-teoretis-devsecops.md) |
| 2 | Konsep Container dan Instalasi Docker | [📄 Buka Laporan](laporan/bab-02-konsep-container-instalasi-docker.md) |
| 3 | Docker Network, Volume, Bind Mount, Tmpfs dan Compose | [📄 Buka Laporan](laporan/bab-03-docker-network-volume-compose.md) |
| 4 | Nginx, Apache, Flask, dan TLS dengan Docker Compose | [📄 Buka Laporan](laporan/bab-04-nginx-apache-tls-docker-compose.md) |
| 5 | PostgreSQL, pgAdmin, Volume, Backup, dan Restore | [📄 Buka Laporan](laporan/bab-05-postgresql-pgadmin-volume-backup-restore.md) |
| 6 | Centralized Logging dengan Fluent Bit dan PostgreSQL | [📄 Buka Laporan](laporan/bab-06-centralized-logging-fluent-bit-postgresql.md) |
| 6 (Studi Kasus) | Centralized Logging & Incident Response PMB DevSecOps Laboratory | [📄 Buka Laporan](laporan/bab-06-studi-kasus-pmb-devsecops-lab.md) |
| 7 | Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana | [📄 Buka Laporan](laporan/bab-07-monitoring-prometheus-cadvisor-node-exporter-grafana.md) |
| 8 | Hardening Container, Secrets, Trivy, dan Private Registry | [📄 Buka Laporan](laporan/bab-08-hardening-container-secrets-trivy-private-registry.md) |
| 9 | IAM, OIDC, PKCE, dan RBAC dengan Keycloak | [📄 Buka Laporan](laporan/bab-09-iam-oidc-pkce-rbac-keycloak.md) |
| 10 | CI/CD Aman dengan Gitea, Drone, Trivy, dan Registry Privat | [📄 Buka Laporan](laporan/bab-10-cicd-aman-gitea-drone-trivy-registry-privat.md) |
| 11 | Security Requirements dan Threat Modeling as Code | [📄 Buka Laporan](laporan/bab-11-security-requirements-threat-modeling-as-code.md) |

---

## 🛠️ Teknologi

| Teknologi | Deskripsi |
|-----------|-----------|
| **Docker** | Platform containerisasi untuk menjalankan dan mengelola container |
| **Linux / Ubuntu 22.04 LTS** | Sistem operasi untuk environment praktikum pada VM Proxmox |
| **NGINX** | Web server dan reverse proxy dengan terminasi TLS |
| **PostgreSQL** | Sistem manajemen basis data relasional open-source |
| **pgAdmin** | Alat administrasi dan manajemen PostgreSQL berbasis web |
| **Fluent Bit** | Log processor dan forwarder ringan untuk pengumpulan log tersentralisasi |
| **Grafana** | Platform visualisasi data dan monitoring dashboard analitik log |
| **Prometheus & cAdvisor** | Sistem monitoring metrik deret waktu (*time-series*) dan resource container/host |
| **Trivy** | Pemindai kerentanan (*vulnerability*), miskonfigurasi, *secrets*, dan pembuat SBOM (*Software Bill of Materials*) |
| **Docker Private Registry** | Registry image container privat lokal terisolasi dengan TLS dan autentikasi htpasswd |
| **Keycloak** | Solusi Identity and Access Management (IAM) open-source untuk autentikasi OpenID Connect (OIDC), OAuth 2.0 PKCE, dan otorisasi RBAC |
| **Gitea** | Layanan hosting repositori Git self-hosted ringan dengan dukungan OAuth2 dan webhook CI/CD |
| **Drone CI** | Platform Continuous Integration & Delivery (CI/CD) berbasis container dengan runner terisolasi dan manajemen secret |
| **Python, PyYAML & Make** | Otomatisasi *Threat Modeling as Code* (validasi model ancaman STRIDE YAML, generator DFD Mermaid, dan *Traceability Matrix*) |
| **Git & GitHub** | Sistem kontrol versi dan platform kolaborasi kode |

---

## 🖥️ Environment Praktikum

```
Platform   : Proxmox VE (Virtual Machine)
OS         : Ubuntu Linux 22.04 LTS
Arsitektur : linux/amd64
Hostname   : ubn-2 / ubuntu-107
User       : ubuntu-2 / ubuntu-107
IP Address : 10.252.108.103
```

---

## ⚠️ Catatan

Repository ini dibuat untuk keperluan dokumentasi pembelajaran dan praktikum DevOps.  
Isi laporan disesuaikan dengan pelaksanaan praktikum yang sebenarnya.  
Seluruh credential, password, dan token yang muncul dalam screenshot bersifat **dummy/lab** dan tidak digunakan di lingkungan produksi.

---

## P.S. Vernanda Mulia Hamonangan Manurung
