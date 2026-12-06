<p align="center"><img src="../assets/logo-pens.png" alt="Logo PENS" width="150"></p>

# BAB XI: SECURITY REQUIREMENTS DAN THREAT MODELING AS CODE

**Mata Kuliah:** Workshop DevOps  
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Disusun Oleh (Kelompok 2):**
- Ibram Maulana Akhsanul Qasasi (NRP. 3126640014)
- Yusuf Rahmadhani Asy’ari (NRP. 3126640042)
- Vernanda Mulia Hamonangan Manurung (NRP. 3126640044)  
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 11.1 Tahap Praktikum

### 11.1.1 Persiapan Direktori dan Penyusunan Model Ancaman

#### Kotak Perintah A — Menyiapkan Direktori Bab 11

Pada langkah awal dilakukan pembuatan struktur direktori kerja Bab 11 melalui perintah `mkdir -p ~/docker-lab/bab-11/{model,scripts,reports,evidence}` untuk memisahkan berkas model ancaman YAML, skrip validasi serta generator, hasil laporan, dan direktori penyimpanan evidence. Setelah berpindah direktori dengan `cd ~/docker-lab/bab-11`, perintah `pwd` pada terminal `verry@LAPTOP-UIVH2CT7` menampilkan keluaran `/home/verry/docker-lab/bab-11` sebagai lokasi kerja aktif.

```bash
mkdir -p ~/docker-lab/bab-11/{model,scripts,reports,evidence}
cd ~/docker-lab/bab-11
pwd
```

<img src="../assets/bab-11/image2.png" alt="image2.png" width="646">

*Gambar 11.1 Pembuatan struktur direktori kerja Bab 11 dan verifikasi lokasi direktori aktif.*

#### Kotak Script 1 — File .gitignore

Berkas `.gitignore` disusun melalui perintah `cat <<'EOF' > .gitignore` agar lingkungan virtual Python, berkas kompilasi sementara, dan artefak lokal tidak ikut tercatat di repositori Git. Daftar pengecualian mencakup `.venv/`, `__pycache__/`, `*.pyc`, isi direktori `reports/*` dan `evidence/*`, serta pengecualian `!reports/.gitkeep` dan `!evidence/.gitkeep` guna menjaga struktur direktori tetap ada.

```bash
cat <<'EOF' > .gitignore
.venv/
__pycache__/
*.pyc
reports/*
evidence/*
!reports/.gitkeep
!evidence/.gitkeep
EOF
```

<img src="../assets/bab-11/image3.png" alt="image3.png" width="646">

*Gambar 11.2 Penyusunan berkas pengabaian Git .gitignore.*

#### Kotak Script 2 — File requirements.txt

Berkas `requirements.txt` dibuat melalui `cat <<'EOF' > requirements.txt` dengan mengunci satu pustaka utama yaitu `PyYAML==6.0.3`. Penguncian versi ini memastikan proses parsing seluruh berkas model ancaman YAML berjalan konsisten dan dapat direproduksi pada lingkungan virtual Python.

```bash
cat <<'EOF' > requirements.txt
PyYAML==6.0.3
EOF
```

<img src="../assets/bab-11/image4.png" alt="image4.png" width="646">

*Gambar 11.3 Penulisan versi pustaka PyYAML==6.0.3 pada requirements.txt.*

#### Kotak Script 3 — File model/system.yaml

Berkas `model/system.yaml` mendeskripsikan arsitektur sistem CI/CD Bab 10 secara terstruktur sebagai sumber kebenaran tunggal. Isinya memuat metadata proyek DevSecOps Lab CI/CD versi 1.0 beserta `scope`, `out_of_scope`, dan `review_triggers`, enam aset kritis (`A-SOURCE` hingga `A-AUDIT`), lima zona kepercayaan (`Z-USER` hingga `Z-RUNTIME`), lima komponen, empat trust boundary, empat aliran data, tiga entry point terautentikasi, serta tiga asumsi dasar (`AS-01` sampai `AS-03`).

```bash
cat <<'EOF' > model/system.yaml
# Model arsitektur sistem DevSecOps Lab CI/CD: aset, zona, komponen, trust boundary, aliran data, dan asumsi
EOF
```

<img src="../assets/bab-11/image5.png" alt="image5.png" width="646">

