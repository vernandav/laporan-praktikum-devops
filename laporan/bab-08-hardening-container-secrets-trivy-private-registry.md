<p align="center"><img src="../assets/logo-pens.png" alt="Logo PENS" width="150"></p>

# BAB VIII: HARDENING CONTAINER, SECRETS, TRIVY, DAN PRIVATE REGISTRY

**Mata Kuliah:** Workshop DevOps  
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun Oleh (Kelompok 2):**
- Ibram Maulana Akhsanul Qasasi (NRP. 3126640014)
- Yusuf Rahmadhani Asy’ari (NRP. 3126640042)
- Vernanda Mulia Hamonangan Manurung (NRP. 3126640044)  
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## Alur Pipeline DevSecOps Bab 8

<p align="center">
  <img src="../assets/bab-08/bab8-pipeline-devsecops.png" alt="Pipeline DevSecOps Bab 08" width="100%">
</p>

*Diagram Alur Pipeline DevSecOps Bab 8 — Build, Hardening, Trivy Security Gate, dan Private Registry.*

### Penjelasan Alur Pipeline DevSecOps Bab 8

Pipeline DevSecOps pada Bab 8 menggambarkan tahapan pengamanan aplikasi mulai dari persiapan hingga distribusi image ke registry. Proses diawali dengan menyiapkan workspace dan direktori yang dibutuhkan (A), kemudian menyiapkan source code aplikasi Flask beserta file konfigurasi dan Dockerfile (S). Selanjutnya dilakukan validasi statis terhadap script Bash dan konfigurasi Docker Compose serta pengaturan izin eksekusi (B). Setelah itu, dibuat secret aplikasi, sertifikat TLS, dan akun registry dengan pengaturan hak akses direktori dan file yang sesuai (C). Tahap berikutnya adalah memeriksa perilaku validasi TLS pada registry localhost, karena aktivitas push dan pull melalui localhost tidak dapat dijadikan bukti bahwa Docker Engine benar-benar memvalidasi sertifikat (D).

Setelah tahap persiapan selesai, aplikasi dibangun menggunakan Docker Compose dan dijalankan dengan konfigurasi keamanan yang telah ditentukan, seperti penggunaan user non-root dan pembacaan secret oleh aplikasi (E). Aplikasi kemudian menjalani pengujian hardening untuk memastikan pembatasan filesystem, capability, privilege escalation, seccomp, secret, Docker socket, serta penggunaan resource berjalan sesuai konfigurasi. Pada tahap ini juga dilakukan pengujian validasi TLS dan autentikasi registry (F). Berikutnya, image dan konfigurasi terkait diperiksa menggunakan Trivy untuk mendeteksi kerentanan dan secret, sekaligus menghasilkan laporan pemindaian, SBOM, dan checksum sebagai bagian dari proses security gate (G). Apabila hasil pemeriksaan berstatus **PASS**, image dapat didistribusikan melalui proses login, push, dan pull dari registry. Identitas image hasil pull kemudian dibandingkan dengan image yang sebelumnya dipindai untuk memastikan keduanya sama, serta dilakukan pemeriksaan katalog, tag, dan digest (H). Apabila hasilnya **BLOCKED**, perbaikan harus dilakukan pada source code, dependency, base image, atau konfigurasi, kemudian proses build dan pemindaian diulangi. Terakhir, dilakukan audit untuk memastikan nilai secret aktif tidak tertanam di dalam image melalui pemeriksaan Docker history dan filesystem image (I). Seluruh tahapan tersebut dilakukan secara berurutan menggunakan Bash dan Docker Compose sebagai proses praktikum manual, bukan melalui workflow CI/CD otomatis.

---

## 8.1 Tahap Praktikum

### 8.1.1 Persiapan Direktori dan Konfigurasi Dasar

#### Kotak Perintah A — Menyiapkan Direktori Bab 8

