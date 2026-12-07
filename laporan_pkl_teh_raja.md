<div align="center">

# LAPORAN PRAKTIK KERJA LAPANGAN
# BERBASIS PROJECT

## RANCANG BANGUN SISTEM POINT OF SALE (POS) DAN MANAJEMEN INVENTORI BAHAN BAKU BERBASIS BILL OF MATERIALS (BOM) DENGAN ARSITEKTUR PROGRESSIVE WEB APP PADA KEDAI TEH RAJA

**di KEDAI ISTANA TEH RAJA**

<br/>

**[LOGO UNU CIREBON 6 × 6 CM]**

<br/>

*Disusun untuk memenuhi persyaratan mata kuliah Praktik Kerja Lapangan (MTI36)*

<br/>

**Disusun oleh:**
**M. YARZUQ WILDANI**
**NIM. 0402231058**

<br/>

**PROGRAM STUDI TEKNIK INFORMATIKA**
**FAKULTAS ILMU KOMPUTER**
**UNIVERSITAS NAHDLATUL ULAMA CIREBON**
**2027**

</div>

---

## LEMBAR PERSETUJUAN

| Komponen Identitas | Keterangan |
| :--- | :--- |
| **Judul Project PKL** | Rancang Bangun Sistem *Point of Sale* (POS) dan Manajemen Inventori Bahan Baku Berbasis *Bill of Materials* (BOM) dengan Arsitektur *Progressive Web App* pada Kedai Teh Raja |
| **Nama Mahasiswa** | M. Yarzuq Wildani |
| **NIM** | 0402231058 |
| **Program Studi** | Teknik Informatika (`MTI36`) |
| **Mitra PKL** | Kedai Istana Teh Raja (2XVC+5Q3, Siandong, Kec. Larangan, Kab. Brebes, Jawa Tengah 52262) |
| **Pembimbing Lapangan** | Lavia Rosulia, S.H. (Divisi Operasional · HP: 085328782341) |
| **Periode Pelaksanaan** | 9 November – 30 Desember 2026 (44 Hari Kerja / 147 Jam di Mitra + 36 Jam Bimbingan & Laporan = 183 Jam ≥ 135 Jam; Batas F-08/F-09: 31 Desember 2026) |

Laporan Praktik Kerja Lapangan Berbasis Project ini telah diperiksa dan disetujui untuk diajukan pada Seminar Hasil (Sidang PKL) Program Studi Teknik Informatika Fakultas Ilmu Komputer Universitas Nahdlatul Ulama Cirebon.

Cirebon, Januari 2027

| Pembimbing Lapangan (Mitra) | Dosen Pembimbing PKL |
| :---: | :---: |
| <br/><br/><br/>**( Lavia Rosulia, S.H. )**<br/>Divisi Operasional Kedai Istana Teh Raja | <br/><br/><br/>**( ___________________ )**<br/>NIDN/NUPTK: ___________ |

Mengetahui,
**Ketua Program Studi Teknik Informatika**

<br/><br/>
**( H. Sukarsa, S.T., M.Kom. )**
NIDN. 0418117605

---

## HALAMAN PENGESAHAN

Laporan Praktik Kerja Lapangan Berbasis Project berjudul **"Rancang Bangun Sistem Point of Sale (POS) dan Manajemen Inventori Bahan Baku Berbasis Bill of Materials (BOM) dengan Arsitektur Progressive Web App pada Kedai Teh Raja"** yang disusun oleh **M. Yarzuq Wildani** (`NIM. 0402231058`) Program Studi **Teknik Informatika (`MTI36`)** telah dipertahankan dalam Seminar Hasil (Sidang PKL) dan disahkan pada:

- **Tanggal Seminar:** 21 Januari 2027

| Pembimbing Lapangan | Dosen Pembimbing PKL | Dosen Penguji |
| :---: | :---: | :---: |
| <br/><br/><br/>**( Lavia Rosulia, S.H. )**<br/>Divisi Operasional Mitra | <br/><br/><br/>**( ______________ )**<br/>NIDN: ____________ | <br/><br/><br/>**( ______________ )**<br/>NIDN: ____________ |

| Mengetahui,<br/>**Dekan Fakultas Ilmu Komputer** | Menyetujui,<br/>**Ketua Program Studi Teknik Informatika** |
| :---: | :---: |
| <br/><br/><br/>**( Teguh Arlovin, S.Kom., M.Kom. )**<br/>NUPTK. 7839776677130182 | <br/><br/><br/>**( H. Sukarsa, S.T., M.Kom. )**<br/>NIDN. 0418117605 |

---

## PERNYATAAN ORISINALITAS

Saya yang bertanda tangan di bawah ini:
- **Nama:** M. Yarzuq Wildani
- **NIM:** 0402231058
- **Program studi:** Teknik Informatika (`MTI36`)

menyatakan dengan sebenar-benarnya bahwa:
1. Laporan PKL ini merupakan karya asli hasil pelaksanaan PKL Berbasis Project saya di **Kedai Istana Teh Raja** (periode 9 November – 30 Desember 2026) dan belum pernah diajukan untuk memperoleh gelar atau memenuhi persyaratan mata kuliah pada program studi atau perguruan tinggi lain.
2. Semua kutipan, data, gambar, kode program, atau informasi dari sumber lain telah saya cantumkan rujukannya secara jelas sesuai kaidah penulisan ilmiah **IEEE Style**, serta seluruh data operasional mitra dilindungi kerahasiaannya sesuai ketentuan perundang-undangan yang berlaku.
3. Dalam proses penulisan laporan dan/atau penyusunan kode pendukung, saya menggunakan alat bantu kecerdasan buatan berupa **Google Antigravity (AI Coding & Writing Assistant)** pada tahap penyusunan tata bahasa, pemeriksaan ejaan, serta bantuan *debugging* sintaks TypeScript/Tailwind CSS dan validasi logika *Bill of Materials*, dengan seluruh substansi, analisis, perancangan, implementasi, pengujian, dan interpretasi hasil tetap berada dalam penguasaan dan tanggung jawab penuh saya.
4. Apabila di kemudian hari ditemukan ketidaksesuaian terhadap pernyataan ini atau pelanggaran integritas akademik, saya bersedia menerima sanksi sesuai peraturan yang berlaku di **Universitas Nahdlatul Ulama Cirebon**.

Cirebon, Januari 2027
Yang menyatakan,

*(Materai Rp10.000)*

**M. Yarzuq Wildani**
NIM. 0402231058

---

## ABSTRAK

*Spasi 1,0 — Bahasa Indonesia*

**RANCANG BANGUN SISTEM POINT OF SALE (POS) DAN MANAJEMEN INVENTORI BAHAN BAKU BERBASIS BILL OF MATERIALS (BOM) DENGAN ARSITEKTUR PROGRESSIVE WEB APP PADA KEDAI TEH RAJA**

Di **Kedai Istana Teh Raja**, Siandong, Kecamatan Larangan, Brebes, seluruh pelayanan meja depan dikerjakan oleh kasir yang juga langsung meracik minuman pesanan pembeli. Selama ini catatan penjualan masih ditulis di nota kertas. Cara manual tersebut membuat staf kesulitan meladeni pembeli saat toko ramai, terutama ketika harus mengingat ukuran gelas (`M`/`L`), panas atau dingin, tingkat gula, dan es batu. Di sisi lain, bahan mentah yang terpakai tiap gelas tidak sempat ditulis satu per satu ke buku stok sehingga hitungan bahan di gudang sering meleset dan barang bisa habis tiba-tiba. Urusan uang modal laci, pengeluaran belanja harian, serta hitung laba kotor saat toko tutup juga memakan waktu dan rawan salah jumlah. Project PKL ini membangun sistem kasir dan kendali stok bahan baku berbasis *Bill of Materials* (BOM) dengan pola *Progressive Web App* (PWA) *Offline-First*. Pengembangannya dikerjakan bertahap dengan pendekatan *Agile* memakai Next.js 16 (App Router), TypeScript, Tailwind CSS, Zustand dengan IndexedDB (`idb-keyval`), Firebase Realtime Database, dan *Web Bluetooth API* (ESC/POS). Hasil utamanya berupa layar kasir (`/pos`) dan halaman admin BOM (`/admin`) untuk atur resep per gelas, potong stok bahan serta kantong kresek otomatis, *Stock Opname*, belanja suplier (*Restock PO*), Rekening Toko, dan laporan laba rugi. Dari sepuluh uji skenario *Black-Box Testing*, semua fitur berjalan baik 100%.

**Kata Kunci:** Kasir (*POS*); *Bill of Materials* (*BOM*); *Progressive Web App*; *Offline-First*; Stok Bahan Baku.

---

## KATA PENGANTAR

Puji syukur saya panjatkan ke hadirat Tuhan Yang Maha Esa atas rahmat-Nya sehingga kegiatan Praktik Kerja Lapangan (PKL) Berbasis Project beserta laporan berjudul **"Rancang Bangun Sistem Point of Sale (POS) dan Manajemen Inventori Bahan Baku Berbasis Bill of Materials (BOM) dengan Arsitektur Progressive Web App pada Kedai Teh Raja"** ini dapat dirampungkan. Laporan ini disusun guna memenuhi syarat kelulusan mata kuliah PKL (`MTI36`, 3 SKS) pada Program Studi Teknik Informatika, Fakultas Ilmu Komputer, Universitas Nahdlatul Ulama (UNU) Cirebon tahun akademik 2026/2027.

Banyak pihak telah membantu sejak persiapan hingga penulisan selesai. Terima kasih saya sampaikan kepada:
1. Bapak Rektor beserta jajaran pimpinan Universitas Nahdlatul Ulama Cirebon.
2. Bapak **Teguh Arlovin, S.Kom., M.Kom.**, Dekan Fakultas Ilmu Komputer UNU Cirebon.
3. Bapak **H. Sukarsa, S.T., M.Kom.**, Ketua Program Studi Teknik Informatika (`MTI36`) UNU Cirebon.
4. Bapak/Ibu Dosen Pembimbing PKL yang sabar membimbing perbaikan sistem dan sistematika penulisan laporan.
5. Pimpinan **Kedai Istana Teh Raja** dan Ibu **Lavia Rosulia, S.H.** selaku Pembimbing Lapangan yang telah mengizinkan observasi langsung, membagikan data takaran resep, serta mendampingi selama 44 hari kerja (9 November–30 Desember 2026).
6. Kedua orang tua, Bapak **M. Nadiri, S.Pd.**, keluarga, dan teman-teman Fakultas Ilmu Komputer UNU Cirebon angkatan 2023 atas dukungan serta doanya.

Sistem dan laporan ini tentu masih memiliki kekurangan. Saran yang membangun sangat saya harapkan agar karya sederhana ini memberi manfaat bagi Kedai Istana Teh Raja maupun mahasiswa lain.

Cirebon, Januari 2027

**M. Yarzuq Wildani**
NIM. 0402231058

---

## DAFTAR ISI
- **HALAMAN SAMPUL** (`i`)
- **LEMBAR PERSETUJUAN** (`ii`)
- **HALAMAN PENGESAHAN** (`iii`)
- **PERNYATAAN ORISINALITAS** (`iv`)
- **ABSTRAK** (`v`)
- **KATA PENGANTAR** (`vi`)
- **DAFTAR ISI** (`vii`)
- **DAFTAR TABEL** (`viii`)
- **DAFTAR GAMBAR** (`ix`)
- **DAFTAR LAMPIRAN** (`x`)
- **BAB I PENDAHULUAN** (`1`)
  - 1.1 Latar Belakang
  - 1.2 Rumusan Masalah
  - 1.3 Tujuan
  - 1.4 Manfaat
  - 1.5 Ruang Lingkup dan Batasan
  - 1.6 Metode Pelaksanaan
  - 1.7 Sistematika Penulisan
- **BAB II GAMBARAN MITRA DAN LANDASAN KONSEPTUAL** (`7`)
  - 2.1 Profil Mitra
  - 2.2 Proses Bisnis atau Kondisi Sistem Berjalan
  - 2.3 Konsep, Standar, dan Teknologi Pendukung
  - 2.4 Kerangka Pemecahan Masalah
- **BAB III PERENCANAAN DAN PELAKSANAAN PROJECT** (`15`)
  - 3.1 Jalur, Lokasi, dan Periode PKL
  - 3.2 Analisis Kebutuhan
  - 3.3 Rencana Kerja dan Jadwal
  - 3.4 Pelaksanaan Project
    - 3.4.1 Perancangan
    - 3.4.2 Implementasi
    - 3.4.3 Pengujian
  - 3.5 Kendala dan Tindakan Perbaikan
- **BAB IV HASIL, EVALUASI, DAN CAPAIAN PEMBELAJARAN** (`32`)
  - 4.1 Hasil Project dan Luaran
  - 4.2 Evaluasi terhadap Target pada Lembar Kesepakatan Project
  - 4.3 Manfaat bagi Mitra dan Keterbatasan
  - 4.4 Refleksi Kompetensi dan Capaian Pembelajaran
- **BAB V PENUTUP** (`40`)
  - 5.1 Kesimpulan
  - 5.2 Saran
- **DAFTAR PUSTAKA** (`42`)
- **LAMPIRAN (A – H)** (`44`)

---

# BAB I
# PENDAHULUAN

## 1.1 Latar Belakang
Aktivitas jual beli harian di usaha minuman menuntut keteraturan pencatatan kas supaya perputaran modal dan kondisi penjualan mudah dipantau [2]. Walau penting, masih banyak kedai mengandalkan nota kertas serta buku tulis biasa. Cara seperti ini memang mudah di awal, tetapi catatannya gampang terselip, rusak, keliru jumlah, dan melelahkan saat harus direkap satu per satu di malam hari [2], [5]. Kesulitan itu bertambah rumit pada toko minuman racikan karena barang yang dijual bukan kemasan jadi, melainkan campuran bahan baku mentah sesuai takaran resep [1].

**Kedai Istana Teh Raja** (dikenal luas dengan nama **Kedai Teh Raja**) adalah gerai minuman kekinian dan kudapan ringan di Desa Siandong, Kecamatan Larangan, Kabupaten Brebes, Jawa Tengah 52262. Varian menu unggulannya meliputi olahan teh melati, teh susu (*milk tea*), *matcha*, teh buah segar, hingga camilan dengan perputaran pembeli yang cukup tinggi. Dari pengamatan langsung di konter dan obrolan bersama Pembimbing Lapangan, layanan harian dikelola satu petugas yang bekerja rangkap sebagai kasir sekaligus pembuat minuman (*single operator*), sementara seluruh nota order dan kas sebelum sistem ini hadir masih ditulis di kertas.

Selama mendampingi meja konter ketika ramai pembeli, ada tiga kendala lapangan sesuai dokumen **F-02**. Pertama, petugas tunggal kewalahan mencatat detail permintaan varian (ukuran gelas `M`/`L`, panas/dingin, kadar gula `0%`–`100%`, serta takaran es) sambil mengurus antrean racikan berikutnya. Kedua, bahan baku yang terpakai tiap menyeduh segelas minuman (*bubuk matcha, daun teh, susu, gula cair, sirup, es batu, cup, sedotan, maupun kantong kresek*) tidak sempat dicatat manual ke buku stok. Himawan dan Kusumadewi [1] mengingatkan bahwa catatan stok yang terputus dari pemakaian bahan mentah menyebabkan angka di buku sering berbeda dari kondisi gudang dan bahan bisa habis tiba-tiba. Ketiga, penghitungan kas awal laci, belanja harian kas kecil (*petty cash*), dan rekap laba kotor masih dihitung ulang manual di buku tulis saat toko tutup [2], [5].

Dari tiga kendala tersebut, project PKL ini mengambil judul **"Rancang Bangun Sistem Point of Sale (POS) dan Manajemen Inventori Bahan Baku Berbasis Bill of Materials (BOM) dengan Arsitektur Progressive Web App pada Kedai Teh Raja"**. Perangkat lunak kasir web dipakai untuk mempercepat transaksi di meja depan, mencetak struk, dan merangkum penjualan otomatis [4], [5]. Bagian stoknya memanfaatkan *Bill of Materials* (BOM) supaya tiap minuman terhubung langsung dengan daftar takaran bahan penyusunnya. Sistem turut menghitung batas porsi siap racik lewat *limiting factor analysis* serta langsung mengurangi saldo bahan mentah begitu pembayaran selesai [1].

Karena toko sebelumnya bekerja penuh secara luring dengan kertas, peralihan ke aplikasi web perlu mengantisipasi saat sinyal internet melemah atau putus mendadak. Aplikasi dibangun memakai pola *Progressive Web App* (PWA) *Offline-First* [2], [3]. Melalui *Web App Manifest*, *Service Worker*, basis data lokal IndexedDB, dan sinkronisasi **Firebase Realtime Database**, aplikasi dapat dipasang di layar gawai atau tablet petugas layaknya aplikasi biasa [2], [3], [7]. Petugas tetap bisa melayani pembelian dan mencetak struk Bluetooth saat sinyal putus, lalu datanya otomatis dikirim begitu koneksi kembali tersambung.

