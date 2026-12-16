# DRAF BAB I – BAB III LAPORAN PRAKTIK KERJA LAPANGAN BERBASIS PROJECT
## SESUAI BUKU PEDOMAN PKL EDISI REVISI I (08 NOVEMBER 2026) — FIKOM UNU CIREBON (TA 2026/2027)

---

<div align="center">

# DRAF LAPORAN PRAKTIK KERJA LAPANGAN
# (BAB I – BAB III)

## RANCANG BANGUN SISTEM POINT OF SALE DAN INVENTORI BAHAN BAKU BILL OF MATERIALS BERBASIS PROGRESSIVE WEB APP

**di KEDAI ISTANA TEH RAJA**

<br/>

**[LOGO UNU CIREBON 6 × 6 CM]**

<br/>

*Disusun sebagai draf kemajuan mata kuliah Praktik Kerja Lapangan (MTI36)*

<br/>

**Disusun oleh:**
**M. YARZUQ WILDANI**
**NIM. 0402231058**

<br/>

**PROGRAM STUDI TEKNIK INFORMATIKA**
**FAKULTAS ILMU KOMPUTER**
**UNIVERSITAS NAHDLATUL ULAMA CIREBON**
**2026**

</div>

---

## LEMBAR PERSETUJUAN

**DRAF (BAB I – BAB III) LAPORAN PRAKTIK KERJA LAPANGAN BERBASIS PROJECT**

| Komponen Identitas | Keterangan |
| :--- | :--- |
| **Judul project** | Rancang Bangun Sistem *Point of Sale* dan Inventori Bahan Baku *Bill of Materials* Berbasis *Progressive Web App* |
| **Nama mahasiswa** | M. Yarzuq Wildani |
| **NIM** | 0402231058 |
| **Program studi** | Teknik Informatika (`MTI36`) |
| **Mitra PKL** | Kedai Istana Teh Raja |
| **Jalur PKL** | A. Reguler |
| **Periode PKL** | 9 November – 31 Desember 2026 |

Draf BAB I – BAB III Laporan Praktik Kerja Lapangan ini disusun dan diserahkan paling lambat tanggal **18 Desember 2026** untuk bahan evaluasi kemajuan PKL pada Fakultas Ilmu Komputer Universitas Nahdlatul Ulama Cirebon.

Cirebon, Desember 2026

| Pembimbing Lapangan, | Dosen Pembimbing PKL, |
| :---: | :---: |
| <br/><br/><br/>**Lavia Rosulia, S.H.**<br/>Pemilik Kedai Istana Teh Raja | <br/><br/><br/>**Teguh Arlovin, S.Kom., M.Kom.**<br/>NUPTK. 7839776677130182 |

---

## KATA PENGANTAR

Puji syukur penulis panjatkan ke hadirat Allah SWT atas rahmat dan karunia-Nya sehingga **Draf BAB I – BAB III Laporan Praktik Kerja Lapangan** yang berjudul **"Rancang Bangun Sistem Point of Sale dan Inventori Bahan Baku Bill of Materials Berbasis Progressive Web App"** di **Kedai Istana Teh Raja** dapat diselesaikan tepat waktu. Naskah ini disusun sebagai bahan bimbingan kemajuan pada Program Studi Teknik Informatika (`MTI36`) Fakultas Ilmu Komputer Universitas Nahdlatul Ulama Cirebon Tahun Akademik 2026/2027.

Penulis menyampaikan terima kasih kepada:
1. Rektor Universitas Nahdlatul Ulama Cirebon;
2. **Teguh Arlovin, S.Kom., M.Kom.**, selaku Dekan Fakultas Ilmu Komputer Universitas Nahdlatul Ulama Cirebon;
3. **H. Sukarsa, S.T., M.Kom.**, selaku Ketua Program Studi Teknik Informatika;
4. **Teguh Arlovin, S.Kom., M.Kom.**, selaku Dosen Pembimbing PKL yang telah membimbing penyusunan draf ini;
5. **Lavia Rosulia, S.H.**, selaku Pembimbing Lapangan di Kedai Istana Teh Raja atas bimbingan dan data lapangan yang diberikan;
6. Kedua orang tua, Bapak **M. Nadiri, S.Pd.**, keluarga, dan rekan mahasiswa Fakultas Ilmu Komputer UNU Cirebon atas dukungan serta doanya.

Penulis menyadari draf ini masih memiliki kekurangan. Kritik dan saran yang membangun sangat penulis harapkan demi kesempurnaan laporan akhir PKL.

Cirebon, Desember 2026

**M. Yarzuq Wildani**
NIM. 0402231058

---

## DAFTAR ISI
- **HALAMAN JUDUL** (`i`)
- **LEMBAR PERSETUJUAN** (`ii`)
- **KATA PENGANTAR** (`iii`)
- **DAFTAR ISI** (`iv`)
- **DAFTAR TABEL** (`v`)
- **DAFTAR GAMBAR** (`vi`)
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
    - 2.1.1 Identitas dan Sejarah Singkat
    - 2.1.2 Visi, Misi, dan Layanan Utama
    - 2.1.3 Struktur Organisasi
    - 2.1.4 Unit Kerja Tempat PKL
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
- **DAFTAR PUSTAKA**

---

# BAB I
# PENDAHULUAN

## 1.1 Latar Belakang
Aktivitas jual beli harian di usaha minuman menuntut keteraturan transaksi kas supaya perputaran modal dan kondisi penjualan mudah dipantau [2]. Walau penting, masih banyak kedai berskala mikro bekerja secara konvensional tanpa sistem digital—baik sekadar mengandalkan ingatan, hitungan kalkulator, maupun cara tradisional lainnya yang menyulitkan perekapan di malam hari [2], [5]. Kesulitan itu bertambah rumit pada toko minuman racikan karena barang yang dijual bukan kemasan jadi, melainkan campuran bahan baku mentah sesuai takaran resep [1].

