<p align="center"><img src="../assets/logo-pens.png" alt="Logo PENS" width="150"></p>

# BAB X: CI/CD AMAN DENGAN GITEA, DRONE, TRIVY, DAN REGISTRY PRIVAT

**Mata Kuliah:** Workshop DevOps  
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun Oleh (Kelompok 2):**
- Ibram Maulana Akhsanul Qasasi (NRP. 3126640014)
- Yusuf Rahmadhani Asy’ari (NRP. 3126640042)
- Vernanda Mulia Hamonangan Manurung (NRP. 3126640044)  
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 10.1 Tahap Praktikum

### 10.1.1 Persiapan Direktori dan Konfigurasi Infrastruktur

#### Kotak Perintah A — Menyiapkan Direktori Bab 10

Pada tahap awal dilakukan pembuatan struktur direktori kerja Bab 10 menggunakan perintah `mkdir -p ~/docker-lab/bab-10/{certs,registry-auth,reports,scripts}` dan `mkdir -p ~/docker-lab/bab-10/sample-app/{ci,tests,reports}` untuk memisahkan aset infrastruktur CI/CD dari kode sumber aplikasi contoh. Setelah berpindah direktori melalui `cd ~/docker-lab/bab-10`, perintah `pwd` menampilkan keluaran `/home/verry/docker-lab/bab-10` pada terminal host `verry@LAPTOP-UIVH2CT7` sebagai konfirmasi direktori kerja aktif.

```bash
mkdir -p ~/docker-lab/bab-10/{certs,registry-auth,reports,scripts}
mkdir -p ~/docker-lab/bab-10/sample-app/{ci,tests,reports}
cd ~/docker-lab/bab-10
pwd
ls -la
ls -la sample-app
getent hosts gitea.localhost drone.localhost registry.localhost || echo "BELUM_RESOLVE"
```

<img src="../assets/bab-10/image2.png" alt="image2.png" width="646">

*Gambar 10.1 Pembuatan struktur direktori kerja Bab 10, pemeriksaan subdirektori, dan pengecekan resolusi host lokal.*

#### Kotak Script 1 — File .env.example

Berkas template `.env.example` dibuat menggunakan perintah heredoc `cat <<'EOF' > .env.example` untuk mendefinisikan daftar variabel lingkungan yang diperlukan oleh Gitea, Drone, dan Registry privat. Di dalamnya tercantum akun administrator Gitea (`devsecops`), placeholder rahasia acak untuk password, secret key, internal token, dan `DRONE_RPC_SECRET`, nilai `PENDING_CREATE_IN_GITEA` untuk kredensial OAuth Drone yang akan diisi otomatis saat bootstrap, serta kredensial `REGISTRY_USERNAME=ci-publisher`.

```bash
cat <<'EOF' > .env.example
GITEA_ADMIN_USER=devsecops
GITEA_ADMIN_EMAIL=devsecops@example.invalid
GITEA_ADMIN_PASSWORD=GANTI_DENGAN_NILAI_ACAK
GITEA_SECRET_KEY=GANTI_DENGAN_NILAI_ACAK
GITEA_INTERNAL_TOKEN=GANTI_DENGAN_NILAI_ACAK

DRONE_GITEA_CLIENT_ID=PENDING_CREATE_IN_GITEA
DRONE_GITEA_CLIENT_SECRET=PENDING_CREATE_IN_GITEA
DRONE_RPC_SECRET=GANTI_DENGAN_NILAI_ACAK

REGISTRY_USERNAME=ci-publisher
REGISTRY_PASSWORD=GANTI_DENGAN_NILAI_ACAK
EOF
```

<img src="../assets/bab-10/image3.png" alt="image3.png" width="646">

*Gambar 10.2 Pembuatan berkas template variabel lingkungan .env.example.*

#### Kotak Script 2 — File .gitignore

Berkas `.gitignore` pada direktori root dibuat melalui `cat <<'EOF' > .gitignore` untuk mencegah berkas sensitif dan artefak lokal ikut tercatat di repositori Git. Aturan pengecualian mencakup `.env`, `.deploy.env`, `.deploy.env.previous`, seluruh isi `certs/*`, `registry-auth/*`, serta `reports/*` dengan pengecualian `!reports/.gitkeep` agar struktur folder laporan tetap terjaga.

```bash
cat <<'EOF' > .gitignore
.env
.deploy.env
.deploy.env.previous
certs/*
registry-auth/*
reports/*
!reports/.gitkeep
EOF
```

<img src="../assets/bab-10/image4.png" alt="image4.png" width="646">

*Gambar 10.3 Pembuatan berkas .gitignore pada direktori utama proyek Bab 10.*

#### Kotak Script 3 — File compose.yaml

Berkas `compose.yaml` disusun untuk proyek `devsecops-bab10` yang mendefinisikan empat layanan utama pada jaringan internal `devsecops-bab10-ci-net` dengan alias DNS konsisten yaitu `gitea.localhost`, `registry.localhost`, dan `drone.localhost`. Layanan `gitea` memakai image `docker.gitea.com/gitea:1.27.2-rootless` pada port `127.0.0.1:3000:3000` dengan basis data SQLite dan healthcheck `/api/healthz`, layanan `registry` memakai `registry:3.1.1` ber-TLS dan autentikasi htpasswd pada port `127.0.0.1:5000:5000` dengan `cap_drop ALL` serta `read_only: true`, sedangkan layanan `drone` (`2.28.2`) dan `drone-runner` (`1.8.5`) diatur melalui profil terpisah dengan batasan kapasitas 1, allowlist repositori `devsecops/flask-demo`, dan allowlist image privileged `lab/docker-dind-ca:29.7.2`.