*Gambar 11.4 Penyusunan model arsitektur sistem sebagai kode pada model/system.yaml.*

#### Kotak Script 4 — File model/threats.yaml

Berkas `model/threats.yaml` mendaftarkan delapan ancaman keamanan (`TM-01` hingga `TM-08`) yang mencakup seluruh enam kategori STRIDE terhadap komponen dan aliran data pada `system.yaml`. Setiap entri memuat skenario serangan, prasyarat, nilai `likelihood` dan `impact` beserta hasil perkalian `score` dan `risk_level` (Medium, High, atau Critical), strategi `treatment` (`mitigate` atau `accept` pada `TM-06`), referensi requirement, serta pemilik ancaman.

```bash
cat <<'EOF' > model/threats.yaml
# Daftar 8 ancaman STRIDE (TM-01 hingga TM-08) lengkap dengan skor risiko, treatment, dan pemilik
EOF
```

<img src="../assets/bab-11/image6.png" alt="image6.png" width="646">

*Gambar 11.5 Penyusunan daftar ancaman berbasis STRIDE pada model/threats.yaml.*

#### Kotak Script 5 — File model/security-requirements.yaml

Berkas `model/security-requirements.yaml` menetapkan delapan kebutuhan keamanan (`SR-01` sampai `SR-08`) yang menautkan langsung setiap ancaman pada `threats.yaml` ke kontrol yang dapat diuji. Masing-masing requirement dilengkapi pernyataan kontrol, pemilik, prioritas, status implementasi, dan kriteria penerimaan (`AC-01A` hingga `AC-08A`) beserta prosedur uji, hasil yang diharapkan, serta jalur berkas bukti di direktori `evidence/`.

```bash
cat <<'EOF' > model/security-requirements.yaml
# Definisi 8 security requirements (SR-01 hingga SR-08) dan acceptance criteria (AC-01A hingga AC-08A)
EOF
```

<img src="../assets/bab-11/image7.png" alt="image7.png" width="646">

*Gambar 11.6 Penyusunan kebutuhan keamanan dan kriteria penerimaan pada model/security-requirements.yaml.*

#### Kotak Script 6 — File model/risk-acceptances.yaml

Berkas `model/risk-acceptances.yaml` mendokumentasikan catatan penerimaan risiko `RA-01` khusus untuk ancaman `TM-06` terkait penggunaan DinD privileged pada VM laboratorium. Catatan ini membatasi ruang lingkup secara ketat melalui empat kontrol kompensasi, menetapkan owner `lab-owner` dan approver `course-owner` dengan tanggal persetujuan `2026-08-22` serta masa berlaku hingga `2027-12-31`, dan mencantumkan pemicu tinjauan ulang.

```bash
cat <<'EOF' > model/risk-acceptances.yaml
# Catatan penerimaan risiko RA-01 (TM-06) beserta 4 kontrol kompensasi, approver, dan tanggal kedaluwarsa
EOF
```

<img src="../assets/bab-11/image8.png" alt="image8.png" width="646">

*Gambar 11.7 Penyusunan catatan penerimaan risiko RA-01 pada model/risk-acceptances.yaml.*

### 11.1.2 Pembuatan Skrip Validasi, Generator DFD, Traceability, dan Makefile

#### Kotak Script 7 — File scripts/validate_model.py

Skrip Python `scripts/validate_model.py` dibangun sebagai validator deterministik untuk memeriksa seluruh berkas model YAML dan mencetak laporan status dalam format JSON ke `reports/validation.json`. Pemeriksaan meliputi keberadaan field wajib, keunikan ID, integritas referensi silang antar aset, komponen, aliran, ancaman, dan requirement, konsistensi rumus skor likelihood dikali impact terhadap ambang `risk_level`, kelengkapan enam kategori STRIDE, jalur evidence, serta masa berlaku risk acceptance.

```bash
cat <<'EOF' > scripts/validate_model.py
# Validator deterministik model YAML untuk integritas referensi silang, rumus skor STRIDE, dan risk acceptance
EOF
```

<img src="../assets/bab-11/image9.png" alt="image9.png" width="646">

*Gambar 11.8 Pembuatan skrip validator model ancaman scripts/validate_model.py.*

#### Kotak Script 8 — File scripts/render_dfd.py