**Kedai Istana Teh Raja** (dikenal luas dengan nama **Kedai Teh Raja**) adalah gerai minuman kekinian dan kudapan ringan di Desa Siandong, Kecamatan Larangan, Kabupaten Brebes, Jawa Tengah 52262. Varian menu unggulannya meliputi olahan teh melati, teh susu (*milk tea*), *matcha*, teh buah segar, hingga camilan dengan perputaran pembeli yang cukup tinggi. Dari pengamatan langsung di konter dan obrolan bersama Pembimbing Lapangan, layanan harian dikelola satu petugas yang bekerja rangkap sebagai kasir sekaligus pembuat minuman (*single operator*). Sebelum sistem ini hadir, gerai belum menggunakan nota ataupun catatan kertas sama sekali; petugas konter melayani pembeli sepenuhnya dengan mengingat pesanan, melihat langsung kondisi stok serta uang laci, dan menghitung menggunakan kalkulator.

Selama mendampingi meja konter ketika ramai pembeli, terdapat tiga kendala lapangan utama yang dirangkum bersama mitra pada dokumen **F-02**. Pertama, petugas tunggal kewalahan menghafal pesanan beserta kustomisasi variannya (ukuran gelas `M`/`L`, panas/dingin, kadar gula `0%`–`100%`, serta takaran es) sambil mengurus antrean racikan berikutnya tanpa ada daftar tertulis. Kedua, bahan baku yang terpakai tiap menyeduh segelas minuman (*bubuk matcha, daun teh, susu, gula cair, sirup, es batu, cup, sedotan, maupun kantong kresek*) tidak pernah terdokumentasi dan hanya dipantau dengan melihat kondisi fisik secara kasat mata di wadah penyimpanan. Himawan dan Kusumadewi [1] mengingatkan bahwa pengelolaan stok yang terputus dari pemakaian bahan mentah menyebabkan taksiran persediaan sering meleset dan bahan bisa habis tiba-tiba. Ketiga, penghitungan harga jual, uang modal awal laci, pengeluaran belanja harian (*petty cash*), hingga laba kotor saat toko tutup hanya dilakukan dengan mengamati fisik uang laci serta menghitungnya ulang memakai kalkulator [2], [5].

Dari tiga kendala tersebut, project PKL ini mengambil judul **"Rancang Bangun Sistem Point of Sale dan Inventori Bahan Baku Bill of Materials Berbasis Progressive Web App"**. Perangkat lunak kasir web dipakai untuk mempercepat transaksi di meja depan, mencetak struk, dan merangkum penjualan otomatis [4], [5]. Bagian stoknya memanfaatkan *Bill of Materials* (BOM) supaya tiap minuman terhubung langsung dengan daftar takaran bahan penyusunnya. Sistem turut menghitung batas porsi siap racik lewat *limiting factor analysis* serta langsung mengurangi saldo bahan mentah begitu pembayaran selesai [1].

Karena toko sebelumnya bekerja penuh secara luring tanpa arsip transaksi tertulis, peralihan ke aplikasi web perlu mengantisipasi saat sinyal internet melemah atau putus mendadak. Aplikasi dibangun memakai pola *Progressive Web App* (PWA) *Offline-First* [2], [3]. Melalui *Web App Manifest*, *Service Worker*, basis data lokal IndexedDB, dan sinkronisasi **Firebase Realtime Database**, aplikasi dapat dipasang di layar gawai atau tablet petugas layaknya aplikasi biasa [2], [3], [7]. Petugas tetap bisa melayani pembelian dan mencetak struk Bluetooth saat sinyal putus, lalu datanya otomatis dikirim begitu koneksi kembali tersambung.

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
Pengerjaan project ini memberi manfaat nyata bagi tiga pihak. Bagi **Kedai Istana Teh Raja**, pekerjaan konter menjadi jauh lebih ringan karena petugas tunggal tidak lagi harus menghafal pesanan beserta variannya di kepala dan cukup memantau antrean dalam satu layar [4], [5]. Stok daun teh, gula, susu, es batu, *cup*, sampai kresek tidak lagi sekadar dikira-kira dengan melihat wadah bahan karena langsung terpotong otomatis oleh rumus resep BOM [1], sementara rekap uang modal, pengeluaran laci, dan laba kotor saat tutup toko langsung tampil otomatis tanpa mengetik ulang di kalkulator [2], [5].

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

### 2.1.1 Identitas dan Sejarah Singkat
**Kedai Istana Teh Raja** (dikenal secara komersial dengan merek **Kedai Teh Raja**) merupakan pelaku usaha mikro, kecil, dan menengah (UMKM) yang bergerak di bidang penjualan minuman olahan teh dan camilan pendamping di Desa Siandong, Kecamatan Larangan, Kabupaten Brebes, Jawa Tengah 52262. Gerai ini dirintis sebagai usaha minuman kekinian lokal dengan fokus efisiensi layanan konter harian, kemudian berkembang memperluas variasi rasa minuman untuk pelajar, pekerja, dan warga sekitar. Data ringkas mitra disajikan pada **Tabel 2.1**.

**Tabel 2.1 Identitas Mitra**