## 1.2 Rumusan Masalah
Mengacu pada tiga kendala mitra pada formulir F-02, project PKL ini menjawab tiga pertanyaan berikut:
1. Bagaimana merancang modul kasir **Point of Sale (POS)** satu layar (`/pos`) supaya staf yang merangkap kasir dan *barista* lebih cepat mencatat order, kustomisasi varian, antrean racikan, pembayaran Tunai/QRIS, serta cetak struk termal Bluetooth?
2. Bagaimana menyusun pengelolaan bahan baku **Bill of Materials (BOM)** (`/admin`) agar setiap penjualan langsung memotong kuantitas bahan mentah dan plastik kresek dengan tepat, mengecek kecukupan bahan kritis, serta memudahkan *Stock Opname* dan belanja stok (*Restock PO*)?
3. Bagaimana mengotomatiskan pembukuan harian (buka/tutup *shift*, kas kecil, saldo Rekening Toko, dan laporan laba rugi) sekaligus menjaga kasir tetap jalan saat jaringan putus memakai PWA *Offline-First*?

## 1.3 Tujuan
Pelaksanaan project PKL di Kedai Teh Raja bertujuan untuk:
1. Membuat aplikasi kasir web PWA *Offline-First* yang dapat dipasang di perangkat operasional gerai dan tetap memproses penjualan secara luring saat koneksi internet terganggu [2], [3].
2. Menyediakan ruang kasir satu layar (`/pos`) khusus petugas tunggal berisi daftar antrean racikan, pilihan varian minuman, kalkulator kembalian Tunai/QRIS, buka-tutup *shift* dan pengeluaran laci, serta cetak struk Bluetooth [4], [8].
3. Membangun panel Admin dan Inventori BOM (`/admin`) untuk mengatur komposisi resep per gelas, memotong bahan baku otomatis saat bayar selesai, mendukung *Stock Opname*, merekam pembelian suplier (*Restock PO*), dan mencetak laporan laba rugi [1].
4. Menyusun Buku Laporan PKL sesuai Pedoman Revisi I FIKOM UNU Cirebon beserta panduan pengoperasian bagi pengelola gerai.

## 1.4 Manfaat
Pengerjaan project ini memberi manfaat nyata bagi tiga pihak. Bagi **Kedai Istana Teh Raja**, pekerjaan konter menjadi jauh lebih ringan karena petugas tunggal tidak lagi menulis varian pesanan di kertas dan cukup memantau antrean dalam satu layar [4], [5]. Stok daun teh, gula, susu, es batu, *cup*, sampai kresek langsung terpotong otomatis oleh rumus resep BOM sehingga selisih gudang maupun barang habis tiba-tiba bisa dicegah lebih awal [1], sementara laporan kas *shift* langsung jadi tanpa hitung manual di buku catatan [2], [5].

Bagi **mahasiswa pelaksana**, kegiatan ini melatih kepekaan mengamati alur kerja UMKM secara langsung sekaligus membiasakan pengerjaan sistem bertahap dari lapangan [1], [4]. Keterampilan teknis di bidang web juga terasah lewat Next.js, TypeScript, simpanan luring Zustand dan IndexedDB, Firebase Realtime Database, sampai printer *Web Bluetooth API* [6], [7], [8]. Sedangkan bagi **Program Studi Teknik Informatika FIKOM UNU Cirebon**, karya ini menambah rujukan nyata proyek PKL yang mendukung digitalisasi usaha kuliner lokal.

## 1.5 Ruang Lingkup dan Batasan
Berpedoman pada usulan project (**Formulir F-02**) serta kesepakatan kerja (**Formulir F-05**), seluruh pengerjaan selama rentang aktivitas gerai **9 November – 30 Desember 2026** (penyerahan administratif F-08/F-09 paling lambat 31 Desember 2026) dibatasi pada komponen berikut:
1. **Fondasi PWA *Offline-First*:** Pengaturan `manifest.json` dan *Service Worker* (`public/sw.js`) sebagai pengelola aset luring, dipadukan simpanan IndexedDB (`idb-keyval`) serta sinkronisasi Firebase Realtime Database [2], [3], [7].
2. **Modul Kasir POS Terpadu (`/pos`):**
   - Kontrol buka-tutup *shift* kasir beserta verifikasi kecocokan uang fisik laci dan input pengeluaran kas kecil (*petty cash*).
   - Pemilihan menu disertai pengatur variasi (`VariantModal`: ukuran `M`/`L`, suhu dingin/panas, level gula `0%`–`100%`, level es), label antrean pelanggan otomatis (`Customer 1, 2, 3...`), tunda pesanan (*Hold/Resume*), dan petunjuk ukuran kantong kresek.
   - Panel Laci Antrean Racikan dalam satu tampilan halaman (`Masuk`, `Sedang Diracik`, `Selesai`) guna mempermudah operator tunggal.
   - Penyelesaian pembayaran Tunai (*Quick Cash* & hitung kembalian), QRIS, maupun Transfer Bank, dilanjutkan cetak struk termal Bluetooth (ESC/POS) atau cetak peramban [8].
3. **Modul Admin & Inventori BOM (`/admin`):**
   - Ringkasan *Dashboard* performa omzet harian, penyaring tanggal dan nomor *shift*, serta daftar bahan mendekati batas habis.
   - Pengelolaan katalog produk berikut penyunting daftar komponen resep **Bill of Materials (BOM)** per porsi gelas.
   - Pemangkasan bahan mentah dan plastik kresek secara otomatis tatkala transaksi selesai serta pemulihan saldo (*rollback*) bilamana order dibatalkan.
   - Daftar bahan baku & pemasok, pencatatan belanja kulakan (*Restock PO*), audit *Stock Opname*, manajemen akun staf, Rekening Toko (*putar modal restok*), serta laporan Laba Rugi berformat unduhan PDF, Excel (`.xlsx`), dan CSV.
4. **Batasan di Luar Cakupan (*Out of Scope*):** Tautan katalog publik (`/menu`) hanya berfungsi sebagai informasi opsional yang patuh pada status buka/tutup toko, sementara jalur kerja staf (`/pos` dan `/admin`) dikunci lewat ketukan rahasia logo 5x (`SecretStaffModal`) dan penjaga rute. Aplikasi **tidak menangani** integrasi konfirmasi otomatis *payment gateway webhook* QRIS perbankan ataupun pembukuan perpajakan badan usaha, serta menonaktifkan modul riset prediktif lanjutan (`isAdvancedUnlocked`) di luar ruang lingkup PKL.

## 1.6 Metode Pelaksanaan
Mengikuti rancangan F-02 serta pola penerapan BOM pada studi Himawan dan Kusumadewi [1], pengerjaan proyek memadukan pengamatan lapangan dengan metode **Agile / Iterative SDLC**. Langkah pertama dilakukan dengan mengamati rutinitas kasir sekaligus *barista* di Kedai Teh Raja, ikut menakar ukuran resep tiap gelas, serta berdiskusi bersama **Ibu Lavia Rosulia, S.H.** untuk memetakan sumber masalah di konter [4], [5]. Hasil temuan itu dirumuskan menjadi daftar layanan kasir, admin, dan kebutuhan penyimpanan luring [2], [4].

Pada tahap desain, disusun diagram *Use Case*, alur proses transaksi, blok arsitektur, sketsa satu layar POS, sampai rancangan node JSON Firebase bersama relasi komposisi BOM [1], [2], [4]. Kode aplikasi ditulis bertahap memakai Next.js 16 (App Router), React, TypeScript, Tailwind CSS, Zustand dengan IndexedDB (`idb-keyval`), Firebase RTDB, *Service Worker* PWA, serta *Web Bluetooth API* [3], [6], [7], [8], lalu hasilnya diperlihatkan langsung ke pengelola kedai di setiap iterasi [1]. Pengujian fungsional memakai **Black-Box Testing** atas sepuluh skenario inti—dari login, *shift*, cetak struk, potong dan batal stok BOM, bahan habis, *opname*, hingga mode luring—tanpa membuka kode internal hingga hasilnya cocok 100% dengan hitungan manual [1], [2], [4], lalu ditutup dengan pelatihan staf, penyerahan **F-08 & F-09**, dan penulisan laporan.

## 1.7 Sistematika Penulisan
Laporan disusun menjadi lima bab berurutan mengikuti Pedoman PKL FIKOM UNU Cirebon. **Bab I Pendahuluan** memaparkan latar belakang kasus kedai, rumusan masalah, tujuan, manfaat, batasan lingkup F-02/F-05, metode kerja, dan alur bab. **Bab II Gambaran Mitra dan Landasan Konseptual** mengenalkan profil Kedai Istana Teh Raja, proses manual berjalan (*As-Is*), teori dari lima jurnal inti maupun dokumen teknis terkait, serta matriks solusi (*To-Be*). **Bab III Perencanaan dan Pelaksanaan Project** membahas lokasi dan periode kerja (termasuk penyesuaian jam UTS), kebutuhan sistem, jadwal dan *Gantt chart*, perancangan UML beserta skema JSON, implementasi POS dan BOM, hasil uji *Black-Box*, serta kendala lapangan dan perbaikannya. **Bab IV Hasil, Evaluasi, dan Capaian Pembelajaran** menguraikan hasil luaran jadi, pencocokan target Formulir F-05, manfaat serta batas sistem, dan refleksi pembelajaran mahasiswa. Terakhir, **Bab V Penutup** memuat kesimpulan jawaban rumusan masalah beserta saran bagi mitra, prodi, dan pengembangan selanjutnya.

---

# BAB II
# GAMBARAN MITRA DAN LANDASAN KONSEPTUAL

## 2.1 Profil Mitra
**Kedai Istana Teh Raja** (dikenal secara komersial dengan merek **Kedai Teh Raja**) merupakan pelaku usaha mikro, kecil, dan menengah (UMKM) yang bergerak di bidang penjualan minuman olahan teh dan camilan pendamping. Gerai mitra beralamat di **2XVC+5Q3, Siandong, Kec. Larangan, Kabupaten Brebes, Jawa Tengah 52262**. Secara historis, gerai ini dirintis sebagai usaha minuman kekinian lokal dengan fokus efisiensi layanan konter harian, kemudian berkembang memperluas variasi rasa minuman dan melayani pesanan reguler masyarakat sekitar.

Layanan utama mitra berfokus pada peracikan minuman berbasis teh melati autentik, *milk tea*, *matcha latte*, teh buah, serta makanan ringan dengan segmen konsumen pelajar, pekerja, dan masyarakat sekitar. Penawaran harga produk berkisar antara Rp3.500 hingga Rp7.000 per *cup* untuk minuman (disertai paket hemat *Imperial Jasmine* Size M 3 *cup* Rp10.000) dan Rp15.000 hingga Rp20.000 untuk menu makanan/camilan, sehingga perputaran transaksi harian berlangsung cukup cepat.

### 2.1.1 Visi dan Misi Mitra
- **Visi:** Menjadi gerai minuman teh lokal yang unggul dalam kualitas cita rasa, kecepatan layanan konter, dan ketertiban pengelolaan stok serta keuangan usaha.
- **Misi:**
  1. Menyajikan minuman racikan berkualitas dengan komposisi takaran bahan baku yang seragam di setiap gelas.
  2. Memberikan pelayanan pemesanan dan pembayaran yang cepat, rapi, dan transparan melalui penyediaan bukti transaksi.
  3. Mewujudkan pengendalian bahan baku dan pembukuan pendapatan harian yang akurat guna menjaga ketersediaan stok operasional.

### 2.1.2 Struktur Organisasi dan Unit Kerja Tempat PKL
Sesuai skala UMKM dan pembagian aktor pada sistem POS [4], mahasiswa ditempatkan pada **Divisi Operasional** di bawah bimbingan Pembimbing Lapangan Ibu **Lavia Rosulia, S.H.** Struktur peran dan unit kerja di lokasi mitra ditunjukkan pada **Tabel 2.1**.

**Tabel 2.1** Struktur Organisasi dan Tanggung Jawab Unit Kerja pada Kedai Istana Teh Raja

| No | Jabatan / Unit Kerja | Tanggung Jawab Operasional di Lokasi Mitra |
| :---: | :--- | :--- |
| 1 | **Pimpinan / Administrator (*Owner*)** | Menetapkan daftar menu dan harga jual, menentukan standar takaran resep (*Bill of Materials*) per *cup*, memantau sisa stok gudang, melakukan belanja ulang bahan baku ke suplier, serta memeriksa laporan keuangan dan laba rugi [4]. |
| 2 | **Pembimbing Lapangan (Divisi Operasional)** | Mengawasi jalannya operasional gerai harian, membimbing pelaksanaan PKL mahasiswa (`Ibu Lavia Rosulia, S.H.`), memeriksa rekonsiliasi uang kas pada tutup *shift*, serta memverifikasi audit fisik stok bahan baku (*stock opname*). |
| 3 | **Staf Kasir Merangkap Barista (Unit Operasional Konter)** | Melayani pemesanan pelanggan di konter, menerima pembayaran tunai/QRIS, langsung meracik minuman sesuai kustomisasi varian (`M`/`L`, suhu, kadar gula, level es), menyerahkan pesanan, serta mencatat pengeluaran kas kecil gerai. |

*Sumber: Hasil observasi dan wawancara Pembimbing Lapangan Kedai Istana Teh Raja (2026).*

## 2.2 Proses Bisnis atau Kondisi Sistem Berjalan
Sebelum aplikasi POS dan BOM dibangun, aktivitas harian di Kedai Teh Raja berjalan manual sepenuhnya memakai nota kertas, kalkulator saku, dan buku catatan biasa. Alurnya selalu berulang sama: pengunjung menyebut pilihan minuman, petugas konter menghitung harga dan menerima bayar, lalu petugas yang sama pindah ke meja bar untuk menyeduh minuman sesuai pesanan. Menjelang malam, pengelola memeriksa laci uang dan menaksir sisa bahan baku secara kira-kira di ruang penyimpanan.

Setelah mengamati meja konter selama minggu orientasi dan mewawancarai Pembimbing Lapangan [4], [5], cara kerja manual tersebut memicu tiga masalah nyata. Masalah pertama muncul karena kasir juga merangkap sebagai peracik. Saat pembeli berdatangan bersamaan, satu petugas harus mengingat ukuran gelas (`M`/`L`), kondisi panas atau es, takaran gula, hingga porsi es batu sambil menata urutan antrean—pekerjaan yang mudah melambat dan rawan salah racik. Temuan lapangan ini sejalan dengan catatan Arman dan Maberur [5] maupun Prayudha dkk. [2] bahwa arsip nota tulis tangan kerap menghambat pelayanan dan menyulitkan pengecekan transaksi.

Masalah kedua berkaitan dengan bahan baku. Satu gelas minuman mencampurkan beberapa bahan seperti daun teh, bubuk *matcha*, gula cair, susu, sirup, es batu, *cup* plastik, sedotan, dan kresek pembungkus. Petugas yang sendirian jelas tidak sempat menulis pengurangan gram atau mililiter bahan setiap kali selesai menyeduh pesanan. Akibatnya catatan gudang sering tidak cocok dengan jumlah barang fisik, dan bahan pokok bisa habis mendadak ketika toko masih buka [1]. Masalah ketiga timbul saat toko tutup malam hari, karena modal awal, catatan kas kecil (*petty cash*), dan hitung omzet kotor masih dijumlahkan manual di buku tulis yang rentan salah hitung dan menyita waktu [2], [4].

## 2.3 Konsep, Standar, dan Teknologi Pendukung

### 2.3.1 Sistem *Point of Sale* (POS)
Dalam penjelasan Widiyanti dan Tisnawati [4], aplikasi *Point of Sale* (POS) bekerja sebagai pengelola transaksi langsung di meja kasir—mulai dari mencatat pesanan, menghitung belanjaan, memotong data barang, mencetak struk, sampai menyiapkan laporan pemasukan agar pekerjaan toko berjalan lebih rapi. Arman dan Maberur [5] juga menyebut bahwa penggunaan sistem POS menggantikan buku catatan manual sehingga hitungan harga dan kuantitas barang terbebas dari salah ketik dan laporan penjualan langsung terbaca oleh pemilik toko [2], [5].

Khusus pada Kedai Teh Raja yang hanya dijaga satu operator di meja depan, layar kasir sengaja tidak dipisah dari layar dapur peracik. Pembayaran, catatan variasi rasa, dan antrean minuman dirangkai ke dalam **satu halaman terpadu (`/pos`)**.

