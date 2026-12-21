# REKAPAY

**Rekapitulasi Penggajian & TPP BKPSDM Kota Pekalongan**

REKAPAY adalah aplikasi web untuk menampilkan, merekap, dan mencetak rincian gaji serta Tambahan Penghasilan Pegawai (TPP) langsung dari Google Spreadsheet. Pegawai dapat melihat penghasilannya sendiri, sedangkan admin dapat memantau seluruh pegawai.

Aplikasi berjalan di atas **Google Apps Script** (backend) dan **Google Sheets** (sumber data), dengan antarmuka satu file `index.html`.

---

## Fitur

### Untuk semua pengguna
- **Login NIP dan kata sandi**, dengan sesi berbasis token yang berlaku 12 jam.
- **Tiga tampilan data**: Kartu, Tabel, dan Rekap tahunan (matriks Januari sampai Desember).
- **Filter dan urutan**: per periode, urut periode terbaru/terlama, total terbesar/terkecil, dan nama.
- **Slip penghasilan** dengan tiga mode: Hanya Gaji, Gaji + TPP, dan Hanya TPP.
- **Cetak PDF** slip berukuran A4 lengkap dengan kop surat, terbilang, dan kolom tanda tangan Kepala BKPSDM.
- **Rekap tahunan dan PPh 21**: penerimaan kotor, total potongan, PPh 21, dan penghasilan bersih per bulan, dengan opsi cetak dan ekspor CSV.
- **Bandingkan periode**: selisih tiap komponen gaji/TPP antara dua periode beserta narasi perbedaan yang bisa disalin.
- **"Kenapa berubah?"**: penjelasan otomatis penyebab naik atau turunnya penghasilan.
- **Grafik tren** penghasilan pribadi (gaji dan TPP), dengan ketuk batang untuk menyaring periode.
- **Ekspor CSV** untuk tabel dan rekap.
- **Mode terang/gelap** dan **sembunyikan nominal** (nominal diburamkan), pilihan tersimpan di browser.
- **Ganti kata sandi** mandiri.

### Khusus admin
- Kartu statistik: total gaji, total TPP, dan total belanja pegawai.
- Dashboard analitik: tren gaji dan TPP, komposisi alokasi anggaran, dan proyeksi pensiun pegawai 5 tahun ke depan (berdasarkan tanggal lahir, usia pensiun 58 tahun).
- Pencarian pegawai berdasarkan nama atau NIP.
- **Periksa data**: mendeteksi TPP hilang, pegawai tidak ada di periode, nominal nol, perubahan besar (ambang 5/10/20 persen), perubahan golongan, dan pegawai baru.
- Bandingkan periode untuk **semua pegawai** sekaligus.
- Tombol **Segarkan data** untuk melewati cache server.

---

## Teknologi

| Bagian | Teknologi |
|---|---|
| Backend | Google Apps Script (Web App) |
| Sumber data | Google Sheets (sheet `Gaji` dan `TPP`) |
| Frontend | HTML, JavaScript murni, Tailwind CSS (CDN) |
| Grafik | Chart.js 4.4.1 |
| Font | Plus Jakarta Sans |

---

## Struktur Data Spreadsheet

Aplikasi membaca dua sheet. Nama sheet harus persis **`Gaji`** dan **`TPP`**, dengan baris judul di atas dan data di bawahnya. NIP berada di **kolom B** pada kedua sheet.

### Sheet `Gaji` (kolom yang dipakai)
`Periode`, `NIP Pegawai`, `Nama Pegawai`, `golongan`, `Masa Kerja Golongan`, `Status Pernikahan`, `Jumlah Anak`, `Tanggal Lahir Pegawai`, `Nama Bank`, `Nomor Rekening Bank Pegawai`, `Gaji Pokok`, `Tunjangan Keluarga`, `Tunjangan Jabatan`, `Tunjangan Fungsional`, `Tunjangan Fungsional Umum`, `Tunjangan Beras`, `Tunjangan PPh`, `Pembulatan Gaji`, `Jumlah Gaji dan Tunjangan`, `Potongan PPh 21`, `Iuran Pensiun (IWP 4,75%)`, `Potongan IWP (1%)`, `Iuran Jaminan Kesehatan`, `Iuran Jaminan Kecelakaan Kerja`, `Iuran Jaminan Kematian`, `Iuran Simpanan Tapera`, `Zakat`, `Bulog`, `Jumlah Potongan`, `Jumlah Ditransfer`