| Unsur | Keterangan |
| :--- | :--- |
| Nama mitra | Kedai Istana Teh Raja |
| Alamat | 2XVC+5Q3, Siandong, Kec. Larangan, Kabupaten Brebes, Jawa Tengah 52262 |
| Bidang usaha/layanan | UMKM Kuliner Minuman Olahan Teh & Camilan |
| Pimpinan | Lavia Rosulia, S.H. |
| Unit kerja tempat PKL | Divisi Operasional |
| Pembimbing Lapangan dan jabatan | Lavia Rosulia, S.H. (Pemilik Kedai / Pembimbing Lapangan) |
| Kontak resmi (surel/telepon) | 085328782341 |

Sumber: Kedai Istana Teh Raja, 2026.

### 2.1.2 Visi, Misi, dan Layanan Utama
- **Visi:** Menjadi gerai minuman teh lokal yang unggul dalam kualitas cita rasa, kecepatan layanan konter, dan ketertiban pengelolaan stok serta keuangan usaha.
- **Misi:**
  1. Menyajikan minuman racikan berkualitas dengan komposisi takaran bahan baku yang seragam di setiap gelas.
  2. Memberikan pelayanan pemesanan dan pembayaran yang cepat, rapi, dan transparan melalui penyediaan bukti transaksi.
  3. Mewujudkan pengendalian bahan baku dan pembukuan pendapatan harian yang akurat guna menjaga ketersediaan stok operasional.

Layanan utama mitra berfokus pada peracikan minuman berbasis teh melati autentik, *milk tea*, *matcha latte*, teh buah, serta makanan ringan dengan segmen konsumen pelajar, pekerja, dan masyarakat sekitar. Penawaran harga produk berkisar antara Rp3.500 hingga Rp7.000 per *cup* untuk minuman (disertai paket hemat *Imperial Jasmine* Size M 3 *cup* Rp10.000) dan Rp15.000 hingga Rp20.000 untuk menu makanan/camilan, sehingga perputaran transaksi harian berlangsung cukup cepat.

### 2.1.3 Struktur Organisasi
Struktur organisasi operasional Kedai Istana Teh Raja serta kedudukan mahasiswa PKL diperlihatkan pada **Gambar 2.1**.

![Struktur Organisasi Kedai Istana Teh Raja](org_chart_tehraja.png)

**Gambar 2.1 Struktur Organisasi Kedai Istana Teh Raja**

Sumber: Kedai Istana Teh Raja, 2026.

### 2.1.4 Unit Kerja Tempat PKL
Sesuai skala UMKM dan pembagian aktor pada sistem POS [4], mahasiswa ditempatkan pada **Divisi Operasional** di bawah bimbingan Pembimbing Lapangan Ibu **Lavia Rosulia, S.H.** Unit ini menangani operasional meja depan, peracikan minuman, pemeriksaan fisik stok bahan di bar serta gudang, dan didukung perangkat ponsel/tablet kasir serta printer termal Bluetooth gerai. Peran dan tanggung jawab unit kerja ditunjukkan pada **Tabel 2.2**.

**Tabel 2.2 Struktur Organisasi dan Tanggung Jawab Unit Kerja pada Kedai Istana Teh Raja**

| No | Jabatan / Unit Kerja | Tanggung Jawab Operasional di Lokasi Mitra |
| :---: | :--- | :--- |
| 1 | **Pimpinan / Administrator (*Owner*)** | Menetapkan daftar menu dan harga jual, menentukan standar takaran resep (*Bill of Materials*) per *cup*, memantau sisa stok gudang, melakukan belanja ulang bahan baku ke suplier, serta memeriksa laporan keuangan dan laba rugi [4]. |
| 2 | **Pembimbing Lapangan (Divisi Operasional)** | Mengawasi jalannya operasional gerai harian, membimbing pelaksanaan PKL mahasiswa (`Ibu Lavia Rosulia, S.H.`), memeriksa rekonsiliasi uang kas pada tutup *shift*, serta memverifikasi audit fisik stok bahan baku (*stock opname*). |
| 3 | **Staf Kasir Merangkap Barista (Unit Operasional Konter)** | Melayani pemesanan pelanggan di konter, menerima pembayaran tunai/QRIS, langsung meracik minuman sesuai kustomisasi varian (`M`/`L`, suhu, kadar gula, level es), menyerahkan pesanan, serta mencatat pengeluaran kas kecil gerai. |

Sumber: Hasil observasi dan wawancara Pembimbing Lapangan Kedai Istana Teh Raja, 2026.

## 2.2 Proses Bisnis atau Kondisi Sistem Berjalan
Sebelum aplikasi POS dan BOM dibangun, aktivitas harian di Kedai Teh Raja berjalan secara informal tanpa menggunakan nota ataupun buku catatan kertas. Alurnya mengandalkan ingatan, pengamatan visual, dan kalkulator: pengunjung menyebut pilihan minuman secara lisan, petugas konter mengingat rincian menu beserta variannya sambil menghitung harga dan kembalian memakai kalkulator saat menerima bayar, lalu petugas yang sama pindah ke meja bar untuk menyeduh minuman sesuai apa yang diingatnya. Menjelang malam saat tutup toko, pengelola hanya melihat sisa fisik bahan baku di tempat penyimpanan untuk menaksir kebutuhan belanja serta menghitung isi uang di laci kasir memakai kalkulator guna mengetahui omzet dan perkiraan laba kotor harian.

Setelah mengamati meja konter selama minggu orientasi dan mewawancarai Pembimbing Lapangan [4], [5], cara kerja yang serba mengandalkan ingatan, pandangan mata, dan kalkulator tersebut memicu tiga masalah nyata. Masalah pertama muncul karena kasir juga merangkap sebagai peracik. Saat pembeli berdatangan bersamaan, satu petugas harus mengingat ukuran gelas (`M`/`L`), kondisi panas atau es, takaran gula, hingga porsi es batu di kepala sambil menata urutan antrean tanpa catatan tertulis—kondisi yang lambat serta rawan membuat varian tertukar atau terlupa. Temuan lapangan ini sejalan dengan catatan Arman dan Maberur [5] maupun Prayudha dkk. [2] bahwa penanganan transaksi tanpa dukungan sistem kasir terkomputerisasi kerap menghambat pelayanan dan menyulitkan pelacakan penjualan.

