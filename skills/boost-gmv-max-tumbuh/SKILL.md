---
name: "boost-gmv-max-tumbuh"
description: "Mingguan: cocokkan top 20 video TTMS, GMV Max per video, dan export Seller Center untuk satu brand; cari kandidat Creative Boost, permata tersembunyi, dan video laku organik yang belum disentuh GMV Max; tulis ke Master Sheet brand."
---

# Boost Video GMV Max (Tumbuh Agency)

Dipakai saat diminta "cek kandidat boost GMV Max {brand}", "top 20 TTMS vs GMV Max", "cari permata tersembunyi", atau rutin mingguan. Tujuannya menemukan video yang terbukti laku tapi jatah spend-nya di GMV Max masih kecil atau nol, lalu menyiapkan daftar Creative Boost dan daftar kode boost yang perlu diminta ulang.

Tiga sumber data, masing-masing jadi satu tab: **TTMS** (browser), **GMV Max** (connector), **Seller Center** (file export dari user). Definisi klik/CTOR beda antar sumber, jadi jangan bandingkan angka CTR/CTOR lintas sumber. **Jangan pernah menjalankan boost, mengeluarkan video, atau mengubah budget tanpa persetujuan user di chat.**

Balas dalam Bahasa Indonesia, singkat, santai.

## 1. Periode

Default: minggu penuh terakhir (Senin–Minggu), misal 24–30 Nov. Periode TTMS dan GMV Max **harus sama persis**.

## 2. Cari akun & sheet brand

1. **Akun iklan**: `auth_advertiser_get`, cari nama brand. Untuk tiap kandidat, `gmv_max_store_list_get` dan pakai akun yang toko-nya `is_gmv_max_available=true` (biasanya akun "{Brand} - WL Tumbuh Agency #000xx"). Catat `advertiser_id`, `store_id`, `store_authorized_bc_id`. Cek project memory dulu, mungkin sudah tercatat.
2. **Master Sheet**: cari di Drive `title contains 'Master Sheet - {Brand}'`. Baca tab `General` untuk **ROI Bottom** dan **Target ROI**. Kalau kosong, tanya user.

## 3. Tarik top 20 TTMS (Market Scope)

Pakai browser user (Claude in Chrome, sudah login):
1. Buka `https://marketscope.tiktok.com/brand/setting/account/select?cb=%2Fbrand%2Fhomepage&accountId=-1`, pilih akun brand (klik radio di kanan baris).
2. Buka `/brand/merchandise/account-performance?accountId={id}`. Set filter tanggal ke periode yang sama.
3. Tabel **"20 video GMV teratas"** (5 baris/halaman, 4 halaman). Ambil: rank, caption, GMV (USD), tayangan, klik, konversi.
4. ID video tidak ada di teks halaman. Ambil dari React fiber tiap `tbody tr`: telusuri `__reactFiber...` → `memoizedProps` sampai 6 level ke atas, ambil angka 19 digit pertama (stringify dengan replacer yang membuang `_owner` dan `children` React element). Ganti halaman dengan klik nomor halaman, tunggu 2 detik, ambil lagi.
5. CTOR TTMS = konversi ÷ klik.

Kalau browser tidak tersedia, minta user upload export top 20 TTMS.

## 3b. Seller Center (export dari user)

Seller Center tidak bisa ditarik lewat connector. Minta user upload file **Video Performance List** (Seller Center > Analitik > Video) untuk periode yang sama. Kalau user tidak upload, lewati tab Seller Center dan bilang di laporan.

1. Baca dengan pandas `header=2` (baris 1 berisi "[Rentang Tanggal]: ...", pakai untuk cek periode). Baca kolom `ID Video` sebagai string.
2. Satu video bisa beberapa baris (per produk). Group by `ID Video`: `Nama Kreator`/`Informasi Video` ambil first, `VV` ambil max, jumlahkan `Klik Produk`, `Pesanan SKU teratribusi`, `GMV dari video (Rp)`. Angka bisa berupa teks berkoma, bersihkan dulu.
3. CTR = Klik Produk ÷ VV, CTOR = Pesanan ÷ Klik Produk. Akun official = nama kreator akun toko brand; sisanya Afiliator.
4. Join ke data GMV Max per video (langkah 4) by ID video: spend, GMV iklan, ROI, gabungan status. Untuk status video yang tidak punya spend, tarik juga `gmv_max_report_get` dims `[item_id]` dengan filter `creative_delivery_statuses` = AUTHORIZATION_NEEDED, EXCLUDED, UNAVAILABLE, REJECTED, NOT_ACTIVE, NOT_DELIVERYING, IN_QUEUE (sort gross_revenue, page_size 1000). Video yang tidak muncul sama sekali = belum di GMV Max.