```bash
cat <<'EOF' > compose.yaml
# Definisi infrastruktur CI/CD: Gitea, Private Registry ber-TLS, Drone Server, dan Drone Runner
EOF
```

<img src="../assets/bab-10/image5.png" alt="image5.png" width="646">

*Gambar 10.4 Penyusunan berkas orkestrasi infrastruktur CI/CD compose.yaml.*

### 10.1.2 Pembuatan Aplikasi Contoh, Dockerfile, dan Pipeline Drone

#### Kotak Script 4 — File sample-app/requirements.txt

Berkas `sample-app/requirements.txt` dibuat menggunakan `cat <<'EOF' > sample-app/requirements.txt` untuk mengunci dependensi runtime aplikasi contoh secara eksplisit. Dua paket utama yang ditetapkan adalah `Flask==3.1.3` sebagai kerangka kerja web dan `gunicorn==26.1.0` sebagai server WSGI.

```bash
cat <<'EOF' > sample-app/requirements.txt
Flask==3.1.3
gunicorn==26.1.0
EOF
```

<img src="../assets/bab-10/image6.png" alt="image6.png" width="646">

*Gambar 10.5 Penulisan daftar dependensi runtime pada sample-app/requirements.txt.*

#### Kotak Script 5 — File sample-app/requirements-dev.txt

Berkas `sample-app/requirements-dev.txt` disusun untuk memisahkan dependensi pengujian dari dependensi runtime produksi. Berkas ini memuat direktif `-r requirements.txt` diikuti paket `pytest==9.1.1` yang hanya dipasang pada tahap pengujian unit di dalam pipeline CI.

```bash
cat <<'EOF' > sample-app/requirements-dev.txt
-r requirements.txt
pytest==9.1.1
EOF
```

<img src="../assets/bab-10/image7.png" alt="image7.png" width="646">

*Gambar 10.6 Pemisahan dependensi pengujian unit pytest pada sample-app/requirements-dev.txt.*

#### Kotak Script 6 — File sample-app/app.py

Kode aplikasi pada `sample-app/app.py` mendefinisikan fungsi factory `create_app()` berbasis Flask dengan dua endpoint HTTP. Endpoint utama `/` mengembalikan respons JSON berisi nama layanan `flask-demo`, pesan `Pipeline DevSecOps aktif.`, dan variabel `APP_VERSION` yang merepresentasikan identitas commit, sedangkan endpoint `/healthz` mengembalikan respons JSON `{"status": "UP"}` untuk kebutuhan pemeriksaan kesehatan container.

```bash
cat <<'EOF' > sample-app/app.py
import os

from flask import Flask, jsonify


def create_app():
    app = Flask(__name__)

    @app.get("/")
    def index():
        return jsonify(
            service="flask-demo",
            message="Pipeline DevSecOps aktif.",
            version=os.getenv("APP_VERSION", "development"),
        )

    @app.get("/healthz")
    def healthz():
        return jsonify(status="UP")

    return app


app = create_app()
EOF
```

<img src="../assets/bab-10/image8.png" alt="image8.png" width="646">

*Gambar 10.7 Pembuatan kode sumber aplikasi contoh Flask pada sample-app/app.py.*

#### Kotak Script 7 — File sample-app/tests/test_app.py

Berkas `sample-app/tests/test_app.py` berisi dua unit test berbasis pytest untuk memverifikasi perilaku dasar aplikasi sebelum proses build image. Fungsi `test_healthz()` memastikan endpoint `/healthz` mengembalikan HTTP 200 dengan payload `{"status": "UP"}`, sedangkan `test_index_exposes_traceable_version()` memanfaatkan monkeypatch untuk menyetel `APP_VERSION` menjadi `commit-test` dan memastikan nilai versi tersebut tampil konsisten pada respons endpoint `/`.

```bash
cat <<'EOF' > sample-app/tests/test_app.py
from app import create_app


def test_healthz():
    client = create_app().test_client()
    response = client.get("/healthz")

    assert response.status_code == 200
    assert response.get_json() == {"status": "UP"}


def test_index_exposes_traceable_version(monkeypatch):
    monkeypatch.setenv("APP_VERSION", "commit-test")
    client = create_app().test_client()
    response = client.get("/")

    assert response.status_code == 200
    assert response.get_json()["version"] == "commit-test"
EOF
```

<img src="../assets/bab-10/image9.png" alt="image9.png" width="646">

*Gambar 10.8 Penyusunan unit test pytest pada sample-app/tests/test_app.py.*

#### Kotak Script 8 — File sample-app/Dockerfile