Masalah kedua berkaitan dengan bahan baku. Satu gelas minuman mencampurkan beberapa bahan seperti daun teh, bubuk *matcha*, gula cair, susu, sirup, es batu, *cup* plastik, sedotan, dan kresek pembungkus. Karena tidak pernah dicatat dan hanya dinilai dengan melihat langsung wadah bahan baku di konter maupun tempat penyimpanan, perkiraan sisa stok sering meleset dari kebutuhan nyata dan bahan pokok bisa habis mendadak ketika toko masih buka [1]. Masalah ketiga timbul saat toko tutup malam hari, karena uang modal awal, pengeluaran belanja harian (*petty cash*), total penerimaan tunai laci, hingga perhitungan laba kotor hanya dihitung ulang berdasarkan apa yang terlihat di laci memakai kalkulator tanpa rekam jejak, sehingga rentan salah hitung dan menyita waktu [2], [4].

## 2.3 Konsep, Standar, dan Teknologi Pendukung

### 2.3.1 Sistem *Point of Sale* (POS)
Dalam penjelasan Widiyanti dan Tisnawati [4], aplikasi *Point of Sale* (POS) bekerja sebagai pengelola transaksi langsung di meja kasir—mulai dari mencatat pesanan, menghitung belanjaan, memotong data barang, mencetak struk, sampai menyiapkan laporan pemasukan agar pekerjaan toko berjalan lebih rapi. Arman dan Maberur [5] juga menyebut bahwa penggunaan sistem POS menggantikan cara pengelolaan konvensional sehingga hitungan harga dan kuantitas barang terbebas dari kekeliruan hitung manual serta laporan penjualan langsung terbaca oleh pemilik toko [2], [5].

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

Agar perpindahan Kedai Teh Raja menuju sistem digital tetap aman saat sinyal melemah, PWA digabungkan dengan strategi *Offline-First* memakai **Zustand** dan basis data lokal **IndexedDB** (`idb-keyval`) serta sinkronisasi **Firebase Realtime Database** [7]. Pembelian yang masuk dan pemotongan resep BOM tetap tersimpan di perangkat seketika meski sedang luring, lalu diunggah otomatis begitu sinyal kembali tersambung.

### 2.3.4 Kerangka Pengembangan Perangkat Lunak dan Pengujian
Aplikasi dikodekan dengan **Next.js 16 (App Router)**, **TypeScript**, dan **Tailwind CSS** agar tampilannya pas di layar tablet maupun ponsel [6], lalu disambungkan ke **Web Bluetooth API** memakai perintah *byte* **ESC/POS** untuk mencetak struk pada printer termal 58mm/80mm [8]. Pengerjaan dilakukan berulang mengikuti metode **Agile / Iterative SDLC** sebagaimana dipakai dalam kasus BOM kuliner [1], didahului diagram UML (*Use Case Diagram*, *Activity Diagram*, *Flowchart*) [2], [4], serta diuji langsung dari sisi masukan dan keluaran antarmuka dengan **Black-Box Testing** [1], [2], [4].

## 2.4 Kerangka Pemecahan Masalah
Keterkaitan antara tiga persoalan mitra pada kondisi manual (*As-Is*), rancangan solusi teknologi pada sistem (*To-Be*), dan indikator keberhasilannya dirangkum pada **Tabel 2.3**.

**Tabel 2.3 Matriks Kerangka Pemecahan Masalah PKL Kedai Istana Teh Raja**

| No | Persoalan Nyata Mitra (*As-Is Manual*) | Rancangan Solusi (*To-Be*) | Modul & Teknologi | Indikator Keberhasilan |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **Peran Ganda Kasir = Barista Mengandalkan Ingatan:** Rawan lupa dan lambat saat mengingat langsung pesanan, varian (`M`/`L`, gula, es), dan antrean tanpa catatan. | **Terminal Kasir POS 1 Layar (`/pos`)** dengan pilihan varian cepat, penomoran otomatis `Customer N`, *Hold Order*, laci **Antrean Racikan**, pembayaran Tunai/QRIS, dan cetak struk Bluetooth. | `app/pos/page.tsx`, `VariantModal.tsx`, `ReceiptModal.tsx`, `lib/printer.ts` | Transaksi & kustomisasi varian tercatat cepat, kasir-barista mengelola antrean racikan tanpa pindah layar, dan struk termal tercetak otomatis. |
| 2 | **Bahan Baku Mentah Hanya Dilihat Kasat Mata:** Pemakaian teh, gula, susu, *cup*, sedotan, kresek tidak terdokumentasi per gelas sehingga perkiraan stok meleset dan habis mendadak. | **Manajemen Inventori Berbasis BOM (`/admin`)** dengan editor resep per *cup*, pemotongan bahan baku & kresek otomatis saat transaksi, validasi *limiting factor*, *Stock Opname*, & *Restock PO*. | `app/admin/page.tsx`, `useInventoryStore` (`lib/store.ts`) | Setiap transaksi memotong stok `ml`/`gram`/`pcs` secara presisi sesuai resep; stok habis otomatis terdeteksi (*BAHAN HABIS*); *Stock Opname* & PO terdokumentasi. |
| 3 | **Hitung Uang & Laba Kotor Pakai Kalkulator Tanpa Catatan:** Uang modal laci, kas kecil, dan perhitungan laba kotor hanya mengandalkan melihat isi laci serta hitung ulang di kalkulator. | **Manajemen Multi-Shift Kasir, Kas Keluar (*Petty Cash*), Rekening Toko, & Laporan Laba Rugi Otomatis** (ekspor PDF & Excel `.xlsx`). | `ShiftSummaryModal.tsx`, `useSalesStore`, `useExpenseStore`, `useStoreAccountStore` | Rekonsiliasi *Expected Cash* vs kas fisik per *shift* terhitung otomatis; laporan laba rugi harian tersusun tanpa hitung manual. |
| 4 | *Mitigasi Gangguan Jaringan saat Digitalisasi Operasional Konter ke Web* | **Arsitektur PWA** ***Offline-First*** menggunakan *Service Worker*, IndexedDB (`idb-keyval`), dan *auto-sync* Firebase RTDB. | `public/sw.js`, `manifest.json`, `FirebaseSync.tsx` | Aplikasi dapat diinstal di HP/tablet, transaksi dan pemotongan BOM tetap jalan saat internet mati, dan data tersinkron otomatis saat *online*. |

