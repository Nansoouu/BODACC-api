<div align="center">

# BODACC.io : API BODACC untuk pengumuman resmi dan data perusahaan Prancis

**Setiap pengumuman perusahaan Prancis, secara real time.** Pendirian, perubahan, penyampaian laporan
keuangan, prosedur kepailitan, penjualan, penghapusan: setiap pengumuman BODACC, terkait dengan
perusahaannya, para pengurusnya, dan sumber resminya. Gratis dan terbuka, dalam 20 bahasa.

[**bodacc.io**](https://bodacc.io) · [Dokumentasi API](https://bodacc.io/id/dokumentasi) · [Swagger](https://bodacc.io/api/swagger-ui) · [RSS](https://bodacc.io/rss.xml)

</div>

## 1. Data BODACC secara langsung

| Kumpulan data BODACC | Jumlah rekaman | Langsung |
|---|---|---|
| Pengumuman resmi BODACC | 51 874 014 | ![Pengumuman](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fbodacc.io%2Fapi%2Fbodacc%2Fstats%2Fcounts-formatted&query=annonces&label=pengumuman&color=blue) |
| Perusahaan Prancis | 30 135 354 | ![Perusahaan](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fbodacc.io%2Fapi%2Fbodacc%2Fstats%2Fcounts-formatted&query=entreprises&label=perusahaan&color=green) |
| Direksi dan pengurus | 5 683 683 | ![Orang](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fbodacc.io%2Fapi%2Fbodacc%2Fstats%2Fcounts-formatted&query=personnes&label=orang&color=orange) |
| Kontrak publik (BOAMP) | 1 739 935 | ![Kontrak](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fbodacc.io%2Fapi%2Fbodacc%2Fstats%2Fcounts-formatted&query=boamp&label=kontrak&color=purple) |

Angka-angka ini tidak disalin tempel: angka-angka ini **disajikan secara langsung oleh API BODACC itu
sendiri**, di
[`/api/bodacc/stats/counts-formatted`](https://bodacc.io/api/bodacc/stats/counts-formatted).
Periksa sendiri, lalu periksa lagi besok.


| Famili BODACC | Pengumuman hari ini |
|---|---|
| Penyampaian laporan keuangan | 2 306 |
| Pendirian | 1 415 |
| Perubahan | 1 193 |
| Penghapusan | 500 |
| Prosedur kepailitan | 323 |
| Pendaftaran | 118 |
| Penjualan dan pengalihan | 65 |

## 2. Apa yang diberikan API BODACC kepada Anda

BODACC (Bulletin Officiel des Annonces Civiles et Commerciales) adalah jurnal resmi kehidupan
perusahaan Prancis. Setiap pendirian, setiap penyampaian laporan keuangan, setiap kepailitan, setiap
penjualan diterbitkan di sana menurut hukum. BODACC.io mengubah jurnal itu menjadi basis data yang
dapat Anda kueri.

**Sebagian besar basis data perusahaan memberi Anda sebuah potret. API BODACC memberi Anda pergerakan.**

Sebuah direktori memberi tahu Anda bahwa perusahaan itu ada: namanya, alamatnya, nomor
pendaftarannya. BODACC memberi tahu Anda **apa yang baru saja dilakukan perusahaan itu**, dan kapan.
Di situlah letak seluruh perbedaannya:

| | Direktori perusahaan | BODACC.io |
|---|---|---|
| Yang Anda dapatkan | catatan identitas yang beku | peristiwa bertanggal |
| Kesegaran | diperbarui setiap kuartal | diterbitkan pagi itu juga |
| Insolvensi | penanda status | prosedurnya, sifatnya, dan tanggalnya |
| Laporan keuangan | status "sudah disampaikan" | setiap penyampaian, dengan tanggal penutupannya |
| Pengurus | sebuah nama | setiap mandat, dengan perusahaan terkait |
| Sumber | salinan | pengumuman resmi dan PDF-nya |

## 3. Pengumuman resmi BODACC secara terperinci

Setiap pengumuman memiliki 23 bidang. Berikut satu pengumuman nyata, persis seperti yang dikembalikan
oleh API BODACC:

```json
{
  "id": "C2026021815184",
  "dateparution": "2026-10-14",
  "familleavis": "dpc",
  "familleavis_lib": "Dépôts des comptes",
  "typeavis_lib": "Avis initial",
  "commercant": "HOLDING BIIZ",
  "ville": "Saint-Louis",
  "cp": "97450",
  "departement_nom_officiel": "La Réunion",
  "tribunal": "Greffe du Tribunal Mixte de Commerce de saint-pierre",
  "registre": ["988208435", "988 208 435"],
  "url": "https://bodacc.io/fr/annonces/C2026021815184-depot-comptes-891082273-131126-taxi-lutece"
}
```

Setiap pengumuman menautkan ke **halaman lengkapnya di bodacc.io**, tempat sumber resmi dan PDF-nya
berada hanya satu klik jauhnya.

Tujuh famili BODACC, dengan istilah yang akan Anda lihat di dalam data:

| Famili BODACC | Di dalam data | Artinya |
|---|---|---|
| Pendirian | `creation` | sebuah perusahaan baru didaftarkan |
| Perubahan | `modification` | anggaran dasar, manajemen, alamat, perubahan modal |
| Penyampaian laporan keuangan | `dpc` | laporan keuangan tahunan disampaikan di kepaniteraan pengadilan |
| Prosedur kepailitan | `collective` | penundaan kewajiban pembayaran utang, likuidasi, pemulihan |
| Penjualan dan pengalihan | `vente` | sebuah usaha dijual atau dialihkan |
| Penghapusan | `radiation` | perusahaan dihapus dari daftar |
| Pendaftaran | `immatriculation` | pendaftaran di daftar niaga |

## 4. Catatan perusahaan BODACC

Setiap pengumuman menunjuk ke perusahaan di baliknya. API BODACC menampilkan perusahaan-perusahaan itu
beserta identitas, aktivitas, dan riwayat akuntansinya:

```json
{
  "siren": "552081317",
  "nom_complet": "EIFFAGE ENERGIE SYSTEMES - INDUSTRIE TERTIAIRE BOURGOGNE FRANCHE-COMTE",
  "adresse_complete": "245 Rue Charles de Freycinet 21600 Longvic",
  "naf_code": "43.21A",
  "nature_juridique": "5710",
  "date_creation": "2025-04-24",
  "etat_administratif": "A",
  "depot_comptes": "oui",
  "dernier_depot": "2026-07-31",
  "derniere_cloture": "2025-12-31",
  "dernier_ecart_jours": 212
}
```

Di luar identitas: kode aktivitas (NAF), bentuk hukum, status administratif, **tanggal penyampaian
laporan keuangan terakhir, tanggal penutupan terakhir, dan jumlah hari sejak saat itu**, serta label
yang mungkin disandang sebuah perusahaan: ekonomi sosial, bio, RGE, Qualiopi.

## 5. Direksi dan pengurus BODACC

Di balik setiap perusahaan berdiri orang-orang yang menjalankannya. API BODACC mendata **4,9 juta
direktur, pengurus, likuidator, dan auditor**, masing-masing dengan:

- mandatnya, perusahaan demi perusahaan, beserta periode yang bersangkutan
- perusahaan lain mereka, sehingga Anda dapat mengikuti seseorang sepanjang kariernya
- pengumuman yang menyangkut mereka

Itulah yang mengubah sebuah daftar resmi menjadi graf: sebuah perusahaan, para pengurusnya, dan
perusahaan-perusahaan yang juga dijalankan para pengurus itu. Satu endpoint menampilkannya secara
langsung.

## 6. API BODACC

REST, JSON, tanpa kunci pada endpoint terbuka, hingga 500 rekaman per panggilan, dengan paginasi
melalui `offset`.

```bash
# Pengumuman BODACC terbaru (selalu yang paling baru lebih dahulu)
curl "https://bodacc.io/api/bodacc/annonces?limit=100"

# Satu pengumuman, dengan perusahaannya, para pengurusnya, dan PDF-nya
curl "https://bodacc.io/api/bodacc/annonces/C2026021815184"

# Sebuah perusahaan berdasarkan SIREN
curl "https://bodacc.io/api/bodacc/entreprises/552081317"

# Setiap pengumuman BODACC yang menyangkut perusahaan itu
curl "https://bodacc.io/api/bodacc/entreprises/552081317/annonces"

# Graf perusahaan: para pengurus dan perusahaan mereka yang lain
curl "https://bodacc.io/api/bodacc/entreprises/552081317/graphe"

# Pencarian berdasarkan nama, kota, departemen, kode aktivitas, atau rentang tanggal
curl "https://bodacc.io/api/bodacc/entreprises?q=eiffage&departement=75"
curl "https://bodacc.io/api/bodacc/annonces?famille=collective&date_debut=2026-10-01"
```

Referensi lengkap: [bodacc.io/id/dokumentasi](https://bodacc.io/id/dokumentasi) — endpoint demi
endpoint, dengan antarmuka Swagger dan spesifikasi OpenAPI yang diterbitkan, dalam 20 bahasa.

## 7. Kumpulan data dan ekspor BODACC

Di luar API, setiap halaman bodacc.io adalah URL yang stabil dan dapat dirayapi: pengumuman resmi,
perusahaan, pengurus, wilayah, kota, statistik — dan situs ini menerbitkan titik masuk yang dapat
dibaca mesin:

- [Sitemap](https://bodacc.io/sitemap.xml) — inventaris URL lengkap, per bahasa
- [Katalog API](https://bodacc.io/.well-known/api-catalog) — dapat ditemukan oleh agen
- [RSS](https://bodacc.io/rss.xml) — feed harian
- [Daftar URL](URLLIST.md) — setiap titik masuk, satu daftar per bahasa

## 8. Cakupan dan kesegaran data BODACC

BODACC terbit pada hari kerja, bukan pada akhir pekan. BODACC.io mengumpulkan setiap terbitan dan
menyediakannya **pagi itu juga**, biasanya dalam beberapa menit setelah dirilis. Setiap pengumuman
mempertahankan tanggal penerbitannya, sehingga Anda selalu dapat mengetahui apa yang baru.

## 9. BODACC digunakan untuk apa

- **Kepatuhan dan KYC** — memeriksa status nyata mitra usaha sebelum menandatangani, bukan statusnya tiga bulan lalu
- **Uji tuntas** — mengikuti penyampaian dokumen sebuah perusahaan, laporan keuangannya, dan riwayat insolvensinya
- **Penilaian kredit dan risiko** — prosedur kepailitan dan penyampaian laporan keuangan adalah sinyal paling awal
- **Intelijen penjualan** — pendirian baru adalah calon klien baru, pada hari terjadinya
- **Jurnalisme** — fakta di tingkat perusahaan, bersumber dan bertanggal
- **Riset** — 51 juta penyampaian, dari daftar tertua hingga pagi ini
- **Hukum dan akuntansi** — menemukan perusahaan yang Anda tangani, dan apa yang mereka sampaikan

## 10. Pertanyaan yang sering diajukan tentang BODACC

**Apakah BODACC.io adalah BODACC resmi?**

Tidak. BODACC.io adalah layanan independen yang membuat data BODACC publik dapat digunakan dan
dikueri. Layanan ini tidak berafiliasi dengan DILA atau badan publik mana pun. Setiap pengumuman
menautkan kembali ke sumber resminya.

**Apakah API BODACC gratis?**

Endpoint terbuka gratis dan tidak memerlukan kunci. Tersedia paket berbayar untuk penggunaan berat —
[lihat harga](https://bodacc.io/id/harga).

**Apa perbedaan antara BODACC dan direktori perusahaan?**

Direktori memberi Anda identitas sebuah perusahaan. BODACC memberi Anda aktivitasnya: apa yang
disampaikannya, kapan, dan apa yang diterbitkan pengadilan tentangnya. Keduanya saling melengkapi —
BODACC.io juga memuat identitas.

**Seberapa segar datanya?**

Pengumuman muncul pada pagi hari saat diterbitkan. Catatan perusahaan diperbarui seiring datangnya
pengumuman.

**Berapa banyak rekaman per panggilan?**

Hingga 500, dengan `offset` untuk paginasi. Tidak ada batas jumlah panggilan pada endpoint terbuka.

**Bisakah saya menggunakannya dalam produksi?**

Ya. API ini terdokumentasi, berversi, dan disajikan dari Cloudflare. Atribusi ke
[bodacc.io](https://bodacc.io) sangat dihargai.

**Bahasa apa saja yang didukung?**

Situs dan dokumentasinya tersedia dalam 20 bahasa. API-nya sendiri netral bahasa: slug dan
endpoint-nya sama untuk semua.

## 11. Dokumentasi BODACC, per bahasa

Setiap folder di bawah ini memuat dokumentasi BODACC yang lengkap dalam bahasanya sendiri: referensi
API, daftar URL, dan rekap harian.

| # | Bahasa | Dokumentasi | URL | Data harian |
|---|---|---|---|---|
| 1 | العربية | [docs/ar/](../ar/README.md) | [URLLIST](../ar/URLLIST.md) | [recaps](../ar/recaps/README.md) |
| 2 | Deutsch | [docs/de/](../de/README.md) | [URLLIST](../de/URLLIST.md) | [recaps](../de/recaps/README.md) |
| 3 | English | [docs/en/](../en/README.md) | [URLLIST](../en/URLLIST.md) | [recaps](../en/recaps/README.md) |
| 4 | Español | [docs/es/](../es/README.md) | [URLLIST](../es/URLLIST.md) | [recaps](../es/recaps/README.md) |
| 5 | فارسی | [docs/fa/](../fa/README.md) | [URLLIST](../fa/URLLIST.md) | [recaps](../fa/recaps/README.md) |
| 6 | Français | [docs/fr/](../fr/README.md) | [URLLIST](../fr/URLLIST.md) | [recaps](../fr/recaps/README.md) |
| 7 | עברית | [docs/he/](../he/README.md) | [URLLIST](../he/URLLIST.md) | [recaps](../he/recaps/README.md) |
| 8 | हिन्दी | [docs/hi/](../hi/README.md) | [URLLIST](../hi/URLLIST.md) | [recaps](../hi/recaps/README.md) |
| 9 | Bahasa Indonesia | [docs/id/](../id/README.md) | [URLLIST](../id/URLLIST.md) | [recaps](../id/recaps/README.md) |
| 10 | Italiano | [docs/it/](../it/README.md) | [URLLIST](../it/URLLIST.md) | [recaps](../it/recaps/README.md) |
| 11 | 日本語 | [docs/ja/](../ja/README.md) | [URLLIST](../ja/URLLIST.md) | [recaps](../ja/recaps/README.md) |
| 12 | 한국어 | [docs/ko/](../ko/README.md) | [URLLIST](../ko/URLLIST.md) | [recaps](../ko/recaps/README.md) |
| 13 | Nederlands | [docs/nl/](../nl/README.md) | [URLLIST](../nl/URLLIST.md) | [recaps](../nl/recaps/README.md) |
| 14 | Polski | [docs/pl/](../pl/README.md) | [URLLIST](../pl/URLLIST.md) | [recaps](../pl/recaps/README.md) |
| 15 | Português | [docs/pt/](../pt/README.md) | [URLLIST](../pt/URLLIST.md) | [recaps](../pt/recaps/README.md) |
| 16 | Русский | [docs/ru/](../ru/README.md) | [URLLIST](../ru/URLLIST.md) | [recaps](../ru/recaps/README.md) |
| 17 | Türkçe | [docs/tr/](../tr/README.md) | [URLLIST](../tr/URLLIST.md) | [recaps](../tr/recaps/README.md) |
| 18 | Українська | [docs/uk/](../uk/README.md) | [URLLIST](../uk/URLLIST.md) | [recaps](../uk/recaps/README.md) |
| 19 | Tiếng Việt | [docs/vi/](../vi/README.md) | [URLLIST](../vi/URLLIST.md) | [recaps](../vi/recaps/README.md) |
| 20 | 中文 | [docs/zh/](../zh/README.md) | [URLLIST](../zh/URLLIST.md) | [recaps](../zh/recaps/README.md) |

## 12. Tautan BODACC

- [BODACC.io](https://bodacc.io) — situs langsung
- [Pencarian perusahaan](https://bodacc.io/id/perusahaan) · [Pengumuman resmi](https://bodacc.io/id/pengumuman) · [Direksi](https://bodacc.io/id/orang)
- [Dokumentasi API](https://bodacc.io/id/dokumentasi) · [Antarmuka Swagger](https://bodacc.io/api/swagger-ui)
- [Harga](https://bodacc.io/id/harga) · [Teknologi](https://bodacc.io/id/teknologi)
- [Daftar URL (indeks multibahasa)](URLLIST.md)

---

*BODACC (Bulletin Officiel des Annonces Civiles et Commerciales) adalah publikasi resmi pengumuman
hukum perusahaan Prancis. BODACC.io adalah layanan independen dan tidak berafiliasi dengan DILA.*