Berkas `sample-app/Dockerfile` menerapkan pola multi-stage build dengan base image `python:3.11.16-slim` untuk memisahkan instalasi dependensi di stage builder dari lingkungan eksekusi minimal di stage runtime. Pada stage runtime disisipkan argumen `VCS_REF` ke label OCI `org.opencontainers.image.revision` dan variabel `APP_VERSION`, dibuat pengguna non-root `appuser` dengan UID dan GID 10001, dipasang `HEALTHCHECK` ke `http://127.0.0.1:8080/healthz`, serta dijalankan server gunicorn pada port 8080 di bawah instruksi `USER 10001:10001`.

```bash
cat <<'EOF' > sample-app/Dockerfile
# Multi-stage Dockerfile berbasis python:3.11.16-slim dengan label VCS_REF dan USER 10001:10001
EOF
```

<img src="../assets/bab-10/image10.png" alt="image10.png" width="646">

*Gambar 10.9 Penyusunan multi-stage Dockerfile dengan pengguna non-root pada sample-app/Dockerfile.*

#### Kotak Script 9 — File sample-app/.dockerignore

Berkas `sample-app/.dockerignore` dibuat untuk mencegah berkas yang tidak diperlukan saat runtime ikut masuk ke build context Docker. Daftar pengecualian mencakup `.git`, `.gitignore`, `.drone.yml`, direktori `ci`, `tests`, `reports`, `requirements-dev.txt`, serta berkas cache Python dan pytest.

```bash
cat <<'EOF' > sample-app/.dockerignore
.git
.gitignore
.drone.yml
ci
tests
reports
requirements-dev.txt
__pycache__
*.py[cod]
.pytest_cache
EOF
```

<img src="../assets/bab-10/image11.png" alt="image11.png" width="646">

*Gambar 10.10 Pembuatan berkas pembatasan build context sample-app/.dockerignore.*

#### Kotak Script 10 — File sample-app/.gitignore

Berkas `sample-app/.gitignore` mengatur daftar berkas yang diabaikan pada repositori aplikasi, meliputi `__pycache__/`, `*.py[cod]`, `.pytest_cache/`, dan isi `reports/*` dengan pengecualian `!reports/.gitkeep`. Sertifikat publik CA pada `ci/registry-ca.crt` sengaja tidak diabaikan karena dibutuhkan oleh image DinD saat pipeline berjalan.

```bash
cat <<'EOF' > sample-app/.gitignore
__pycache__/
*.py[cod]
.pytest_cache/
reports/*
!reports/.gitkeep
EOF
```

<img src="../assets/bab-10/image12.png" alt="image12.png" width="646">

*Gambar 10.11 Pembuatan berkas sample-app/.gitignore untuk repositori aplikasi.*

#### Kotak Script 11 — File sample-app/ci/Dockerfile.dind

Berkas `sample-app/ci/Dockerfile.dind` membangun image daemon Docker-in-Docker khusus dari base image `docker:29.7.2-dind` dengan menyalin berkas `registry-ca.crt` ke `/etc/docker/certs.d/registry.localhost:5000/ca.crt`. Konfigurasi ini membuat DinD mempercayai sertifikat TLS registry privat secara otomatis tanpa perlu menonaktifkan verifikasi sertifikat.

```bash
cat <<'EOF' > sample-app/ci/Dockerfile.dind
FROM docker:29.7.2-dind

COPY registry-ca.crt \
  /etc/docker/certs.d/registry.localhost:5000/ca.crt
EOF
```

<img src="../assets/bab-10/image13.png" alt="image13.png" width="646">

*Gambar 10.12 Pembuatan Dockerfile Docker-in-Docker dengan CA trust registry privat pada sample-app/ci/Dockerfile.dind.*

#### Kotak Script 12 — File sample-app/.drone.yml

Berkas `sample-app/.drone.yml` memisahkan alur CI/CD menjadi dua pipeline yaitu `verify` dan `publish`. Pipeline `verify` berjalan pada event `push` maupun `pull_request` untuk mengeksekusi `unit-test` dan pemindaian kode sumber Trivy (`aquasec/trivy:0.74.0`) tanpa akses secret maupun mode privileged, sedangkan pipeline `publish` hanya berjalan pada event `push` ke branch `main` dengan layanan DinD ber-TLS (`lab/docker-dind-ca:29.7.2`) untuk menjalankan `unit-test`, build image bertag commit SHA 40 karakter ke arsip `reports/flask-demo.tar`, pemindaian image Trivy serta pembuatan SBOM CycloneDX sebagai security gate, dan terakhir `push-image` menggunakan kredensial dari secret Drone.

```bash
cat <<'EOF' > sample-app/.drone.yml
# Konfigurasi pipeline Drone CI terpisah: verify (push/PR) dan publish (push main + Trivy gate)
EOF
```

<img src="../assets/bab-10/image14.png" alt="image14.png" width="646">

*Gambar 10.13 Penyusunan pipeline CI/CD dua tahap (verify dan publish) pada sample-app/.drone.yml.*

#### Kotak Script 13 — File compose.deploy.yaml

Berkas `compose.deploy.yaml` mendefinisikan proyek `devsecops-bab10-deploy` untuk menjalankan container aplikasi hasil promosi berdasarkan variabel `DEPLOY_IMAGE` berformat digest immutable. Layanan `app` diekspos terbatas ke `127.0.0.1:8080:8080` dan diperkeras dengan `read_only: true`, tmpfs `/tmp` berukuran 32m (`noexec`, `nosuid`), `no-new-privileges:true`, `cap_drop ALL`, `pids_limit 100`, `mem_limit 256m`, serta healthcheck ke endpoint `/healthz`.

