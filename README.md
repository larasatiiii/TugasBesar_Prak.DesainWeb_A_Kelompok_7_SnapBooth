# SnapBooth

Website informasi dan reservasi studio photobooth self-service. Pengunjung bisa melihat paket sesi, membaca info studio, lalu mengisi formulir reservasi secara online.

Proyek UAS Desain Web, Teknik Informatika, Universitas Pancasila.

## Fitur

- Halaman satu layar (single page) dengan navigasi ke bagian Beranda, Paket, Cara Reservasi, Info Studio, dan Reservasi
- Lima paket sesi: Classic Strip, Duo Date, Squad Pack, Retro Film, Graduation Set
- Kartu paket responsif: vertikal di desktop, horizontal di HP
- Formulir reservasi dengan validasi dan notifikasi sukses
- Modal ketentuan reservasi
- Navbar tetap di atas dan menu collapse di layar kecil

## Teknologi

- HTML5
- CSS3 (custom style di `css/style.css`)
- [Bootstrap 5.3.3](https://getbootstrap.com/) via CDN
- JavaScript (validasi form dan notifikasi)
- Google Fonts: Bricolage Grotesque dan DM Sans

## Struktur Folder

```
snapbooth/
├── index.html
├── laporan/         # berisi file pdf dan ppt
├── README.md
├── css/
│   └── style.css
├── desain/          # wireframe dan mockup
└── images/          # backdrop paket (SVG)
```

## Cara Menjalankan

1. Unduh atau clone proyek ini.
2. Buka `index.html` di browser.

Tidak perlu instalasi apa pun. Koneksi internet hanya dibutuhkan untuk memuat Bootstrap dan Google Fonts dari CDN.

## Desain

### Wireframe

Rancangan tata letak awal sebelum diberi warna dan gaya visual.

**Desktop**

![Wireframe desktop](desain/wireframe-desktop.png)

**Mobile**

| Beranda | Paket | Cara & Info | Reservasi |
|:---:|:---:|:---:|:---:|
| <img src="desain/wireframe-mobile-1-beranda.png" width="180" alt="Wireframe mobile beranda"> | <img src="desain/wireframe-mobile-2-paket.png" width="180" alt="Wireframe mobile paket"> | <img src="desain/wireframe-mobile-3-cara-info.png" width="180" alt="Wireframe mobile cara dan info"> | <img src="desain/wireframe-mobile-4-reservasi.png" width="180" alt="Wireframe mobile reservasi"> |

### Mockup

Tampilan akhir dengan warna, font, dan komponen.

**Desktop**

![Mockup desktop](desain/mockup-dekstop.png)

**Mobile**

| Beranda | Paket | Cara & Info | Reservasi |
|:---:|:---:|:---:|:---:|
| <img src="desain/mockup-mobile-1-beranda.png" width="180" alt="Mockup mobile beranda"> | <img src="desain/mockup-mobile-2-paket.png" width="180" alt="Mockup mobile paket"> | <img src="desain/mockup-mobile-3-cara-info.png" width="180" alt="Mockup mobile cara dan info"> | <img src="desain/mockup-mobile-4-reservasi.png" width="180" alt="Mockup mobile reservasi"> |

### Palet Warna

| Nama | Kode | Fungsi |
|---|---|---|
| Ink | `#1B1F3B` | Teks, navbar, border |
| Flash | `#FFD23F` | Tombol dan aksen |
| Curtain | `#D7263D` | Harga dan tautan |
| Soft | `#F1EFFF` | Latar seksi |

## Tim Pengembang

| No | Nama Lengkap | NIM | Peran |
|:---:|---|---|---|
| 1 | Adelita Daeli | 4525210049 | Koordinator |
| 2 | Larasati Dewi | 4525210037 | Desainer |
| 3 | Khaira Rahma Aprilliani | 4525210108 | Desainer |
| 4 | Ayu Arimbi | 4525210140 | Developer |
| 5 | Ardhelia Salsabila Al-Bahri | 4525210092 | Developer & QA |

Mata kuliah: Desain Web, Teknik Informatika, Universitas Pancasila.