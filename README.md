# SiHADIR — Smart Attendance System

Sistem presensi pintar berbasis pengenalan wajah (*face recognition*) menggunakan Python, OpenCV, dan `face_recognition`, dengan pencatatan kehadiran otomatis ke file Excel harian.

---

## Fitur Utama

- **Registrasi Wajah Interaktif (`register_face.py`)** — input NIM & Nama langsung di jendela kamera, auto-capture dengan pengecekan kualitas (ketajaman/blur, pencahayaan, ukuran wajah), dan opsi langsung *encode*.
- **Face Encoding (`encode_faces.py`)** — mengekstrak *face encodings* dari folder mahasiswa ke `data/encodings/encodings.pkl`.
- **Presensi Realtime (`attendance.py`)** — pengenalan wajah realtime dengan konfirmasi beberapa frame berturut-turut, cooldown anti-duplikat, HUD status, dan ekspor otomatis ke `data/attendance/attendance_YYYY-MM-DD.xlsx`.

---

## Struktur Direktori

```text
sihadir-smart-attendance/
├── register_face.py          # Registrasi wajah mahasiswa lewat kamera
├── encode_faces.py           # Generate encoding dari foto wajah
├── attendance.py             # Program utama absensi realtime
├── requirements.txt          # Daftar dependensi Python
├── docs/
│   ├── draft-sihadir.md              # Draf analisis Systems Engineering (SiHADIR)
│   └── context-diagram-sihadir.png   # Context Diagram sistem SiHADIR
└── data/
    ├── faces/                # Foto wajah per mahasiswa (di-ignore di Git)
    │   └── NIM_NamaLengkap/
    │       └── face_01.jpg
    ├── encodings/            # File encodings.pkl hasil generate (di-ignore di Git)
    └── attendance/           # Rekap absensi harian .xlsx (di-ignore di Git)
```

> **Catatan Privasi:** Foto wajah mahasiswa, file `encodings.pkl`, dan rekap Excel di dalam folder `data/` secara otomatis diabaikan oleh `.gitignore` agar data biometrik dan identitas pribadi tidak terunggah ke repositori publik.

---

## Cara Pakai

### 1. Install Dependencies

Disarankan menggunakan Python **3.10+** di dalam virtual environment:

```bash
pip install -r requirements.txt
```

> **Catatan dlib (Windows):**
> Jika instalasi `face-recognition` gagal saat membangun `dlib`, install via conda:
> ```bash
> conda install -c conda-forge dlib
> pip install face-recognition opencv-python openpyxl
> ```
> Atau pasang pre-built wheel `dlib` yang sesuai dengan versi Python yang dipakai.

### 2. Daftarkan Data Wajah

Ada dua cara menyiapkan data wajah mahasiswa:

#### Opsi A — Lewat Kamera (Direkomendasikan)

```bash
python register_face.py
```

- Ketik **NIM** dan **Nama** di jendela aplikasi (`TAB` untuk pindah field, `ENTER` untuk lanjut, `ESC` untuk batal).
- Posisikan wajah di depan kamera; sistem otomatis mengambil **5 foto** saat kualitas foto memenuhi syarat (tidak buram, pencahayaan cukup, jarak wajah pas).
- Setelah selesai, tekan **`E`** untuk langsung menjalankan encoding, **`N`** untuk mendaftarkan mahasiswa berikutnya, atau **`Q`** untuk keluar.

#### Opsi B — Manual via Folder

Buat folder di dalam `data/faces/` dengan format `NIM_Nama_Lengkap` (gunakan underscore `_` sebagai pengganti spasi):

```text
data/faces/
├── 1234567890_Budi_Santoso/
│   ├── face_01.jpg
│   └── face_02.jpg
└── 9876543210_Ani_Rahayu/
    └── face_01.jpg
```

Format foto yang didukung: `.jpg`, `.jpeg`, `.png`.

### 3. Generate Face Encodings

Jika belum menjalankan opsi `[E]` di `register_face.py` (atau setelah menambah/mengubah foto secara manual), jalankan:

```bash
python encode_faces.py
```

Output disimpan ke `data/encodings/encodings.pkl`. Jalankan ulang skrip ini setiap kali ada data wajah baru.

### 4. Jalankan Absensi Realtime

```bash
python attendance.py
```

- Tekan **`Q`** untuk keluar.
- Rekap absensi harian otomatis tersimpan di `data/attendance/attendance_YYYY-MM-DD.xlsx`.

---

## Parameter Konfigurasi

### `attendance.py`

| Parameter            | Default | Keterangan                                            |
|----------------------|---------|-------------------------------------------------------|
| `COOLDOWN_SECONDS`   | `30`    | Jeda minimum antar absensi orang yang sama (detik)    |
| `FRAME_SCALE`        | `0.5`   | Skala frame untuk deteksi (lebih kecil = lebih cepat) |
| `TOLERANCE`          | `0.50`  | Threshold kecocokan wajah (`0.4` ketat, `0.6` longgar)|
| `RECOGNITION_FRAMES` | `5`     | Jumlah frame berturut-turut yang harus cocok          |

### `register_face.py`

| Parameter        | Default | Keterangan                                          |
|------------------|---------|-----------------------------------------------------|
| `TARGET_PHOTOS`  | `5`     | Jumlah foto yang diambil per mahasiswa              |
| `AUTO_CAPTURE`   | `True`  | `True` untuk auto-capture, `False` manual (`SPACE`) |
| `AUTO_INTERVAL`  | `1`     | Jeda antar pengambilan foto otomatis (detik)        |
| `BLUR_THRESHOLD` | `30.0`  | Ambang ketajaman Laplacian (makin tinggi = makin ketat) |
| `MIN_FACE_SIZE`  | `90`    | Tinggi minimum kotak wajah dalam piksel             |

---

## Warna Kotak di Kamera (`attendance.py`)

| Warna     | Arti                                         |
|-----------|----------------------------------------------|
| 🟡 Kuning | Wajah dikenali, sedang konfirmasi / cooldown |
| 🟢 Hijau  | Sudah tercatat hadir                         |
| 🔴 Merah  | Wajah tidak dikenal                          |

---

## Tips Akurasi

- Gunakan **3–5 foto** per mahasiswa dengan sedikit variasi sudut dan ekspresi.
- Pastikan pencahayaan cukup terang dan wajah tidak terhalang.
- Resolusi foto minimal **300×300 px**.
- Jika sering salah kenali, turunkan `TOLERANCE` ke `0.45`.
- Jika sering tidak terdeteksi, naikkan `TOLERANCE` ke `0.55`.

---

## Dokumentasi Systems Engineering

Rancangan sistem, batasan sistem (*system boundary*), analisis siklus hidup (ISO/IEC/IEEE 15288), dan context diagram tersedia di:

- [Draf Systems Engineering — SiHADIR](docs/draft-sihadir.md)
- [Context Diagram SiHADIR](docs/context-diagram-sihadir.png)