*Sumber: Analisis kesesuaian solusi terhadap Formulir F-02 dan Formulir F-05 (2026).*

---

# BAB III
# PERENCANAAN DAN PELAKSANAAN PROJECT

## 3.1 Jalur, Lokasi, dan Periode PKL
Kegiatan Praktik Kerja Lapangan dilaksanakan melalui **Jalur A (Reguler Berbasis Project)** di Program Studi Teknik Informatika (`MTI36`), Fakultas Ilmu Komputer Universitas Nahdlatul Ulama Cirebon Tahun Akademik 2026/2027. Penempatan mahasiswa bertempat pada Divisi Operasional **Kedai Istana Teh Raja** (`2XVC+5Q3, Siandong, Kec. Larangan, Kab. Brebes, Jawa Tengah 52262`) di bawah bimbingan Pembimbing Lapangan **Ibu Lavia Rosulia, S.H.** (`085328782341`) serta bimbingan akademik Dosen Pembimbing PKL (DPP) **Bapak Teguh Arlovin, S.Kom., M.Kom.** (`NUPTK. 7839776677130182`).

Sesuai ketentuan Kalender Akademik pada Pedoman PKL Edisi Revisi I, kegiatan operasional langsung di lokasi mitra dilaksanakan pada **9 November hingga 30 Desember 2026** dengan penyesuaian jadwal Ujian Tengah Semester (UTS) UNU Cirebon pada **23 November – 5 Desember 2026** serta libur Hari Natal (**25 Desember 2026**), sedangkan tanggal **31 Desember 2026** ditetapkan sebagai batas administratif penyerahan Formulir F-08 dan F-09. Ringkasan identitas pelaksanaan disajikan pada **Tabel 3.1**, sedangkan rincian pemenuhan beban kerja 3 SKS (135 jam) ditampilkan pada **Tabel 3.2**.

**Tabel 3.1 Identitas Pelaksanaan PKL**

| Unsur | Keterangan |
| :--- | :--- |
| Jalur PKL | A. Reguler Berbasis Project |
| Mitra dan unit kerja | Kedai Istana Teh Raja — Divisi Operasional |
| Pembimbing Lapangan (PL) | Lavia Rosulia, S.H. (Pemilik Kedai / Pembimbing Lapangan) |
| Dosen Pembimbing PKL (DPP) | Teguh Arlovin, S.Kom., M.Kom. (NUPTK. 7839776677130182) |
| Periode pelaksanaan | 9 November – 31 Desember 2026 *(kegiatan lokasi mitra 9 Nov – 30 Des 2026)* |
| Pola kehadiran | Paruh Waktu (Senin – Sabtu, 09.00–13.00 atau 13.00–16.00 WIB; penyesuaian jam selama UTS 23 November – 5 Desember 2026) |
| Jumlah jam kegiatan | 147 jam di lokasi mitra sesuai rekap logbook F-06 (melampaui batas minimal 105 jam mitra) |
| Judul project (F-05) | Rancang Bangun Sistem Point of Sale dan Inventori Bahan Baku Bill of Materials Berbasis Progressive Web App |

Sumber: Lembar Kesepakatan Project (F-05) dan logbook (F-06), 2026.

**Tabel 3.2 Realisasi Distribusi Beban Kerja PKL 3 SKS**

| Komponen Kegiatan | Ketentuan Pedoman Revisi I FIKOM | Realisasi Pelaksanaan Mahasiswa | Dokumen Bukti |
| :--- | :--- | :--- | :--- |
| **Lokasi Mitra & Unit** | UMKM / Instansi relevan bidang TI | **Kedai Istana Teh Raja** (Divisi Operasional) | Formulir F-02, F-03, F-04 |
| **Periode & Pola Kehadiran** | Kegiatan mitra 9 Nov – 30 Des 2026; batas F-08/F-09 pada 31 Des 2026 | 9 Nov – 30 Des 2026 · Paruh Waktu (**6 Hari/Minggu: Senin–Sabtu**; penyesuaian jam saat UTS 23 Nov–5 Des 2026) | Formulir F-05 & F-06 |
| **1. Kehadiran & Aktivitas di Lokasi Mitra** | Bagian utama beban 3 SKS (min. **105 jam** di mitra) | **147 jam** (**44 Hari Kerja Efektif** di gerai mitra: observasi, analisis resep BOM, implementasi, pengujian langsung, pelatihan staf, & serah terima) | Logbook Harian (**F-06**) |
| **2. Pembimbingan Dosen (DPP)** | Minimal 6 kali bimbingan (**10 jam**) | **12 jam** (6 sesi bimbingan bersama **Teguh Arlovin, S.Kom., M.Kom.**: persetujuan F-05, rancangan UML/BOM, draf Bab I–III, progres POS/BOM, uji *Black-Box*, & finalisasi) | Kartu Bimbingan (**F-07**) |
| **3. Penyusunan Laporan & Dokumentasi** | Penyusunan laporan & luaran (**20 jam**) | **24 jam** (Penulisan laporan Bab I–V sesuai gaya IEEE, *User Manual*, video demo 3–5 menit, & bahan seminar) | Laporan PKL & Repositori |
| **Total Akumulasi Beban PKL** | **Minimum 135 Jam** *(Pedoman Bab II)* | **147 Jam di Mitra + 36 Jam Bimbingan & Laporan = 183 Jam** *(Melampaui syarat minimal)* | Rekapitulasi F-06 & F-07 |