## 4. Tarik data GMV Max per video

1. `gmv_max_report_get` dims `[campaign_id]` untuk daftar kampanye. Pakai kampanye **produk** saja (LIVE tidak ikut).
2. Dims `[item_group_id]` (filter campaign_ids) untuk daftar SPU.
3. Dims `[item_id]` (filter campaign_ids + item_group_ids), metrics: `creative_delivery_status, cost, gross_revenue, roi, orders, product_impressions, product_clicks, product_click_rate, ad_conversion_rate, ad_video_view_rate_2s, ad_video_view_rate_6s`, sort `gross_revenue`, page_size 300. Output besar tersimpan ke file; olah dengan Python `-I`.
4. Abaikan `item_id = -1` (bukan video). Satu video bisa muncul beberapa baris (beda kampanye/SPU): jumlahkan cost, GMV, order, klik; gabungkan status.
5. Caption/akun: `gmv_max_video_get` keyword=item_id, `need_auth_code_video=true`. Kena rate limit kalau >3 paralel.

## 5. Aturan rekomendasi

Tab TTMS x GMV Max (per video top 20):
- **BOOST**: ROI iklan ≥ Target ROI, CTOR TTMS ≥ median top 20, spend GMV Max < Rp1 jt/minggu
- **PERTAHANKAN**: spend ≥ Rp1 jt dan ROI ≥ ROI Bottom
- **PANTAU**: ROI antara Bottom dan Target, atau ROI bagus tapi CTOR rendah
- **JANGAN BOOST**: ROI iklan < ROI Bottom
- Tambah catatan "butuh otorisasi ulang" kalau ada status `AUTHORIZATION_NEEDED`.

Tab Boost GMV Max (semua video GMV Max, klik ≥100):
- **BOOST** (permata tersembunyi): ROI ≥ Target, CTR atau CVR ≥ median, spend < Rp1 jt. Ambil 15 teratas by GMV.
- **PERTAHANKAN**: spend ≥ Rp1 jt dan ROI ≥ Bottom
- **KELUARKAN**: spend ≥ Rp300 rb dan ROI < Bottom
- **CEK OTORISASI**: status `AUTHORIZATION_NEEDED` dengan GMV ≥ Rp300 rb
- Kolom "Top 20 TTMS?" diisi "Ya (#rank)" atau "Tidak".

Tab Seller Center, 3 tabel (masing-masing **top 10 saja**, jangan tampilkan semua video):
1. **Top 10 Video**: 10 video GMV dari video tertinggi. Rekomendasi: KANDIDAT BOOST (ROI ≥ Target, spend < Rp1 jt, pesanan ≥10), ROI RENDAH (ROI < Bottom dan spend ≥ Rp300 rb), SUDAH JALAN (sisanya yang punya spend), MINTA KODE ULANG, BELUM DAPAT SPEND, BELUM DI GMV MAX. Kolom "Perlu Kode Ulang?" = Ya kalau ada `AUTHORIZATION_NEEDED` di kampanye mana pun.
2. **Permata Tersembunyi** (spend rendah, performa tinggi): klik produk ≥100, pesanan ≥3, spend GMV Max < Rp300 rb/minggu, ROI ≥ Target, CTR ≥ median, CTOR ≥ median (median dari semua video Seller Center dengan klik ≥100). Ambil 10 GMV tertinggi. Rekomendasi: KANDIDAT BOOST, tambah "+ KODE ULANG" kalau AUTH_NEEDED, "(cek status)" kalau NOT_DELIVERING/IN_QUEUE. Tulis di A2 tabel: nilai median, jumlah yang lolos.
3. **Laku Organik, Belum Disentuh GMV Max**: spend GMV Max = 0 dan GMV dari video > 0. Kelompokkan: MINTA KODE ULANG (AUTHORIZATION_NEEDED), BELUM DAPAT SPEND (NOT_DELIVERING / IN_QUEUE / UNAVAILABLE), BELUM DI GMV MAX (tidak ditemukan). Ambil 10 GMV tertinggi. Langkahnya: minta kode boost / masukkan ke GMV Max, lalu tes Creative Boost budget kecil, karena baru terbukti organik, belum di iklan.

Jangan mengarang angka. Semua dari data.

## 6. Tulis ke Master Sheet (3 tab tetap, diupdate tiap minggu)

Nama tab pakai prefix sumber dan **tanpa tanggal**. Periode ditulis di **kolom A "Periode"** (mis. "24–30 Nov 2026") di setiap baris data, jadi tiap minggu cukup update tab yang sama. Kalau tab belum ada, buat. Kalau periode yang sama sudah ada di tab, tanya dulu sebelum menimpa; minggu baru ditaruh di atas data minggu lalu (atau ganti isinya kalau user minta hanya minggu terbaru).

