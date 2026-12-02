---
name: "top30-video-ctor-gmv-tumbuh"
description: "Ranking mingguan Top 30 video untuk diiklankan per brand client Tumbuh dari 2 file Video Performance List (internal/official + eksternal/afiliator), urut Pesanan (min 10 pesanan, CTOR >1%), otomatis jadi tab baru di Google Sheet brand yang sama."
---

# Top 30 Video Iklan by Pesanan (Tumbuh Agency)

Dipakai saat Rizky kirim file **Video Performance List** (export TikTok Shop Seller Center) untuk satu brand, biasanya tanpa instruksi panjang ("sortir kayak kemarin", "top 30", atau cuma kirim 2 file). Tujuannya memilih **30 video** yang akan diiklankan minggu itu, karena slot iklan per brand dibatasi 30. Hasilnya **otomatis ditaruh sebagai tab baru di Google Sheet brand yang sama**, jadi link-nya tidak pernah berubah.

## 1. Input & cek file

Tiap minggu Rizky kirim **dua file**:
1. **Internal**: akun tertaut, official & marketing milik brand (contoh Raecca: raeccaid, raeccaofficial, raecca.officialll, raeccaidn). Biasanya ribuan baris.
2. **Eksternal**: akun afiliator. Biasanya puluhan ribu baris dan ribuan kreator.

Sebelum mengolah:
- Baca kedua file. Baris 1 berisi `[Rentang Tanggal]: YYYY-MM-DD ~ YYYY-MM-DD`, header di **baris 3** (`header=2` di pandas).
- Tentukan mana internal dan mana eksternal dari daftar `Nama Kreator`: sedikit kreator dengan nama brand berarti internal, ribuan kreator berarti eksternal.
- **Cek file kembar** (md5 sama atau isinya identik) dan cek apakah keduanya sama-sama internal atau eksternal. Kalau iya, berhenti dan minta file yang kurang. Jangan bikin Top 30 dari satu sumber saja.
- Cek periode kedua file sama dan tidak ada ID video yang dobel di antara keduanya.
- Kolom eksternal punya `Negara kreator`, internal tidak. Itu normal.
- Tentukan brand dari nama akun internal. Kalau ragu, tanya.
- Salin upload ke folder kerja sendiri, jalankan Python dengan `-I`.

## 2. Definisi metrik (dari kolom file)

- **CTOR** = `Pesanan SKU teratribusi` ÷ `Klik Produk` (kolom `CTOR (pesanan SKU)`, string persen, misal "3.36%").
- **CTR** = kolom `Rasio klik tayang (Video)` (string persen).
- **GMV** = `GMV dari video (Rp)` (total langsung + tidak langsung).
- **Pesanan** = `Pesanan SKU teratribusi`.
- Konversi persen: hapus `%` dan `,`, lalu ÷100.

## 3. Aturan seleksi (yang sudah di-acc Rizky)

1. Gabungkan internal + eksternal. Tambahkan kolom `Sumber Akun`: "Internal / Official & Marketing" atau "Eksternal / Afiliator".
2. Filter: **Pesanan ≥ 10** dan **CTOR > 1%**. Tidak ada filter lain (Klik Produk, CTR, median CTOR, dan skor gabungan sudah tidak dipakai).
3. Urutkan **Pesanan dari terbanyak**. Kalau pesanan sama, urutkan CTOR lebih tinggi dulu, lalu GMV lebih besar.
4. Ambil **30 teratas**. Kalau yang lolos kurang dari 30, ambil semua yang lolos dan sebutkan jumlahnya di laporan (jangan longgarkan syarat tanpa izin Rizky).
6. ID Video disimpan sebagai **teks** supaya 19 digitnya tidak terpotong.
7. Link video = `https://www.tiktok.com/@{Nama Kreator}/video/{ID Video}`.

Jangan mengarang angka. Semua angka dihitung dari file.

## 4. Format tab (wajib sama)

Nama tab: `Top 30 {tgl awal}–{tgl akhir} {Bulan singkat}`, misal `Top 30 16–22 Nov`. Kalau periodenya lintas bulan, tulis `Top 30 28 Nov–4 Des`.

