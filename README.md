# Aplikasi KGB Pegawai (Kejaksaan Negeri OKU)

Aplikasi desktop berbasis **Electron + React + TypeScript + SQLite** untuk mengelola jadwal **Kenaikan Gaji Berkala (KGB)** pegawai di lingkungan **Kejaksaan Negeri Ogan Komering Ulu (OKU)** serta menghasilkan surat pemberitahuan KGB berformat Microsoft Word (`.docx`) secara otomatis berdasarkan **Peraturan Pemerintah Nomor 5 Tahun 2024**.

---

## Fitur Utama

- **Import Data Pegawai dari Excel (`.xlsx` / `.xls`)**:
  - Mapping header kolom secara fleksibel (*case-insensitive*), mendukung format gabungan kolom seperti `NIP / NRP` dan `Pangkat / Golongan` (misalnya `Jaksa Madya / (IV/a)`).
  - Validasi per-baris tanpa membatalkan baris yang valid, dilengkapi ringkasan hasil import (*Data Baru*, *Diperbarui*, *Gagal*, dan detail baris bermasalah).
  - Transaksi **Upsert** (`ON CONFLICT(nip) DO UPDATE`) agar import ulang tidak menyebabkan data ganda.
- **Perhitungan Otomatis Masa Kerja & Jadwal KGB**:
  - Ekstraksi otomatis tahun dan bulan pengangkatan (TMT) dari 6 digit tengah pada **NIP PNS 18 digit**.
  - Perhitungan penyesuaian **MKG Awal (`mkg_awal`)** otomatis berdasarkan kolom Excel atau awalan NRP dan perpindahan golongan (penyesuaian ijazah).
  - Pencocokan gaji pokok dan proyeksi jadwal KGB berikutnya terhadap tabel referensi gaji (`tabel_gaji`, 545 baris untuk Golongan `I/A` s.d. `IV/E`), termasuk deteksi status **"Gaji Berkala Sudah Mentok"**.
- **Pemantauan & Pengaturan Waktu Generate (H-3 Bulan)**:
  - Indikator warna urgensi pada kolom *KGB Berikutnya*: **Merah** ($\le 3$ bulan), **Kuning** ($\le 6$ bulan), dan **Hijau** ($> 6$ bulan).
  - Tombol **Generate** per pegawai otomatis nonaktif hingga memasuki periode **3 bulan sebelum bulan KGB berlaku (H-3 bulan)**.
  - Pengurutan (*sorting*) berdasarkan jadwal KGB terdekat, terjauh, atau nama pegawai.
- **Generate Dokumen Word (`.docx`) Satuan & Massal**:
  - Mendukung seleksi satu per satu, *Select All*, atau klik-dan-seret (*drag-select*) pada baris tabel untuk **Generate Selected**.
  - Modal pemilihan tanggal surat (mengisi tanggal surat dan kode `MM/YYYY` pada nomor surat).
  - Folder penyimpanan dokumen dapat diubah dan tersimpan persisten di `config.json`.
- **Reset Data Pegawai**: Menghapus seluruh data pada tabel `pegawai` dan mereset auto-increment tanpa menghapus tabel referensi gaji `tabel_gaji`.

---

## Tech Stack

| Lapisan | Teknologi |
| --- | --- |
| Desktop Runtime | Electron `^44.1.1` (`electron-builder` NSIS Windows) |
| Frontend UI | React `^19.2.8`, TypeScript `~6.0.2`, Tailwind CSS `^4.3.3`, Vite `^8.2.2` |
| Database Lokal | SQLite via `better-sqlite3` `^13.0.3` (mode `WAL`) |
| Parsing Excel | `xlsx` (SheetJS) `^0.18.5` |
| Generator Dokumen | `docxtemplater` `^3.69.3` & `pizzip` `^3.2.0` |

---

## Struktur Proyek

