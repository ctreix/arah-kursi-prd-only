# PRD: Simulasi Indikator Arah Hadap Kursi (Studi Kasus Access by KAI)

Repo ini hanya berisi PRD, changelog, kode sumber, dan deployment (tanpa UX Skill / agent.md).
Tugas: Worksheet 12 / Project Vibe Code, mata kuliah Rekayasa Interaksi.

> Prototipe konsep untuk tugas kuliah. Bukan aplikasi resmi KAI. Semua data (kereta, harga, kursi) adalah data contoh.

- Demo: https://ctreix.github.io/arah-kursi-prd-only/ 
- Perubahan: lihat [CHANGELOG.md](CHANGELOG.md)

## 1. Latar Belakang dan Masalah

Pada layar Select Seat di Access by KAI tidak ada penanda visual arah hadap kursi (searah atau berlawanan arah laju kereta). Pengguna yang ingin tahu arah hadap harus mencari sendiri di luar aplikasi atau menebak. Temuan ini berasal dari observasi pada Worksheet 1 dan wawancara 3 responden pada Worksheet 5.

Batasan: 3 responden adalah sampel kecil dan mungkin bias seleksi (dipilih dari lingkungan terdekat). Temuan adalah bahan hipotesis, bukan bukti umum.

## 2. Pengguna

Persona: Reza (penumpang kereta jarak menengah, peka terhadap mabuk perjalanan, sering memesan sendiri lewat aplikasi). Detail pada Worksheet 6.

## 3. Tujuan dan Metrik Keberhasilan

Metrik berikut adalah USULAN, bukan target resmi:

| Metrik | Kondisi awal (observasi W5) | Target usulan |
|---|---|---|
| Pengguna menyebut arah hadap kursi tanpa sumber luar | 0 dari 3 bisa lewat aplikasi | 3 dari 3 |
| Waktu memilih kursi sesuai preferensi arah | 3:15, 4:10, 2:20 | di bawah 2:00 |
| Pengguna mencari konfirmasi di luar aplikasi | belum dihitung per responden | 0 dari 3 |

## 4. Kebutuhan Pengguna (dari Worksheet 8)

| ID | Kebutuhan | Prioritas | Catatan |
|---|---|---|---|
| KU-1 | Pengguna tahu arah hadap kursi saat memilih | Tinggi | |
| KU-2 | Informasi arah hadap akurat dan bisa dipercaya | Tinggi | ASUMSI: ketersediaan data arah hadap dari pihak operator belum diketahui |
| KU-3 | Informasi mudah dipahami pengguna dengan literasi digital beragam | Sedang | |
| KU-4 | Pengguna yakin sebelum membayar | Rendah | INTERPRETASI |

## 5. Kebutuhan Fungsional (FR)

| ID | Kebutuhan fungsional | Dari |
|---|---|---|
| FR-1 | Setiap kursi pada denah menampilkan penanda arah hadap (panah + teks, bukan warna saja) | KU-1, KU-3 |
| FR-2 | Pengguna dapat mengetuk kursi dan melihat keterangan arah hadap dalam kalimat | KU-1 |
| FR-3 | Pengguna dapat memfilter kursi berdasarkan arah hadap | KU-1 |
| FR-4 | Layar menampilkan arah gerak kereta dan legenda simbol | KU-3 |
| FR-5 | Ringkasan pesanan memuat arah hadap kursi terpilih | KU-4 |
| FR-6 | Kursi terisi tidak dapat dipilih dan pesan penjelasan ditampilkan | KU-2 |

## 6. Kebutuhan Non-Fungsional (UXR)

- UXR-1: Target sentuh minimal 44 px.
- UXR-2: Informasi tidak bergantung pada warna saja (panah + teks + pola garis putus untuk kursi terisi).
- UXR-3: Setiap kursi punya label aksesibel (aria-label) berisi nomor, status, dan arah hadap.
- UXR-4: Fokus keyboard terlihat jelas.
- UXR-5: Tampilan nyaman pada lebar layar ponsel (390 px).