- **A1**: `{Brand} — Ranking Video by Pesanan` (bold, 16pt, navy #1F2A5C)
- **A2**: `Periode: {d–d Bulan YYYY} · Gabungan akun internal (official & marketing) + eksternal (afiliator) · Syarat: Pesanan ≥10, CTOR >1% · Urut Pesanan terbanyak` (italic, abu-abu)
- **A3**: kosong
- **Baris 4 header**, fill navy #1F2A5C, teks putih bold, rata tengah:
  `Rank | Kreator | Link Video | ID Video | CTOR | GMV (Rp) | Pesanan | Klik Produk | CTR | Sumber Akun | Kode Boost | Checklist`
- **Baris 5–34** data:
  - Rank bold, rata tengah
  - CTOR & CTR format `0.00%`. CTOR bold biru #3B5BDB dengan fill hijau muda #E5F4E4
  - GMV, Pesanan, Klik format `#,##0`
  - Sumber Akun: fill ungu muda #EFEDFF untuk internal, biru muda #E7F1FB untuk eksternal
  - **Kode Boost** dibiarkan kosong (diisi tim)
  - **Checklist** berupa checkbox (data validation `BOOLEAN`, nilai awal FALSE)
- Freeze baris 1–4 dan kolom A–B. Font Arial. Lebar kolom kira-kira (px) A 56, B 150, C 340, D 160, E–I 90–110, J 220, K 250, L 80.

## 5. Tempat output: otomatis tab baru di sheet yang sama

Rizky cukup kirim 2 file. Jangan tanya mau ditaruh di mana: langsung update sheet brand yang sudah ada dengan **tab baru**, link tetap sama, tab lama tidak diubah.

Baca skill `google-workspace` + `references/sheets.md` dulu.

**Sheet per brand (sudah ada):**

| Brand | Google Sheet ID |
|---|---|
| Raecca | `114yZ65J5HWjLp40NXWX9D0IBZO1Pg0vMkj-zrei1nI0` |

Link: `https://docs.google.com/spreadsheets/d/{ID}/edit`

Langkah:
1. `get_spreadsheet` (fields `sheets.properties`) untuk melihat tab yang ada. Kalau tab untuk periode itu sudah ada, jangan ditimpa: tanya Rizky dulu.
2. `update_spreadsheet` → `addSheet` dengan `index: 0` (paling depan) dan judul tab sesuai format. Ambil `sheetId` dari reply.
3. `update_values` ke `'{tab}'!A1:L34`: judul, periode, baris kosong, header, 30 baris data. ID Video ditulis dengan awalan `'` supaya tetap teks. CTOR/CTR ditulis sebagai angka pecahan (0.0573), Checklist `false`.
4. Satu `update_spreadsheet` untuk semua format: `repeatCell` (font, fill, number format, alignment), fill Sumber Akun per baris, `setDataValidation` `BOOLEAN` di L5:L34, lebar kolom (`updateDimensionProperties`), freeze 4 baris + 2 kolom (`updateSheetProperties`).
5. Verifikasi (bagian 6).

**Brand belum ada di tabel:** cari dulu di Drive (`title contains '{Brand} — Ranking Video'`) supaya tidak bikin file dobel. Kalau memang belum ada, buat .xlsx dengan openpyxl sesuai format, upload lewat Drive `create_file` (convert ke Google Sheet) dengan judul "{Brand} — Ranking Video by CTOR & GMV (Top 30 Iklan)", lalu pasang checkbox `BOOLEAN` di L5:L34. Kasih tahu Rizky link-nya, dan sarankan ID-nya ditambahkan ke tabel di atas supaya minggu depan langsung masuk ke file yang sama.

**Akses edit:** share `anyoneWithLink` role `writer` hanya saat membuat file baru dan Rizky minta akses dibuka. File yang sudah ada tidak perlu di-share ulang.

Kalau Google Sheets tidak tersedia di sesi itu, bilang ke Rizky dan minta connector-nya dinyalakan. Jangan bikin file baru sebagai gantinya.

## 6. Verifikasi sebelum lapor

Baca ulang tab baru (`get_values`) dan pastikan:
- 30 baris, urutan Rank 1–30
- ID video utuh (19 digit) dan link benar
- persen tampil benar (bukan 573%)
- checkbox ada di 30 baris
- warna Sumber Akun sesuai
- tab lama tidak berubah

## 7. Laporan ke Rizky (singkat, Bahasa Indonesia, santai)

- Link file (sama seperti sebelumnya) + nama tab baru.
- 3–5 poin yang perlu keputusan, semuanya dihitung dari data:
  - perubahan total GMV, total pesanan Top 30, dan jumlah video lolos dibanding minggu lalu (ambil dari tab minggu lalu kalau ada)
  - video yang **bertahan** di Top 30 dari minggu lalu vs yang **baru masuk**
  - **konsentrasi kreator** (satu kreator memakai banyak slot, misal >3). Tawarkan batas maksimal 3 per kreator.
  - berapa video internal yang masuk
  - video dengan pesanan banyak tapi CTOR mepet (1–2%): volumenya datang dari traffic besar, bukan konversi kuat, jadi perlu dipantau saat diiklankan
  - akun yang kelihatannya milik brand tapi tercatat di file eksternal (contoh: raeccabeauty)
- Jangan menyimpulkan "CTOR bagus pasti bagus saat diiklankan" tanpa data iklan. Kalau Rizky kirim report per video dari GMV Max, bandingkan hasilnya.

## Catatan

- Kalau Rizky minta daftar lengkap (bukan cuma top 30), pakai filter yang sama tanpa batas 30, urut Pesanan lalu CTOR.
- Format kolom di atas sudah di-acc Rizky. Jangan diubah tanpa diminta.