- `[TTMS] Top 20 vs GMV Max`: Periode | Rank TTMS | Rekomendasi | Caption | ID Video | Link Video | GMV TTMS (USD) | Tayangan | Klik | Konversi | CTOR | Spend GMV Max (Rp) | GMV dari Iklan (Rp) | ROI Iklan | Status GMV Max | Catatan | Approve Boost
- `[GMV Max] Kandidat Boost`: Periode | No | Kategori | Alasan | Akun | Caption | ID Video | Link Video | Spend | GMV | ROI | Pesanan | Klik Produk | CTR | CVR | View 2 detik | Status GMV Max | Top 20 TTMS? | Approve
- `[Seller Center] Video Performance`: 3 tabel bertumpuk (Top 10 Video, Permata Tersembunyi, Laku Organik Belum Disentuh GMV Max), masing-masing dengan judul + baris aturan + header sendiri, dipisah 1 baris kosong. Kolom: Periode | No | Rekomendasi | Kreator | Akun | Caption | ID Video | GMV dari Video (Rp) | Pesanan | Klik Produk | Tayangan | CTR | CTOR | Spend GMV Max (Rp) | GMV dari Iklan (Rp) | ROI Iklan | Status GMV Max | Perlu Kode Ulang? | Link | Cek

Catatan teknis Sheets: tab baru dibuat dengan rowCount secukupnya (tambah dengan `appendDimension` kalau perlu). Rumus HYPERLINK lewat API bisa jadi #ERROR! di sheet berlocale Indonesia, jadi tulis link sebagai URL biasa `https://www.tiktok.com/@{kreator}/video/{id}`. Format tabel kedua/ketiga bisa disalin dari tabel pertama dengan `copyPaste` PASTE_FORMAT.

Format: A1 judul bold 16pt navy #1F2A5C, A2 sumber + aturan (italic abu-abu, tanpa tanggal karena periode ada di kolom A), header baris 4 fill navy teks putih bold. ID video sebagai teks (awalan `'`). Link `https://www.tiktok.com/@/video/{id}`. Persen `0.00%`, rupiah `#,##0`, ROI `0.00`. Warna kategori: BOOST hijau, PERTAHANKAN biru muda, PANTAU kuning, JANGAN BOOST/KELUARKAN merah muda. Checkbox BOOLEAN di kolom Approve/Cek. Freeze 4 baris + 3 kolom (Periode, No/Rank, Rekomendasi). Font Arial. Kalau tab periode itu sudah ada, tanya dulu sebelum menimpa.

Verifikasi dengan `get_values` sebelum lapor.

## 7. Laporan ke user

- Link Master Sheet + nama 3 tab.
- Daftar kandidat BOOST (akun, caption singkat, CTOR, ROI, spend).
- Temuan: video dengan spend terbesar tapi ROI < Bottom, jumlah video ROI < Bottom, video yang butuh otorisasi ulang, permata tersembunyi terbaik, dan jumlah + GMV video laku organik yang belum disentuh GMV Max (per kelompok: kode ulang, belum dapat spend, belum di GMV Max).
- Video yang muncul di lebih dari satu sumber (mis. top 20 TTMS dan permata tersembunyi Seller Center) jadi prioritas utama.
- Kalau ada minggu lalu: bandingkan, video boost minggu lalu ROI-nya bertahan atau turun.
- Tutup dengan tanya mau disiapkan Creative Boost untuk kandidat mana. Tidak ada eksekusi tanpa persetujuan.

## Prinsip boost (untuk menjawab pertanyaan user)

- Pakai Creative Boost untuk video terpilih, bukan menaikkan budget kampanye (budget tambahan cenderung lari ke video yang sudah dominan).
- Prioritas: kandidat dari top 20 TTMS dulu, permata tersembunyi sebagai tes kecil 3 hari (datanya tipis, ROI bisa turun saat spend naik).
- Evaluasi 3–7 hari: ROI ≥ Target lanjut, < Bottom stop.
- Mengeluarkan video ROI < Bottom membebaskan budget untuk video lain tanpa menaikkan budget.
- Video afiliator hanya bisa ikut GMV Max kalau sudah terotorisasi (kode boost / ad authorization code dari kreator). Video akun official tidak perlu kode.
- Dua jenis potensi yang tertahan GMV Max: (1) permata tersembunyi, sudah terbukti di iklan tapi spend kecil, langsung Creative Boost; (2) laku organik tapi spend nol (otorisasi habis, tidak dikirim, atau belum masuk), minta kode / masukkan dulu lalu tes kecil.
- Seller Center cukup dicek bulanan kalau user tidak mau export tiap minggu; TTMS + GMV Max tetap mingguan.