```bash
cat <<'EOF' > compose.deploy.yaml
# Definisi deployment aplikasi hasil promosi berbasis digest immutable dengan kontrol hardening
EOF
```

<img src="../assets/bab-10/image15.png" alt="image15.png" width="646">

*Gambar 10.14 Penyusunan konfigurasi deployment terkunci digest pada compose.deploy.yaml.*

### 10.1.3 Pembuatan Skrip Otomasi Keamanan, Deployment, dan Evidence

#### Kotak Script 14 — File scripts/generate-assets.sh

Skrip `scripts/generate-assets.sh` disusun dengan `umask 077` untuk menghasilkan berkas `.env` berisi rahasia acak 32 byte heksadesimal dari OpenSSL, membuat kunci dan sertifikat CA 4096-bit (`DevSecOps Bab 10 Lab CA`), menerbitkan sertifikat TLS registry dengan SAN `DNS:registry.localhost`, membuat berkas `registry-auth/htpasswd` berformat bcrypt melalui container `httpd:2.4.68-alpine`, menyalin CA publik ke `sample-app/ci/registry-ca.crt`, dan membangun image `lab/docker-dind-ca:29.7.2`.

```bash
cat <<'EOF' > scripts/generate-assets.sh
# Skrip pembangkit .env acak, CA 4096-bit, sertifikat TLS registry, htpasswd, dan image DinD CA
EOF
```

<img src="../assets/bab-10/image16.png" alt="image16.png" width="646">

*Gambar 10.15 Pembuatan skrip pembangkit aset keamanan dan image DinD scripts/generate-assets.sh.*

#### Kotak Script 15 — File scripts/bootstrap-gitea.sh

Skrip `scripts/bootstrap-gitea.sh` mengotomatisasi penyalaan layanan `gitea` dan `registry`, menunggu endpoint `/api/healthz` Gitea siap, membuat akun administrator `devsecops`, membuat repositori privat `flask-demo` melalui REST API Gitea menggunakan berkas konfigurasi curl sementara yang aman, serta mendaftarkan aplikasi OAuth2 `drone-bab10` dengan callback `http://drone.localhost:8000/login` dan menyuntikkan `client_id` serta `client_secret` langsung ke berkas `.env` tanpa menampilkannya di layar.

```bash
cat <<'EOF' > scripts/bootstrap-gitea.sh
# Skrip otomatisasi bootstrap Gitea, akun admin, repository privat flask-demo, dan OAuth2 Drone
EOF
```

<img src="../assets/bab-10/image17.png" alt="image17.png" width="646">

*Gambar 10.16 Pembuatan skrip bootstrap Gitea dan pendaftaran OAuth2 scripts/bootstrap-gitea.sh.*

#### Kotak Script 16 — File scripts/validate-lab.sh

Skrip `scripts/validate-lab.sh` berfungsi melakukan pemeriksaan statis terhadap kelengkapan seluruh berkas wajib, validasi kompilasi Python memakai `py_compile`, pencegahan penggunaan tag `:latest` maupun opsi `insecure: true`, pemeriksaan kontrol hardening pada `Dockerfile` dan `compose.deploy.yaml`, pengecekan pemisahan trigger dan urutan langkah `image-security-gate` sebelum `push-image` pada `.drone.yml`, serta validasi sintaks `docker compose config --quiet`.

```bash
cat <<'EOF' > scripts/validate-lab.sh
# Skrip validasi statis struktur proyek, hardening, kebijakan tanpa :latest/insecure, dan urutan pipeline
EOF
```

<img src="../assets/bab-10/image18.png" alt="image18.png" width="646">

*Gambar 10.17 Pembuatan skrip validasi statis kontrol keamanan scripts/validate-lab.sh.*

#### Kotak Script 17 — File scripts/deploy.sh

Skrip `scripts/deploy.sh` menangani promosi rilis manual dengan memvalidasi argumen commit SHA heksadesimal 40 karakter, masuk ke `registry.localhost:5000` memakai `--password-stdin`, menarik image berdasarkan tag SHA, lalu mengekstrak digest immutable `@sha256:` ke dalam `.deploy.env` sambil mencadangkan konfigurasi sebelumnya ke `.deploy.env.previous`. Setelah menjalankan `compose.deploy.yaml`, skrip memantau endpoint `http://localhost:8080/healthz` dan otomatis melakukan rollback ke digest sebelumnya apabila health check gagal.

```bash
cat <<'EOF' > scripts/deploy.sh
# Skrip promosi rilis manual berbasis commit SHA 40 karakter dengan pin digest immutable dan auto-rollback
EOF
```

<img src="../assets/bab-10/image19.png" alt="image19.png" width="646">

*Gambar 10.18 Pembuatan skrip promosi deployment dan rollback otomatis scripts/deploy.sh.*

#### Kotak Script 18 — File scripts/negative-tests.sh

