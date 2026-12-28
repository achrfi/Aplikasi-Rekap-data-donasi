<a name="atas"></a>
<div align="center">
  <h1>Rekap Data Donasi</h1>
  <p><strong>Aplikasi terminal untuk mencatat donatur, memeriksa status donasi, dan membandingkan nominal.</strong></p>

  <p>
    <a href="https://go.dev/"><img src="https://img.shields.io/badge/Go-007D9C?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go" /></a>
    <a href="#mulai-cepat"><img src="https://img.shields.io/badge/Windows-CLI-2563A8?style=for-the-badge" alt="Windows CLI" /></a>
    <a href="#implementasi-alpro"><img src="https://img.shields.io/badge/Array-1.000%20donatur-087F68?style=for-the-badge" alt="Kapasitas array: 1.000 donatur" /></a>
    <a href="main.go"><img src="https://img.shields.io/badge/Kode-main.go-25364A?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Lihat kode main.go" /></a>
  </p>

  <p><strong>Tugas Besar Algoritma dan Pemrograman · Telkom University</strong></p>

  <p>
    <a href="#tentang-aplikasi">Tentang</a> ·
    <a href="#mulai-cepat">Mulai cepat</a> ·
    <a href="#panduan-menu">Menu</a> ·
    <a href="#alur-program">Alur</a> ·
    <a href="#implementasi-alpro">Algoritma</a> ·
    <a href="#pengujian-manual">Pengujian</a>
  </p>

  <img src="docs/rekap-donasi.svg" width="100%" alt="Daftar donatur: Anto, Budi, dan Jaki sudah berdonasi. Dimas belum berdonasi." />
  <p><sub>Menu 2 · Lihat Donatur · <a href="main.go#L33-L38">Data awal</a></sub></p>
</div>

## Tentang aplikasi

**Rekap Data Donasi** menyajikan daftar donatur beserta status, nominal, dan tujuan donasi. Setiap catatan juga memuat ID, nama, dan kota asal donatur.

Pengguna dapat mengurutkan daftar berdasarkan nominal atau ID, mencari donatur tanpa mengubah urutan daftar, serta melihat selisih antara donasi terbesar dan terkecil.

> [!IMPORTANT]
> **Perubahan data hanya tersimpan selama sesi berlangsung.** Saat aplikasi dibuka kembali, program memuat empat catatan awal.

## Mulai cepat