### 2.3.2 Manajemen Inventori Bahan Baku Berbasis *Bill of Materials* (BOM)
Pada usaha kuliner, memotong angka stok produk jadi tidak menggambarkan pemakaian bahan baku sesungguhnya di meja racik [1]. Himawan dan Kusumadewi [1] menerangkan bahwa struktur **Bill of Materials (BOM)** menautkan tiap item menu dengan daftar bahan mentah penyusunnya dalam bentuk resep terukur. Begitu pembeli membayar di kasir, saldo setiap bahan baku pada resep langsung berkurang otomatis sesuai takaran gelasnya [1].

Kajian [1] juga menerapkan hitung *Limiting Factor Analysis* untuk mencari batas gelas maksimal yang masih sanggup diracik dari sisa bahan paling sedikit, seperti ditunjukkan pada Persamaan `(2.1)`:

$$Q_{\max} = \left\lfloor \min_{i=1}^{n} \left( \frac{S_i}{R_i} \right) \right\rfloor$$ (2.1)

dengan $Q_{\max}$ adalah kuantitas maksimum produk yang siap diracik, $n$ adalah jumlah bahan baku pada resep, $S_i$ adalah sisa stok bahan baku ke-$i$, dan $R_i$ adalah takaran kebutuhan bahan baku ke-$i$ per satu *cup* [1]. Apabila salah satu $S_i < R_i$ sehingga $Q_{\max} = 0$, sistem otomatis menandai menu bersangkutan berstatus **BAHAN HABIS** agar kasir tidak menerima pesanan yang bahannya kosong.

