# uts-ml-
# Sumber Data ISPU DKI Jakarta

- Nama data: Indeks Standar Pencemar Udara (ISPU) di Provinsi DKI Jakarta
- Sumber: https://satudata.jakarta.go.id (kata kunci: `Indeks Standar Pencemar Udara`)
- Berkas mentah: `data/raw/data-indeks-standar-pencemar-udara-(ispu)-di-provinsi-dki-jakarta-komponen-data.xlsx` (sheet `Data`, 3.501 baris × 13 kolom)
- SHA-256 berkas mentah: `901934efc0e138335c168331288d37a5a8608d3891899aea7c489455b491b21f`
- Lisensi: salin teks lisensi persis dari halaman unduhan portal
- Tanggal unduh: `10-12-2026`
- Rentang pengamatan valid: `2024-01-01` s.d. `2025-11-30`
- Satuan observasi: 1 stasiun SPKU (`DKI1`-`DKI5`) pada 1 tanggal pengamatan

## Cara Menyiapkan
1. Simpan berkas `.xlsx` asli di `data/raw/` tanpa mengedit sel di Excel.
2. Jalankan `notebooks/01_eda.ipynb` untuk menyusun `data/ispu_gabungan_bersih.csv` dan mengunci `data/split_uji.csv`.