```text
my-electron-app/
├── build/                          # Resource ikon untuk electron-builder (icon.ico, icon.png)
├── electron/
│   ├── main.cts                    # Main process: BrowserWindow, koneksi SQLite, IPC, generate .docx
│   ├── preload.cts                 # Jembatan aman contextBridge (window.electronAPI)
│   └── db.cts                      # Query transaksi upsert, kalkulasi KGB (getPegawaiKGB), resetPegawai
├── public/                         # Aset statis (icon.ico, app-icon.png, LOGO-BIN.png, logo.png)
├── src/
│   ├── assets/database/SQLite.db   # Database SQLite bawaan (pegawai & tabel_gaji)
│   ├── components/
│   │   ├── Header.tsx              # Header aplikasi & logo Kejaksaan/Pembinaan
│   │   ├── Footer.tsx              # Footer hak cipta Kejaksaan Negeri OKU
│   │   ├── ImportButton.tsx        # Tombol pilih & proses file Excel
│   │   ├── ImportResultCard.tsx    # Kartu ringkasan hasil import & detail error
│   │   ├── Table.tsx               # Tabel pegawai, sorting, drag-select, modal tanggal surat
│   │   └── GeneratedButton.tsx     # Tombol Generate dengan kunci otomatis H-3 bulan
│   ├── types/
│   │   ├── pegawai.ts              # Definisi tipe PegawaiRow, Employee, PegawaiKGB, ImportResult
│   │   └── electron.d.ts           # Deklarasi tipe global window.electronAPI
│   ├── utils/
│   │   ├── excelParser.ts          # Parser Excel (.xlsx/.xls) & ekstraksi NIP/NRP/Golongan
│   │   ├── nipParser.ts            # Ekstraksi tahun & bulan pengangkatan dari NIP 18 digit
│   │   └── employeeTransformer.ts  # Validasi baris & hitung total masa kerja + mkg_awal
│   ├── App.tsx                     # Root komponen state & aksi utama UI
│   ├── Layout.tsx                  # Layout utama (Header + Main + Footer)
│   └── main.tsx                    # Entry point React
├── templates/
│   └── kgb-template.docx           # Template resmi surat KGB Kejaksaan Negeri OKU
├── index.html                      # Entry HTML aplikasi renderer
├── package.json                    # Script npm & konfigurasi electron-builder
├── tsconfig.electron.json          # Konfigurasi TypeScript untuk folder electron/
└── vite.config.ts                  # Konfigurasi Vite (base: './' untuk Electron)
```

---

## Arsitektur & Alur Data

Aplikasi menerapkan isolasi keamanan Electron standar (`contextIsolation: true`, `nodeIntegration: false`):

1. **Renderer Process (`src/`)**: Menangani UI React dan parsing file Excel di memori browser menggunakan SheetJS (`excelParser.ts` → `employeeTransformer.ts`).
2. **Preload Script (`electron/preload.cts`)**: Mengekspos objek `window.electronAPI` yang berisi 6 saluran IPC:
   - `importPegawai(data)` → `db:importPegawai`
   - `getPegawaiKGB()` → `db:getPegawaiKGB`
   - `resetPegawai()` → `db:resetPegawai`
   - `generateDokumenKGB(id, tanggalSurat?)` → `doc:generateKGB`
   - `selectOutputFolder()` → `doc:selectOutputFolder`
   - `getOutputFolder()` → `doc:getOutputFolder`
3. **Main Process (`electron/main.cts` & `electron/db.cts`)**:
   - Pada mode *development*, mengakses database langsung di `src/assets/database/SQLite.db` dan template di `templates/kgb-template.docx`.
   - Pada mode *production* (hasil build `.exe`), database disalin pertama kali dari `process.resourcesPath/database/SQLite.db` ke `app.getPath('userData')/database/SQLite.db` agar dapat dibaca dan ditulis tanpa kendala izin folder instalasi.
   - Preferensi folder penyimpanan dokumen disimpan di `app.getPath('userData')/config.json` (default: `Documents/Dokumen KGB`).

---

## Skema Database SQLite

### 1. Tabel `pegawai`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | `INTEGER PRIMARY KEY AUTOINCREMENT` | ID internal pegawai |
| `nip` | `TEXT NOT NULL UNIQUE` | NIP PNS 18 digit (kunci unik upsert) |
| `nama` | `TEXT NOT NULL` | Nama lengkap pegawai |
| `golongan` | `TEXT NOT NULL` | Golongan ruang Romawi (`I`, `II`, `III`, `IV`) |
| `subgolongan` | `TEXT NOT NULL` | Subgolongan (`a`–`e`) |
| `tahun_pengangkatan` | `INTEGER` | Tahun TMT pengangkatan (dari NIP digit 9–12) |
| `bulan_pengangkatan` | `INTEGER` | Bulan TMT pengangkatan (dari NIP digit 13–14) |
| `total_masa_kerja` | `INTEGER` | `tahunSekarang - tahun_pengangkatan` |
| `mkg_awal` | `INTEGER NOT NULL DEFAULT 0` | Kredit/penyesuaian MKG awal |
| `pangkat_golongan` | `TEXT` | Teks pangkat/golongan lengkap dari Excel |
| `satuan_kerja` | `TEXT` | Nama satuan kerja |
| `status_pegawai` | `TEXT` | Status kepegawaian |