Siapkan [Go](https://go.dev/doc/install) dan [Git](https://git-scm.com/downloads). Buka terminal, lalu jalankan:

```bash
git clone https://github.com/achrfi/Aplikasi-Rekap-data-donasi.git
cd Aplikasi-Rekap-data-donasi
go run main.go
```

Aplikasi menggunakan pustaka standar Go. Kamu bisa langsung memilih menu tanpa menyiapkan database atau memasang paket tambahan.

<details>
<summary><strong>Alternatif untuk Windows 64-bit: jalankan berkas yang tersedia</strong></summary>

Buka PowerShell di folder proyek yang berisi `main.exe`, lalu jalankan:

```powershell
.\main.exe
```

Setelah mengubah `main.go`, jalankan versi terbaru dengan `go run main.go`.

</details>

> [!TIP]
> Perlebar terminal hingga sekitar 162 kolom agar tabel tampil utuh. Fungsi pembersih layar memakai `cmd /c cls` di Windows. Pada sistem lain, tampilan menu sebelumnya bisa tetap terlihat.

### Pencarian berdasarkan ID

1. Pilih `7` dan tekan **Enter** untuk mencari donatur berdasarkan ID.
2. Masukkan `789`. Hasilnya adalah **Dimas** dari Jakarta, dengan nominal **Rp10.000** untuk **Panti Asuhan** dan status **Belum Donasi**.
3. Tekan **Enter** untuk kembali, lalu pilih `2` untuk membandingkannya dengan donatur lain.

## Panduan menu

| Pilihan | Menu | Cara menggunakan |
| :---: | :--- | :--- |
| `1` | Tambah donatur | Masukkan ID baru, nama, kota, nominal, status, dan tujuan donasi. |
| `2` | Lihat donatur | Tampilkan seluruh catatan, jumlah donatur per status, total nominal, dan rata-rata. |
| `3` | Edit donatur | Cari ID, lalu ubah satu kolom atau semua kolom selain ID. Pilih `7` untuk kembali. |
| `4` | Hapus donatur | Periksa data berdasarkan ID. Ketik `y` untuk menghapus atau `n` untuk membatalkan. |
| `5` | Urut data | Pilih nominal (`1`/`2`) atau ID (`3`/`4`), masing-masing dari kecil ke besar atau sebaliknya. Pilih `5` untuk kembali. |
| `6` | Cari berdasarkan jumlah | Masukkan nominal untuk menampilkan semua donatur dengan jumlah yang sama. |
| `7` | Cari berdasarkan ID | Masukkan ID untuk melihat satu catatan donatur. |
| `8` | Donasi ekstrem | Pilih terbesar (`1`), terkecil (`2`), atau keduanya beserta selisih (`3`). Pilih `4` untuk kembali. |
| `9` | Keluar | Akhiri sesi dan tutup program. |

<details>
<summary><strong>Format input donatur baru</strong></summary>

Pilih `1`, lalu masukkan setiap nilai saat pertanyaannya muncul. Tulis nominal tanpa `Rp` atau pemisah ribuan. Untuk status, gunakan `true` jika sudah berdonasi dan `false` jika belum.

```text
Masukkan ID Donatur: 321
Masukkan Nama Donatur: Naya Putri
Masukkan Kota Asal: Banda Aceh
Masukkan Jumlah Donasi: 25000
Masukkan Status Donasi (true/false): true
Masukkan Tujuan Donasi: Panti Asuhan
```

Kembali ke menu utama dan pilih `6`, lalu masukkan `25000` untuk menemukan catatan baru.

</details>

### Cara membaca rekap

Pada data awal, jumlah yang ditampilkan sebagai **Total Dana Terkumpul** adalah **Rp50.000**. Fungsi [`infoDonasi`](main.go#L1057-L1084) menjumlahkan seluruh nominal, termasuk Rp10.000 milik Dimas yang masih berstatus *Belum Donasi*.

| Perhitungan dari data awal | Hasil |
| :--- | ---: |
| Nominal dengan status *Sudah Donasi* | **Rp40.000** |
| Nominal dengan status *Belum Donasi* | Rp10.000 |
| Rata-rata yang ditampilkan program (Rp50.000 ÷ 4) | Rp12.500 |

## Alur program

```mermaid
flowchart TD
    A["Muat data awal"] --> B{"Menu utama"}
    B -->|1, 3, 4| C["Tambah, edit, atau hapus"]
    B -->|2, 8| D["Lihat rekap atau nilai ekstrem"]
    B -->|5| E["Urutkan daftar"]
    B -->|6, 7| F["Cari nominal atau ID"]
    B -->|9| G["Akhiri sesi"]
    C --> H["Tekan Enter"]
    D --> H
    E --> H
    F --> H
    H --> B
```

## Implementasi ALPRO

Setiap elemen [array `dataDonatur`](main.go#L11-L23) berisi satu `struct donatur`. Array memiliki kapasitas **1.000 elemen**. Variabel `jumlahDonatur` mencatat banyaknya elemen aktif. Saat satu catatan dihapus, program menggeser elemen berikutnya ke kiri dan mengurangi penghitung tersebut.

| Operasi | Algoritma | Waktu terburuk |
| :--- | :--- | :---: |
| [Cari semua nominal yang cocok](main.go#L546-L596) | Sequential search | O(n) |
| [Urutkan nominal naik atau turun](main.go#L468-L500) | Insertion sort | O(n²) |
| [Urutkan ID naik atau turun](main.go#L502-L544) | Selection sort | O(n²) |
| [Cari ID pada data terurut](main.go#L689-L706) | Binary search | O(log n) |
| [Cari nominal terbesar dan terkecil](main.go#L1032-L1054) | Pemindaian linear | O(n) |

**Mengapa urutan daftar tetap sama setelah mencari ID?** [Menu 7](main.go#L631-L641) menyalin data aktif ke `tempData`, mengurutkan salinan berdasarkan ID, lalu menjalankan *binary search*. Pencariannya sendiri membutuhkan waktu O(log n), sedangkan keseluruhan proses membutuhkan O(n²) karena pengurutan dilakukan setiap kali. [Menu 5](main.go#L408-L450) mengubah urutan array utama secara langsung melalui pointer.

## Pengujian manual

Mulai sesi baru dan jalankan pemeriksaan berikut secara berurutan. Masukkan satu nilai setiap kali program meminta input.

| Pemeriksaan | Langkah | Hasil yang diharapkan |
| :--- | :--- | :--- |
| Periksa data awal | Pilih `2` | 4 donatur: 3 sudah berdonasi dan 1 belum. |
| Bandingkan nominal | Pilih `8` → `3` | Jaki Rp20.000, Anto Rp5.000, selisih Rp15.000. |
| Urutkan dari nominal terkecil | Pilih `5` → `1` | Anto, Dimas, Budi, Jaki. |
| Periksa urutan setelah pencarian | Cari ID `456` di menu `7`, lalu pilih `2` | Pencarian menemukan Budi. Daftar tetap diawali Anto dan Dimas. |
| Batalkan penghapusan | Pilih `4` → `123` → `n`, lalu pilih `2` | Anto tetap tercatat dan jumlah donatur tetap 4. |

---

<div align="center">
  <p>Dikembangkan oleh <strong>Achmad Rafi Dwiyandar</strong> dan <strong>Sarah Nur Aqilah Tanjung</strong></p>
  <sub>Algoritma dan Pemrograman · Telkom University</sub>
  <p><a href="#atas">Kembali ke atas ↑</a></p>
</div>