### Sheet `TPP` (kolom yang dipakai)
`Periode TPP`, `NIP Pegawai`, `Nama Pegawai`, `Nama Jabatan`, `Golongan`, `TPP Beban Kerja`, `TPP Tempat Bertugas`, `TPP Kondisi kerja`, `TPP Kelangkaan Profesi`, `TPP Prestasi Kerja`, `Jumlah TPP`, `Potongan PPh 21`, `Iuran Jaminan Kesehatan`, `Iuran Pensiun`, `Tunjangan Jaminan Hari Tua`, `Potongan IWP`, `Zakat`, `Bulog`, `Jumlah Potongan`, `Jumlah Ditransfer`

**Catatan format periode:** isi kolom periode harus memuat nama bulan atau awalan angka bulan (misalnya `01. Januari 2026` atau `Januari 2026`) dan tahun 4 digit, agar dapat diurutkan dan dimasukkan ke rekap tahunan.

**Kepala BKPSDM** pada tanda tangan slip diambil otomatis dari baris sheet `TPP` yang kolom `Nama Jabatan`-nya bernilai "Kepala".

---

## Fungsi Backend (Apps Script)

Frontend memanggil fungsi berikut lewat `google.script.run`. Seluruhnya harus tersedia di `Code.gs`:

| Fungsi | Kegunaan |
|---|---|
| `verifikasiLogin(nip, password)` | Memverifikasi login. Mengembalikan `{status, nama, nip, role, token, message}` |
| `getGajiPegawai(token)` | Data gaji dan TPP milik pegawai yang login |
| `getAllGaji(token, paksa)` | Seluruh data gaji dan TPP (khusus admin). `paksa = true` melewati cache |
| `ubahSandi(token, sandiLama, sandiBaru)` | Mengganti kata sandi |
| `catatAkses(token, aksi, detail)` | Mencatat aksi (buka slip, cetak, ekspor) |
| `logoutServer(token)` | Mengakhiri sesi di server |

Respons data memakai bentuk `{status: 'success', gaji: [...], tpp: [...], waktu}`. Status lain yang dikenali frontend: `expired` (sesi habis) dan `forbidden` (tidak berhak). Data admin disimpan sementara (cache) sampai 10 menit.

> File `Code.gs` tidak termasuk dalam repositori ini. Dokumen ini hanya mendefinisikan kontrak antara frontend dan backend.

---

## Cara Pemasangan

1. **Siapkan spreadsheet** dengan sheet `Gaji` dan `TPP` sesuai struktur di atas.
2. **Buat proyek Apps Script** dari spreadsheet tersebut (Extensions, lalu Apps Script).
3. **Tambahkan `Code.gs`** yang berisi fungsi-fungsi backend di atas, termasuk `doGet()` yang menyajikan `index.html` lewat `HtmlService`.
4. **Tambahkan `index.html`** ke proyek Apps Script (File, lalu HTML).
5. **Deploy** sebagai Web App (Deploy, lalu New deployment, lalu Web app), kemudian atur akses sesuai kebutuhan.
6. **Bagikan tautan** web app kepada pegawai.

### Kop surat slip
Kop surat dimuat dari gambar Google Drive melalui konstanta `KOP_SURAT_URL` di `index.html`. Ganti ID berkas pada tautan tersebut bila kop surat diperbarui, dan pastikan berkas dapat diakses oleh pengguna. Bila gambar gagal dimuat, slip otomatis memakai kop teks cadangan.

### Tampilan layar penuh tanpa banner Google
Bila aplikasi dibuka dalam iframe dari halaman lain, banner "Aplikasi ini dibuat oleh pengguna Google Apps Script" dapat disembunyikan dengan menggeser iframe ke atas. Fungsi JavaScript di dalam aplikasi tidak terpengaruh.

---

## Keamanan dan Privasi

- Data pegawai bersifat sensitif. Batasi akses spreadsheet hanya untuk pengelola.
- Nomor rekening pada slip disamarkan (4 digit terakhir diganti `****`).
- Token sesi disimpan di `localStorage` dan kedaluwarsa setelah 12 jam atau saat keluar.
- Seluruh pembatasan hak akses (pegawai hanya melihat datanya sendiri) **harus ditegakkan di backend**, bukan hanya di tampilan.
- Hindari menyimpan kata sandi sebagai teks polos di spreadsheet; gunakan hash.
- Rekap PPh 21 di aplikasi dihitung dari data slip dan **bukan bukti potong resmi**. Untuk keperluan SPT gunakan bukti potong dari bendahara.

---

## Catatan Penggunaan

- Setelah mengubah isi spreadsheet, admin perlu menekan **Segarkan data** agar tampilan sesuai.
- Jika slip tidak bisa dicetak, izinkan **pop-up** untuk situs ini di browser.
- Bila muncul pesan data kosong, periksa nama sheet (`Gaji`, `TPP`) dan kolom NIP pada kolom B.
- Bila grafik tidak tampil, periksa koneksi internet karena Chart.js dan Tailwind dimuat dari CDN.

---

## Lisensi

Aplikasi internal BKPSDM Kota Pekalongan.