Sumber: Data administrasi PKL mahasiswa FIKOM UNU Cirebon TA 2026/2027, 2026.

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
Pelaksanaan project dilakukan secara iteratif mengikuti siklus *Agile* [1] selama **8 minggu (44 hari kerja efektif di lokasi mitra, 9 November – 30 Desember 2026, diikuti batas administratif serah terima F-08/F-09 pada 31 Desember 2026)** sebagaimana dirangkum pada **Tabel 3.3**. Visualisasi tahapan kerja berbasis *Gantt chart* disajikan pada **Tabel 3.4**, sedangkan kesesuaian linimasa terhadap target akademik Fakultas Ilmu Komputer ditunjukkan pada **Tabel 3.5**.

**Tabel 3.3 Rencana Kerja Project**

| Minggu | Rentang Tanggal | Hari Kerja / Jam | Kegiatan dan Fokus *Agile* | Luaran/Bukti |
| :---: | :--- | :---: | :--- | :--- |
| **I** | 9 – 14 Nov 2026 | 6 Hari / 20 Jam | Orientasi mitra, observasi alur kerja kasir merangkap *barista*, pengukuran takaran resep bahan baku (BOM) per *cup*, dan identifikasi kendala kas harian [4], [5]. | Logbook F-06 Minggu I, Tabel master menu & takaran resep BOM. |
| **II** | 16 – 21 Nov 2026 | 6 Hari / 20 Jam | Diskusi penyelarasan **F-05** (tanda tangan ≤ 20 Nov), perancangan UML (*Use Case*, *Activity Diagram*, *Flowchart*), skema JSON Firebase RTDB, serta *Wireframe* POS 1 layar [2]. | **F-05 Disahkan PL & DPP**, Diagram UML & *Wireframe*, Bimbingan 1–2 (F-07). |
| **III** | 23 – 28 Nov 2026 *(UTS)* | 6 Hari / 20 Jam | Iterasi 1 (jadwal disesuaikan jam UTS): Inisialisasi Next.js 16 + TypeScript, arsitektur state `lib/store.ts` (Zustand + IndexedDB), otentikasi staf, `VariantModal`, dan promo bundling. | Fondasi aplikasi *Offline-First* & modul katalog/varian berjalan. |
| **IV** | 30 Nov – 5 Des 2026 *(UTS)* | 6 Hari / 20 Jam | Iterasi 2 (jadwal disesuaikan jam UTS): Implementasi inti *Bill of Materials* (`useInventoryStore`), rumus variasi ukuran/gula/es, aturan kresek bertingkat, *rollback*, dan *limiting factor* [1]. | Mesin pemotongan & pengembalian stok bahan baku BOM terverifikasi. |
| **V** | 7 – 12 Des 2026 | 6 Hari / 20 Jam | Iterasi 3: Pembangunan Terminal Kasir POS (`/pos`), pembayaran Tunai/QRIS, laci antrean racikan, Buka/Tutup *Shift*, Kas Keluar, dan cetak struk Bluetooth [8]. | Modul `/pos` siap uji & hasil cetak struk fisik printer termal; Bimbingan 3 (F-07). |
| **VI** | 14 – 19 Des 2026 | 6 Hari / 20 Jam | Iterasi 4: Pembangunan Panel Admin (`/admin`), `FirebaseSync`, PWA `sw.js`, dan penyerahan wajib **Draf Bab I–III** (18 Des 2026). | Modul `/admin` & PWA terpasang di gerai; **Draf Bab I–III**; Bimbingan 4 (F-07). |
| **VII** | 21 – 26 Des 2026 *(Libur 25 Des)* | 5 Hari / 17 Jam | Pengujian fungsional *Black-Box Testing* modul POS & BOM bersama kasir mitra [1], [2], [4], serta pelatihan staf (*User Training*) dan pendampingan akhir pekan. | Lembar uji *Black-Box* 100% valid & kesiapan operasional kasir mitra. |
| **VIII** | 28 – 30 Des 2026 *(F-08/F-09 ≤ 31 Des)* | 3 Hari / 10 Jam | Penyusunan *User Manual*, evaluasi bersama Ibu Lavia Rosulia, S.H., penutupan aktivitas di mitra (30 Des), serta penyerahan **F-08 & F-09** (≤ 31 Des 2026). | **F-06 Disahkan (44 Hari / 147 Jam)**, **F-08 & F-09**, Bimbingan 5 (F-07). |

Sumber: Realisasi rencana kerja Formulir F-05 dan Logbook F-06 Kedai Istana Teh Raja, 2026.

**Tabel 3.4 *Gantt Chart* Pelaksanaan Project PKL di Kedai Istana Teh Raja (Minggu I – VIII)**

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