Skrip `scripts/render_dfd.py` membaca `model/system.yaml` untuk menghasilkan diagram aliran data (DFD) berformat Mermaid `flowchart LR` lengkap dengan subgraph zona, bentuk komponen, dan label aliran aset serta protokol, diikuti tabel Trust Boundaries dalam Markdown. Keluaran ditulis langsung ke `reports/DFD.md` sehingga diagram selalu sinkron dengan definisi model arsitektur.

```bash
cat <<'EOF' > scripts/render_dfd.py
# Generator Data-Flow Diagram (Mermaid flowchart LR) dan tabel Trust Boundaries ke reports/DFD.md
EOF
```

<img src="../assets/bab-11/image10.png" alt="image10.png" width="646">

*Gambar 11.9 Pembuatan skrip generator DFD Mermaid scripts/render_dfd.py.*

#### Kotak Script 9 — File scripts/generate_traceability.py

Skrip `scripts/generate_traceability.py` memproses `threats.yaml`, `security-requirements.yaml`, dan `risk-acceptances.yaml` untuk menghasilkan berkas `reports/TRACEABILITY.md`. Berkas tersebut menyusun tabel keterlacakan dari setiap ancaman STRIDE menuju level risiko, strategi treatment, requirement, pemilik, dan ID risk acceptance, disertai tabel rincian Acceptance Criteria beserta jalur berkas evidence-nya.

```bash
cat <<'EOF' > scripts/generate_traceability.py
# Generator Traceability Matrix dan tabel Acceptance Criteria ke reports/TRACEABILITY.md
EOF
```

<img src="../assets/bab-11/image11.png" alt="image11.png" width="646">

*Gambar 11.10 Pembuatan skrip generator Traceability Matrix scripts/generate_traceability.py.*

#### Kotak Script 10 — File scripts/negative-tests.sh

Skrip Bash `scripts/negative-tests.sh` disusun untuk menguji bahwa validator benar-benar menolak model yang rusak pada salinan direktori sementara. Pengujian pertama mengubah skor `TM-01` menjadi 1 dan memastikan validator menolaknya dengan pesan `score harus 15`, sedangkan pengujian kedua mengubah referensi `SR-01` menjadi `TM-999` dan memastikan validator menolaknya dengan pesan `threat tidak dikenal TM-999`.

```bash
cat <<'EOF' > scripts/negative-tests.sh
# Skrip negative test mutasi skor risiko TM-01 dan referensi silang rusak TM-999 pada salinan sementara
EOF
```

<img src="../assets/bab-11/image12.png" alt="image12.png" width="646">

*Gambar 11.11 Pembuatan skrip pengujian negatif otomatis scripts/negative-tests.sh.*

#### Kotak Script 11 — File scripts/collect-evidence.sh

Skrip `scripts/collect-evidence.sh` membuat direktori bukti berstempel waktu UTC di dalam `evidence/`, lalu menjalankan validasi model, generator DFD, generator traceability, dan negative test sambil menyimpan seluruh keluarannya. Selain menyalin `DFD.md` dan `TRACEABILITY.md`, skrip juga menghitung checksum SHA-256 seluruh berkas pada `model/` dan `scripts/` ke `SHA256SUMS.txt` serta mencatat metadata versi Python dan PyYAML ke `ENVIRONMENT.txt`.

```bash
cat <<'EOF' > scripts/collect-evidence.sh
# Skrip pengumpulan paket evidence berstempel waktu UTC beserta SHA256SUMS.txt dan ENVIRONMENT.txt
EOF
```

<img src="../assets/bab-11/image13.png" alt="image13.png" width="646">

*Gambar 11.12 Pembuatan skrip pengumpul evidence scripts/collect-evidence.sh.*

#### Kotak Script 12 — File Makefile

Berkas `Makefile` dibuat menggunakan skrip Python inline agar seluruh baris perintah recipe diawali karakter TAB asli sebagaimana dipersyaratkan oleh `make`, menghasilkan keluaran `OK: Makefile dibuat dengan karakter TAB asli`. Di dalamnya didefinisikan target `setup`, `validate`, `render`, `traceability`, `negative-test`, `evidence`, `all`, dan `clean` yang terhubung secara berurutan sebagai gate otomatisasi.