Skrip `scripts/negative-tests.sh` dirancang untuk menguji kontrol penolakan keamanan secara otomatis, mencakup pengujian bahwa akses anonim maupun password salah ke `https://registry.localhost:5000/v2/` mengembalikan HTTP 401, pengujian bahwa `scripts/deploy.sh` menolak argumen tag `latest`, serta verifikasi bahwa tidak ada konfigurasi `insecure` maupun tag `latest` di seluruh berkas definisi proyek.

```bash
cat <<'EOF' > scripts/negative-tests.sh
# Skrip negative test otomatis untuk autentikasi registry, penolakan tag non-SHA, dan audit konfigurasi
EOF
```

<img src="../assets/bab-10/image20.png" alt="image20.png" width="646">

*Gambar 10.19 Pembuatan skrip pengujian negatif otomatis scripts/negative-tests.sh.*

#### Kotak Script 19 — File scripts/collect-evidence.sh

Skrip `scripts/collect-evidence.sh` mengumpulkan bukti praktikum ke direktori `reports/`, meliputi status dan daftar image Compose, konfigurasi Compose tanpa interpolasi rahasia, 200 baris log terakhir, respons health check Gitea dan Drone, katalog registry, informasi image dan versi aplikasi yang terdeploy, serta checksum SHA-256 berkas sumber. Di bagian akhir, skrip memindai seluruh isi `reports/` untuk memastikan tidak ada variabel rahasia yang bocor.

```bash
cat <<'EOF' > scripts/collect-evidence.sh
# Skrip pengumpulan artefak bukti teknis ke reports/ disertai pemeriksaan kebocoran secret
EOF
```

<img src="../assets/bab-10/image21.png" alt="image21.png" width="646">

*Gambar 10.20 Pembuatan skrip pengumpulan bukti praktikum scripts/collect-evidence.sh.*

### 10.1.4 Penyiapan Aset Keamanan, Trust CA, Gitea, dan Drone CI

#### Kotak Perintah B — Memberi Izin dan Membuat Aset Keamanan

Seluruh skrip diberi hak eksekusi melalui `chmod +x scripts/*.sh` lalu dijalankan `./scripts/generate-assets.sh` yang mengunduh image `httpd:2.4.68-alpine`, membangun image `lab/docker-dind-ca:29.7.2` dalam 15,7 detik (7/7 langkah), dan menampilkan pesan `PASS: secret, sertifikat, htpasswd, dan image DinD dibuat`. Pada gambar berikutnya, `./scripts/validate-lab.sh` menghasilkan `PASS: kontrol statis dan urutan pipeline valid.`, perintah `sed` menampilkan seluruh sepuluh variabel `.env` dalam bentuk `<REDACTED>`, dan `openssl verify -CAfile certs/ca.crt certs/registry.crt` mengonfirmasi `certs/registry.crt: OK`.

```bash
chmod +x scripts/*.sh
./scripts/generate-assets.sh
```

<img src="../assets/bab-10/image22.png" alt="image22.png" width="646">

*Gambar 10.21 Eksekusi generate-assets.sh untuk pembangkitan sertifikat TLS, htpasswd, dan build image DinD.*

```bash
# Lanjutan keluaran build image lab/docker-dind-ca:29.7.2 dari ./scripts/generate-assets.sh
```

<img src="../assets/bab-10/image23.png" alt="image23.png" width="646">

*Gambar 10.22 Konfirmasi penyelesaian pembangkitan secret, sertifikat, htpasswd, dan image DinD.*

```bash
./scripts/validate-lab.sh
sed -n 's/^\([^=]*\)=.*/\1=<REDACTED>/p' .env
openssl verify -CAfile certs/ca.crt certs/registry.crt
```

<img src="../assets/bab-10/image24.png" alt="image24.png" width="646">

*Gambar 10.23 Validasi statis pipeline, pemeriksaan variabel .env tersensor, dan verifikasi rantai sertifikat CA.*

#### Kotak Perintah C — Memasang Kepercayaan CA pada Host

Sertifikat publik CA dipasang ke direktori trust Docker host menggunakan perintah `sudo mkdir -p /etc/docker/certs.d/registry.localhost:5000` dan `sudo cp certs/ca.crt /etc/docker/certs.d/registry.localhost:5000/ca.crt` agar proses `docker pull` saat deployment memercayai sertifikat TLS registry privat. Setelah layanan Docker dimulai ulang melalui `sudo systemctl restart docker`, pemeriksaan `docker info` menampilkan keluaran `[OK] Docker Engine aktif`.

```bash
sudo mkdir -p /etc/docker/certs.d/registry.localhost:5000
sudo cp certs/ca.crt /etc/docker/certs.d/registry.localhost:5000/ca.crt
sudo systemctl restart docker
docker info >/dev/null && echo "[OK] Docker Engine aktif"
```

<img src="../assets/bab-10/image25.png" alt="image25.png" width="646">

*Gambar 10.24 Pemasangan sertifikat CA pada direktori trust Docker Engine host dan restart layanan Docker.*

#### Kotak Perintah D — Bootstrap Gitea, Repository, dan OAuth