Sumber: Dokumen perencanaan jadwal project PKL Formulir F-05, 2026.

**Tabel 3.5 Kesesuaian Linimasa Pelaksanaan Mahasiswa dengan Jadwal Resmi Pedoman Revisi I FIKOM UNU Cirebon**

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

Sumber: Tabel 4.2 Buku Pedoman PKL Edisi Revisi I FIKOM UNU Cirebon, 2026.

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
Mengacu pada standar pemodelan sistem POS menggunakan UML [2], [4], interaksi aktor pada sistem diringkas dalam pemetaan *Use Case* pada **Tabel 3.6**, sedangkan alur eksekusi transaksi dan pemotongan bahan baku BOM ditunjukkan pada **Gambar 3.2**.

**Tabel 3.6 Pemetaan Aktor dan Daftar *Use Case* Sistem POS & BOM Kedai Teh Raja**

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
Karena sistem menggunakan **Firebase Realtime Database** (basis data NoSQL berstruktur pohon JSON) yang dipadukan penyimpanan lokal **IndexedDB**, relasi antar entitas seperti relasi tabel pada sistem BOM konvensional (`products`, `stocks`/`ingredients`, dan `product_recipes`) [1] dimodelkan menggunakan referensi ID dokumen (`ingredientId`, `sessionId`, `id`). Spesifikasi struktur *node* utama ditunjukkan pada **Tabel 3.7**.

**Tabel 3.7 Spesifikasi Struktur *Node* Basis Data pada Firebase RTDB dan IndexedDB**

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
Mengacu pada metode evaluasi perangkat lunak POS dan BOM dalam referensi jurnal [1], [2], [4], pengujian dilakukan menggunakan **Black-Box Testing** dengan sepuluh skenario uji yang berfokus pada kesesuaian input dan output antarmuka di gerai mitra. Hasil pengujian dirangkum pada **Tabel 3.8**.

**Tabel 3.8 Skenario dan Hasil Pengujian**

| No | Skenario Uji | Hasil yang Diharapkan | Hasil Uji | Status |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **Autentikasi Staf & Proteksi Rute** (ketuk logo 5x `SecretStaffModal`, login kasir/admin, uji akses `/pos` dan `/admin` tanpa login) | Staf masuk sesuai hak akses; akses langsung tanpa sesi otomatis dialihkan keluar rute staf. | Login sesuai peran dan rute tanpa sesi terlindungi otomatis. | Sesuai |
| 2 | **Buka Shift & Rekap Tutup Shift Kasir** (buka shift `/pos` modal Rp100.000, transaksi + kas keluar Rp15.000, tutup shift) | `ShiftSummaryModal` menghitung akurat *Expected Cash* (Modal + Tunai − Kas Keluar) dan selisih kas. | Rekonsiliasi *Expected Cash* dan isolasi antar sesi tampil tepat. | Sesuai |
| 3 | **Transaksi POS 1 Layar & Varian Minuman** (*Royale Milk Tea* ukuran `L`, gula `50%`, *Less Ice*, bayar tunai, ubah status antrean) | Harga `L` terhitung benar, kembalian tepat, dan status antrean diproses hingga *Selesai* di `/pos`. | Kalkulasi harga, kembalian, dan pengelolaan antrean berjalan lancar. | Sesuai |
| 4 | **Cetak Struk Termal Bluetooth ESC/POS** (tekan cetak Bluetooth di `ReceiptModal` dan cetak browser 58mm) | Printer termal mencetak struk lengkap daftar item, varian, label kresek, total, dan kembalian. | Paket terkirim via *Web Bluetooth* chunking 100 *byte*, struk jelas. | Sesuai |
| 5 | **Pengaturan Resep BOM & Pembatasan Stok** (atur resep di `/admin`, turunkan stok salah satu bahan di bawah 1 porsi) | Relasi resep tersimpan dan menu otomatis berstatus **BAHAN HABIS** sehingga tidak bisa dipesan. | Kartu menu menandai bahan habis dan checkout terblokir otomatis. | Sesuai |
| 6 | **Pemotongan Stok Bahan Baku BOM Otomatis** (jual 2 *cup Royale Milk Tea* M gula 100% lalu cek saldo `/admin`) | `Daun Teh Hitam` −20g, `Susu Segar` −200ml, `Gula Cair` −60ml, `Es Batu`/`Cup` −2 pcs, `Kresek 21` −1 pcs. | Seluruh pemotongan bahan mentah dan plastik kresek cocok 100%. | Sesuai |
| 7 | **Faktor Pengali Large (L) & *Rollback* Pembatalan** (beli 1 minum `L` + 1 snack, lalu batalkan order di `/admin`) | Bahan cair/bubuk `L` dikali $1{,}5\times$, kemasan $1\times$, snack tidak dihitung *cup*; pembatalan mengembalikan stok utuh. | Pengali varian dan restorasi saldo BOM (`restoreIngredientsForOrder`) presisi. | Sesuai |
| 8 | **Restock PO Suplier & Audit Stock Opname** (input belanja via Rekening Toko, uji saldo kurang, catat *Stock Opname* fisik) | Restok ditolak saat saldo kurang; saat valid stok bertambah dan selisih fisik tercatat di `opnameLogs`. | Proteksi saldo modal, penambahan PO, dan log selisih *opname* berfungsi benar. | Sesuai |
| 9 | **Ketahanan Mode *Offline-First* & Sinkronisasi** (matikan internet, proses 3 transaksi `/pos`, lalu nyalakan internet di $>100$ order) | Order tersimpan di IndexedDB saat *offline*, struk tercetak, dan antrean terkirim lengkap ke Firebase RTDB. | Nol pesanan hilang; seluruh pesanan dan potong BOM tersinkron ke cloud. | Sesuai |
| 10 | **Laporan Laba Rugi, Filter Shift & Ekspor File** (filter *Dashboard* & *Laba Rugi* per tanggal/shift, ekspor PDF & `.xlsx`) | Angka omzet, pengeluaran, dan laba bersih terfilter akurat serta berkas PDF dan `.xlsx` terunduh rapi. | Filter multi-*shift* serta unduhan laporan PDF dan Excel sesuai data. | Sesuai |