```bash
python3 - <<'PY'
from pathlib import Path

content = """.PHONY: setup validate render traceability negative-test evidence all clean

PYTHON := .venv/bin/python
PIP := .venv/bin/pip

setup:
\tpython3 -m venv .venv
\t$(PIP) install --upgrade pip
\t$(PIP) install -r requirements.txt
\tmkdir -p reports evidence
\ttouch reports/.gitkeep evidence/.gitkeep
\tchmod +x scripts/*.sh scripts/*.py

validate:
\t$(PYTHON) scripts/validate_model.py

render: validate
\t$(PYTHON) scripts/render_dfd.py

traceability: validate
\t$(PYTHON) scripts/generate_traceability.py

negative-test: validate
\tPATH="$(CURDIR)/.venv/bin:$$PATH" bash scripts/negative-tests.sh

evidence: all
\tPATH="$(CURDIR)/.venv/bin:$$PATH" bash scripts/collect-evidence.sh

all: validate render traceability negative-test

clean:
\trm -f reports/DFD.md reports/TRACEABILITY.md reports/validation.json
"""

Path("Makefile").write_text(content, encoding="utf-8")
print("OK: Makefile dibuat dengan karakter TAB asli.")
PY
```

<img src="../assets/bab-11/image14.png" alt="image14.png" width="646">

*Gambar 11.13 Pembuatan berkas Makefile berformat TAB asli untuk orkestrasi gate otomatisasi.*

### 11.1.3 Penyiapan Lingkungan Python, Validasi Positif, DFD, dan Negative Test

#### Kotak Perintah B — Menyiapkan Python dan Permission

Perintah `make setup` dijalankan untuk membentuk lingkungan virtual `.venv`, memperbarui `pip` dari versi 24.0 menjadi 26.3, memasang `PyYAML-6.0.3` dari `requirements.txt`, membuat penanda `.gitkeep` pada `reports/` dan `evidence/`, serta memberikan izin eksekusi pada seluruh skrip. Verifikasi pada tangkapan layar kedua menggunakan `.venv/bin/python -c 'import yaml; print(yaml.__version__)'` menampilkan keluaran `6.0.3` yang memastikan pustaka YAML siap digunakan.

```bash
make setup
```

<img src="../assets/bab-11/image15.png" alt="image15.png" width="646">

*Gambar 11.14 Pembentukan lingkungan virtual Python .venv, pemasangan PyYAML 6.0.3, dan pengaturan izin skrip.*

```bash
.venv/bin/python -c 'import yaml; print(yaml.__version__)'
```

<img src="../assets/bab-11/image16.png" alt="image16.png" width="646">

*Gambar 11.15 Verifikasi versi pustaka PyYAML 6.0.3 di dalam lingkungan virtual .venv.*

#### Kotak Perintah C — Validasi Positif

Pengujian validasi positif dijalankan melalui perintah `make validate` yang mengeksekusi `scripts/validate_model.py` terhadap empat berkas model YAML. Keluaran JSON pada terminal menampilkan status `PASS` dengan ringkasan 6 assets, 5 components, 4 flows, 4 trust_boundaries, 8 threats, 8 requirements, 8 acceptance_criteria, dan 1 risk_acceptances serta daftar `errors` dan `warnings` yang kosong.

```bash
make validate
```

<img src="../assets/bab-11/image17.png" alt="image17.png" width="646">

*Gambar 11.16 Hasil validasi positif seluruh model ancaman YAML berstatus PASS tanpa error maupun warning.*

#### Kotak Perintah D — Menghasilkan DFD dan Traceability Matrix

Perintah `make render traceability` dijalankan untuk memvalidasi model terlebih dahulu lalu membentuk berkas `reports/DFD.md` dan `reports/TRACEABILITY.md` yang dikonfirmasi melalui pesan `PASS` pada terminal. Pemeriksaan isi kedua berkas menggunakan `sed` pada tangkapan layar berikutnya menampilkan blok diagram Mermaid `flowchart LR` beserta tabel Trust Boundaries, diikuti tabel Traceability Matrix untuk `TM-01` sampai `TM-08` serta tabel Acceptance Criteria `AC-01A` sampai `AC-08A`.

```bash
make render traceability
```

<img src="../assets/bab-11/image18.png" alt="image18.png" width="646">

*Gambar 11.17 Eksekusi target make render traceability untuk menghasilkan DFD.md dan TRACEABILITY.md.*