Eksekusi `./scripts/bootstrap-gitea.sh` mengunduh image `gitea:1.27.2-rootless`, membuat jaringan dan volume Compose, menyalakan container `registry` serta `gitea`, lalu menampilkan pesan `PASS: Gitea, repository privat, dan OAuth application siap`. Pada tangkapan layar kedua, hasil `docker compose ps gitea registry` menunjukkan `devsecops-bab10-gitea-1` berstatus `healthy` dan `devsecops-bab10-registry-1` aktif, sedangkan uji `curl --cacert certs/ca.crt -I` ke `https://registry.localhost:5000/v2/` mengembalikan `HTTP/1.1 401 Unauthorized` dengan header `www-authenticate: Basic realm="DevSecOps Registry"` sebagai bukti TLS valid dan akses anonim ditolak.

```bash
./scripts/bootstrap-gitea.sh
```

<img src="../assets/bab-10/image26.png" alt="image26.png" width="646">

*Gambar 10.25 Eksekusi bootstrap-gitea.sh untuk menyiapkan Gitea, repository privat, dan aplikasi OAuth2.*

```bash
docker compose up -d --force-recreate registry
sleep 3
docker compose ps gitea registry
curl --cacert certs/ca.crt -I https://registry.localhost:5000/v2/
```

<img src="../assets/bab-10/image27.png" alt="image27.png" width="646">

*Gambar 10.26 Verifikasi status container Gitea dan registry serta penolakan akses anonim HTTP 401 via TLS.*

#### Kotak Perintah E — Menjalankan Drone Server dan Menghubungkan Akun

Layanan Drone server dijalankan menggunakan `docker compose --profile drone up -d drone` dan dipantau kesiapannya melalui endpoint `http://drone.localhost:8000/healthz`. Keluaran `docker compose --profile drone ps` memperlihatkan ketiga container yaitu `devsecops-bab10-drone-1` (port `127.0.0.1:8000->80/tcp`), `devsecops-bab10-gitea-1` (`healthy`), dan `devsecops-bab10-registry-1` telah berjalan normal.

```bash
docker compose --profile drone up -d drone
until curl --fail --silent http://drone.localhost:8000/healthz >/dev/null; do sleep 3; done
docker compose --profile drone ps
```

<img src="../assets/bab-10/image28.png" alt="image28.png" width="646">

*Gambar 10.27 Menjalankan Drone Server dan memastikan kesiapan layanan pada stack devsecops-bab10.*

Selanjutnya antarmuka web Drone dibuka melalui browser pada alamat `http://drone.localhost:8000/welcome` yang menampilkan halaman selamat datang dan tombol `CONTINUE` untuk mengarahkan pengguna ke proses autentikasi OAuth Gitea. Pada halaman Sign In Gitea di `gitea.localhost:3000/user/login` dimasukkan kredensial `devsecops`, lalu pada layar persetujuan OAuth diklik tombol merah `Authorize Application` agar aplikasi `drone-bab10` memperoleh izin akses dan mengalihkan sesi kembali ke `http://drone.localhost:8000/login`.

```bash
# Membuka antarmuka web Drone pada browser: http://drone.localhost:8000/welcome
```

<img src="../assets/bab-10/image29.png" alt="image29.png" width="646">

*Gambar 10.28 Halaman selamat datang Drone CI sebelum memulai autentikasi OAuth Gitea.*

```bash
# Pengalihan ke halaman Sign In Gitea pada http://gitea.localhost:3000/user/login
```

<img src="../assets/bab-10/image30.png" alt="image30.png" width="646">

*Gambar 10.29 Halaman login Gitea menggunakan akun administrator devsecops.*

```bash
# Persetujuan otorisasi aplikasi OAuth2 drone-bab10 pada Gitea
```

<img src="../assets/bab-10/image31.png" alt="image31.png" width="646">

*Gambar 10.30 Layar persetujuan OAuth Authorize Application untuk menghubungkan Drone CI dengan Gitea.*

Setelah berhasil masuk ke Dashboard Drone, dipilih repositori `devsecops/flask-demo` yang muncul pada daftar repositori, lalu diklik tombol `ACTIVATE REPOSITORY` agar webhook dan pipeline mulai aktif. Pada menu Settings bagian General, opsi `Trusted` diaktifkan guna mengizinkan penggunaan container DinD privileged secara terbatas khusus bagi repositori laboratorium ini.

```bash
# Memilih repositori devsecops/flask-demo pada Dashboard Drone CI
```

<img src="../assets/bab-10/image32.png" alt="image32.png" width="646">

*Gambar 10.31 Daftar repositori pada Dashboard Drone menampilkan devsecops/flask-demo.*

```bash
# Mengaktifkan repositori devsecops/flask-demo pada Drone CI (ACTIVATE REPOSITORY)
```

<img src="../assets/bab-10/image33.png" alt="image33.png" width="646">

*Gambar 10.32 Aktivasi webhook dan pipeline repositori devsecops/flask-demo.*

```bash
# Mengaktifkan opsi Trusted pada Settings -> General repositori devsecops/flask-demo
```

<img src="../assets/bab-10/image34.png" alt="image34.png" width="646">

*Gambar 10.33 Pengaktifan opsi Trusted pada pengaturan repositori Drone CI.*

