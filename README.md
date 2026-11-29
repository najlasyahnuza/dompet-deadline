# Dompet Deadline

Aplikasi desktop berbasis **Java Swing** dan **SQLite** untuk membantu mahasiswa mengelola keuangan harian (pemasukan dan pengeluaran) sekaligus memantau daftar tugas kuliah beserta tenggat waktu dan akumulasi biaya pengeluaran yang terkait dengan setiap tugas dalam satu layar terpadu.

Proyek ini dikembangkan untuk memenuhi **Tugas Besar Praktikum Pemrograman Berorientasi Objek (PBO)**.

---

## Latar Belakang & Masalah yang Diselesaikan

Mahasiswa sering menghadapi dua kendala sekaligus menjelang akhir bulan: keterbatasan anggaran dan menumpuknya tenggat tugas kuliah. Pencatatan keuangan dan daftar tugas yang terpisah membuat biaya tersembunyi dari setiap tugas (seperti biaya cetak/print laporan, fotokopi, jilid, maupun pembelian alat praktikum) sulit dilacak. 

**Dompet Deadline** menghubungkan setiap transaksi pengeluaran secara langsung ke tugas terkait sehingga pengguna dapat memantau sisa saldo bersih, tiga tenggat paling mendesak, serta total biaya tiap tugas secara *real-time*.

---

## Identitas Pengembang