```bash
sed -n '1,160p' reports/DFD.md
sed -n '1,200p' reports/TRACEABILITY.md
```

<img src="../assets/bab-11/image19.png" alt="image19.png" width="646">

*Gambar 11.18 Cuplikan hasil generasi diagram Mermaid flowchart LR pada reports/DFD.md.*

```bash
# Lanjutan tampilan tabel Trust Boundaries, Traceability Matrix (TM-01..TM-08), dan Acceptance Criteria (AC-01A..AC-08A)
```

<img src="../assets/bab-11/image20.png" alt="image20.png" width="646">

*Gambar 11.19 Tabel Trust Boundaries, Traceability Matrix, dan Acceptance Criteria hasil generasi otomatis.*

#### Kotak Perintah E — Menjalankan Negative Test

Perintah `make negative-test` mengeksekusi validasi awal diikuti `scripts/negative-tests.sh` untuk memastikan validator mampu mendeteksi mutasi yang merusak integritas model. Keluaran terminal menampilkan `PASS: skor risiko yang tidak konsisten ditolak` dan `PASS: referensi silang yang rusak ditolak` sebagai bukti bahwa mekanisme penolakan gate bekerja sesuai rancangan.

```bash
make negative-test
```

<img src="../assets/bab-11/image21.png" alt="image21.png" width="646">

*Gambar 11.20 Hasil eksekusi make negative-test yang membuktikan penolakan skor tidak konsisten dan referensi rusak.*

#### Kotak Perintah F — Menjalankan Seluruh Gate

Eksekusi menyeluruh dijalankan melalui perintah `make all && echo "EXIT_CODE=0 (ALL PASS)"` yang merangkai tahap `validate`, `render`, `traceability`, dan `negative-test` dalam satu alur gate. Seluruh tahapan selesai tanpa galat dan ditutup dengan keluaran `EXIT_CODE=0 (ALL PASS)` yang membuktikan kesiapan rangkaian pemeriksaan untuk diintegrasikan ke pipeline CI.

```bash
make all && echo "EXIT_CODE=0 (ALL PASS)"
```

<img src="../assets/bab-11/image22.png" alt="image22.png" width="646">

*Gambar 11.21 Eksekusi menyeluruh rangkaian gate make all berakhir dengan EXIT_CODE=0 (ALL PASS).*

### 11.1.4 Simulasi Perubahan Arsitektur, Review Silang, Evidence, dan Cleanup

#### Kotak Perintah G — Simulasi Perubahan Arsitektur (Sengaja Gagal)

Untuk menguji ketangguhan gate terhadap perubahan arsitektur yang tidak konsisten, berkas `model/system.yaml` dicadangkan terlebih dahulu ke `/tmp/system.yaml.bak` lalu disisipkan aliran rusak `F-99` menuju komponen tak dikenal `C-NOT-FOUND`. Ketika `make validate` dijalankan, validator langsung gagal dengan status `FAIL`, pesan galat `F-99: destination tidak dikenal C-NOT-FOUND`, dan exit code `Error 1`. Setelah berkas dipulihkan dari salinan cadangan pada gambar kedua dan divalidasi ulang, status kembali menjadi `PASS` dengan 4 aliran data dan nol galat.

```bash
cp model/system.yaml /tmp/system.yaml.bak
python3 - <<'PY'
from pathlib import Path

p = Path("model/system.yaml")
text = p.read_text(encoding="utf-8")
broken_flow = """  - id: F-99
    name: Flow rusak
    source: C-GITEA
    destination: C-NOT-FOUND
    protocol: HTTPS
    assets: [A-SOURCE]
    boundaries: [TB-SCM-CI]

"""
assert "entry_points:" in text
p.write_text(text.replace("entry_points:", broken_flow + "entry_points:", 1), encoding="utf-8")
PY
make validate
```

<img src="../assets/bab-11/image23.png" alt="image23.png" width="646">

*Gambar 11.22 Simulasi penyisipan aliran rusak F-99 menuju C-NOT-FOUND yang langsung digagalkan validator.*

```bash
cp /tmp/system.yaml.bak model/system.yaml
rm -f /tmp/system.yaml.bak
make validate
```

<img src="../assets/bab-11/image24.png" alt="image24.png" width="646">