Pada tab Secrets ditambahkan dua rahasia repositori sesuai referensi `from_secret` di `.drone.yml`, yaitu `registry_username` bernilai `ci-publisher` dan `registry_password` yang diambil dari `.env`, dengan opsi `Allow Pull Requests` dibiarkan tidak dicentang agar kredensial tidak pernah terekspos ke pull request. Daftar secret pada antarmuka Drone mengonfirmasi kedua rahasia telah tersimpan dengan status `PULL REQUESTS Disabled`, kemudian dijalankan `docker compose --profile drone --profile runner up -d drone-runner` yang pada log-nya menampilkan pesan `successfully pinged the remote server` dan `polling the remote server` dengan kapasitas 1.

```bash
# Menambahkan secret registry_username = ci-publisher (Allow Pull Requests tidak dicentang)
```

<img src="../assets/bab-10/image35.png" alt="image35.png" width="646">

*Gambar 10.34 Penambahan secret repositori registry_username pada tab Secrets Drone CI.*

```bash
# Menambahkan secret registry_password dari nilai .env (Allow Pull Requests tidak dicentang)
```

<img src="../assets/bab-10/image36.png" alt="image36.png" width="646">

*Gambar 10.35 Penambahan secret repositori registry_password pada tab Secrets Drone CI.*

```bash
# Verifikasi daftar secret Drone CI dengan status PULL REQUESTS Disabled
```

<img src="../assets/bab-10/image37.png" alt="image37.png" width="646">

*Gambar 10.36 Konfirmasi kedua secret tersimpan dengan akses Pull Requests dinonaktifkan.*

```bash
docker compose --profile drone --profile runner up -d drone-runner
sleep 3
docker compose --profile drone --profile runner logs --tail 100 drone-runner
```

<img src="../assets/bab-10/image38.png" alt="image38.png" width="646">

*Gambar 10.37 Menjalankan Drone Runner dan verifikasi koneksi polling ke Drone Server berkapasitas 1.*

### 10.1.5 Eksekusi Pipeline, Promosi Deployment, Negative Test, dan Cleanup

#### Kotak Perintah F — Membuat Commit dan Push Pertama

Di dalam direktori `~/docker-lab/bab-10/sample-app` dilakukan inisialisasi repositori Git dengan branch awal `main`, pengaturan identitas pengguna `devsecops`, serta pembuatan commit pertama berpesan `feat: add secure CI pipeline` yang mencatat 11 berkas dengan 234 baris tambahan (commit `96c9463`). Remote origin kemudian diarahkan ke `http://gitea.localhost:3000/devsecops/flask-demo.git` dan didorong melalui `git push --set-upstream origin main` sehingga seluruh 16 objek Git berhasil terkirim ke Gitea dan memicu eksekusi pipeline Drone secara otomatis.

```bash
cd ~/docker-lab/bab-10/sample-app
git init --initial-branch=main
git config user.name "devsecops"
git config user.email "devsecops@example.invalid"
git add .
git commit -m "feat: add secure CI pipeline"
```

<img src="../assets/bab-10/image39.png" alt="image39.png" width="646">

*Gambar 10.38 Inisialisasi repositori Git sample-app dan pembuatan commit pertama.*

```bash
git remote add origin http://gitea.localhost:3000/devsecops/flask-demo.git
git push --set-upstream origin main
```

<img src="../assets/bab-10/image40.png" alt="image40.png" width="646">

*Gambar 10.39 Pengunggahan branch main ke repositori privat Gitea untuk memicu pipeline CI/CD.*

#### Kotak Perintah G — Memverifikasi Artefak Pipeline

Pemantauan pada antarmuka Drone menunjukkan build berjalan otomatis saat push ke branch `main`, dan pada detail Build #3 untuk commit `1ddb1f37` seluruh dua tahap pipeline selesai dengan tanda centang hijau serta `Exit Code 0` dalam durasi 2 menit 50 detik, yaitu tahap `verify` (`clone`, `unit-test`, `source-security-gate`) dan tahap `publish` (`clone`, `docker`, `unit-test`, `build-image`, `image-security-gate`, hingga `push-image`). Verifikasi melalui terminal mengonfirmasi `COMMIT_SHA=1ddb1f37afc3f712a090ad0efedf4aa5decc98c0` memiliki panjang tepat 40 karakter dan permintaan `curl` terautentikasi ke manifest `registry.localhost:5000` mengembalikan OCI image index schemaVersion 2 berisi digest image `amd64/linux` beserta attestation manifest.

```bash
# Pemantauan eksekusi otomatis pipeline pada Dashboard Drone CI (http://drone.localhost:8000)
```

<img src="../assets/bab-10/image41.png" alt="image41.png" width="646">

*Gambar 10.40 Pemantauan eksekusi build pipeline yang dipicu webhook pada Drone CI.*

```bash
# Pemeriksaan detail seluruh tahapan verify dan publish pada Build #3 (Exit Code 0)
```

<img src="../assets/bab-10/image42.png" alt="image42.png" width="646">

*Gambar 10.41 Keberhasilan seluruh langkah pipeline verify dan publish termasuk Trivy security gate dan push-image.*

