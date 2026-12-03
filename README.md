# Segmentasi RFM Nasabah Microfinance: Dari Riwayat Cicilan ke Prioritas Collection & Pinjaman Lanjutan

Analisis 42.144 pembayaran cicilan dari 5.000 pinjaman microfinance untuk membagi nasabah aktif ke segmen yang bisa langsung ditindaklanjuti: **siapa yang perlu ditagih, siapa yang perlu dijaga, dan siapa yang siap ditawari pinjaman lanjutan**.

## Business Problem

RFM (*Recency, Frequency, Monetary*) lazim dipakai di ritel. Kalau diterapkan mentah-mentah ke pinjaman cicilan, RFM justru menandai nasabah yang sudah **lunas** sebagai "hilang". Project ini mengadaptasi RFM untuk riwayat cicilan, lalu menguji apakah segmennya benar-benar **memprediksi masalah bayar**, supaya tim collection dan marketing yang tenaganya terbatas tahu nasabah mana yang ditangani lebih dulu dan dengan cara apa.

## Dataset & Tools

- **Data:** [Kiva Loans (Duke University, Statistical Science)](https://stat.duke.edu/datasets/kiva-loans), file `loans_samp_0(1).xls`: 42.144 baris × 42 kolom (1 baris = 1 pembayaran), 5.000 pinjaman microfinance di 51 negara melalui 120 mitra lapangan, pembayaran April 2006 sampai 1 Januari 2010 (USD)
- **Tools:** Python (pandas, numpy, matplotlib, scikit-learn)

File `.xls` dari sumber sebenarnya teks CSV (Latin-1), jadi dibaca dengan `read_csv`, bukan sebagai file Excel. Tidak ada baris yang dibuang dan tidak ada nilai yang diisi tebakan.

## Metodologi

| Tahap | Isi | Hasil |
|---|---|---|
| 1. Cleaning & EDA | Audit kualitas data, ritme setoran dan jadwal cicilan, arti recency per status pinjaman | [`notebooks/01_cleaning_eda.ipynb`](notebooks/01_cleaning_eda.ipynb) |
| 2. Segmentasi RFM | Skor RFM, 4 segmen berbasis aturan, validasi (KMeans, uji out-of-time, uji sensitivitas ambang), profil, dan rekomendasi | [`notebooks/02_rfm_segmentation.ipynb`](notebooks/02_rfm_segmentation.ipynb) |

**Definisi.** *R* = hari sejak cicilan > 0 USD terakhir per 1 Januari 2010. *F* = jumlah cicilan > 0 USD. *M* = total USD yang sudah dibayar. *Delinquent* = penanda Kiva bahwa pinjaman tertinggal dari jadwal. *Bermasalah* = gagal bayar atau masih delinquent. 1 pinjaman diperlakukan sebagai 1 nasabah.

**Segmen** (hanya untuk 1.818 pinjaman aktif; skor FM = rata-rata skor kuintil F dan M, 1–5):

| Segmen | Aturan | Nasabah |
|---|---|---|
| Lancar Mapan | R ≤ 30 hari, skor FM > 3 | 674 (37,1%) |
| Lancar Awal | R ≤ 30 hari, skor FM ≤ 3 | 893 (49,1%) |
| Telat | R 31–90 hari | 151 (8,3%) |
| Menunggak | R > 90 hari | 100 (5,5%) |

Ambang R mengikuti siklus cicilan (median jarak antar-cicilan 30 hari) dan bucket DPD 30/90 hari. Ambang ini diuji khusus untuk 562 pinjaman **bersetoran mingguan**, yang nasabahnya bercicilan mingguan tetapi kewajiban mitranya ke Kiva tetap bulanan. Ambang per siklus (7/21 hari) tidak menaikkan daya pisah (AUC 0,738 vs 0,737 pada uji per 1 Juli 2009) dan membuat label tidak konsisten (Menunggak mingguan hanya 59,2% delinquent vs 97,7% bulanan), jadi 30/90 hari dipertahankan untuk semua pinjaman.

KMeans dipakai sebagai pembanding, bukan pengganti: silhouette tertingginya hanya 0,409 (struktur lemah) dengan kecocokan sedang terhadap segmen aturan (ARI 0,426).

## Key Findings

1. **RFM ala ritel salah membaca pinjaman cicilan.** Di seluruh pinjaman, recency hampir identik dengan umur pinjaman (korelasi peringkat 0,86), dan **93,5%** pinjaman dengan skor R terburuk (skor 1–2) sudah **lunas**. Karena itu segmentasi hanya dihitung untuk 1.818 pinjaman aktif.
2. **Recency adalah alarm tunggakan yang tajam.** Di pinjaman aktif, delinquent 0,7% bila membayar dalam 30 hari terakhir, lalu 25,2% (31–90 hari) dan 98,0% (> 90 hari). Skor R kuintil gagal menangkap pola ini: skor 2–4 sama-sama 0,0% delinquent.
3. **Segmen memprediksi masalah setahun ke depan.** Dihitung per 1 Januari 2009, segmen Lancar Mapan berakhir bermasalah 1,5%, Lancar Awal 7,8%, Telat 54,5%, dan Menunggak 90,0% per 1 Januari 2010, selisih **60,4 kali** antara Menunggak dan Lancar Mapan.
4. **Beban sangat timpang.** Telat + Menunggak hanya 13,8% nasabah aktif dan 9,6% sisa pinjaman (USD 63.554), tetapi memuat **92,5%** pinjaman delinquent. Lancar Awal memegang 62,0% sisa pinjaman.
5. **Risiko terbesar datang dari mitra, bukan dari nasabah.** 88,0% nasabah Menunggak berasal dari 2 mitra (102 Tanzania dan 60 Pakistan). Pada uji out-of-time, 44 dari 55 kasus Lancar Awal berasal dari satu mitra yang masih lancar lalu berhenti menyetor, sesuatu yang tidak terlihat di skor nasabah.

## Grafik Utama

![Recency per status pinjaman](outputs/01_recency_per_status.png)

![Uji out-of-time segmen](outputs/02_uji_out_of_time.png)

![Profil segmen](outputs/02_profil_segmen.png)

Grafik lain ada di [`outputs/`](outputs/), beserta contoh hasil segmentasi 100 baris ([`rfm_segmen_sample100.csv`](outputs/rfm_segmen_sample100.csv)).

## Business Recommendation

1. **Collection: hubungi segmen Telat dalam 7 hari** (151 nasabah), dahulukan yang bersetoran mingguan: 51,5% delinquent vs 17,8% untuk setoran bulanan, dan pada uji per 1 Juli 2009, 13 dari 14 berakhir bermasalah vs 34 dari 49. Lebih dari separuh Telat berakhir bermasalah dalam setahun.
2. **Perlakukan Menunggak sebagai masalah mitra.** Eskalasi ke 2 mitra yang memegang 88,0% Menunggak: audit setoran dan tahan penyaluran baru sampai setoran pulih.
3. **Pasang alarm level mitra** (setara cabang): porsi pinjaman aktif per mitra dengan R > 30 hari, dipantau setiap minggu.
4. **Jaga Lancar Awal**, pemegang 62,0% sisa pinjaman, dengan pengingat sebelum jatuh tempo di cicilan-cicilan pertama.
5. **Marketing: tawarkan pinjaman lanjutan** ke 256 nasabah Lancar Mapan yang sudah membayar ≥ 80% dan 1.162 nasabah yang lunas dalam 180 hari terakhir.
6. **Hitung ulang segmen setiap bulan dan uji dampaknya** dengan A/B test, misalnya pengingat vs tanpa pengingat di Lancar Awal.

## Limitations

- Data **microfinance internasional 2006–2009 (Kiva)**, jadi angka dan ambangnya menggambarkan cara kerja metode, bukan patokan untuk portofolio kredit lain.
- Pembayaran adalah **setoran mitra lapangan ke Kiva**, bukan pembayaran langsung nasabah. Mitra bisa menalangi cicilan yang macet, jadi tingkat gagal bayar 2,00% adalah batas bawah. Untuk 562 pinjaman yang nasabahnya bercicilan mingguan, keterlambatan nasabah ke mitra juga tidak terlihat sampai mitra berhenti menyetor.
- **Jadwal hanya memuat cicilan pertama** (jatuh tempo dan nominal), jadi jadwal lengkap tidak bisa direkonstruksi dan R adalah hari sejak setoran terakhir, bukan DPD resmi. Dengan jadwal angsuran lengkap, R sebaiknya diganti DPD, dan untuk cicilan mingguan ambangnya dinyatakan dalam jumlah angsuran terlewat.
- **1 pinjaman = 1 nasabah**; riwayat lintas pinjaman tidak tersedia, jadi pinjaman lanjutan tidak bisa diamati.
- Uji out-of-time hanya memuat 22 pinjaman Telat dan 30 Menunggak. Lancar Mapan vs Lancar Awal tidak stabil sebagai pembeda risiko (5,4% vs 6,3% pada uji per 1 Juli 2009), sehingga skor FM dipakai untuk nilai, bukan risiko.
- Dataset ini jarang dipakai untuk RFM, jadi desain skor diadaptasi sendiri dari pola data.
- Semua temuan adalah **hubungan, bukan sebab-akibat**.

## Resume Bullet Point

> Membangun segmentasi RFM untuk 1.818 pinjaman microfinance aktif dari 42.144 pembayaran cicilan dengan Python (pandas, scikit-learn): mengganti kuintil recency ala ritel (93,5% pinjaman dengan skor terburuk ternyata sudah lunas) dengan ambang berbasis siklus cicilan (30/90 hari), lalu memvalidasi 4 segmen secara out-of-time: 1,5% vs 90,0% pinjaman berakhir bermasalah setahun kemudian (60,4 kali), dengan 92,5% pinjaman delinquent terkonsentrasi di 13,8% nasabah aktif.

## Cara Menjalankan Ulang

1. Unduh `loans_samp_0(1).xls` dari [halaman Kiva Loans Duke](https://stat.duke.edu/datasets/kiva-loans) ke `data/raw/` tanpa mengganti nama file. Jangan dibuka lalu disimpan ulang di Excel: beberapa nama peminjam mengandung karakter TAB yang dianggap Excel sebagai pemisah kolom, sehingga isi baris bergeser.
2. Siapkan Python 3.14:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Jalankan notebook berurutan:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace notebooks/01_cleaning_eda.ipynb
   jupyter nbconvert --to notebook --execute --inplace notebooks/02_rfm_segmentation.ipynb
   ```
   Notebook 01 menulis data olahan ke `data/processed/` (tidak di-commit). Notebook 02 menulis grafik dan contoh 100 baris ke `outputs/`.