## 7. User Stories

1. Sebagai penumpang yang mudah mabuk perjalanan, saya ingin melihat arah hadap setiap kursi agar bisa memilih kursi searah laju.
2. Sebagai penumpang, saya ingin memfilter kursi menurut arah hadap agar tidak memeriksa kursi satu per satu.
3. Sebagai penumpang, saya ingin keterangan arah hadap berupa kalimat agar tidak salah menafsirkan simbol.
4. Sebagai penumpang, saya ingin melihat arah hadap di ringkasan agar yakin sebelum lanjut.
5. Sebagai penumpang, saya ingin tahu mengapa sebuah kursi tidak bisa dipilih.
6. Sebagai pengguna pembaca layar, saya ingin nomor, status, dan arah hadap kursi dibacakan.

## 8. Ruang Lingkup

Termasuk: 5 layar simulasi, data contoh, indikator + filter arah hadap.
Tidak termasuk: login, pembayaran, data nyata KAI, banyak penumpang, pilihan kelas selain Ekonomi, backend.

Asumsi data contoh: baris 1-5 menghadap searah laju, baris 6-10 berlawanan arah laju. Pola ini adalah rekaan untuk simulasi dan tidak mewakili susunan kereta sebenarnya.

## 9. Screen Architecture Flow (Workbook P12-A)

| Layar | Nama | Tujuan | Aksi utama | Menuju |
|---|---|---|---|---|
| 1 | Cari Kereta | Menentukan rute dan tanggal | Cari kereta | 2 |
| 2 | Hasil Pencarian | Memilih kereta | Ketuk kartu kereta | 3 |
| 3 | Pilih Kursi | Memilih kursi dengan info arah hadap | Ketuk kursi, filter, Lanjut | 4 |
| 4 | Ringkasan Pesanan | Memeriksa pesanan | Konfirmasi / Ganti kursi | 5 atau 3 |
| 5 | Selesai (Simulasi) | Menutup alur | Ulangi simulasi | 1 |

## 10. Wireframe Checklist (Workbook P12-B)

| Item | Status | Bukti |
|---|---|---|
| Navigation | Ada | Tombol kembali di header, indikator langkah 1-5 |
| Hierarchy | Ada | Judul layar, denah dominan, tombol aksi di bawah |
| CTA | Ada | Satu tombol utama per layar |
| Content | Ada | Legenda, keterangan arah hadap, teks banner |
| Feedback | Ada | Kursi terpilih berwarna/terisi dan kotak info berubah |
| Error state | Ada | Stasiun sama, kursi terisi (`docs/03a-error-kursi-terisi.png`) |
| Empty state | Ada (terbatas) | Pesan jika filter tidak punya kursi tersedia. Dengan data contoh saat ini keadaan ini tidak terpicu, hanya ada di kode. |

## 11. Prototype Interactivity (Workbook P12-C)

Start: layar 1 (Cari Kereta) > Action: cari, pilih kereta, pilih kursi > Task: memilih kursi dengan arah hadap tertentu > Result: layar 5 menampilkan kursi dan arah hadapnya.

Tangkapan layar ada di folder `docs/`.

## 12. Keterbatasan

- Sampel riset 3 responden, kemungkinan bias seleksi.
- Data arah hadap adalah rekaan. Pada produk nyata sumbernya harus dari operator (lihat KU-2).
- Prototipe belum diuji dengan pengguna. Metrik di bagian 3 belum diukur.
- Pengujian aksesibilitas baru berupa pemeriksaan manual, belum dengan pembaca layar sungguhan.

## 13. Menjalankan dan Deployment

Kode adalah satu berkas `index.html` tanpa dependensi.

- Lokal: buka `index.html` di browser.
- Deployment: GitHub Pages (Settings > Pages > Deploy from a branch > `main` / root).