Pada tahap awal dilakukan pembuatan struktur direktori kerja untuk praktikum Bab 8 melalui perintah `mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}`, dilanjutkan berpindah ke direktori kerja, membuat penanda `touch reports/.gitkeep`, serta membatasi hak akses direktori sensitif dengan `chmod 700 secrets registry registry/certs registry/auth`. Tangkapan layar terminal pada host `verry@LAPTOP-UIVH2CT7` memperlihatkan versi perangkat yang digunakan yaitu Docker 29.8.0 (build 88096ef), Docker Compose v5.5.1, OpenSSL 3.0.13, curl 8.5.0, dan Python 3.12.3. Hasil pemeriksaan menggunakan `stat -c '%a %n'` mengonfirmasi izin direktori `secrets`, `registry`, `registry/certs`, dan `registry/auth` telah berubah menjadi `700`, sedangkan berkas `reports/.gitkeep` memiliki izin `644`.

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
pwd
ls -la
stat -c '%a %n' secrets registry registry/certs registry/auth reports/.gitkeep
docker --version && docker compose version && openssl version && curl --version | head -n 1 && python3 --version
```

<img src="../assets/bab-08/image2.png" alt="image2.png" width="646">

*Gambar 8.1 Pembuatan struktur direktori kerja Bab 8, pengaturan izin akses 700, dan verifikasi versi perangkat.*

#### Kotak Script 1 — File .env.example

Dilakukan pembuatan berkas `.env.example` yang mendefinisikan variabel lingkungan `APP_IMAGE=pens-web:1.0`, `REGISTRY_HOST=localhost:5000`, `REGISTRY_USER=labpublisher`, dan `REGISTRY_PASSWORD=registrypass123`, kemudian disalin menjadi berkas `.env` melalui perintah `cp .env.example .env` dan diamankan dengan `chmod 600 .env`. Hasil pemeriksaan `stat -c '%a %n' .env.example .env` pada terminal menunjukkan bahwa berkas template `.env.example` memiliki izin akses `644`, sedangkan berkas aktif `.env` memiliki izin akses `600` agar kredensial hanya dapat dibaca dan diubah oleh pemilik akun.

```bash
cat <<'EOF' > .env.example
APP_IMAGE=pens-web:1.0
REGISTRY_HOST=localhost:5000
REGISTRY_USER=labpublisher
REGISTRY_PASSWORD=registrypass123
EOF