| Keterangan | Informasi |
| :--- | :--- |
| **Nama** | Najla Putri Syahnuza |
| **NPM** | 250810701100115 |
| **Program Studi** | Informatika |
| **Fakultas** | Fakultas Matematika dan Ilmu Pengetahuan Alam (FMIPA) |
| **Universitas** | Universitas Syiah Kuala (USK) |
| **Mata Kuliah** | Praktikum Pemrograman Berorientasi Objek (PBO) |
| **GitHub** | [najlasyahnuza](https://github.com/najlasyahnuza) |

---

## Tampilan Aplikasi

![Dashboard Dompet Deadline](docs/screenshots/dashboard.png)

---

## Fitur Utama

### Fitur Wajib
| Fitur | Deskripsi |
| :--- | :--- |
| **Dashboard Satu Layar** | Menampilkan kartu ringkasan Sisa Uang (Saldo Bersih), total pemasukan & pengeluaran, total biaya tugas yang masih aktif, serta daftar 3 tenggat terdekat yang belum selesai. |
| **Manajemen Transaksi & Kategori (CRUD)** | Mencatat transaksi pemasukan dan pengeluaran yang dapat dihubungkan ke tugas tertentu, menambah kategori baru (`PEMASUKAN` / `PENGELUARAN`), serta mengurutkan (*sorting*) data melalui header kolom tabel. |
| **Manajemen Tugas & Tenggat Kuliah (CRUD)** | Mengelola daftar tugas berdasarkan mata kuliah, waktu tenggat, prioritas (`TINGGI`, `SEDANG`, `RENDAH`), status penyelesaian, penyorotan merah otomatis untuk tugas terlambat, serta kalkulasi akumulasi biaya per tugas. |
| **Grafik Pengeluaran Java2D** | Grafik batang kustom yang digambar langsung menggunakan `Graphics2D` (`paintComponent`) lengkap dengan filter pemilihan bulan untuk membandingkan pengeluaran per kategori. |
| **Pengingat Tenggat Otomatis** | Pemeriksaan berkala menggunakan `javax.swing.Timer` yang memicu notifikasi desktop melalui `SystemTray` (atau dialog cadangan jika `SystemTray` tidak didukung) untuk tugas belum selesai dengan tenggat ≤ 24 jam tanpa notifikasi berulang. |
| **Ekspor Laporan CSV** | Mengekspor seluruh riwayat transaksi beserta keterkaitan tugasnya ke format `.csv` melalui dialog `JFileChooser`. |
| **Penyimpanan Permanen SQLite** | Seluruh data tersimpan secara lokal di direktori pengguna (`~/.dompet-deadline/dompet_deadline.db`) menggunakan JDBC dan `PreparedStatement`. |

### Fitur Bonus
- **Build & Manajemen Dependensi dengan Apache Maven:** Konfigurasi `pom.xml` menggunakan `maven-shade-plugin` untuk menghasilkan berkas *executable* `.jar` mandiri (`dompet-deadline-1.0.0.jar`).
- **Pencarian & Filter Real-Time (*Live Search*):** Kolom pencarian langsung pada tabel Catatan Keuangan maupun Daftar Tugas untuk menyaring data secara instan berdasarkan kategori, catatan, judul tugas, mata kuliah, maupun status.

---

## Teknologi yang Digunakan

- **Java JDK 21 (Kompatibel JDK 11+)** & **Java Swing / Java2D** — Antarmuka desktop terpadu dan grafik batang kustom.
- **SQLite** & **JDBC (`org.xerial:sqlite-jdbc`)** — Basis data relasional lokal untuk penyimpanan data permanen.
- **Apache Maven** & **Maven Shade Plugin** — Manajemen dependensi, pengujian otomatis, dan pengemasan *executable* JAR.
- **JUnit 5 (`junit-jupiter`)** — Pengujian unit (*unit testing*) untuk validasi logika bisnis.

---

## Prasyarat & Spesifikasi Lingkungan

- **Java Development Kit (JDK):** Versi 11 atau lebih baru (dikembangkan dan diuji pada JDK 21).
- **Apache Maven:** Versi 3.6.0 atau lebih baru (opsional jika langsung menjalankan berkas `.jar` dari halaman Releases).
- **Sistem Operasi:** Windows, macOS, atau Linux dengan lingkungan desktop grafis (GUI).
- **Koneksi Internet (Hanya saat Build Pertama):** Diperlukan sekali oleh Maven untuk mengunduh dependensi pustaka. Setelah terunduh, aplikasi berjalan sepenuhnya secara *offline*.

---

## Cara Instalasi dan Menjalankan

### Opsi 1: Menjalankan Langsung dari GitHub Releases (Direkomendasikan)
1. Buka halaman [Releases](https://github.com/najlasyahnuza/dompet-deadline/releases) pada repositori ini.
2. Unduh berkas **`dompet-deadline-1.0.0.jar`** pada bagian **Assets**.
3. Jalankan berkas melalui terminal / Command Prompt / PowerShell:
   ```bash
   java -jar dompet-deadline-1.0.0.jar
   ```

### Opsi 2: Membangun dari Kode Sumber (Build via Maven)
1. *Clone* repositori ini ke komputer lokal:
   ```bash
   git clone [https://github.com/najlasyahnuza/dompet-deadline.git](https://github.com/najlasyahnuza/dompet-deadline.git)
   cd dompet-deadline
   ```
2. Jalankan pengujian unit dan pengemasan `.jar`:
   ```bash
   mvn clean test
   mvn clean package
   ```
3. Jalankan aplikasi hasil *build*:
   ```bash
   java -jar target/dompet-deadline-1.0.0.jar
   ```

---

## Cara Menggunakan Aplikasi

1. **Kelola Kategori:** Tambahkan kategori pemasukan atau pengeluaran sesuai kebutuhan (misalnya *Uang Saku*, *Cetak & Jilid*, *Kuota & Internet*).
2. **Tambah Tugas Kuliah:** Klik **+ Tugas**, isi judul tugas, nama mata kuliah, tanggal/jam tenggat, dan tingkat prioritas.
3. **Catat Pemasukan & Pengeluaran:** Klik **+ Transaksi**, pilih jenis transaksi, kategori, nominal dalam rupiah bulat, serta pilih **Terkait Tugas** apabila pengeluaran tersebut berkaitan dengan tugas tertentu.
4. **Pantau Dashboard & Grafik:** Cek sisa saldo bersih, total biaya tugas aktif, 3 tenggat terdekat, serta filter grafik pengeluaran berdasarkan bulan.
5. **Ekspor Laporan:** Klik **Ekspor CSV** pada panel Catatan Keuangan untuk menyimpan rekap transaksi ke komputer.

---

## Arsitektur & Struktur Proyek

Proyek ini menerapkan pola arsitektur berlapis (*Layered Architecture*) dengan pemisahan tanggung jawab yang jelas antara tampilan, logika bisnis, model data, dan akses basis data:

```text
dompet-deadline/
├── docs/
│   └── screenshots/
│       └── dashboard.png              # Tangkapan layar aplikasi
├── src/
│   ├── main/java/com/dompetdeadline/
│   │   ├── Main.java                  # Titik masuk (entry point) aplikasi
│   │   ├── model/                     # Entitas domain (Kategori, Tugas, Transaksi)
│   │   ├── repository/                # Koneksi SQLite & akses data (JDBC + PreparedStatement)
│   │   ├── service/                   # Logika bisnis, validasi input, & kalkulasi keuangan/tenggat
│   │   └── ui/                        # Antarmuka Java Swing & grafik batang Java2D
│   └── test/java/com/dompetdeadline/
│       └── service/ServiceTest.java   # Unit test JUnit 5 untuk lapisan service
├── .gitignore                         # Daftar file/folder yang diabaikan Git (target/, *.db, dll.)
├── LICENSE                            # Lisensi perangkat lunak (MIT License)
├── pom.xml                            # Konfigurasi build Apache Maven
└── README.md                          # Dokumentasi proyek
```

---

## Rancangan Database & Ketentuan Teknis

Berkas basis data SQLite dibuat secara otomatis pada direktori pengguna (`~/.dompet-deadline/dompet_deadline.db` di Linux/macOS atau `%USERPROFILE%\.dompet-deadline\dompet_deadline.db` di Windows) dan tidak disertakan ke dalam repositori Git.

Tabel utama pada basis data:
- **`kategori`** — Menyimpan daftar kategori transaksi (`id`, `nama`, `jenis`).
- **`tugas`** — Menyimpan daftar tugas kuliah (`id`, `judul`, `mata_kuliah`, `tenggat`, `prioritas`, `selesai`).
- **`transaksi`** — Menyimpan catatan keuangan (`id`, `tanggal`, `jumlah`, `kategori_id`, `tugas_id`, `catatan`) dengan relasi *foreign key* ke tabel `kategori` dan relasi opsional ke tabel `tugas`.

Penerapan standar teknis kode:
- Seluruh tata letak antarmuka menggunakan *Layout Manager* Swing (tanpa `setLayout(null)`).
- Nilai nominal uang disimpan menggunakan tipe bilangan bulat (`long`/`int`), bukan tipe *floating-point* (`double`).
- Seluruh kueri SQL terisolasi di paket `repository` dan menggunakan `PreparedStatement` untuk mencegah *SQL Injection*.

---

## Pengujian

Pengujian otomatis menggunakan **JUnit 5** dijalankan melalui perintah:

```bash
mvn clean test
```

Seluruh pengujian pada `ServiceTest` untuk kalkulasi saldo bersih, akumulasi biaya per tugas, validasi input, dan deteksi tugas mendesak telah berjalan dan lulus tanpa *error*.

---

## Lisensi

Proyek ini dilisensikan di bawah ketentuan [MIT License](LICENSE).