Di Kedai Teh Raja, nilai kebutuhan $R_i$ diatur lebih luwes lewat fungsi `calculateRecipeIngredientQty`:
- **Faktor Ukuran Cup:** Bahan cair dan bubuk untuk ukuran *Large* (`L`) otomatis dikali $1{,}5\times$, sedangkan barang kemasan habis pakai (*Cup Plastik*, *Sedotan*, *Tutup/Lid*, dan *Plastik Kresek*) tetap dihitung $1\times$.
- **Faktor Takaran Gula & Es Batu:** Pemakaian *Gula Cair* mengikuti pilihan kadar kemanisan pembeli ($0\%$, $25\%$, $50\%$, $75\%$, atau $100\%$), sementara *Es Batu* menyesuaikan suhu dan takaran es (`0` untuk *Panas*/*No-Ice*, $0{,}5\times$ *Less Ice*, $1\times$ *Normal*, serta $1{,}5\times$ *Extra Ice*).
- **Alokasi Kemasan Plastik Kresek Otomatis:** Total *cup* minuman dalam satu keranjang dipakai menghitung jenis kantong kresek lewat `calculateKresekForCupCount` ($1$ *cup* $\rightarrow$ Kresek 1 Cup; $2$–$4$ *cup* $\rightarrow$ Kresek 21; $5$–$7$ *cup* $\rightarrow$ Kresek 28), sedangkan produk *snack* non-*cup* tidak ikut dihitung.

### 2.3.3 Arsitektur *Progressive Web App* (PWA) dan Pendekatan *Offline-First*
Prayudha dkk. [2] bersama Adelin dkk. [3] menjelaskan bahwa **Progressive Web App (PWA)** membawa kemampuan aplikasi *native* ke dalam peramban web standar sehingga satu kode dapat dipakai di komputer maupun ponsel tanpa lewat toko aplikasi [2], [3]. Dua penyusun pokoknya yaitu [3]:
1. **Web App Manifest (`manifest.json`):** Berkas JSON berisi identitas toko, ikon peluncur (`icon-192.png`, `icon-512.png`), alamat awal (`start_url`), serta mode tampilan (`display: standalone`) agar ikon aplikasi bisa dipasang langsung di layar depan perangkat kasir [2], [3].
2. **Service Worker (`sw.js`):** Skrip latar belakang peramban yang mencegat permintaan jaringan dan menyimpan berkas halaman serta gambar ke **Cache API**, sehingga layar kasir tetap terbuka ketika internet mati [3].

Agar perpindahan Kedai Teh Raja dari catatan kertas tetap aman saat sinyal melemah, PWA digabungkan dengan strategi *Offline-First* memakai **Zustand** dan basis data lokal **IndexedDB** (`idb-keyval`) serta sinkronisasi **Firebase Realtime Database** [7]. Pembelian yang masuk dan pemotongan resep BOM tetap tersimpan di perangkat seketika meski sedang luring, lalu diunggah otomatis begitu sinyal kembali tersambung.

### 2.3.4 Kerangka Pengembangan Perangkat Lunak dan Pengujian
Aplikasi dikodekan dengan **Next.js 16 (App Router)**, **TypeScript**, dan **Tailwind CSS** agar tampilannya pas di layar tablet maupun ponsel [6], lalu disambungkan ke **Web Bluetooth API** memakai perintah *byte* **ESC/POS** untuk mencetak struk pada printer termal 58mm/80mm [8]. Pengerjaan dilakukan berulang mengikuti metode **Agile / Iterative SDLC** sebagaimana dipakai dalam kasus BOM kuliner [1], didahului diagram UML (*Use Case Diagram*, *Activity Diagram*, *Flowchart*) [2], [4], serta diuji langsung dari sisi masukan dan keluaran antarmuka dengan **Black-Box Testing** [1], [2], [4].

## 2.4 Kerangka Pemecahan Masalah
Keterkaitan antara tiga persoalan mitra pada kondisi manual (*As-Is*), rancangan solusi teknologi pada sistem (*To-Be*), dan indikator keberhasilannya dirangkum pada **Tabel 2.2**.

**Tabel 2.2** Matriks Kerangka Pemecahan Masalah PKL Kedai Istana Teh Raja

| No | Persoalan Nyata Mitra (*As-Is Manual*) | Rancangan Solusi (*To-Be*) | Modul & Teknologi | Indikator Keberhasilan |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **Peran Ganda Kasir = Barista:** Sulit dan lambat mencatat pesanan, kustomisasi varian (`M`/`L`, gula, es), dan antrean saat jam ramai. | **Terminal Kasir POS 1 Layar (`/pos`)** dengan pilihan varian cepat, penomoran otomatis `Customer N`, *Hold Order*, laci **Antrean Racikan**, pembayaran Tunai/QRIS, dan cetak struk Bluetooth. | `app/pos/page.tsx`, `VariantModal.tsx`, `ReceiptModal.tsx`, `lib/printer.ts` | Transaksi & kustomisasi varian tercatat cepat, kasir-barista mengelola antrean racikan tanpa pindah layar, dan struk termal tercetak otomatis. |
| 2 | **Bahan Baku Mentah Tidak Tercatat:** Pemakaian teh, gula, susu, *cup*, sedotan, kresek tidak sempat ditulis per gelas sehingga stok selisih dan habis mendadak. | **Manajemen Inventori Berbasis BOM (`/admin`)** dengan editor resep per *cup*, pemotongan bahan baku & kresek otomatis saat transaksi, validasi *limiting factor*, *Stock Opname*, & *Restock PO*. | `app/admin/page.tsx`, `useInventoryStore` (`lib/store.ts`) | Setiap transaksi memotong stok `ml`/`gram`/`pcs` secara presisi sesuai resep; stok habis otomatis terdeteksi (*BAHAN HABIS*); *Stock Opname* & PO terdokumentasi. |
| 3 | **Rekap Keuangan Harian Manual:** Uang modal laci, kas kecil, dan perhitungan laba kotor rawan salah hitung saat tutup toko. | **Manajemen Multi-Shift Kasir, Kas Keluar (*Petty Cash*), Rekening Toko, & Laporan Laba Rugi Otomatis** (ekspor PDF & Excel `.xlsx`). | `ShiftSummaryModal.tsx`, `useSalesStore`, `useExpenseStore`, `useStoreAccountStore` | Rekonsiliasi *Expected Cash* vs kas fisik per *shift* terhitung otomatis; laporan laba rugi harian tersusun tanpa hitung manual. |
| 4 | *Mitigasi Gangguan Jaringan saat Digitalisasi dari Kertas ke Web* | **Arsitektur PWA** ***Offline-First*** menggunakan *Service Worker*, IndexedDB (`idb-keyval`), dan *auto-sync* Firebase RTDB. | `public/sw.js`, `manifest.json`, `FirebaseSync.tsx` | Aplikasi dapat diinstal di HP/tablet, transaksi dan pemotongan BOM tetap jalan saat internet mati, dan data tersinkron otomatis saat *online*. |

*Sumber: Analisis kesesuaian solusi terhadap Formulir F-02 dan Formulir F-05 (2026).*

---

# BAB III
# PERENCANAAN DAN PELAKSANAAN PROJECT

## 3.1 Jalur, Lokasi, dan Periode PKL
Kegiatan Praktik Kerja Lapangan dilaksanakan melalui **Jalur A (Reguler Berbasis Project)** di Program Studi Teknik Informatika (`MTI36`), Fakultas Ilmu Komputer Universitas Nahdlatul Ulama Cirebon Tahun Akademik 2026/2027. Penempatan mahasiswa bertempat pada Divisi Operasional **Kedai Istana Teh Raja** (`2XVC+5Q3, Siandong, Kec. Larangan, Kab. Brebes, Jawa Tengah 52262`) dengan bimbingan Pembimbing Lapangan **Ibu Lavia Rosulia, S.H.** (`085328782341`).

Sesuai ketentuan Kalender Akademik pada Pedoman PKL Edisi Revisi I, kegiatan operasional langsung di lokasi mitra dilaksanakan pada **9 November hingga 30 Desember 2026** dengan penyesuaian jadwal Ujian Tengah Semester (UTS) UNU Cirebon pada **23 November – 5 Desember 2026** serta libur Hari Natal (**25 Desember 2026**), sedangkan tanggal **31 Desember 2026** ditetapkan sebagai batas administratif penyerahan Formulir F-08 dan F-09. Rincian pemenuhan beban kerja minimal 3 SKS (135 jam) disajikan pada **Tabel 3.1**.

**Tabel 3.1** Identitas Pelaksanaan, Periode, dan Realisasi Distribusi Jam Kerja PKL

| Komponen Kegiatan | Ketentuan Pedoman Revisi I FIKOM | Realisasi Pelaksanaan Mahasiswa | Dokumen Bukti |
| :--- | :--- | :--- | :--- |
| **Lokasi Mitra & Unit** | UMKM / Instansi relevan bidang TI | **Kedai Istana Teh Raja** (Divisi Operasional) | Formulir F-02, F-03, F-04 |
| **Periode & Pola Kehadiran** | Kegiatan mitra 9 Nov – 30 Des 2026; batas F-08/F-09 pada 31 Des 2026 | 9 Nov – 30 Des 2026 · Paruh Waktu (**6 Hari/Minggu: Senin–Sabtu**; penyesuaian jam saat UTS 23 Nov–5 Des 2026) | Formulir F-05 & F-06 |
| **1. Kehadiran & Aktivitas di Lokasi Mitra** | Bagian utama beban 3 SKS (min. **105 jam** di mitra) | **147 jam** (**44 Hari Kerja Efektif** di gerai mitra: observasi, analisis resep BOM, implementasi, pengujian langsung, pelatihan staf, & serah terima) | Logbook Harian (**F-06**) |
| **2. Pembimbingan Dosen (DPP)** | Minimal 6 kali bimbingan (**10 jam**) | **12 jam** (6 sesi bimbingan: persetujuan F-05, rancangan UML/BOM, draf Bab I–III, progres POS/BOM, uji *Black-Box*, & finalisasi) | Kartu Bimbingan (**F-07**) |
| **3. Penyusunan Laporan & Dokumentasi** | Penyusunan laporan & luaran (**20 jam**) | **24 jam** (Penulisan laporan Bab I–V sesuai gaya IEEE, *User Manual*, video demo 3–5 menit, & bahan seminar) | Laporan PKL & Repositori |
| **Total Akumulasi Beban PKL** | **Minimum 135 Jam** *(Pedoman Bab II)* | **147 Jam di Mitra + 36 Jam Bimbingan & Laporan = 183 Jam** *(Melampaui syarat minimal)* | Rekapitulasi F-06 & F-07 |

*Sumber: Data administrasi PKL mahasiswa FIKOM UNU Cirebon TA 2026/2027 (2026).*

## 3.2 Analisis Kebutuhan
Berdasarkan hasil wawancara dengan Pembimbing Lapangan serta observasi langsung di meja kasir dan area racik Kedai Teh Raja [4], dirumuskan kebutuhan fungsional berdasarkan pembagian aktor pada sistem POS [4] serta kebutuhan non-fungsional sebagai berikut.

### 3.2.1 Kebutuhan Fungsional Berdasarkan Aktor Pengguna
Sesuai karakteristik operasional Kedai Teh Raja, hak akses utama difokuskan pada dua peran internal pengelola gerai dan didukung satu akses publik terbatas:
1. **Aktor Kasir Merangkap Barista (`/pos`):**
   - Melakukan buka *shift* kasir dengan memasukkan saldo uang modal awal laci (*Starting Cash*), serta menutup *shift* dengan memasukkan uang fisik aktual di akhir sesi untuk menghitung rekonsiliasi selisih kas (*Expected Cash* vs *Actual Cash*).
   - Memilih menu minuman/makanan, mengatur kustomisasi varian pada `VariantModal` (ukuran `M`/`L`, suhu `Es`/`Panas`, level gula `0%`–`100%`, level es `No/Less/Normal/Extra Ice`), menerapkan promo paket otomatis (*Imperial Jasmine 3M = Rp10.000*), dan memberi label pelanggan otomatis (`Customer 1, 2, 3...`).
   - Memproses pembayaran Tunai (dengan tombol cepat uang pas/pecahan dan hitung kembalian otomatis), QRIS dinamis, atau Transfer Bank, serta menunda pesanan sementara (*Hold/Resume Order*).
   - Memantau antrean pesanan dan mengubah status peracikan (`Masuk` $\rightarrow$ `Sedang Diracik` $\rightarrow$ `Selesai`) langsung dari Laci Antrean dalam layar `/pos`, disertai panduan ukuran kantong kresek kemasan.
   - Mencatat pengeluaran uang kas laci untuk belanja mendadak (*Petty Cash*) dan mencetak struk transaksi via *thermal printer* Bluetooth ESC/POS (`lib/printer.ts`) maupun dialog cetak peramban [8].
2. **Aktor Administrator / Pemilik Kedai (`/admin`):**
   - Mengelola data master produk menu, harga ukuran `M` dan `L`, ketersediaan menu, serta menyusun daftar komposisi resep **Bill of Materials (BOM)** per *cup* (bahan baku beserta kuantitas `ml`/`gram`/`pcs`).
   - Memantau saldo stok 12 bahan baku & kemasan bawaan beserta bahan tambahan kustom secara *real-time*, menerima indikator peringatan stok menipis (*Low-Stock Alert*), mencatat penambahan stok melalui **Restock / Purchase Order (PO)** ke suplier, dan melakukan pencocokan stok fisik gudang melalui **Audit Stock Opname**.
   - Memantau *Dashboard* KPI omzet harian dan grafik produk terlaris (dengan filter tanggal & multi-*shift*), mengelola riwayat transaksi POS (termasuk pembatalan/void pesanan yang otomatis mengembalikan stok bahan baku BOM), mengelola akun karyawan, serta memantau **Rekening Toko (*Putaran Modal Restok*)** dan **Laporan Laba Rugi & Kas** dengan ekspor ke PDF, Excel (`.xlsx`), dan CSV.
3. **Aktor Pendukung — Pelanggan Terbatas (`/menu` & Proteksi Akses Staf):**
   - Sebagai fitur pelengkap, pengunjung gerai dapat melihat daftar menu yang otomatis menampilkan label **"BAHAN HABIS"** apabila bahan penyusun BOM tidak mencukupi. Seluruh halaman internal (`/pos` dan `/admin`) terlindungi autentikasi staf melalui pemicu rahasia ketukan 5x pada logo (`SecretStaffModal`) dan *route guard* sehingga tidak dapat dibuka oleh pengunjung tanpa hak akses.

### 3.2.2 Kebutuhan Non-Fungsional
1. **Ketahanan *Offline-First* (PWA):** Halaman aplikasi harus tetap dapat dimuat melalui *Service Worker* (`public/sw.js`) saat koneksi internet gerai mati/lambat [3], dan seluruh transaksi kasir maupun pemotongan bahan baku BOM tetap tercatat di **IndexedDB** sebelum dikirimkan ke Firebase Realtime Database saat sinyal pulih [7].
2. **Keamanan & Isolasi Rute:** Perubahan data operasional hanya boleh diakses oleh akun ber-role `cashier` (`/pos`) atau `admin` (`/pos` & `/admin`) yang telah lolos autentikasi.
3. **Ergonomi Satu Layar (*Single-Screen Ergonomics*):** Tata letak `/pos` harus responsif pada tablet maupun smartphone kasir tanpa pergeseran horizontal berlebih, meminimalkan jumlah ketukan bagi staf kasir yang merangkap *barista*.
4. **Kesesuaian Cetak Termal Nirkabel:** Struk penjualan harus terformat rapi sesuai lebar kertas termal kasir 58mm/80mm dengan pengiriman paket data bertahap (*chunking*) ke printer Bluetooth [8].

## 3.3 Rencana Kerja dan Jadwal
Pelaksanaan project dilakukan secara iteratif mengikuti siklus *Agile* [1] selama **8 minggu (44 hari kerja efektif di lokasi mitra, 9 November – 30 Desember 2026, diikuti batas administratif serah terima F-08/F-09 pada 31 Desember 2026)** sebagaimana dirangkum pada **Tabel 3.2**. Visualisasi tahapan kerja berbasis *Gantt chart* disajikan pada **Tabel 3.3**, sedangkan kesesuaian linimasa terhadap target akademik Fakultas Ilmu Komputer ditunjukkan pada **Tabel 3.4**.

**Tabel 3.2** Jadwal Pelaksanaan Project PKL di Kedai Istana Teh Raja (9 November – 30 Desember 2026)

| Minggu | Rentang Tanggal | Hari Kerja / Jam | Fokus Tahapan *Agile* & Aktivitas di Mitra | Luaran / Bukti Administratif |
| :---: | :--- | :---: | :--- | :--- |
| **I** | 9 – 14 Nov 2026 | 6 Hari / 20 Jam | Orientasi mitra, observasi alur kerja kasir merangkap *barista*, pengukuran takaran resep bahan baku (BOM) per *cup*, dan identifikasi kendala kas harian [4], [5]. | Logbook F-06 Minggu I, Tabel master menu & takaran resep BOM. |
| **II** | 16 – 21 Nov 2026 | 6 Hari / 20 Jam | Diskusi penyelarasan **F-05** (tanda tangan ≤ 20 Nov), perancangan UML (*Use Case*, *Activity Diagram*, *Flowchart*), skema JSON Firebase RTDB, serta *Wireframe* POS 1 layar [2]. | **F-05 Disahkan PL & DPP**, Diagram UML & *Wireframe*, Bimbingan 1–2 (F-07). |
| **III** | 23 – 28 Nov 2026 *(UTS)* | 6 Hari / 20 Jam | Iterasi 1 (jadwal disesuaikan jam UTS): Inisialisasi Next.js 16 + TypeScript, arsitektur state `lib/store.ts` (Zustand + IndexedDB), otentikasi staf, `VariantModal`, dan promo bundling. | Fondasi aplikasi *Offline-First* & modul katalog/varian berjalan. |
| **IV** | 30 Nov – 5 Des 2026 *(UTS)* | 6 Hari / 20 Jam | Iterasi 2 (jadwal disesuaikan jam UTS): Implementasi inti *Bill of Materials* (`useInventoryStore`), rumus variasi ukuran/gula/es, aturan kresek bertingkat, *rollback*, dan *limiting factor* [1]. | Mesin pemotongan & pengembalian stok bahan baku BOM terverifikasi. |
| **V** | 7 – 12 Des 2026 | 6 Hari / 20 Jam | Iterasi 3: Pembangunan Terminal Kasir POS (`/pos`), pembayaran Tunai/QRIS, laci antrean racikan, Buka/Tutup *Shift*, Kas Keluar, dan cetak struk Bluetooth [8]. | Modul `/pos` siap uji & hasil cetak struk fisik printer termal; Bimbingan 3 (F-07). |
| **VI** | 14 – 19 Des 2026 | 6 Hari / 20 Jam | Iterasi 4: Pembangunan Panel Admin (`/admin`), `FirebaseSync`, PWA `sw.js`, dan penyerahan wajib **Draf Bab I–III** (18 Des 2026). | Modul `/admin` & PWA terpasang di gerai; **Draf Bab I–III**; Bimbingan 4 (F-07). |
| **VII** | 21 – 26 Des 2026 *(Libur 25 Des)* | 5 Hari / 17 Jam | Pengujian fungsional *Black-Box Testing* modul POS & BOM bersama kasir mitra [1], [2], [4], serta pelatihan staf (*User Training*) dan pendampingan akhir pekan. | Lembar uji *Black-Box* 100% valid & kesiapan operasional kasir mitra. |
| **VIII** | 28 – 30 Des 2026 *(F-08/F-09 ≤ 31 Des)* | 3 Hari / 10 Jam | Penyusunan *User Manual*, evaluasi bersama Ibu Lavia Rosulia, S.H., penutupan aktivitas di mitra (30 Des), serta penyerahan **F-08 & F-09** (≤ 31 Des 2026). | **F-06 Disahkan (44 Hari / 147 Jam)**, **F-08 & F-09**, Bimbingan 5 (F-07). |

*Sumber: Realisasi rencana kerja Formulir F-05 dan Logbook F-06 Kedai Istana Teh Raja (2026).*

**Tabel 3.3** *Gantt Chart* Pelaksanaan Project PKL di Kedai Istana Teh Raja (Minggu I – VIII)

| Tahapan Kerja (*Agile SDLC*) | M1 (9–14 Nov) | M2 (16–21 Nov) | M3 (23–28 Nov) | M4 (30 Nov–5 Des) | M5 (7–12 Des) | M6 (14–19 Des) | M7 (21–26 Des) | M8 (28–30 Des) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Orientasi & Observasi Mitra | █ | | | | | | | |
| 2. Analisis Kebutuhan & TTD F-05 | █ | █ | | | | | | |
| 3. Perancangan UML, JSON & Wireframe | | █ | | | | | | |
| 4. Iterasi 1: PWA, Auth & Varian | | | █ | | | | | |
| 5. Iterasi 2: Mesin Inventori BOM | | | | █ | | | | |
| 6. Iterasi 3: Terminal Kasir POS | | | | | █ | | | |
| 7. Iterasi 4: Admin, Sync & Bab I–III | | | | | | █ | | |
| 8. *Black-Box Testing* & Pelatihan | | | | | | █ | █ | |
| 9. *User Manual* & Serah Terima | | | | | | | | █ |

*Sumber: Dokumen perencanaan jadwal project PKL Formulir F-05 (2026).*

**Tabel 3.4** Kesesuaian Linimasa Pelaksanaan Mahasiswa dengan Jadwal Resmi Pedoman Revisi I FIKOM UNU Cirebon

| Tanggal / Periode Resmi | Agenda / Target Resmi Pedoman Revisi I | Realisasi / Status Mahasiswa |
| :--- | :--- | :--- |
| 5 November 2026 | Sosialisasi Pedoman & Prosedur PKL | Mengikuti sosialisasi dan menyiapkan F-01 s.d. F-03 |
| 9 November 2026 | Awal pelaksanaan PKL Berbasis Project | Mulai orientasi lapangan Hari ke-1 di Kedai Istana Teh Raja |
| Paling lambat 20 November 2026 | Penandatanganan Formulir Kesepakatan Project (`F-05`) | F-05 disepakati bersama PL & DPP (Minggu II, 16 Nov 2026) |
| 23 November – 5 Desember 2026 | Periode Ujian Tengah Semester (UTS) UNU Cirebon | Jam kehadiran PKL disesuaikan fleksibel di luar jadwal ujian UTS |
| Paling lambat 18 Desember 2026 | Penyerahan **Draf Bab I–III** kepada Dosen Pembimbing | Diserahkan & dievaluasi pada Bimbingan ke-4 (18 Des 2026) |
| 30 Desember 2026 | Akhir kegiatan aktif PKL di lokasi mitra | Penutupan operasional mitra & verifikasi F-06 (44 Hari / 147 Jam) |
| 21 – 31 Desember 2026 | Serah terima hasil & penyerahan nilai PL (`F-08` & `F-09`) | Penyerahan F-08 (tertutup) dan F-09 selesai tepat waktu 31 Des 2026 |
| Paling lambat 11 Januari 2027 | Draf laporan lengkap + bukti cek kemiripan (≤ 25%) | Disiapkan pasca Bimbingan ke-6 (9 Jan 2027) |
| 12 – 14 Jan & 21 Jan 2027 | Pendaftaran seminar (`F-10`) dan **Sidang Seminar Hasil PKL** | Siap dipresentasikan sesuai jadwal seminar Prodi Teknik Informatika |
| Paling lambat 5 Februari 2027 | Penyerahan laporan final, salindia, video demo (3–5 menit), & repo | Paket luaran lengkap disiapkan untuk pengunggahan final (`F-13`) |

*Sumber: Tabel 4.2 Buku Pedoman PKL Edisi Revisi I FIKOM UNU Cirebon (2026).*

## 3.4 Pelaksanaan Project

### 3.4.1 Perancangan
Tahap perancangan mencakup pemodelan arsitektur aplikasi luring-daring, interaksi aktor pengguna, alur pemotongan bahan baku, serta skema struktur data JSON tanpa relasi SQL tradisional.

**a. Arsitektur Aplikasi *Offline-First* PWA**
Sesuai konsep *Progressive Web App* [2], [3], aplikasi menggunakan arsitektur berlapis (*client-storage-cloud*) yang menjamin operasional kasir dan pemotongan stok tetap berjalan di gerai meskipun koneksi internet terputus (**Gambar 3.1**).

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                 ANTARMUKA PENGGUNA PWA (NEXT.JS 16 + TAILWIND)               │
│                                                                              │
│  ┌────────────────────────────────────┐   ┌───────────────────────────────┐  │
│  │  MODUL KASIR POS 1 LAYAR (/pos)    │   │ MODUL ADMIN & BOM (/admin)    │  │
│  │  • Input Transaksi & Varian M/L    │   │ • Editor Resep BOM per Cup    │  │
│  │  • Laci Antrean Racikan 3 Tab      │   │ • Restock PO & Stock Opname   │  │
│  │  • Shift Kasir & Petty Cash        │   │ • Rekening Toko & Laba Rugi   │  │
│  │  • Cetak Struk Web Bluetooth       │   │ • Ekspor PDF & Excel (.xlsx)  │  │
│  └─────────────────┬──────────────────┘   └──────────────┬────────────────┘  │
└────────────────────┼─────────────────────────────────────┼───────────────────┘
                     │    (Aksi State & Validasi BOM)      │
                     ▼                                     ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│           MANAJEMEN STATE & LOGIKA BISNIS (ZUSTAND — lib/store.ts)           │
│    useAuthStore · useProductStore · useSalesStore · useInventoryStore        │
│    useExpenseStore · useStoreAccountStore · useSupplierStore                 │
└────────────────────┬─────────────────────────────────────┬───────────────────┘
                     │ Persistensi Lokal Instan            │ Sync WebSocket
                     ▼                                     ▼
┌────────────────────────────────────┐   ┌─────────────────────────────────────┐
│   PENYIMPANAN LOKAL (OFFLINE)      │   │    CLOUD REALTIME DATABASE          │
│   • IndexedDB (idb-keyval)         │◄─►│    • Firebase RTDB (JSON Tree)      │
│   • Service Worker Cache (sw.js)   │   │    • Auto-Flush Antrean Online      │
│   • Antrean offlineOrders/Logs     │   │    • Sinkronisasi Lintas Perangkat  │
└────────────────────────────────────┘   └─────────────────────────────────────┘
```
**Gambar 3.1** Diagram Arsitektur *Offline-First* PWA Sistem POS dan Inventori BOM Kedai Teh Raja

*Sumber: Perancangan arsitektur perangkat lunak project PKL (2026).*

**b. Pemodelan Proses (*Use Case*, *Activity Diagram*, dan *Flowchart*)**
Mengacu pada standar pemodelan sistem POS menggunakan UML [2], [4], interaksi aktor pada sistem diringkas dalam pemetaan *Use Case* pada **Tabel 3.5**, sedangkan alur eksekusi transaksi dan pemotongan bahan baku BOM ditunjukkan pada **Gambar 3.2**.

**Tabel 3.5** Pemetaan Aktor dan Daftar *Use Case* Sistem POS & BOM Kedai Teh Raja

| Aktor | Kode & Nama *Use Case* | Deskripsi Fungsional dalam Sistem |
| :--- | :--- | :--- |
| **Kasir / Barista** | `UC-01` Autentikasi & Buka/Tutup Shift | Login staf via modal akses (`SecretStaffModal`), input modal awal uang laci saat buka toko, dan rekonsiliasi uang fisik saat tutup *shift*. |
| **Kasir / Barista** | `UC-02` Proses Transaksi POS & Varian | Memilih menu, menentukan ukuran (`M`/`L`), suhu, level gula/es, memilih pembayaran Tunai/QRIS/Transfer, dan mencetak struk Bluetooth ESC/POS. |
| **Kasir / Barista** | `UC-03` Kelola Antrean Racikan & Kas Keluar | Memperbarui status pesanan pada laci antrean (`Masuk` $\rightarrow$ `Diracik` $\rightarrow$ `Selesai`) dalam 1 layar dan mencatat pengeluaran kas kecil (*Petty Cash*). |
| **Administrator** | `UC-04` Kelola Produk & Resep BOM | Melakukan CRUD daftar menu, harga `M`/`L`, serta menyusun komposisi resep bahan baku mentah per *cup*. |
| **Administrator** | `UC-05` Kelola Bahan Baku, Opname & PO | Memantau stok kritis, mencatat penambahan stok (*Restock PO* suplier), melakukan *Stock Opname* fisik, dan melihat log selisih gudang. |
| **Administrator** | `UC-06` Laporan Laba Rugi, Rekening & Akun | Mengelola Rekening Toko (*putar modal*), meninjau laporan Laba Rugi per hari/per *shift*, ekspor PDF/Excel, serta manajemen akun staf. |

*Sumber: Pemodelan UML Use Case sistem POS & BOM Kedai Teh Raja (2026).*

```text
  [Kasir/Barista]                [Aplikasi POS /pos]               [BOM & Database]
         │                                │                                │
         ├──► Pilih Menu & Varian ───────►│                                │
         │    (Size M/L, Gula, Es)        ├──► Cek Kecukupan Bahan BOM ───►│
         │                                │◄── Validasi Limiting Factor ───┤
         ├──► Klik Bayar & Proses ───────►│                                │
         │                                ├──► Simpan Order (IndexedDB) ──►│
         │                                ├──► Potong Stok Bahan & Kresek ►│
         │                                │    (decrementIngredients)      │
         │◄── Tampil & Cetak Struk ───────┤                                │
         │    (Bluetooth ESC/POS / Print) │    [Jika Online: Sync RTDB] ──►│
         ▼                                ▼                                ▼
```
**Gambar 3.2** *Activity Flow* Transaksi Kasir POS Terintegrasi Pemotongan Bahan Baku BOM

*Sumber: Perancangan alur kerja sistem POS & BOM Kedai Teh Raja (2026).*

**c. Perancangan Struktur Basis Data JSON Tree**
Karena sistem menggunakan **Firebase Realtime Database** (basis data NoSQL berstruktur pohon JSON) yang dipadukan penyimpanan lokal **IndexedDB**, relasi antar entitas seperti relasi tabel pada sistem BOM konvensional (`products`, `stocks`/`ingredients`, dan `product_recipes`) [1] dimodelkan menggunakan referensi ID dokumen (`ingredientId`, `sessionId`, `id`). Spesifikasi struktur *node* utama ditunjukkan pada **Tabel 3.6**.

**Tabel 3.6** Spesifikasi Struktur *Node* Basis Data pada Firebase RTDB dan IndexedDB

| Nama *Node* | Kunci Utama | Atribut Utama | Fungsi & Relasi Data |
| :--- | :--- | :--- | :--- |
| `products` | `id` (`string`) | `name`, `price`, `largePrice`, `category`, `stock`, `minStockThreshold`, `isAvailable`, `recipe[]` (`ingredientId`, `quantity`) | Menyimpan data menu serta relasi komposisi resep BOM (`recipe[]`) menuju koleksi `ingredients`. |
| `ingredients` | `id` (`string`) | `name`, `stock`, `unit` (`ml`, `gram`, `pcs`), `minStockThreshold` | Menyimpan stok aktual 12 bahan baku & kemasan kresek bawaan maupun bahan kustom dalam satuan dasar. |
| `orders` | `id` (`nanoid`) | `date`, `sessionId`, `items[]`, `subtotal`, `discount`, `promoName`, `total`, `customerName`, `cashierName`, `status`, `paymentMethod` | Merekam setiap transaksi penjualan, detail varian item, promo paket, dan keterkaitannya ke sesi *shift*. |
| `sessions` | `id` (`string`) | `cashierName`, `startTime`, `endTime`, `startingCash`, `totalSales`, `expectedCash`, `actualCash`, `cashExpenses`, `status` | Mengelola catatan buka/tutup *shift* kasir beserta rekonsiliasi kas laci. |
| `expenses` | `id` (`string`) | `date`, `sessionId`, `amount`, `description`, `category`, `paidVia`, `cashierName` | Mencatat pengeluaran kas kecil laci kasir (`kas_laci`) maupun belanja restok dari rekening toko. |
| `opnameLogs` | `id` (`string`) | `date`, `ingredientId`, `ingredientName`, `systemStock`, `actualStock`, `difference`, `reason`, `notes` | Menyimpan histori audit *Stock Opname* fisik dan selisih stok sistem vs aktual. |
| `suppliers` | `id` (`string`) | `name`, `contactPerson`, `phone`, `address`, `itemsSupplied[]` | Menyimpan data pemasok bahan baku untuk kebutuhan pemesanan ulang (*Restock PO*). |
| `storeAccountMovements` | `id` (`string`) | `date`, `type`, `amount`, `description`, `recordedBy` | Mencatat mutasi setoran modal dan penarikan dana pada fitur Rekening Toko. |
| `users` & `pklLogbook` | `id` (`string`) | `username`, `password`, `role` / `dayNumber`, `date`, `checkIn`, `checkOut`, `activity` | Menyimpan akun akses Kasir/Admin serta data logbook kehadiran harian PKL (Formulir F-06). |

*Sumber: Skema perancangan basis data NoSQL Firebase RTDB & IndexedDB (2026).*

### 3.4.2 Implementasi

**a. Implementasi Konfigurasi PWA *Offline-First* (`public/manifest.json` & `public/sw.js`)**
Mengacu pada komponen inti PWA pada kajian Adelin dkk. [3], berkas `public/manifest.json` mengatur identitas aplikasi (`short_name: "Teh Raja POS"`, `display: "standalone"`, `start_url: "/"`, dan ikon aplikasi 192px/512px). Sementara itu, berkas [`public/sw.js`](file:///d:/TEHRAJA/teh-raja/public/sw.js) mendaftarkan *event* `install`, `activate`, dan `fetch` untuk meng-*cache* rute inti (`/`, `/pos`, `/admin`, `/manifest.json`, aset gambar), dengan strategi *Network-First with Cache Fallback* pada navigasi halaman dan mengecualikan lalu lintas API Firebase Realtime Database agar koneksi WebSocket tetap berjalan langsung secara *real-time*.

Untuk penyimpanan data operasional saat luring, berkas [`lib/store.ts`](file:///d:/TEHRAJA/teh-raja/lib/store.ts) membungkus seluruh *store* Zustand menggunakan *middleware* `persist` ke dalam `idbStorage` berbasis pustaka `idb-keyval` (IndexedDB). Ketika perangkat kasir dalam kondisi *offline*, transaksi masuk ke daftar `offlineOrders` dan komponen [`components/FirebaseSync.tsx`](file:///d:/TEHRAJA/teh-raja/components/FirebaseSync.tsx) otomatis mengosongkan antrean tersebut ke Firebase RTDB (`flushOfflineQueue`) sesaat setelah koneksi kembali terdeteksi (*online*).

**b. Implementasi Terminal Kasir POS Terpadu (`/pos`)**
Antarmuka Terminal Kasir pada [`app/pos/page.tsx`](file:///d:/TEHRAJA/teh-raja/app/pos/page.tsx) menggabungkan katalog produk cepat, filter kategori, keranjang pesanan, pemilihan varian (`VariantModal.tsx`), penomoran pelanggan otomatis harian (`Customer 1, 2, 3...`), *Hold Order*, pembayaran Tunai/QRIS/Transfer, pencatatan *Kas Keluar*, manajemen Buka/Tutup *Shift* (`ShiftSummaryModal.tsx`), dan Laci Antrean Racikan 3 tab (`Masuk`, `Sedang Diracik`, `Selesai`) dalam satu layar tunggal.

Untuk kebutuhan bukti pembayaran fisik tanpa komputer desktop besar, modul [`lib/printer.ts`](file:///d:/TEHRAJA/teh-raja/lib/printer.ts) menyediakan kelas `ThermalPrinter` yang menyusun rangkaian *byte* standar **ESC/POS** (`ESC @` inisialisasi, `ESC a` perataan teks, `ESC E` cetak tebal, `GS !` ukuran huruf) serta fungsi `printViaBluetooth(payload)` yang memanfaatkan **Web Bluetooth API** [8] dengan mekanisme pemecahan paket data (*chunking* per 100 *byte* dengan jeda 25 ms) agar buffer printer termal Bluetooth 58mm/80mm tidak mengalami macet saat mencetak struk.

**c. Implementasi Manajemen Bahan Baku Berbasis *Bill of Materials* (BOM)**
Pusat pengelolaan BOM berada pada `useInventoryStore` di [`lib/store.ts`](file:///d:/TEHRAJA/teh-raja/lib/store.ts) serta antarmuka Tab **Menu & Resep BOM** dan **Bahan Baku & Suplier** di [`app/admin/page.tsx`](file:///d:/TEHRAJA/teh-raja/app/admin/page.tsx). Sistem menyediakan 12 komponen bahan baku & kemasan awal (`DEFAULT_INGREDIENTS`: `Daun Teh Hitam`, `Bubuk Matcha Jepang`, `Gula Cair`, `Susu Segar`, `Sirup Buah Mangga/Leci`, `Es Batu`, `Cup Plastik M/L`, `Kentang Beku / Snack`, `Roti Gandum & Topping`, serta 3 jenis kantong kresek `Plastik Kresek 1 Cup`, `Plastik Kresek 21 (2-4 Cup)`, dan `Plastik Kresek 28 (5-7 Cup)`), dan admin dapat menambah bahan baku kustom baru beserta batas peringatan stok minimum (`minStockThreshold`).

Berikut adalah potongan kode aktual fungsi perhitungan takaran varian (`calculateRecipeIngredientQty`) dan pemotongan otomatis BOM beserta kemasan kresek (`decrementIngredientsForOrder`) pada [`lib/store.ts`](file:///d:/TEHRAJA/teh-raja/lib/store.ts):

```typescript
// Potongan kode asli: lib/store.ts (Kalkulasi Resep BOM per Varian Minuman)
export function calculateRecipeIngredientQty(
    recipeItem: RecipeItem,
    cartItem: CartItem,
    ingredients: Ingredient[] = []
): number {
    const matchedIng = ingredients.find(i => i.id === recipeItem.ingredientId);
    const ingName = matchedIng?.name || '';

    // Kemasan habis pakai (cup, sedotan, tutup, kresek) tetap 1x meski ukuran Large (L)
    const isDisposablePackaging =
        recipeItem.ingredientId === 'ing-cup' ||
        recipeItem.ingredientId.startsWith('ing-kresek') ||
        /\b(cup|sedotan|kresek|tutup|lid|botol|kemasan|plastik)\b/i.test(ingName);
    const sizeMultiplier = !isDisposablePackaging && cartItem.variants?.size === 'L' ? 1.5 : 1;

    let qty = recipeItem.quantity * sizeMultiplier * cartItem.quantity;

    const isSugarIngredient =
        recipeItem.ingredientId === 'ing-sugar' || /\bgula\b/i.test(ingName);
    if (isSugarIngredient && cartItem.variants?.sugar) {
        const sugarLvl = parseInt(cartItem.variants.sugar.replace('%', ''));
        if (!isNaN(sugarLvl)) qty = qty * (sugarLvl / 100);
    }

    const isIceIngredient =
        recipeItem.ingredientId === 'ing-ice' || /\bes\s*batu\b/i.test(ingName);
    if (isIceIngredient) {
        if (cartItem.variants?.temperature === 'panas' || cartItem.variants?.ice === 'no-ice') {
            qty = 0;
        } else if (cartItem.variants?.ice === 'less') {
            qty = Math.ceil(qty * 0.5);
        } else if (cartItem.variants?.ice === 'extra') {
            qty = Math.ceil(qty * 1.5);
        }
    }

    return Math.round(qty * 100) / 100;
}
```

Ketika transaksi kasir diselesaikan, sistem mengeksekusi `decrementIngredientsForOrder(items, products)` untuk memotong setiap bahan baku pada resep produk sekaligus memotong alokasi kantong plastik kresek berdasarkan jumlah total *cup* minuman (`countOrderCupQuantity` & `calculateKresekForCupCount`), dan apabila pesanan dibatalkan (*cancelled*), sistem memanggil `restoreIngredientsForOrder` untuk mengembalikan seluruh bahan baku dan plastik kresek tersebut ke gudang. Untuk mencegah penjualan menu yang bahan bakunya kosong, fungsi `getInsufficientBomIngredients` mengevaluasi kecukupan seluruh akumulasi bahan baku keranjang sebelum transaksi dapat dibayar.

**d. Implementasi Pembukuan Keuangan, Rekening Toko & Bukti Kehadiran PKL**
Pada tab **Laba Rugi & Kas** di [`app/admin/page.tsx`](file:///d:/TEHRAJA/teh-raja/app/admin/page.tsx), sistem memadukan data pemasukan transaksi valid, pengeluaran kas kecil laci (`kas_laci`), pengeluaran belanja bahan (`Restock PO`), serta fitur **Rekening Toko** (`useStoreAccountStore`) untuk memantau saldo modal kerja tersedia dan memblokir pencatatan restok dari rekening apabila saldo tidak mencukupi. Seluruh laporan dapat disaring berdasarkan tanggal maupun nomor *shift* (`Shift 1`, `Shift 2`, dst.) dan diekspor menjadi dokumen PDF ([`components/ReportGenerator.tsx`](file:///d:/TEHRAJA/teh-raja/components/ReportGenerator.tsx)) atau Excel (`.xlsx`). Selain itu, tab **Logbook PKL** ([`components/PklLogbookPanel.tsx`](file:///d:/TEHRAJA/teh-raja/components/PklLogbookPanel.tsx)) turut terintegrasi untuk mendokumentasikan catatan presensi dan aktivitas harian PKL sesuai Formulir F-06.

### 3.4.3 Pengujian
Mengacu pada metode evaluasi perangkat lunak POS dan BOM dalam referensi jurnal [1], [2], [4], pengujian dilakukan menggunakan **Black-Box Testing** dengan sepuluh skenario uji (*test case*) yang berfokus pada kesesuaian input dan output antarmuka di gerai mitra. Hasil pengujian dirangkum pada **Tabel 3.7**.

**Tabel 3.7** Hasil Pengujian Fungsional Sistem POS dan Inventori BOM (*Black-Box Testing*)

| Kode Uji | Fitur / Skenario Uji | Prosedur Pengujian | Hasil yang Diharapkan | Hasil Aktual | Kesimpulan |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **TC-01** | **Autentikasi Staf & Proteksi Rute** | Mengetuk logo 5x (`SecretStaffModal`) dan login akun kasir/admin, serta menguji akses URL `/pos` atau `/admin` tanpa login. | Staf masuk ke modul sesuai hak akses; akses langsung tanpa login dialihkan (*redirect*) keluar dari rute staf. | Login sukses sesuai peran dan rute tanpa sesi otomatis terlindungi. | **Valid** |
| **TC-02** | **Buka Shift & Rekap Tutup Shift Kasir** | Membuka *shift* kasir di `/pos` dengan modal awal Rp100.000, mencatat beberapa transaksi + kas keluar Rp15.000, lalu menutup *shift*. | `ShiftSummaryModal` menghitung tepat *Expected Cash* (Modal + Penjualan Tunai − Kas Keluar) serta selisih kas aktual. | Rekonsiliasi *Expected Cash* dan isolasi antar sesi *shift* tampil akurat. | **Valid** |
| **TC-03** | **Transaksi POS 1 Layar & Varian Minuman** | Memilih menu *Royale Milk Tea* ukuran `L`, level gula `50%`, *Less Ice*, lalu membayar tunai di `/pos` dan mengubah status antrean racikan. | Harga `L` terhitung benar, kembalian tampil tepat, dan status antrean dapat diproses hingga *Selesai* di layar `/pos`. | Kalkulasi harga, kembalian, dan pengelolaan antrean berjalan lancar dalam 1 layar. | **Valid** |
| **TC-04** | **Cetak Struk Termal Bluetooth ESC/POS** | Menyelesaikan pembayaran di `/pos`, lalu menekan tombol cetak struk Bluetooth pada `ReceiptModal` dan cetak browser 58mm. | Printer termal mencetak struk lengkap berisi daftar item, varian, label kemasan kresek, total, dan kembalian. | Data terkirim via *Web Bluetooth* chunking 100 *byte* dan struk tercetak terbaca jelas. | **Valid** |
| **TC-05** | **Pengaturan Resep Produk BOM & Pembatasan Stok** | Menambahkan/mengubah resep *Royale Milk Tea* di tab Menu & Resep BOM `/admin`, lalu menurunkan stok salah satu bahan di bawah takaran 1 porsi. | Relasi resep tersimpan ke produk dan produk otomatis berstatus **BAHAN HABIS** sehingga tidak dapat dipesan. | Kartu menu menampilkan penanda habis dan checkout terblokir otomatis. | **Valid** |
| **TC-06** | **Pemotongan Stok Bahan Baku BOM Otomatis** | Membeli 2 *cup Royale Milk Tea* ukuran Medium gula 100% (resep: 10g teh, 100ml susu, 30ml gula, 1 es, 1 *cup*), lalu memeriksa saldo di `/admin`. | Saldo `Daun Teh Hitam` berkurang $20\text{ gram}$, `Susu Segar` $-200\text{ ml}$, `Gula Cair` $-60\text{ ml}$, `Es Batu` & `Cup` $-2\text{ pcs}$, dan `Kresek 21` $-1\text{ pcs}$. | Seluruh pengurangan bahan mentah dan plastik kresek cocok 100% dengan hitungan manual. | **Valid** |
| **TC-07** | **Faktor Pengali Large (L) & *Rollback* Pembatalan** | Membeli 1 *cup* minuman ukuran `L` (dengan sedotan) dan 1 *snack*, kemudian membatalkan (*cancel*) pesanan tersebut di tab Pesanan POS `/admin`. | Bahan cair/bubuk *Large* dikali $1{,}5\times$ sedangkan *cup* & sedotan tetap $1\times$; *snack* tidak dihitung *cup*; saat dibatalkan seluruh stok kembali utuh. | Pengali varian dan restorasi saldo BOM (`restoreIngredientsForOrder`) bekerja presisi. | **Valid** |
| **TC-08** | **Restock PO Suplier & Audit Stock Opname** | Menginput pembelian stok baru di `/admin` dibayar via Rekening Toko (termasuk uji saldo kurang), lalu mencatat penyesuaian *Stock Opname* fisik. | Restok ditolak saat saldo rekening kurang; saat valid, saldo bahan bertambah dan *Stock Opname* merekam selisih di `opnameLogs`. | Proteksi saldo modal, penambahan stok PO, dan log selisih *opname* berfungsi benar. | **Valid** |
| **TC-09** | **Ketahanan Mode *Offline-First* & Sinkronisasi** | Memutus koneksi internet perangkat kasir, memproses 3 transaksi di `/pos`, lalu mengaktifkan internet kembali pada database $>100$ transaksi. | Pesanan tetap tersimpan di IndexedDB saat *offline*, struk tetap tercetak, dan antrean terkirim lengkap ke Firebase RTDB saat *online*. | Nol pesanan hilang; seluruh pesanan dan pengurangan BOM tersinkron ke cloud. | **Valid** |
| **TC-10** | **Laporan Laba Rugi, Filter Shift & Ekspor File** | Memfilter tab *Dashboard* & *Laba Rugi & Kas* per tanggal dan per sesi *shift*, lalu mengekspor laporan PDF dan Excel (`.xlsx`). | Angka omzet, pengeluaran, dan laba bersih terfilter akurat per *shift*, serta berkas PDF dan `.xlsx` terunduh rapi. | Filter multi-*shift* serta hasil unduhan PDF dan Excel sesuai data transaksi. | **Valid** |

*Sumber: Log pengujian fungsional sistem di gerai Kedai Istana Teh Raja (2026).*

## 3.5 Kendala dan Tindakan Perbaikan
Sepanjang perancangan dan pemasangan sistem di gerai Kedai Teh Raja, beberapa hambatan teknis maupun jadwal muncul di lapangan lalu langsung diselesaikan sebagai berikut. Awalnya layar antrean minuman dibuat terpisah dari menu kasir. Saat diuji di toko, petugas tunggal yang sedang sibuk justru kerepotan bolak-balik layar. Karena itu panel **Antrean & Struk** ditarik masuk ke satu tampilan `/pos` supaya input pesanan sampai ubah status racikan selesai di tempat yang sama.

Hambatan kedua muncul ketika histori order melewati 100 baris di Firebase RTDB. Penggunaan kueri `limitToLast(100)` dengan kunci acak `nanoid` sempat membuat data pesanan terbaru terpotong sewaktu pembaruan dan hilang dari rekap sesi *shift*. Penanganannya dilakukan dengan memuat seluruh *node* `orders`, menambah penggabungan *anti-regress*, daftar tunda lokal `pendingOrderIds`, dan fungsi rekonsiliasi sesi `tryReconcileClosedSessions` di [`components/FirebaseSync.tsx`](file:///d:/TEHRAJA/teh-raja/components/FirebaseSync.tsx). Berikutnya, pemanggilan langsung API `Notification` pada mode *Standalone PWA* di beberapa ponsel menimbulkan galat layar, sementara barang kemasan tambahan ikut terhitung $1{,}5\times$ untuk varian *Large*. Keduanya dibereskan lewat pengecekan `typeof Notification !== "undefined"`, penyediaan [`app/error.tsx`](file:///d:/TEHRAJA/teh-raja/app/error.tsx) sebagai pembersih cache `sw.js`, dan saringan nama kemasan sekali pakai pada `calculateRecipeIngredientQty`.

Di sisi non-teknis, Iterasi 1 dan Iterasi 2 bertabrakan dengan jadwal Ujian Tengah Semester (UTS) UNU Cirebon tanggal **23 November – 5 Desember 2026**. Solusinya diatur bersama Ibu Lavia Rosulia, S.H. melalui *shift* hadir yang luwes—masuk sesi pagi (`09:00–12:00`) atau siang (`13:00–16:00`) di luar jam ujian sehingga beban 20 jam per minggu tetap terpenuhi penuh.

---

# BAB IV
# HASIL, EVALUASI, DAN CAPAIAN PEMBELAJARAN

## 4.1 Hasil Project dan Luaran
Dari pengerjaan PKL Berbasis Project di Kedai Istana Teh Raja, luaran utama yang diserahkan meliputi aplikasi web kasir dan inventori BOM (**Web POS Teh Raja**) yang sudah lolos cek tipe TypeScript (`npx tsc --noEmit`), terpasang di gawai gerai dalam mode PWA *Offline-First*, dan tersambung ke Firebase Realtime Database. Kedua modul intinya—layar kasir `/pos` beserta cetak Bluetooth ESC/POS maupun panel admin BOM `/admin` untuk atur resep 12 bahan bawaan dan bahan tambahan, *Restock PO*, *Stock Opname*, Rekening Toko, dan ekspor laporan PDF/`.xlsx`—sudah berfungsi penuh. Seluruh kode sumber juga diunggah ke repositori Git (`https://github.com/JuxxxWildan10/teh-raja.git`), dilengkapi Buku Laporan PKL, Logbook Kehadiran F-06 (**44 hari / 147 jam** di lokasi mitra hingga 30 Desember 2026), Panduan Operasional staf, salindia presentasi, serta video demo aplikasi berdurasi 3–5 menit.

## 4.2 Evaluasi terhadap Target pada Lembar Kesepakatan Project
Ringkasan perbandingan antara rencana target yang disepakati pada Formulir F-02 dan F-05 10 unsur dengan realisasi fitur terpasang disajikan pada **Tabel 4.1**.

**Tabel 4.1** Evaluasi Realisasi Luaran Project terhadap Target Formulir F-02 dan F-05

| No | Target Luaran yang Direncanakan (F-02 / F-05) | Realisasi Sistem yang Dicapai | Status Pencapaian |
| :---: | :--- | :--- | :---: |
| 1 | **Aplikasi Web POS berbasis PWA *Offline-First*** (tetap beroperasi saat internet mati/lambat). | Implementasi `public/manifest.json`, Service Worker (`sw.js`), penyimpanan lokal **IndexedDB** (`idb-keyval`), serta antrean sinkronisasi otomatis ke Firebase RTDB (`FirebaseSync.tsx`). | **Tercapai (100%)** |
| 2 | **Modul Kasir POS Terpadu (`/pos`)** untuk kasir merangkap *barista* (antrean racikan, varian, Tunai/QRIS, kembalian, shift kas kecil, cetak struk Bluetooth). | Halaman `/pos` 1 layar memuat `VariantModal`, penomoran pelanggan, *Hold Order*, laci antrean racikan 3 tab, buka/tutup multi-*shift* & *Petty Cash*, pembayaran Tunai/QRIS/Transfer, dan cetak Bluetooth ESC/POS (`lib/printer.ts`). | **Tercapai (100%)** |
| 3 | **Modul Admin & Manajemen Inventori BOM (`/admin`)** (resep per *cup*, pemotongan otomatis, *Stock Opname*, *Restock PO*, laporan laba rugi). | Panel `/admin` menyediakan CRUD menu & editor resep BOM, pemotongan & *rollback* otomatis (`useInventoryStore`) + plastik kresek per *cup*, *Stock Opname*, *Restock PO* suplier, Rekening Toko, dan laporan Laba Rugi (ekspor PDF/`.xlsx`). | **Tercapai (100%)** |
| 4 | **Dokumen Laporan PKL, Panduan Sistem (*User Manual*), & Bukti Serah Terima (F-08/F-09)**. | Buku Laporan PKL terstruktur Bab I–V berstandar sitasi IEEE, dokumen Logbook F-06 (44 hari / 147 jam), panduan operasional staf, serta serah terima tepat waktu ≤ 31 Desember 2026. | **Tercapai (100%)** |

*Sumber: Evaluasi realisasi terhadap Lembar Kesepakatan Project Formulir F-05 (2026).*

## 4.3 Manfaat bagi Mitra dan Keterbatasan

### 4.3.1 Manfaat Nyata bagi Mitra Kedai Istana Teh Raja
Kehadiran aplikasi ini membawa perubahan praktis di meja depan. Staf yang bekerja sendirian tidak perlu lagi menulis rincian rasa pesanan di kertas atau menjumlah uang dengan kalkulator karena semua beres di satu perangkat: menerima bayar, melihat antrean racikan, mengecek ukuran plastik kresek, sampai mencetak struk. Pengendalian bahan baku juga jauh lebih tertib karena tiap minuman terjual langsung mengurangi gram atau mililiter bahan dan kemasan sesuai resep BOM, dilengkapi penanda stok kritis dan pencatatan *Stock Opname* [1]. Di akhir hari, uang modal awal, kas kecil laci, saldo Rekening Toko, serta laba bersih tiap *shift* langsung muncul otomatis.

### 4.3.2 Keterbatasan Sistem pada Lingkup PKL Saat Ini
Meski target F-05 telah terpenuhi, ada tiga batas wajar sistem yang masih perlu diperhatikan. Pembayaran QRIS memang sudah menampilkan kode nominal pesanan, tetapi tanda lunas tetap harus ditekan manual oleh kasir sesudah mengecek notifikasi masuk di gawai *merchant*. Selain itu, ketepatan saldo digital bahan baku sangat bergantung pada kedisiplinan staf menakar sesuai resep standar dan ketertiban menginput belanja baru maupun hasil *Stock Opname* [1]. Peringatan stok menipis juga masih memakai angka batas statis (`minStockThreshold`) dan belum membaca tren penjualan historis otomatis.

## 4.4 Refleksi Kompetensi dan Capaian Pembelajaran
Menjalani PKL langsung di Kedai Teh Raja melatih tiga kemampuan utama mahasiswa. Pertama, belajar menggali persoalan nyata di gerai kecil—khususnya beban kerja ganda kasir dan putusnya pencatatan bahan baku—lalu menuangkannya menjadi spesifikasi aplikasi tepat guna [4], [5]. Kedua, mempraktikkan pengembangan web modern di kondisi nyata memakai PWA *Offline-First*, Zustand dengan IndexedDB, Firebase Realtime Database, dan integrasi cetak *Web Bluetooth ESC/POS* [2], [3], [8]. Ketiga, menerjemahkan komposisi resep minuman ke model pemotongan stok BOM dinamis lengkap dengan batas *limiting factor* dan pemulihan saldo saat order dibatalkan [1].

---

# BAB V
# PENUTUP

## 5.1 Kesimpulan
Dari seluruh proses observasi, rancang bangun, pemasangan di gerai, serta uji coba sepuluh skenario fitur di **Kedai Istana Teh Raja**, ada tiga simpulan pokok yang menjawab rumusan masalah project:
1. Modul kasir digital (`/pos`) dapat membantu pekerjaan petugas tunggal **kasir sekaligus barista**. Menyatukan pilihan menu, variasi ukuran dan gula/es, nomor urut pembeli, antrean racikan tiga status dalam satu halaman, pembayaran Tunai/QRIS/Transfer, dan cetak struk Bluetooth ESC/POS (`lib/printer.ts`) membuat pelayanan jauh lebih sigap dibanding catatan kertas sebelumnya [4], [5].
2. Pengaturan bahan baku **Bill of Materials (BOM)** berhasil dijalankan lewat halaman `/admin` dan *store* `useInventoryStore` (`lib/store.ts`). Setiap pembelian otomatis memotong bahan mentah (teh, matcha, gula cair, susu, sirup, es batu) dan kemasan (*cup*, sedotan, berikut kantong kresek sesuai jumlah *cup*), menutup menu yang bahannya habis via cek *limiting factor* [1], mengembalikan saldo jika order dibatalkan, serta mendukung *Stock Opname* dan belanja pemasok.
3. Rekapitulasi kas harian—dari buka/tutup *shift*, biaya *Petty Cash*, Rekening Toko, hingga ekspor laporan Laba Rugi berformat PDF atau `.xlsx`—telah berjalan otomatis. Fondasi PWA *Offline-First* lewat `manifest.json`, `sw.js`, IndexedDB, dan sinkronisasi Firebase RTDB menjaga gerai tetap melayani transaksi saat koneksi internet padam [2], [3], dan seluruh sepuluh skenario uji *Black-Box Testing* terverifikasi 100% valid [1], [2], [4].

## 5.2 Saran
Untuk menjaga keberlanjutan penggunaan di **Kedai Istana Teh Raja**, staf disarankan melakukan audit *Stock Opname* rutin minimal tiap akhir pekan agar selisih kecil akibat tumpahan atau takaran tangan tetap terkoreksi. Pengelola juga sebaiknya memakai Google Chrome di tablet/ponsel yang sudah memasang PWA serta rutin menginput belanja bahan di menu *Restock PO* agar saldo Rekening Toko dan laporan Laba Rugi selalu cocok. Bagi **Program Studi Teknik Informatika FIKOM UNU Cirebon**, studi penerapan BOM di web luring ini dapat dipakai sebagai contoh nyata pengembangan sistem informasi UMKM di mata kuliah terkait. Sedangkan untuk **pengembangan lanjutan**, sistem bisa ditingkatkan dengan *webhook* konfirmasi QRIS otomatis dari penyedia pembayaran serta fitur peramalan kebutuhan belanja (*demand forecasting*) berbasis riwayat penjualan POS untuk menentukan titik pesan ulang secara adaptif [1].

---

# DAFTAR PUSTAKA
*(Disusun menggunakan Gaya Sitasi IEEE berdasarkan Jurnal Referensi Asli dan Dokumentasi Teknis Resmi)*

[1] P. A. Himawan and S. Kusumadewi, "Implementasi Bill of Materials Pada Sistem Point of Sale Untuk Manajemen Stok Berbasis Bahan Baku di Industri Kuliner," *Jurnal Pendidikan, Sains dan Teknologi (Edusaintek)*, vol. 13, no. 1, pp. 223–232, 2026, doi: 10.47668/edusaintek.v13i1.2260.

[2] I. D. Prayudha, M. A. Irwansyah, and H. Anra, "Rancang Bangun Aplikasi Point of Sale (POS App) Berbasis Progressive Web App untuk Usaha Mikro Kecil dan Menengah," *JUSTIN (Jurnal Sistem dan Teknologi Informasi)*, vol. 12, no. 2, pp. 330–337, Apr. 2024, doi: 10.26418/justin.v12i2.76824.

[3] N. M. Adelin, M. A. Muhammad, P. B. Wintoro, and K. Akhir, "Implementasi Progressive Web Apps (PWA) untuk Meningkatkan Kinerja dan Performa Situs Maritimepreneur," *JITET (Jurnal Informatika dan Teknik Elektro Terapan)*, vol. 12, no. 1, pp. 655–663, Jan. 2024, doi: 10.23960/jitet.v12i1.3904.

[4] V. Widiyanti and R. Tisnawati, "Perancangan Sistem Informasi Point of Sale di PT. Abercode Software Berbasis Web," *Jurnal Sosial dan Teknologi (SOSTECH)*, vol. 4, no. 10, pp. 838–850, Okt. 2024.

[5] M. Arman and R. Maberur, "Perancangan Aplikasi Point Of Sales Pada Toko Cahaya Purnama Soppeng," *Jurnal Ilmiah Sistem Informasi dan Teknik Informatika (JISTI)*, vol. 5, no. 1, pp. 43–50, Apr. 2022.

[6] Vercel Inc., "Next.js App Router Documentation," *Next.js Official Docs*, 2025. [Online]. Tersedia: https://nextjs.org/docs

[7] Google LLC, "Firebase Realtime Database Documentation," *Firebase Documentation*, 2025. [Online]. Tersedia: https://firebase.google.com/docs/database

[8] W3C Web Bluetooth Community Group, "Web Bluetooth Specification," *World Wide Web Consortium (W3C)*, 2024. [Online]. Tersedia: https://webbluetoothcg.github.io/web-bluetooth/

---

# LAMPIRAN
*(Disusun sesuai Tabel 5.1 Struktur Lampiran Kode A–H Buku Pedoman PKL Edisi Revisi I FIKOM UNU Cirebon. Sesuai ketentuan Bab VII & Lampiran 1, Formulir F-08 Penilaian Pembimbing Lapangan bersifat tertutup dan tidak dilampirkan dalam laporan.)*

## Lampiran A: Surat Penerimaan PKL dari Mitra (Formulir F-04)

| Komponen Surat Penerimaan (F-04) | Keterangan Resmi dari Mitra |
| :--- | :--- |
| **Instansi / Mitra Penerima** | Kedai Istana Teh Raja (`2XVC+5Q3, Siandong, Kec. Larangan, Kabupaten Brebes, Jawa Tengah 52262`) |
| **Mahasiswa Diterima** | M. Yarzuq Wildani (`NIM. 0402231058` — Program Studi Teknik Informatika `MTI36`) |
| **Periode Pelaksanaan di Mitra** | 9 November 2026 s.d. 30 Desember 2026 *(Penyerahan F-08 & F-09 paling lambat 31 Desember 2026)* |
| **Pola Kehadiran** | Paruh Waktu (Senin – Sabtu, 3–4 jam/hari; disesuaikan fleksibel pada masa UTS 23 Nov – 5 Des 2026) |
| **Pembimbing Lapangan (PL)** | Lavia Rosulia, S.H. (`Divisi Operasional · HP: 085328782341`) |
| **Status Dokumen Fisik** | Diterbitkan dan ditandatangani resmi oleh pimpinan/pejabat mitra (`18 November 2026`). |

---

## Lampiran B: Lembar Kesepakatan Project yang Ditandatangani (Formulir F-05 — Format 10 Unsur Revisi I)

| No | Unsur Kesepakatan Project (F-05 Revisi I) | Isian Resmi Kesepakatan Mahasiswa, Mitra & DPP |
| :---: | :--- | :--- |
| **1** | **Latar Persoalan Mitra** | 1. Staf kasir merangkap *barista* (*single operator*) kesulitan dan lambat mencatat pesanan, kustomisasi varian (gula/es/ukuran), serta antrean pada jam sibuk.<br/>2. Pemakaian bahan baku mentah (*teh, matcha, gula, susu, sirup, es, cup, sedotan, kresek*) tidak sempat dicatat manual per racikan sehingga memicu selisih stok dan bahan habis mendadak.<br/>3. Rekapitulasi keuangan harian (modal awal kasir, kas kecil, dan laba kotor) masih manual di buku catatan dan rawan salah hitung saat tutup toko. |
| **2** | **Tujuan Project** | Membangun aplikasi web POS berbasis PWA *Offline-First* yang mengintegrasikan terminal kasir satu layar (`/pos`) dan manajemen inventori bahan baku berbasis *Bill of Materials* (`/admin`) untuk mempercepat layanan, menertibkan stok bahan mentah, dan mengotomatisasi laporan kas/laba rugi Kedai Teh Raja. |
| **3** | **Ruang Lingkup (Termasuk yang Tidak Dikerjakan)** | **Cakupan Dikerjakan:** PWA *Offline-First* (`sw.js` + IndexedDB + Firebase RTDB), Modul Kasir `/pos` (varian, antrean 3 tab, buka/tutup *shift*, *petty cash*, Tunai/QRIS, cetak Bluetooth ESC/POS), Modul Admin `/admin` (resep BOM, potong/rollback stok & kresek otomatis, *Stock Opname*, *Restock PO*, Rekening Toko, ekspor laporan PDF/`.xlsx`), serta proteksi akses *Tap Logo 5x*.<br/>**Tidak Dikerjakan:** Integrasi *webhook* QRIS *payment gateway* otomatis perbankan, modul perpajakan akuntansi korporat, serta fitur riset lanjutan (`isAdvancedUnlocked`) di luar lingkup PKL. |
| **4** | **Luaran dan Kriteria Keberhasilan** | 1. Web App POS PWA *Offline-First* (lolos uji *offline* & sinkron Firebase RTDB).<br/>2. Modul POS `/pos` & cetak struk Bluetooth ESC/POS (lolos 10 skenario uji *Black-Box* 100% Valid).<br/>3. Modul BOM `/admin` memotong gram/ml/pcs bahan & kresek tepat 100% sesuai rumus resep.<br/>4. Buku Laporan PKL, Panduan Sistem (*User Manual*), Video Demo 3–5 menit, dan Repositori Git. |
| **5** | **Teknologi / Metode** | **Metode:** *Agile / Iterative SDLC* (Observasi, UML & JSON Design, Iterasi Kode 4 tahap, *Black-Box Testing*, *User Training*).<br/>**Teknologi:** Next.js 16 (App Router), React, TypeScript, Tailwind CSS, Zustand + IndexedDB (`idb-keyval`), Firebase Realtime Database, Service Worker PWA, dan *Web Bluetooth API* (ESC/POS). |
| **6** | **Lingkup Tugas Setiap Anggota** | Pelaksanaan **Perorangan / Individu** atas nama **M. Yarzuq Wildani (`0402231058`)** yang bertanggung jawab penuh atas observasi proses bisnis, perancangan UML & skema data, pengkodean frontend/state/BOM/PWA, pengujian *Black-Box*, pelatihan staf, hingga penyusunan dokumentasi akhir. |
| **7** | **Jadwal Hadir & Penyesuaian Jam UTS** | **Periode Mitra:** 9 November – 30 Desember 2026 (Paruh Waktu Senin–Sabtu, 09:00–13:00 atau 13:00–16:00 WIB, 3–4 jam/hari; **44 hari / 147 jam**).<br/>**Penyesuaian Jam UTS (23 November – 5 Desember 2026):** Kehadiran di gerai mitra disesuaikan secara fleksibel pada sesi pagi (`09:00–12:00`) atau siang (`13:00–16:00`) di luar jam Ujian Tengah Semester UNU Cirebon sehingga porsi 20 jam/minggu tetap terpenuhi penuh. Libur Nasional: 25 Desember 2026. |
| **8** | **Akses Data dan Fasilitas dari Mitra** | Mitra menyediakan akses data daftar menu & harga jual, standar gramasi takaran resep per *cup*, saldo awal bahan baku, akses pengujian di perangkat kasir/tablet & printer termal Bluetooth gerai, serta pendampingan langsung selama operasional konter. |
| **9** | **Kerahasiaan dan Kepemilikan Luaran** | Kedai Istana Teh Raja memperoleh hak penuh penggunaan perangkat lunak pada operasional gerai; mahasiswa menjaga kerahasiaan data transaksi/omzet mitra sesuai regulasi pelindungan data serta berhak mempublikasikan laporan akademik dan melanjutkan pengembangan untuk Skripsi. |
| **10** | **Bentuk Serah Terima Hasil** | Penyerahan sistem aplikasi Web POS terpasang di perangkat mitra, akses repositori GitHub dan akun Firebase RTDB mitra, Panduan Penggunaan (*User Manual*), serta Berita Acara Penyelesaian & Serah Terima (**Formulir F-08 & F-09**) paling lambat 31 Desember 2026. |

**Pengesahan Lembar Kesepakatan Project (F-05):** Disetujui pada **16 November 2026** (sebelum batas 20 November 2026) dengan penandatanganan tiga pihak: Pembimbing Lapangan (**Lavia Rosulia, S.H.**), **Dosen Pembimbing PKL**, dan Mahasiswa (**M. Yarzuq Wildani**).

---

## Lampiran C: Rekap dan Logbook Kehadiran serta Kegiatan Harian PKL (Formulir F-06 — 44 Hari Kerja / 147 Jam)

**A. Tabel Rekapitulasi Kehadiran Mingguan (Minggu I – VIII)**

| Minggu | Rentang Tanggal | Jumlah Hari Hadir | Uraian Singkat Capaian Mingguan di Lokasi Mitra | Akumulasi Jam | Paraf PL (Lavia Rosulia, S.H.) |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **I** | 9 – 14 Nov 2026 | 6 Hari (Sen–Sab) | Orientasi lingkungan kerja Kedai Istana Teh Raja, observasi alur kerja kasir merangkap *barista*, serta pengukuran takaran resep bahan baku (BOM) per *cup*. | 20 Jam | *Terverifikasi* |
| **II** | 16 – 21 Nov 2026 | 6 Hari (Sen–Sab) | Penandatanganan **Formulir F-05**, perancangan UML (*Use Case*, *Activity Diagram*, *Flowchart*), skema JSON Firebase RTDB, serta *Wireframe* UI/UX POS & BOM. | 20 Jam | *Terverifikasi* |
| **III** | 23 – 28 Nov 2026 *(UTS)* | 6 Hari (Sen–Sab) | Inisialisasi Next.js 16 & TypeScript, implementasi `lib/store.ts` (Zustand + IndexedDB *Offline-First*), katalog menu, otentikasi staf, dan `VariantModal`. | 20 Jam | *Terverifikasi* |
| **IV** | 30 Nov – 5 Des 2026 *(UTS)* | 6 Hari (Sen–Sab) | Implementasi mesin *Bill of Materials* (`useInventoryStore`): rumus pemotongan bahan otomatis per varian, *rollback* pembatalan, aturan kemasan kresek, dan validasi stok kritis. | 20 Jam | *Terverifikasi* |
| **V** | 7 – 12 Des 2026 | 6 Hari (Sen–Sab) | Pembangunan Terminal Kasir POS 1 layar (`/pos`), pembayaran Tunai/QRIS, Laci Antrean Racikan 3 Tab, Buka/Tutup *Shift*, Kas Kecil, dan cetak struk *Web Bluetooth* ESC/POS. | 20 Jam | *Terverifikasi* |
| **VI** | 14 – 19 Des 2026 | 6 Hari (Sen–Sab) | Pembangunan Panel Admin (`/admin`): *Dashboard* KPI, Editor Resep BOM, *Restock PO* Suplier, *Stock Opname* Fisik, Rekening Toko & Laba Rugi, serta `FirebaseSync` & PWA. | 20 Jam | *Terverifikasi* |
| **VII** | 21 – 26 Des 2026* | 5 Hari (Sen–Sab) | Proteksi akses rahasia **Tap Logo 5x (`SecretStaffModal`)**, pengujian fungsional *Black-Box Testing* POS & BOM bersama kasir mitra, serta pelatihan staf (*User Training*). | 17 Jam | *Terverifikasi* |
| **VIII** | 28 – 30 Des 2026 | 3 Hari (Sen–Rab) | Penyusunan Buku Panduan (*User Manual*), verifikasi akhir **Formulir F-06**, evaluasi PL, dan serah terima perangkat lunak di lokasi mitra *(F-08/F-09 tgl 31 Des)*. | 10 Jam | *Terverifikasi* |
| **Total** | **9 Nov – 30 Des 2026** | **44 Hari Kerja** | **Seluruh target luaran F-05 tuntas 100% (Melampaui syarat min. 105 jam mitra & 135 jam total PKL)** | **147 Jam** | **Valid (100%)** |

*\*Catatan: Jumat, 25 Desember 2026 merupakan Hari Libur Nasional; 23 Nov–5 Des 2026 jam kehadiran disesuaikan dengan jadwal UTS; kegiatan aktif mitra diakhiri 30 Des 2026 dan 31 Des 2026 merupakan batas administratif penyerahan Form F-08 (tertutup) dan F-09.*

**B. Tabel Rincian Logbook Kehadiran dan Kegiatan Harian PKL (Formulir F-06 Lengkap)**

| Hari Ke | Mgg | Hari, Tanggal | Jam Hadir | Durasi | Tahapan | Uraian Kegiatan Harian & Bukti Luaran di Lokasi Mitra | Status | Paraf PL |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: |
| **1** | I | Senin, 9 Nov 2026 | 09:00–13:00 | 4 Jam | Observasi & Analisis | Penerimaan resmi mahasiswa PKL oleh Pembimbing Lapangan (Ibu Lavia Rosulia, S.H.), pengenalan profil Kedai Istana Teh Raja, serta orientasi SOP operasional gerai. *(Luaran: Berita acara orientasi mitra)* | Hadir | ✓ Paraf |
| **2** | I | Selasa, 10 Nov 2026 | 09:00–12:00 | 3 Jam | Observasi & Analisis | Observasi langsung alur pelayanan staf kasir yang merangkap sebagai *barista* (*single operator*) saat melayani antrean pesanan dan peracikan minuman. *(Luaran: Catatan analisis workflow kasir-barista)* | Hadir | ✓ Paraf |
| **3** | I | Rabu, 11 Nov 2026 | 13:00–16:00 | 3 Jam | Observasi & Analisis | Mendampingi operasional jam sibuk (*rush hour*) siang-sore untuk mengidentifikasi kendala pencatatan manual kustomisasi varian minuman (ukuran *cup*, level gula, level es). *(Luaran: Daftar kendala pencatatan manual)* | Hadir | ✓ Paraf |
| **4** | I | Kamis, 12 Nov 2026 | 09:00–13:00 | 4 Jam | Observasi & Analisis | Inventarisasi seluruh daftar menu minuman Kedai Istana Teh Raja beserta harga jual ukuran Medium (`M`) dan Large (`L`) serta aturan paket *bundling*. *(Luaran: Tabel master menu & harga)* | Hadir | ✓ Paraf |
| **5** | I | Jumat, 13 Nov 2026 | 13:00–16:00 | 3 Jam | Observasi & Analisis | Pengukuran dan pencatatan takaran resep bahan baku mentah (*Bill of Materials*) per *cup* bersama *barista*: gramasi daun teh, ml gula, susu, es batu, *cup*, dan kantong kresek. *(Luaran: Dokumen standar resep BOM 9 bahan utama)* | Hadir | ✓ Paraf |
| **6** | I | Sabtu, 14 Nov 2026 | 09:00–12:00 | 3 Jam | Observasi & Analisis | Observasi proses pencatatan buku kas harian, modal awal laci kasir, pengeluaran kas kecil (*petty cash*), dan evaluasi selisih stok fisik akhir pekan. *(Luaran: Rekap masalah selisih stok & pembukuan kas)* | Hadir | ✓ Paraf |
| **7** | II | Senin, 16 Nov 2026 | 09:00–13:00 | 4 Jam | Perancangan Sistem | Diskusi perumusan solusi sistem POS & BOM bersama Pembimbing Lapangan serta penyusunan dan penandatanganan Lembar Kesepakatan Project (**Formulir F-05**). *(Luaran: Formulir F-05 disetujui PL & DPP)* | Hadir | ✓ Paraf |
| **8** | II | Selasa, 17 Nov 2026 | 09:00–12:00 | 3 Jam | Perancangan Sistem | Perancangan alur sistem (*Flowchart* POS & BOM), *Use Case Diagram*, dan *Activity Diagram* untuk aktor Kasir-Barista serta Administrator. *(Luaran: Diagram UML & Flowchart sistem)* | Hadir | ✓ Paraf |
| **9** | II | Rabu, 18 Nov 2026 | 13:00–16:00 | 3 Jam | Perancangan Sistem | Perancangan struktur basis data JSON NoSQL pada Firebase Realtime Database dan skema penyimpanan lokal IndexedDB untuk arsitektur *Offline-First*. *(Luaran: Skema struktur node JSON Firebase RTDB)* | Hadir | ✓ Paraf |
| **10** | II | Kamis, 19 Nov 2026 | 09:00–13:00 | 4 Jam | Perancangan Sistem | Pembuatan desain antarmuka (*Wireframe* UI/UX) terminal Kasir POS 1 layar dan panel Admin Inventori BOM yang ergonomis untuk layar tablet/smartphone kasir. *(Luaran: Desain Wireframe POS & Admin)* | Hadir | ✓ Paraf |
| **11** | II | Jumat, 20 Nov 2026 | 13:00–16:00 | 3 Jam | Perancangan Sistem | *Review* desain *Wireframe* bersama Pembimbing Lapangan dan staf kasir Kedai Teh Raja untuk memastikan tata letak tombol mudah dioperasikan saat meracik. *(Luaran: Persetujuan desain UI POS 1 layar)* | Hadir | ✓ Paraf |
| **12** | II | Sabtu, 21 Nov 2026 | 09:00–12:00 | 3 Jam | Perancangan Sistem | Pendampingan operasional akhir pekan di gerai sekaligus pengambilan foto produk minuman asli untuk aset visual katalog menu POS. *(Luaran: Aset foto produk teroptimasi)* | Hadir | ✓ Paraf |
| **13** | III | Senin, 23 Nov 2026 | 09:00–13:00 | 4 Jam | Implementasi POS | *(Penyesuaian UTS)* Inisialisasi project aplikasi menggunakan Next.js 16 (App Router), TypeScript, dan Tailwind CSS beserta konfigurasi koneksi Firebase Realtime Database (`lib/firebase.ts`). *(Luaran: Repositori project Next.js 16 aktif)* | Hadir | ✓ Paraf |
| **14** | III | Selasa, 24 Nov 2026 | 09:00–12:00 | 3 Jam | Implementasi POS | *(Penyesuaian UTS)* Implementasi arsitektur Global State Management Zustand (`lib/store.ts`) yang diintegrasikan dengan penyimpanan lokal IndexedDB (`idb-keyval`). *(Luaran: Modul Zustand Store Offline-First)* | Hadir | ✓ Paraf |
| **15** | III | Rabu, 25 Nov 2026 | 13:00–16:00 | 3 Jam | Implementasi POS | *(Penyesuaian UTS)* Penyusunan data master menu dan komposisi resep awal (`data/menu.ts`) sesuai hasil observasi takaran bahan baku di Kedai Istana Teh Raja. *(Luaran: File data master produk & resep BOM)* | Hadir | ✓ Paraf |
| **16** | III | Kamis, 26 Nov 2026 | 09:00–12:00 | 3 Jam | Implementasi POS | *(Penyesuaian UTS)* Pembangunan modul otentikasi staf (`useAuthStore`) dengan pembagian hak akses *role* Kasir serta Administrator. *(Luaran: Sistem login & proteksi hak akses)* | Hadir | ✓ Paraf |
| **17** | III | Jumat, 27 Nov 2026 | 13:00–16:00 | 3 Jam | Implementasi POS | *(Penyesuaian UTS)* Implementasi modal kustomisasi varian minuman (`VariantModal.tsx`): pilihan Ukuran Cup (`M`/`L`), Suhu (`Es`/`Panas`), Tingkat Gula (`0%`–`100%`), dan Level Es. *(Luaran: Komponen VariantModal dinamis)* | Hadir | ✓ Paraf |
| **18** | III | Sabtu, 28 Nov 2026 | 09:00–13:00 | 4 Jam | Implementasi POS | Uji coba awal pemilihan menu dan kustomisasi varian bersama staf kasir di gerai serta penyesuaian aturan promo paket *bundling* (3 Cup Medium Rp 10.000). *(Luaran: Kalkulasi otomatis paket bundling)* | Hadir | ✓ Paraf |
| **19** | IV | Senin, 30 Nov 2026 | 09:00–13:00 | 4 Jam | Implementasi BOM | *(Penyesuaian UTS)* Implementasi algoritma inti *Bill of Materials* (`useInventoryStore`): fungsi `calculateRecipeIngredientQty` untuk menghitung takaran bahan per varian ukuran dan level gula. *(Luaran: Fungsi kalkulasi gram/ml/pcs bahan)* | Hadir | ✓ Paraf |
| **20** | IV | Selasa, 1 Des 2026 | 09:00–12:00 | 3 Jam | Implementasi BOM | *(Penyesuaian UTS)* Implementasi fungsi `decrementIngredientsForOrder` dan `restoreIngredientsForOrder` untuk pemotongan stok bahan otomatis saat transaksi dan *rollback* saat batal. *(Luaran: Mekanisme potong & rollback stok BOM)* | Hadir | ✓ Paraf |
| **21** | IV | Rabu, 2 Des 2026 | 13:00–16:00 | 3 Jam | Implementasi BOM | *(Penyesuaian UTS)* Implementasi algoritma pemotongan kemasan kantong kresek otomatis berdasarkan jumlah *cup* dalam pesanan (`Kresek 1 Cup`, `Kresek 21`, & `Kresek 28`). *(Luaran: Logika potong stok kresek otomatis)* | Hadir | ✓ Paraf |
| **22** | IV | Kamis, 3 Des 2026 | 09:00–12:00 | 3 Jam | Implementasi BOM | *(Penyesuaian UTS)* Pembuatan fungsi *Limiting Factor Validation* (`getInsufficientBomIngredients`) untuk mencegah kasir memproses pesanan apabila salah satu bahan baku penyusun habis. *(Luaran: Validasi pengaman stok bahan kritis)* | Hadir | ✓ Paraf |
| **23** | IV | Jumat, 4 Des 2026 | 13:00–16:00 | 3 Jam | Implementasi BOM | *(Penyesuaian UTS)* Pengembangan antarmuka halaman katalog (`/menu`) dan keranjang belanja (`CartDrawer.tsx`) dengan indikator ketersediaan stok bahan baku secara langsung. *(Luaran: Katalog terintegrasi status stok BOM)* | Hadir | ✓ Paraf |
| **24** | IV | Sabtu, 5 Des 2026 | 09:00–13:00 | 4 Jam | Implementasi BOM | Simulasi dan verifikasi kesesuaian pemotongan gramasi bahan baku di sistem dengan pemakaian fisik bahan baku di bar Kedai Istana Teh Raja. *(Luaran: Verifikasi akurasi rumus pemotongan BOM)* | Hadir | ✓ Paraf |
| **25** | V | Senin, 7 Des 2026 | 09:00–13:00 | 4 Jam | Implementasi POS | Pembangunan halaman utama Terminal Kasir POS (`app/pos/page.tsx`) dengan tata letak 1 layar terpadu untuk meminimalkan perpindahan halaman bagi kasir-barista. *(Luaran: Antarmuka Terminal Kasir POS /pos)* | Hadir | ✓ Paraf |
| **26** | V | Selasa, 8 Des 2026 | 09:00–12:00 | 3 Jam | Implementasi POS | Implementasi modul pembayaran multi-metode (Tunai dengan tombol nominal cepat/*Quick Cash*, kalkulator uang kembalian otomatis, QRIS, dan Transfer). *(Luaran: Modul checkout & kalkulator kembalian)* | Hadir | ✓ Paraf |
| **27** | V | Rabu, 9 Des 2026 | 13:00–16:00 | 3 Jam | Implementasi POS | Pembuatan Laci Antrean Racikan 3 Tab (`Masuk`, `Sedang Diracik`, `Selesai`) di halaman POS untuk memudahkan kasir memantau urutan peracikan minuman. *(Luaran: Fitur Laci Antrean Racikan 3 Tab)* | Hadir | ✓ Paraf |
| **28** | V | Kamis, 10 Des 2026 | 09:00–13:00 | 4 Jam | Implementasi POS | Implementasi fitur Buka *Shift* Kasir (input modal awal laci), pencatatan pengeluaran kas kecil (*Petty Cash*), dan Tutup *Shift* (`ShiftSummaryModal.tsx`). *(Luaran: Modul Shift Kasir & rekonsiliasi kas)* | Hadir | ✓ Paraf |
| **29** | V | Jumat, 11 Des 2026 | 13:00–16:00 | 3 Jam | Implementasi POS | Pengembangan modul pencetakan struk kasir *thermal* via *Web Bluetooth API* dengan protokol perintah *byte* ESC/POS (`lib/printer.ts` & `ReceiptModal.tsx`). *(Luaran: Fitur cetak struk Bluetooth chunking)* | Hadir | ✓ Paraf |
| **30** | V | Sabtu, 12 Des 2026 | 09:00–12:00 | 3 Jam | Implementasi POS | Uji coba langsung pencetakan struk transaksi dari browser HP/tablet kasir ke perangkat *printer thermal* Bluetooth di gerai Kedai Istana Teh Raja. *(Luaran: Bukti cetak struk fisik transaksi)* | Hadir | ✓ Paraf |
| **31** | VI | Senin, 14 Des 2026 | 09:00–13:00 | 4 Jam | Implementasi BOM | Pembangunan Panel Admin (`app/admin/page.tsx`): *Dashboard* ringkasan KPI penjualan harian, grafik tren transaksi, dan kartu peringatan bahan baku kritis. *(Luaran: Tab Dashboard Admin & early-warning stok)* | Hadir | ✓ Paraf |
| **32** | VI | Selasa, 15 Des 2026 | 09:00–12:00 | 3 Jam | Implementasi BOM | Implementasi Tab Menu & Editor Resep BOM di halaman Admin untuk memudahkan pemilik kedai mengubah komposisi gramasi bahan baku per produk. *(Luaran: Modul CRUD Produk & Editor Resep BOM)* | Hadir | ✓ Paraf |
| **33** | VI | Rabu, 16 Des 2026 | 13:00–16:00 | 3 Jam | Implementasi BOM | Implementasi Tab Bahan Baku & Suplier: fitur pencatatan belanja bahan baku (*Restock Purchase Order*) dan fitur Audit *Stock Opname* Fisik. *(Luaran: Modul Restock PO & Audit Stock Opname)* | Hadir | ✓ Paraf |
| **34** | VI | Kamis, 17 Des 2026 | 09:00–12:00 | 3 Jam | Implementasi BOM | Implementasi Tab Laba Rugi & Kas: fitur Rekening Toko *Real-Time* (putar modal dari pendapatan untuk belanja restok bahan) serta ekspor laporan Excel/PDF. *(Luaran: Modul Rekening Toko & Laporan Laba Rugi)* | Hadir | ✓ Paraf |
| **35** | VI | Jumat, 18 Des 2026 | 13:00–16:00 | 3 Jam | Implementasi POS | Implementasi komponen sinkronisasi latar belakang (`FirebaseSync.tsx`) dan *Service Worker* PWA (`public/sw.js`) untuk *auto-flush* transaksi *offline* saat kembali *online*. *(Luaran: Sinkronisasi Offline-to-Online & PWA)* | Hadir | ✓ Paraf |
| **36** | VI | Sabtu, 19 Des 2026 | 09:00–13:00 | 4 Jam | Pengujian & Evaluasi | Instalasi aplikasi PWA pada perangkat smartphone/tablet operasional di Kedai Istana Teh Raja serta uji coba ketahanan mode *Offline* (Wi-Fi/data dimatikan). *(Luaran: PWA terpasang & lolos uji transaksi offline)* | Hadir | ✓ Paraf |
| **37** | VII | Senin, 21 Des 2026 | 09:00–13:00 | 4 Jam | Implementasi POS | Implementasi fitur keamanan akses staf melalui ketukan rahasia 5x pada logo (`SecretStaffModal.tsx`) dan fitur sakelar Buka/Tutup Kedai Online. *(Luaran: Proteksi akses staf & kontrol status kedai)* | Hadir | ✓ Paraf |
| **38** | VII | Selasa, 22 Des 2026 | 09:00–12:00 | 3 Jam | Pengujian & Evaluasi | Pelaksanaan pengujian fungsional *Black-Box Testing* bersama staf kasir dan Pembimbing Lapangan terhadap modul POS, pembayaran, dan cetak struk Bluetooth. *(Luaran: Hasil uji Black-Box modul POS 100% Valid)* | Hadir | ✓ Paraf |
| **39** | VII | Rabu, 23 Des 2026 | 13:00–16:00 | 3 Jam | Pengujian & Evaluasi | Pelaksanaan pengujian *Black-Box Testing* modul Inventori BOM: uji akurasi pemotongan resep otomatis, *rollback* batal pesanan, *Stock Opname*, dan *Restock PO*. *(Luaran: Hasil uji Black-Box modul BOM 100% Valid)* | Hadir | ✓ Paraf |
| **40** | VII | Kamis, 24 Des 2026 | 09:00–12:00 | 3 Jam | Pengujian & Evaluasi | Pelatihan penggunaan sistem (*User Training*) kepada kasir-barista dan pengelola Kedai Istana Teh Raja untuk operasional harian dan tutup *shift*. *(Luaran: Staf mitra mahir mengoperasikan POS & BOM)* | Hadir | ✓ Paraf |
| **41** | VII | Sabtu, 26 Des 2026 | 09:00–13:00 | 4 Jam | Pengujian & Evaluasi | Pendampingan penuh penggunaan sistem POS & BOM pada transaksi riil akhir pekan serta evaluasi performa sinkronisasi Firebase RTDB. *(Luaran: Rekap transaksi operasional riil akurat)* | Hadir | ✓ Paraf |
| **42** | VIII | Senin, 28 Des 2026 | 09:00–13:00 | 4 Jam | Dokumentasi & Serah Terima | Penyusunan Buku Panduan Penggunaan Sistem (*User Manual*) untuk kasir dan admin mitra serta finalisasi dokumentasi teknis laporan PKL. *(Luaran: Buku Panduan Operasional POS & BOM)* | Hadir | ✓ Paraf |
| **43** | VIII | Selasa, 29 Des 2026 | 09:00–12:00 | 3 Jam | Dokumentasi & Serah Terima | Presentasi hasil akhir sistem, evaluasi capaian luaran F-05, serta verifikasi rekapitulasi Logbook Kehadiran (**Formulir F-06**) bersama Ibu Lavia Rosulia, S.H. *(Luaran: Verifikasi F-05 & Draf F-06)* | Hadir | ✓ Paraf |
| **44** | VIII | Rabu, 30 Des 2026 | 13:00–16:00 | 3 Jam | Dokumentasi & Serah Terima | Penandatanganan pengesahan **Formulir F-06** (44 Hari / 147 Jam), serah terima perangkat lunak Sistem POS & BOM, akun Firebase, dan *User Manual* sekaligus penutupan kegiatan aktif di lokasi mitra *(disusul penyerahan administratif F-08 & F-09 pada 31 Des 2026)*. *(Luaran: Berita Acara Serah Terima & F-06 Disahkan)* | Hadir | ✓ Paraf |
| **Total** | **I–VIII** | **44 Hari Kerja Efektif** | **Senin – Sabtu** | **147 Jam** | **Seluruh Tahapan Tuntas** | **Melampaui Syarat Minimal 105 Jam Mitra & 135 Jam Total PKL (147 Jam + 36 Jam Bimbingan/Laporan = 183 Jam)** | **100% Hadir** | **Disahkan PL** |

---

## Lampiran D: Kartu Bimbingan PKL oleh Dosen Pembimbing (Formulir F-07 — 6 Kali Bimbingan)

| Bimbingan Ke- | Tanggal | Materi Konsultasi & Arahan Dosen Pembimbing | Tanda Tangan DPP |
| :---: | :--- | :--- | :---: |
| **1** | 16 November 2026 | Verifikasi topik project di mitra Kedai Teh Raja (fokus POS untuk kasir merangkap *barista* dan inventori bahan baku BOM) serta persetujuan Formulir F-05. | *(Paraf DPP)* |
| **2** | 20 November 2026 | Pemeriksaan Laporan Kemajuan 1: Analisis kebutuhan fungsional/non-fungsional, arsitektur *Offline-First*, dan skema relasi resep BOM pada Firebase. | *(Paraf DPP)* |
| **3** | 8 Desember 2026 | Konsultasi progres implementasi modul Kasir POS (`/pos`) satu layar dan fungsi pemotongan bahan baku otomatis (`decrementIngredientsForOrder`). | *(Paraf DPP)* |
| **4** | 18 Desember 2026 | Penyerahan dan evaluasi **Draf Bab I–III** (sesuai tenggat wajib 18 Desember 2026) serta pemeriksaan Laporan Kemajuan 2. | *(Paraf DPP)* |
| **5** | 29 Desember 2026 | Evaluasi hasil pengujian *Black-Box*, mekanisme keamanan akses *5x Tap Logo*, serta penyusunan Bab IV dan Bab V (termasuk peta pengembangan lanjutan untuk Skripsi). | *(Paraf DPP)* |
| **6** | 9 Januari 2027 | Pemeriksaan draf lengkap Bab I–V, verifikasi sitasi gaya IEEE, cek tingkat kemiripan (*similarity* ≤ 25%), dan persetujuan pendaftaran sidang (**F-10**). | *(Paraf DPP)* |

---

## Lampiran E: Surat Keterangan Selesai PKL dari Mitra (Formulir F-09)

- **Nomor Surat Mitra:** `[Sesuai registrasi mitra, tertanggal 31 Desember 2026]`
- **Isi Keterangan:** Kedai Istana Teh Raja menerangkan bahwa mahasiswa **M. Yarzuq Wildani** (`NIM. 0402231058`, Teknik Informatika `MTI36` FIKOM UNU Cirebon) telah menyelesaikan kegiatan PKL Berbasis Project pada Divisi Operasional pada **9 November – 30 Desember 2026** (**44 hari kerja / 147 jam**) dengan predikat baik dan menyelesaikan luaran *Web POS & Inventori BOM PWA*.
- **Penandatangan:** Pembimbing Lapangan (**Lavia Rosulia, S.H.**) / Pimpinan Kedai Istana Teh Raja.

---

## Lampiran F: Dokumentasi Kegiatan PKL di Lokasi Mitra

| Kode Foto | Nama Dokumentasi | Deskripsi Bukti Lapangan / Sistem | Lokasi Berkas Referensi |
| :---: | :--- | :--- | :--- |
| **DOK-01** | Tampilan Antarmuka Login & Akses Rahasia | Layar login staf (`/login` & `SecretStaffModal`) untuk isolasi peran Kasir dan Administrator. | `DOKUMENTASI/LOGINpng.png` |
| **DOK-02** | Buka Toko & Manajemen Shift Kasir | Tangkapan layar alur input modal awal uang tunai laci sebelum memulai operasional kasir. | `DOKUMENTASI/BUKA TOKO.png` |
| **DOK-03** | Terminal Kasir POS (`/pos`) & Struk | Antarmuka POS 1 layar, laci antrean racikan, serta hasil cetak struk penjualan termal. | `DOKUMENTASI/POS.png`, `STRUK .png` |
| **DOK-04** | Panel Admin Dashboard & CRUD Stok BOM | Ringkasan KPI penjualan harian, peringatan stok kritis, editor resep BOM, dan kelola stok bahan baku. | `DOKUMENTASI/DASHBOARD.png`, `TAMPILAN CRUD STOKpng.png` |
| **DOK-05** | Riwayat Tutup Shift & Ekspor Laporan | Catatan rekonsiliasi akhir shift (*logout*) serta bukti ekspor rekapitulasi PDF harian. | `DOKUMENTASI/RIWAYAT LOGOUT.png`, `Laporan_Harian_2026-03-11.pdf` |

---

## Lampiran G: Daftar Artefak Project, Spesifikasi Teknis, dan Hasil Pengujian

1. **Repositori Kode Sumber:** `https://github.com/JuxxxWildan10/teh-raja.git` (`Next.js 16 + TypeScript + Tailwind CSS + Zustand + IndexedDB + Firebase RTDB`).
2. **Panduan Penggunaan Sistem (*User Manual*):** Tersedia pada dokumen `README.md` / panduan operasional kasir-admin gerai Kedai Teh Raja.
3. **Salindia Seminar & Video Demo Aplikasi:** Disiapkan untuk kebutuhan presentasi Sidang PKL (21 Januari 2027) beserta video demonstrasi alur `/pos`, `/admin`, *Offline-First*, dan pemotongan stok BOM berdurasi **3–5 menit** untuk pengunggahan paket final (**F-13**, paling lambat 5 Februari 2027).

---

## Lampiran H: Bukti Serah Terima Hasil Project kepada Mitra

- **Tanggal Serah Terima:** 30 Desember 2026 *(pengesahan administratif F-08 & F-09 selesai 31 Desember 2026)*.
- **Pihak Menyerahkan:** M. Yarzuq Wildani (`NIM. 0402231058`).
- **Pihak Menerima:** Ibu Lavia Rosulia, S.H. (`Pembimbing Lapangan — Kedai Istana Teh Raja`).
- **Daftar Barang / Luaran Diserahkan:** (1) Aplikasi Web POS & Inventori BOM terpasang (*PWA Offline-First*) pada perangkat kasir mitra; (2) Akses akun administrator & konfigurasi Firebase RTDB; (3) Panduan operasional sistem (*User Manual*) bagi staf kasir-barista.