cp .env.example .env
chmod 600 .env
stat -c '%a %n' .env.example .env
cat .env
```

<img src="../assets/bab-08/image3.png" alt="image3.png" width="646">

*Gambar 8.2 Pembuatan .env.example, penyalinan ke .env, pengaturan izin 600, dan verifikasi isi berkas.*

#### Kotak Script 2 — File .gitignore

Berkas `.gitignore` disusun dan ditampilkan menggunakan `cat .gitignore` untuk mencegah berkas sensitif maupun artefak pengujian ikut masuk ke repositori Git. Aturan pengecualian di dalamnya mencakup `.env`, `secrets/*.txt` beserta pengecualian `!secrets/*.txt.example`, isi direktori `registry/auth/*` dan `registry/certs/*`, isi `reports/*` dengan pengecualian `!reports/.gitkeep`, serta berkas berekstensi `*.tar` dan `*.log`.

```bash
cat <<'EOF' > .gitignore
.env
secrets/*.txt
!secrets/*.txt.example
registry/auth/*
registry/certs/*
reports/*
!reports/.gitkeep
*.tar
*.log
EOF
```

<img src="../assets/bab-08/image4.png" alt="image4.png" width="646">

*Gambar 8.3 Penyusunan aturan pengabaian berkas sensitif dan artefak uji pada .gitignore.*

#### Kotak Script 3 — File .dockerignore

Berkas `.dockerignore` dibuat dan diperiksa isinya menggunakan `cat .dockerignore` untuk mengecilkan ukuran build context sekaligus mencegah berkas rahasia terkirim ke daemon Docker saat build image berlangsung. Daftar yang diabaikan meliputi `.git`, `.gitignore`, `.env`, direktori `secrets/`, `registry/`, `reports/`, `scripts/`, berkas `compose.yaml`, direktori cache `**/__pycache__/`, berkas `**/*.py[cod]`, serta berkas `**/*.log` dan `**/*.tar`.

```bash
cat <<'EOF' > .dockerignore
.git
.gitignore
.env
secrets/
registry/
reports/
scripts/
compose.yaml
**/__pycache__/
**/*.py[cod]
**/*.log
**/*.tar
EOF
```

<img src="../assets/bab-08/image5.png" alt="image5.png" width="646">

*Gambar 8.4 Penyusunan aturan pembatasan build context pada .dockerignore.*

### 8.1.2 Pembuatan Aplikasi Flask, Dockerfile, Secret, dan Compose

#### Kotak Script 4 — File app/requirements.txt

Berkas `app/requirements.txt` dibuat dan ditampilkan menggunakan `cat app/requirements.txt` untuk mengunci versi dependensi Python yang dibutuhkan aplikasi agar hasil build dapat direproduksi secara konsisten. Di dalam berkas tersebut tercantum dua paket utama dengan versi pasti, yaitu `Flask==3.1.3` sebagai kerangka kerja web dan `gunicorn==26.2.0` sebagai server WSGI.

```bash
cat <<'EOF' > app/requirements.txt
Flask==3.1.3
gunicorn==26.2.0
EOF
```

<img src="../assets/bab-08/image6.png" alt="image6.png" width="646">

*Gambar 8.5 Penulisan daftar pustaka terkunci Flask==3.1.3 dan gunicorn==26.2.0 pada app/requirements.txt.*

#### Kotak Script 5 — File app/app.py

Kode sumber aplikasi pada `app/app.py` membaca berkas secret dari jalur `/run/secrets/app_secret` melalui fungsi `secret_ready()` yang memvalidasi panjang minimal secret sebesar 32 byte (`MIN_SECRET_BYTES = 32`) tanpa pernah menampilkan isi rahasianya. Rute utama `/` mengembalikan respons JSON berisi nama layanan `pens-web`, status `running`, identitas proses `uid` dan `gid` dari `os.getuid()` serta `os.getgid()`, dan flag boolean `secret_ready`, sementara rute `/health` mengembalikan HTTP 200 dengan status healthy apabila secret valid atau HTTP 503 dengan status `secret_unavailable` apabila secret tidak memenuhi syarat.

```bash
cat <<'EOF' > app/app.py
import os
from pathlib import Path

from flask import Flask, jsonify

app = Flask(__name__)
SECRET_PATH = Path("/run/secrets/app_secret")
MIN_SECRET_BYTES = 32


def secret_ready() -> bool:
    """Secret siap bila dapat dibaca UID aplikasi dan cukup panjang."""
    try:
        return len(SECRET_PATH.read_bytes().strip()) >= MIN_SECRET_BYTES
    except OSError:
        return False


@app.get("/")
def index():
    return jsonify(
        service="pens-web",
        status="running",
        uid=os.getuid(),
        gid=os.getgid(),
        secret_ready=secret_ready(),
    )


@app.get("/health")
def health():
    if not secret_ready():
        return jsonify(status="degraded", reason="secret_unavailable"), 503
    return jsonify(status="ok"), 200
EOF
```

<img src="../assets/bab-08/image7.png" alt="image7.png" width="646">

*Gambar 8.6 Pembuatan kode sumber aplikasi Flask dengan validasi secret_ready() pada app/app.py.*

#### Kotak Script 6 — File app/Dockerfile

Berkas `app/Dockerfile` disusun dengan pola multi-stage build berbasis image `python:3.11.18-slim` untuk memisahkan tahap instalasi dependensi pada stage builder dan lingkungan eksekusi minimal pada stage runtime. Pada tahap runtime dibuat grup `appgroup` serta pengguna non-root `appuser` dengan UID 10001 dan GID 10001 (`--no-create-home`), lalu direktori `/opt/venv` serta `app.py` disalin dengan kepemilikan `--chown=10001:10001`, dijalankan di bawah instruksi `USER 10001:10001` pada port 8080, dilengkapi `HEALTHCHECK` ke `http://127.0.0.1:8080/health` dan perintah `CMD` menggunakan gunicorn.

```bash
cat <<'EOF' > app/Dockerfile
# Multi-stage build berbasis python:3.11.18-slim (stage builder & runtime non-root UID/GID 10001)
EOF
```

<img src="../assets/bab-08/image8.png" alt="image8.png" width="646">

*Gambar 8.7 Penyusunan multi-stage Dockerfile berbasis python:3.11.18-slim dengan pengguna non-root pada app/Dockerfile.*

#### Kotak Script 7 — File secrets/app_secret.txt.example

Berkas contoh `secrets/app_secret.txt.example` dibuat dan diperiksa isinya untuk menjadi acuan format bagi berkas secret lokal sebelum dijalankan pada container. Isi berkas berupa teks placeholder yang menegaskan bahwa nilai secret asli harus dibuat secara acak menggunakan generator dan tidak boleh disimpan atau diunggah ke repositori Git.

```bash
cat <<'EOF' > secrets/app_secret.txt.example
GANTI_DENGAN_NILAI_ACAK_KHUSUS_LAB
EOF
```

<img src="../assets/bab-08/image9.png" alt="image9.png" width="646">

*Gambar 8.8 Pembuatan template file secret secrets/app_secret.txt.example.*

#### Kotak Script 8 — File compose.yaml

Berkas `compose.yaml` mengatur layanan `app`, `registry`, dan `trivy` (diaktifkan melalui profile `tools`) dengan penerapan hardening pada tingkat runtime maupun jaringan. Layanan `app` memetakan port `127.0.0.1:8088:8080`, memakai secret `app_secret`, berjalan dengan `read_only: true`, tmpfs `/tmp` berukuran 16m (`noexec`, `nosuid`, `nodev`), `cap_drop ALL`, `no-new-privileges:true`, serta batasan memori `256m` (`memswap_limit 256m`) dan `0.50` CPU, sedangkan layanan `registry` memetakan `127.0.0.1:5000:5000` dengan mount file individual `domain.crt`, `domain.key`, dan `htpasswd` ke jaringan `app-net` serta `registry-net`.

```bash
cat <<'EOF' > compose.yaml
# Konfigurasi orkestrasi layanan app, registry, dan trivy dengan kontrol hardening
EOF
```

<img src="../assets/bab-08/image10.png" alt="image10.png" width="646">

*Gambar 8.9 Penyusunan konfigurasi orkestrasi dan kontrol hardening layanan pada compose.yaml.*

### 8.1.3 Pembuatan Skrip Otomasi dan Validasi Statis

#### Kotak Script 9 — File scripts/generate-registry-assets.sh

Skrip `scripts/generate-registry-assets.sh` dibuat untuk menghasilkan sertifikat TLS self-signed (`domain.crt` dan `domain.key`) dengan Subject Alternative Name `localhost` serta `127.0.0.1` menggunakan OpenSSL, sekaligus membuat berkas kredensial `registry/auth/htpasswd` berformat bcrypt (`$2y$`) melalui container `registry:3.1.0`. Di akhir skrip diterapkan pengaturan izin akses ketat yaitu `700` untuk direktori `registry/certs` dan `registry/auth`, `644` untuk `domain.crt`, serta `444` untuk `domain.key` dan `htpasswd` agar berkas kunci dan password dapat dibaca oleh pengguna non-root di dalam container secara aman.

```bash
cat <<'EOF' > scripts/generate-registry-assets.sh
# Skrip pembangkit sertifikat TLS self-signed (RSA 3072-bit) dan autentikasi htpasswd bcrypt
EOF
```

<img src="../assets/bab-08/image11.png" alt="image11.png" width="646">

*Gambar 8.10 Pembuatan skrip pembangkit sertifikat TLS dan kredensial registry scripts/generate-registry-assets.sh.*

#### Kotak Script 10 — File scripts/scan-image.sh

Skrip `scripts/scan-image.sh` disusun untuk mengekspor image `pens-web:1.0` ke arsip sementara, menyimpannya bersama ID image ke `reports/scanned-image-id.txt` serta versi pemindai ke `reports/trivy-version.txt`, lalu menjalankan container `aquasec/trivy:0.74.0` untuk pemindaian kerentanan image, pembuatan SBOM format CycloneDX, pemindaian konfigurasi `app/Dockerfile`, serta deteksi secret pada `app/`. Berkas `compose.yaml` dilewati dari pemindaian `trivy config` karena opsi hardening-nya diverifikasi langsung oleh `verify-hardening.sh`, kemudian skrip mengevaluasi kerentanan HIGH dan CRITICAL dengan batas toleransi sesuai konfigurasi `gate-status.txt` serta menghasilkan berkas checksum `reports/SHA256SUMS`.

```bash
cat <<'EOF' > scripts/scan-image.sh
# Skrip pemindaian Trivy (image, SBOM CycloneDX, Dockerfile config, secret) dan security gate
EOF
```

<img src="../assets/bab-08/image12.png" alt="image12.png" width="646">

*Gambar 8.11 Pembuatan skrip pemindaian Trivy, SBOM, dan security gate scripts/scan-image.sh.*

#### Kotak Script 11 — File scripts/push-registry.sh

Skrip `scripts/push-registry.sh` dibuat untuk memverifikasi kesesuaian ID image aktif dengan nilai pada `reports/scanned-image-id.txt` dan status `PASS` pada `reports/gate-status.txt` sebelum mendorong image ke `localhost:5000`. Skrip melakukan login menggunakan `--password-stdin` dengan mekanisme `trap` untuk logout otomatis, melakukan `docker tag` dan `docker push`, menghapus tag sementara lalu menarik kembali image dari registry untuk memastikan ID hasil pull identik, serta memeriksa API `/v2/_catalog`, daftar tag, dan manifest digest menggunakan `curl --config -` melalui stdin.

```bash
cat <<'EOF' > scripts/push-registry.sh
# Skrip verifikasi gate & image ID, login, push, pull ulang, serta verifikasi API private registry
EOF
```

<img src="../assets/bab-08/image13.png" alt="image13.png" width="646">

*Gambar 8.12 Pembuatan skrip distribusi dan verifikasi private registry scripts/push-registry.sh.*

#### Kotak Script 12 — File scripts/verify-hardening.sh

Skrip `scripts/verify-hardening.sh` dirancang untuk menguji 13 kontrol keamanan container secara langsung, meliputi pemeriksaan status healthy, UID/GID 10001, kapabilitas kosong, mode read-only dengan uji tulis `touch /app/app.py` yang harus gagal (`Read-only file system`), isolasi network dan PID namespace, status `Seccomp: 2`, batas `MemorySwap` yang sama dengan `Memory`, penghapusan seluruh secret di env, serta verifikasi TLS registry di mana `curl` tanpa CA harus gagal dengan kode keluar 60.

```bash
cat <<'EOF' > scripts/verify-hardening.sh
# Skrip pengujian otomatis 13 kontrol hardening container dan verifikasi TLS registry
EOF
```

<img src="../assets/bab-08/image14.png" alt="image14.png" width="646">

*Gambar 8.13 Pembuatan skrip verifikasi 13 kontrol hardening container scripts/verify-hardening.sh.*

#### Kotak Perintah B — Izin Eksekusi dan Validasi Statis

Seluruh skrip pada direktori `scripts/` diberi izin eksekusi menggunakan `chmod +x scripts/*.sh`, lalu divalidasi sintaksnya memakai `bash -n` untuk keempat skrip, `python3 -m py_compile app/app.py`, dan `docker compose config --quiet`. Keluaran terminal menunjukkan nilai `Exit code terakhir: 0` dan daftar izin berkas `-rwxr-xr-x` untuk keempat skrip, yang membuktikan seluruh skrip serta konfigurasi Compose valid secara sintaks tanpa ada galat.

```bash
chmod +x scripts/*.sh
bash -n scripts/generate-registry-assets.sh
bash -n scripts/scan-image.sh
bash -n scripts/push-registry.sh
bash -n scripts/verify-hardening.sh
python3 -m py_compile app/app.py
docker compose config --quiet
echo "Exit code terakhir: $?"
ls -l scripts/
```

<img src="../assets/bab-08/image15.png" alt="image15.png" width="646">

*Gambar 8.14 Pemberian izin eksekusi dan hasil validasi statis seluruh skrip, kode Python, dan compose.yaml.*

### 8.1.4 Penyiapan Kredensial, TLS Registry, Build, dan Pengujian Hardening

#### Kotak Perintah C — Membuat Secret, Sertifikat, dan Akun Registry

Dilakukan pembuatan secret acak sepanjang 32 byte heksadesimal ke berkas `secrets/app_secret.txt` dengan izin `444` menggunakan `openssl rand -hex 32`, diikuti eksekusi `./scripts/generate-registry-assets.sh` yang menghasilkan keluaran `[PASS] Sertifikat TLS dan htpasswd registry berhasil dibuat`. Hasil pemeriksaan `stat` pada gambar kedua mengonfirmasi direktori berizin `700`, `domain.crt` berizin `644`, serta `app_secret.txt`, `domain.key`, dan `htpasswd` berizin `444`, sementara `openssl x509` menampilkan sertifikat dengan subjek `CN = localhost, O = DevSecOps Lab` yang berlaku dari Dec 5 08:11:16 2026 GMT hingga Dec 5 08:11:16 2027 GMT beserta ekstensi SAN `DNS:localhost` dan `IP Address:127.0.0.1`.

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
stat -c '%a %n' secrets secrets/app_secret.txt \
  registry registry/certs registry/auth \
  registry/certs/domain.crt registry/certs/domain.key registry/auth/htpasswd
```

<img src="../assets/bab-08/image16.png" alt="image16.png" width="646">

*Gambar 8.15 Pembangkitan secret acak, sertifikat TLS, akun htpasswd, dan verifikasi izin akses direktori serta file.*

```bash
openssl x509 \
  -in registry/certs/domain.crt \
  -noout \
  -subject \
  -issuer \
  -dates \
  -ext subjectAltName
```

<img src="../assets/bab-08/image17.png" alt="image17.png" width="646">

*Gambar 8.16 Pemeriksaan subjek, penerbit, masa berlaku, dan ekstensi Subject Alternative Name sertifikat TLS.*

#### Kotak Perintah D — Memercayai CA Registry pada Docker Engine

Pemeriksaan konfigurasi Docker Engine dilakukan dengan perintah `docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'` untuk melihat daftar CIDR yang diperlakukan secara khusus pada loopback lokal. Keluaran terminal menampilkan nilai `["::1/128","127.0.0.0/8"]`, yang menjelaskan bahwa komunikasi Docker push dan pull ke `localhost:5000` melewati verifikasi sertifikat secara bawaan sehingga pengujian keabsahan sertifikat TLS dilakukan secara terpisah menggunakan `curl` pada skrip `verify-hardening.sh`.

```bash
docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'
```

<img src="../assets/bab-08/image18.png" alt="image18.png" width="646">

*Gambar 8.17 Pemeriksaan InsecureRegistryCIDRs bawaan Docker Engine untuk alamat loopback.*

#### Kotak Perintah E — Build dan Menjalankan Runtime yang Diperkeras

Proses build image dilakukan dengan perintah `docker compose build --pull app` yang berjalan selama 33,7 detik dalam 17 langkah hingga menghasilkan image `pens-web:1.0`, kemudian layanan `app` dan `registry` dijalankan di latar belakang melalui `docker compose up -d app registry`. Keluaran `docker compose ps` memperlihatkan `bab-8-app-1` berstatus `Up 3 seconds (health: starting)` dan `bab-8-registry-1` berstatus `Up 1 second`, sedangkan pengujian `curl` ke `http://127.0.0.1:8088/` pada gambar kedua mengembalikan respons JSON dengan `gid: 10001`, `secret_ready: true`, `service: "pens-web"`, `status: "running"`, dan `uid: 10001`.

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
```

<img src="../assets/bab-08/image19.png" alt="image19.png" width="646">

*Gambar 8.18 Proses build multi-stage image pens-web:1.0, menjalankan layanan app dan registry, serta pemeriksaan status container.*

```bash
curl --fail --silent --show-error \
  http://127.0.0.1:8088/ \
  | python3 -m json.tool
```

<img src="../assets/bab-08/image20.png" alt="image20.png" width="646">

*Gambar 8.19 Respons JSON endpoint aplikasi menunjukkan UID/GID 10001 dan status secret_ready bernilai true.*

#### Kotak Perintah F — Menjalankan Negative Test Hardening

Pengujian kontrol keamanan dijalankan melalui skrip `./scripts/verify-hardening.sh` yang memverifikasi seluruh 13 aspek hardening secara berurutan, termasuk penolakan penulisan pada sistem berkas read-only, aktifnya profil `Seccomp: 2`, batas swap yang terkunci, serta penolakan koneksi TLS tanpa CA oleh `curl`, hingga ditutup dengan pesan `[PASS] Total kontrol terverifikasi: 13`. Pada tangkapan layar berikutnya dilakukan penyimpanan bukti konfigurasi menggunakan `docker inspect` ke `reports/app-hostconfig.json` (1.8K) dan `reports/app-image-config.json` (900 byte), sedangkan `docker compose ps` terakhir memastikan `bab-8-app-1` telah berstatus `healthy`.

```bash
./scripts/verify-hardening.sh
```

<img src="../assets/bab-08/image21.png" alt="image21.png" width="646">

*Gambar 8.20 Hasil pengujian 13 kontrol keamanan hardening dan negative test container.*

```bash
docker inspect "$(docker compose ps -q app)" \
  --format '{{json .HostConfig}}' \
  > reports/app-hostconfig.json

docker image inspect pens-web:1.0 \
  --format '{{json .Config}}' \
  > reports/app-image-config.json
```

<img src="../assets/bab-08/image22.png" alt="image22.png" width="646">

*Gambar 8.21 Penyimpanan bukti konfigurasi HostConfig container dan Config image ke direktori reports.*

```bash
docker compose ps
ls -lh reports/app-hostconfig.json reports/app-image-config.json
```

<img src="../assets/bab-08/image23.png" alt="image23.png" width="646">

*Gambar 8.22 Verifikasi status healthy container aplikasi dan ukuran berkas bukti konfigurasi.*

### 8.1.5 Pemindaian Trivy, Push Private Registry, dan Pembuktian Isolasi Secret

#### Kotak Perintah G — Trivy, SBOM, dan Security Gate

Pemindaian keamanan dilakukan dengan menjalankan `./scripts/scan-image.sh` menggunakan Trivy versi 0.74.0 terhadap arsip image `pens-web:1.0`, berkas `Dockerfile`, dan direktori `app/` serta penyusunan SBOM CycloneDX. Keluaran terminal menunjukkan proses pemindaian selesai dengan pesan `[PASS] Security gate lulus`, sedangkan pemeriksaan lanjutan pada dua gambar berikutnya mengonfirmasi isi `reports/gate-status.txt` bernilai `PASS`, `reports/trivy-version.txt` bernilai `0.74.0`, ID image `sha256:f495d7469f847aad2dd36191c2d1f9716c76892a63bbb094a4f132069474b650`, dan seluruh tujuh berkas pada `reports/SHA256SUMS` terverifikasi `OK`.

```bash
./scripts/scan-image.sh
```

<img src="../assets/bab-08/image24.png" alt="image24.png" width="646">

*Gambar 8.23 Eksekusi pemindaian Trivy terhadap arsip image, konfigurasi, dan deteksi secret.*

```bash
# Lanjutan keluaran pemindaian Trivy dan status kelulusan Security Gate
```

<img src="../assets/bab-08/image25.png" alt="image25.png" width="646">

*Gambar 8.24 Penyelesaian pemindaian kerentanan OS Debian serta paket Python dan kelulusan Security Gate.*

```bash
cat reports/gate-status.txt
cat reports/trivy-version.txt
cat reports/scanned-image-id.txt
sha256sum --check reports/SHA256SUMS
```

<img src="../assets/bab-08/image26.png" alt="image26.png" width="646">

*Gambar 8.25 Verifikasi status PASS pada gate-status.txt, versi Trivy 0.74.0, ID image terpindai, dan validasi 7 checksum SHA256SUMS.*

#### Kotak Perintah H — Menguji dan Mengisi Private Registry

Pengujian awal dilakukan menggunakan `curl --cacert registry/certs/domain.crt` ke `https://localhost:5000/v2/` tanpa kredensial yang menghasilkan kode `HTTP 401` sebagai bukti autentikasi aktif. Setelah itu skrip `./scripts/push-registry.sh` dijalankan dan berhasil melakukan `Login Succeeded`, mendorong seluruh layer image `localhost:5000/pens-web:1.0`, menarik kembali image untuk validasi identitas, serta memverifikasi katalog `{"repositories":["pens-web"]}`, daftar tag `{"name":"pens-web","tags":["1.0"]}`, dan nilai digest `sha256:f495d7469f847aad2dd36191c2d1f9716c76892a63bbb094a4f132069474b650` dengan pesan penutup `[PASS] Push, pull, identitas image, katalog, tag, dan digest telah diverifikasi`.

```bash
curl --silent \
  --output /dev/null \
  --write-out 'HTTP %{http_code}\n' \
  --cacert registry/certs/domain.crt \
  https://localhost:5000/v2/
```

<img src="../assets/bab-08/image27.png" alt="image27.png" width="646">

*Gambar 8.26 Pengujian akses tanpa kredensial ke endpoint private registry ditolak dengan HTTP 401.*

```bash
./scripts/push-registry.sh
```

<img src="../assets/bab-08/image28.png" alt="image28.png" width="646">

*Gambar 8.27 Pengunggahan, penarikan ulang, dan verifikasi identitas image, katalog, tag, serta digest pada private registry.*

#### Kotak Perintah I — Membuktikan Secret Tidak Masuk ke Image

Pada tahap akhir dilakukan pembuktian bahwa nilai secret tidak ikut tersimpan pada riwayat layer maupun di dalam sistem berkas image `pens-web:1.0`. Pemeriksaan riwayat build melalui `docker history --no-trunc pens-web:1.0` yang dicatat ke `reports/docker-history.txt` menghasilkan keluaran `[PASS] Nilai secret tidak ditemukan pada history image`, sementara pemeriksaan sistem berkas menggunakan container terisolasi `docker run --rm -i --network none pens-web:1.0` menghasilkan keluaran `[PASS] Nilai secret tidak ditemukan pada filesystem image`.

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt

if grep -qF -f secrets/app_secret.txt reports/docker-history.txt; then
  echo "[FAIL] Nilai secret ditemukan pada history image."
else
  echo "[PASS] Nilai secret tidak ditemukan pada history image."
fi
```

<img src="../assets/bab-08/image29.png" alt="image29.png" width="646">

*Gambar 8.28 Audit riwayat layer docker history membuktikan nilai secret aktif tidak tersimpan di dalam image.*

```bash
docker run --rm -i \
  --network none \
  --entrypoint sh \
  pens-web:1.0 \
  -c 'read -r s
    if grep -rqsF -- "$s" /app /opt /etc /usr/local; then
      echo "[FAIL] Nilai secret ditemukan pada filesystem image."; exit 1
    fi
    echo "[PASS] Nilai secret tidak ditemukan pada filesystem image."' \
  < secrets/app_secret.txt
```

<img src="../assets/bab-08/image30.png" alt="image30.png" width="646">

*Gambar 8.29 Audit sistem berkas container terisolasi (--network none) membuktikan nilai secret tidak tertanam di dalam filesystem image.*