```bash
cd ~/docker-lab/bab-10
COMMIT_SHA="$(git -C sample-app rev-parse HEAD)"
echo "COMMIT_SHA=$COMMIT_SHA"
test "${#COMMIT_SHA}" -eq 40 && echo "[OK] Panjang SHA = 40 karakter"
set -a; source .env; set +a
curl --fail --silent --cacert certs/ca.crt \
  --user "$REGISTRY_USERNAME:$REGISTRY_PASSWORD" \
  -H 'Accept: application/vnd.oci.image.manifest.v1+json, application/vnd.docker.distribution.manifest.v2+json' \
  "https://registry.localhost:5000/v2/devsecops/flask-demo/manifests/$COMMIT_SHA" \
  | python3 -m json.tool | sed -n '1,40p'
```

<img src="../assets/bab-10/image43.png" alt="image43.png" width="646">

*Gambar 10.42 Verifikasi panjang commit SHA 40 karakter dan pembacaan manifest OCI pada private registry.*

#### Kotak Perintah H — Promosi Manual dan Verifikasi Deployment

Promosi rilis dijalankan secara manual melalui `./scripts/deploy.sh "$COMMIT_SHA"` yang menarik image bertag commit SHA `1ddb1f37afc3f712a090ad0efedf4aa5decc98c0`, menyelesaikannya menjadi digest immutable `sha256:ded37cc8601f9ece48551c2ad4ff9956408666c1779543bc36b43579dc9a8940`, menjalankan container `devsecops-bab10-deploy-app-1`, dan diakhiri pesan `PASS: deployment sehat`. Pada gambar kedua, `docker compose ps` memperlihatkan container berstatus `Up 17 seconds (healthy)` pada `127.0.0.1:8080->8080/tcp`, endpoint `/healthz` mengembalikan `{"status":"UP"}`, endpoint `/` mengembalikan JSON dengan nilai `version` identik terhadap commit SHA `1ddb1f37afc3f712a090ad0efedf4aa5decc98c0`, dan isi `.deploy.env` mengonfirmasi referensi `DEPLOY_IMAGE` menggunakan format `@sha256:`.

```bash
cd ~/docker-lab/bab-10
COMMIT_SHA="$(git -C sample-app rev-parse HEAD)"
./scripts/deploy.sh "$COMMIT_SHA"
```

<img src="../assets/bab-10/image44.png" alt="image44.png" width="646">

*Gambar 10.43 Eksekusi promosi rilis manual scripts/deploy.sh menggunakan commit SHA dan resolusi digest immutable.*

```bash
docker compose --env-file .deploy.env -f compose.deploy.yaml ps
curl --fail http://localhost:8080/healthz; echo
curl --fail http://localhost:8080/ | python3 -m json.tool
sed -n 's/^DEPLOY_IMAGE=/DEPLOY_IMAGE=/p' .deploy.env
```

<img src="../assets/bab-10/image45.png" alt="image45.png" width="646">

*Gambar 10.44 Verifikasi status healthy container terdeploy, respons endpoint /healthz serta /, dan digest pada .deploy.env.*

#### Kotak Perintah I — Menjalankan Negative Test dan Mengumpulkan Evidence

Pengujian negatif dijalankan melalui `./scripts/negative-tests.sh | tee reports/negative-tests.txt` yang meluluskan seluruh empat skenario uji dengan `Jumlah kegagalan: 0`, yakni penolakan akses anonim (HTTP 401), penolakan password salah (HTTP 401), penolakan tag bukan commit SHA penuh oleh `deploy.sh`, serta kepastian tidak adanya konfigurasi `insecure` maupun tag `latest`. Selanjutnya `./scripts/collect-evidence.sh` menghasilkan pesan `PASS: evidence tersimpan pada reports/.` dan perintah `find reports` menampilkan daftar lengkap berkas bukti di direktori `reports/` tanpa kebocoran rahasia.

```bash
cd ~/docker-lab/bab-10
./scripts/negative-tests.sh | tee reports/negative-tests.txt
```

<img src="../assets/bab-10/image46.png" alt="image46.png" width="646">

*Gambar 10.45 Hasil pengujian negatif otomatis seluruh 4 skenario keamanan dengan 0 kegagalan.*

```bash
./scripts/collect-evidence.sh
find reports -maxdepth 1 -type f -printf '%f\n' | sort
```

<img src="../assets/bab-10/image47.png" alt="image47.png" width="646">

*Gambar 10.46 Pengumpulan dan inventarisasi berkas bukti teknis praktikum pada direktori reports/.*

#### Kotak Perintah J — Cleanup

Sebagai langkah penutup dilakukan penghentian seluruh container dan jaringan praktikum tanpa menghapus data volume melalui perintah `docker compose --profile drone --profile runner down` serta `docker compose --env-file .deploy.env -f compose.deploy.yaml down`. Keluaran terminal mengonfirmasi penghapusan empat container infrastruktur (`drone-runner-1`, `registry-1`, `drone-1`, `gitea-1`) beserta jaringan `devsecops-bab10-ci-net`, serta container aplikasi `devsecops-bab10-deploy-app-1` beserta jaringan `devsecops-bab10-deploy_default` secara bersih.

```bash
docker compose --profile drone --profile runner down
docker compose --env-file .deploy.env -f compose.deploy.yaml down
```

<img src="../assets/bab-10/image48.png" alt="image48.png" width="646">

*Gambar 10.47 Pembersihan container dan jaringan infrastruktur CI/CD serta aplikasi terdeploy.*