### 2. Tabel `tabel_gaji`
Tabel referensi gaji pokok PNS berdasarkan **PP Nomor 5 Tahun 2024** (`545` baris), dengan kolom `id`, `mkg`, `golongan`, `subgolongan`, `gaji_pokok`, serta constraint `UNIQUE (mkg, golongan, subgolongan)`. Baris jeda antar periode KGB memiliki `gaji_pokok = 0` sehingga query selalu memfilter `gaji_pokok > 0`.

---

## Logika Bisnis Utama

### 1. Ekstraksi NIP 18 Digit (`src/utils/nipParser.ts`)
Format NIP PNS: `[8 digit tanggal lahir][6 digit TMT: YYYYMM][4 digit nomor urut]`.
Fungsi `parseNipDate()` mengambil indeks 8–13 (`YYYYMM`) untuk memperoleh `tahun_pengangkatan` dan `bulan_pengangkatan`.

### 2. Penyesuaian MKG Awal (`src/utils/employeeTransformer.ts`)
Jika kolom `MKG Awal` / `Penyesuaian MKG` tidak diisi di Excel, `hitungMkgAwalOtomatis()` membaca awalan NRP (`6` = `3a`, `5` = `2c`, `4` = `2a`):
- Formasi awal subgolongan `b`, `c`, atau `d` mendapat kredit awal `+3` tahun.
- Perpindahan golongan (penyesuaian ijazah): Golongan `I` → `>= II` dikurangi `6` tahun; Golongan `<= II` → `>= III` dikurangi `5` tahun; Golongan `III` → `IV` tidak ada pengurangan.

### 3. Perhitungan Jadwal KGB (`electron/db.cts`)
`effective_mkg = COALESCE(mkg_awal, 0) + total_masa_kerja`
Query `getPegawaiKGB()` mencari di `tabel_gaji` dengan 3 prioritas:
1. `tg_curr`: `mkg = effective_mkg` dan `gaji_pokok > 0` → KGB jatuh di tahun berjalan (`currentYear`).
2. `tg_next`: `MIN(mkg)` valid di atas `effective_mkg` → `tahun_kgb_berikutnya = currentYear + (tg_next.mkg - effective_mkg)`.
3. `tg_max`: jika melebihi batas MKG tertinggi → menampilkan gaji maksimum dan `tahun_kgb_berikutnya = NULL` (*Gaji Berkala Sudah Mentok*).

### 4. Template Dokumen Word (`templates/kgb-template.docx`)
Placeholder yang diisi oleh `Docxtemplater`:
`{bln_thn}`, `{tanggal_surat}`, `{nama}`, `{pangkat_golongan}`, `{nip}`, `{satuan_kerja}`, `{gaji_lama}`, `{masa_kerja_lama}`, `{gaji_baru}`, `{masa_kerja_baru}`, `{dalam_golongan}`, `{tanggal_pengangkatan}`, `{tahun_kgb_berikutnya}`.

Output disimpan dengan format nama: `KGB_<tahun>_<nama_tersanitasi>.docx`.

---

## Panduan Pengembangan & Build

### Prasyarat
- Node.js (disarankan v20+ / v22+) & npm
- Windows (untuk build installer NSIS `.exe` dan modul native `better-sqlite3`)

### Instalasi Dependensi
```bash
npm install
```

### Menjalankan Mode Development
Menjalankan Vite dev server + kompilasi TypeScript Electron + membuka jendela Electron:
```bash
npm run electron:dev
```

### Linting & Build
```bash
# Cek linter
npm run lint

# Build frontend (dist/) dan electron main/preload (dist-electron/)
npm run build
npm run build:electron

# Build installer Windows (.exe) ke folder dist-final/
npm run build:exe
```

### Ikon Aplikasi
- Ikon aplikasi menggunakan lambang resmi Kejaksaan RI (`public/logo.png`) yang dikemas dalam:
  - `public/icon.ico` & `build/icon.ico` (multi-resolusi: 16, 24, 32, 48, 64, 128, 256 px)
  - `public/app-icon.png` & `build/icon.png` (512×512 px)
- `electron/main.cts` memuat ikon dari `public/` pada mode development dan dari `dist/` pada mode production, sedangkan `electron-builder` menggunakan `build/icon.ico` untuk ikon `.exe` dan shortcut Windows.