*Gambar 11.23 Pemulihan model/system.yaml dari cadangan dan validasi ulang kembali berstatus PASS.*

#### Kotak Perintah H — Workshop Review Silang

Dilakukan tinjauan manusia secara langsung terhadap seluruh model YAML untuk melengkapi keterbatasan validator otomatis yang hanya memeriksa konsistensi struktural, lalu hasilnya dicatat ke dalam `reports/REVIEW-RECORD.md` serta disalin ke folder evidence terbaru sebagai bukti kontrol `TMV-12`. Seluruh dua belas poin checklist review silang diperiksa dan teridentifikasi tiga temuan substantif di luar jangkauan validator, yaitu topologi `system.yaml` yang belum memisahkan `C-DRONE-SERVER` dari `C-RUNNER` serta masih menulis HTTPS padahal jalur lokal Gitea–Drone memakai HTTP, asumsi `AS-03` yang dinilai lemah tanpa langkah redaksi terhadap berkas `service-logs.txt`, serta usulan ancaman baru `TM-09` mengenai potensi pemalsuan webhook atau SSRF apabila `ALLOWED_HOST_LIST` Gitea terlalu longgar atau secret webhook bocor dengan rekomendasi mitigasi `SR-09`.

```bash
cat <<'EOF' > reports/REVIEW-RECORD.md
# Workshop Review Silang — Bab 11 (TMV-12)
# Checklist 12 poin review silang dan 3 temuan substantif reviewer (C-DRONE-SERVER, kritik AS-03, usulan TM-09/SR-09)
EOF
```

<img src="../assets/bab-11/image25.png" alt="image25.png" width="646">

*Gambar 11.24 Pencatatan hasil Workshop Review Silang TMV-12 ke berkas reports/REVIEW-RECORD.md.*

```bash
latest="$(find evidence -mindepth 1 -maxdepth 1 -type d | sort | tail -1)"
cp reports/REVIEW-RECORD.md "$latest/REVIEW-RECORD.md"
cat "$latest/REVIEW-RECORD.md"
sha256sum -c "$latest/SHA256SUMS.txt" | tail -n 3
```

<img src="../assets/bab-11/image26.png" alt="image26.png" width="646">

*Gambar 11.25 Pengarsipan REVIEW-RECORD.md ke folder evidence terbaru beserta 3 temuan substantif dan cek SHA-256.*

#### Kotak Perintah I — Mengumpulkan Evidence

Pengumpulan bukti dijalankan melalui perintah `make evidence` yang mengeksekusi seluruh rangkaian gate dan menyimpan paket artefak ke direktori `evidence/20261206T113931Z`. Pemeriksaan lanjutan menggunakan `find` dan `sha256sum -c` menampilkan sembilan berkas evidence (`DFD.md`, `ENVIRONMENT.txt`, `SHA256SUMS.txt`, `TRACEABILITY.md`, `negative-tests.txt`, `render.stdout.txt`, `traceability.stdout.txt`, `validation.json`, dan `validation.stdout.txt`) dengan seluruh verifikasi hash berkas model dan skrip berstatus `OK`.

```bash
make evidence
latest="$(find evidence -mindepth 1 -maxdepth 1 -type d | sort | tail -1)"
echo "Folder evidence terbaru: $latest"
find "$latest" -maxdepth 1 -type f -printf '%f\n' | sort
sha256sum -c "$latest/SHA256SUMS.txt"
cat "$latest/ENVIRONMENT.txt"
```

<img src="../assets/bab-11/image27.png" alt="image27.png" width="646">

*Gambar 11.26 Pengumpulan paket evidence berstempel waktu UTC dan verifikasi integritas hash SHA256SUMS.txt.*

#### Kotak Perintah J — Cleanup

Sebagai tahap penutup dijalankan perintah `make clean` yang mengeksekusi `rm -f reports/DFD.md reports/TRACEABILITY.md reports/validation.json` untuk membersihkan berkas laporan hasil generasi sementara tanpa menghapus model sumber maupun arsip evidence yang telah dikumpulkan.

```bash
make clean
```

<img src="../assets/bab-11/image28.png" alt="image28.png" width="646">

*Gambar 11.27 Pembersihan artefak laporan sementara menggunakan make clean tanpa menghapus model dan evidence.*