Sumber: Hasil pengujian, 2026.

## 3.5 Kendala dan Tindakan Perbaikan
Sepanjang perancangan dan pemasangan sistem di gerai Kedai Teh Raja, beberapa hambatan teknis maupun jadwal muncul di lapangan lalu langsung diselesaikan sebagai berikut. Awalnya layar antrean minuman dibuat terpisah dari menu kasir. Saat diuji di toko, petugas tunggal yang sedang sibuk justru kerepotan bolak-balik layar. Karena itu panel **Antrean & Struk** ditarik masuk ke satu tampilan `/pos` supaya input pesanan sampai ubah status racikan selesai di tempat yang sama.

Hambatan kedua muncul ketika histori order melewati 100 baris di Firebase RTDB. Penggunaan kueri `limitToLast(100)` dengan kunci acak `nanoid` sempat membuat data pesanan terbaru terpotong sewaktu pembaruan dan hilang dari rekap sesi *shift*. Penanganannya dilakukan dengan memuat seluruh *node* `orders`, menambah penggabungan *anti-regress*, daftar tunda lokal `pendingOrderIds`, dan fungsi rekonsiliasi sesi `tryReconcileClosedSessions` di [`components/FirebaseSync.tsx`](file:///d:/TEHRAJA/teh-raja/components/FirebaseSync.tsx). Berikutnya, pemanggilan langsung API `Notification` pada mode *Standalone PWA* di beberapa ponsel menimbulkan galat layar, sementara barang kemasan tambahan ikut terhitung $1{,}5\times$ untuk varian *Large*. Keduanya dibereskan lewat pengecekan `typeof Notification !== "undefined"`, penyediaan [`app/error.tsx`](file:///d:/TEHRAJA/teh-raja/app/error.tsx) sebagai pembersih cache `sw.js`, dan saringan nama kemasan sekali pakai pada `calculateRecipeIngredientQty`.

Di sisi non-teknis, Iterasi 1 dan Iterasi 2 bertabrakan dengan jadwal Ujian Tengah Semester (UTS) UNU Cirebon tanggal **23 November – 5 Desember 2026**. Solusinya diatur bersama Ibu Lavia Rosulia, S.H. melalui *shift* hadir yang luwes—masuk sesi pagi (`09:00–12:00`) atau siang (`13:00–16:00`) di luar jam ujian sehingga beban 20 jam per minggu tetap terpenuhi penuh.

---

---

# DAFTAR PUSTAKA
*(Disusun menggunakan Gaya Sitasi IEEE berdasarkan Jurnal Referensi Asli dan Dokumentasi Teknis Resmi)*

[1] P. A. Himawan dan S. Kusumadewi, "Implementasi Bill of Materials Pada Sistem Point of Sale Untuk Manajemen Stok Berbasis Bahan Baku di Industri Kuliner," *Jurnal Pendidikan, Sains dan Teknologi (Edusaintek)*, vol. 13, no. 1, hlm. 223–232, 2026, doi: 10.47668/edusaintek.v13i1.2260.

[2] I. D. Prayudha, M. A. Irwansyah, dan H. Anra, "Rancang Bangun Aplikasi Point of Sale (POS App) Berbasis Progressive Web App untuk Usaha Mikro Kecil dan Menengah," *JUSTIN (Jurnal Sistem dan Teknologi Informasi)*, vol. 12, no. 2, hlm. 330–337, Apr. 2024, doi: 10.26418/justin.v12i2.76824.

[3] N. M. Adelin, M. A. Muhammad, P. B. Wintoro, dan K. Akhir, "Implementasi Progressive Web Apps (PWA) untuk Meningkatkan Kinerja dan Performa Situs Maritimepreneur," *JITET (Jurnal Informatika dan Teknik Elektro Terapan)*, vol. 12, no. 1, hlm. 655–663, Jan. 2024, doi: 10.23960/jitet.v12i1.3904.

[4] V. Widiyanti dan R. Tisnawati, "Perancangan Sistem Informasi Point of Sale di PT. Abercode Software Berbasis Web," *Jurnal Sosial dan Teknologi (SOSTECH)*, vol. 4, no. 10, hlm. 838–850, Okt. 2024.

[5] M. Arman dan R. Maberur, "Perancangan Aplikasi Point Of Sales Pada Toko Cahaya Purnama Soppeng," *Jurnal Ilmiah Sistem Informasi dan Teknik Informatika (JISTI)*, vol. 5, no. 1, hlm. 43–50, Apr. 2022.

[6] Vercel Inc., "Next.js App Router Documentation," *Next.js Official Docs*, 2025. [Daring]. Tersedia: https://nextjs.org/docs

[7] Google LLC, "Firebase Realtime Database Documentation," *Firebase Documentation*, 2025. [Daring]. Tersedia: https://firebase.google.com/docs/database

[8] W3C Web Bluetooth Community Group, "Web Bluetooth Specification," *World Wide Web Consortium (W3C)*, 2024. [Daring]. Tersedia: https://webbluetoothcg.github.io/web-bluetooth/
