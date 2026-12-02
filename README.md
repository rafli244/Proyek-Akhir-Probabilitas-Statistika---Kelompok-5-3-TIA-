# Proyek Akhir Probabilitas dan Statistika — Jalur A (Per Hari)

**Judul:** Analisis Perbedaan Intensitas Titik Panas Harian (*Fire Radiative Power*) antara Musim Kemarau dan Musim Hujan di Provinsi Riau Tahun 2019–2023 Menggunakan Uji Mann-Whitney U

## Identitas Kelompok 5 (Kelas 3 TIA)
- Rafli Hanafi (2455301157)
- Aditya Aulia Subhan (2455301007)
- M. Fitra Azizi (2355301103)
- Abiyyu Nauval Sugiarto (2455301002)

**Dosen Pengampu:** Mona Elviyenti, S.Si., M.Si.  
**Program Studi:** Teknik Informatika — Politeknik Caltex Riau (2026)

## Ringkasan Metodologi & Hasil (Jalur A)
- **Sumber Data:** NASA FIRMS MODIS C6.1 (`Fire Archive Indonesia 2019-2023.csv`, 188.506 baris) disaring dengan batas Provinsi Riau GADM 4.1 (level 1, termasuk titik pesisir radius 2 km proyeksi UTM `EPSG:32647`), kebakaran vegetasi (`type == 0`), dan `FRP > 0` → menghasilkan **14.572** titik valid dan **966** hari valid (**560** hari Kemarau, **406** hari Hujan).
- **Uji Prasyarat (α = 0,05):** Uji Kolmogorov-Smirnov dan Levene menunjukkan distribusi tidak normal (`p < 0,001`) dan varians tidak homogen (`p = 0,0188` antarmusim; `p = 0,0049` antartahun) → ditetapkan **Jalur Non-Parametrik**.
- **Uji Hipotesis:**
  - **Mann-Whitney U (Kemarau vs Hujan):** Median `15,28 MW` vs `13,25 MW`; `U = 125.523,5`; `Z = 2,7669`; `p = 0,0057`; `r = 0,089` (**Tolak H0**, ukuran efek sangat kecil).
  - **Kruskal-Wallis H (Antar Tahun 2019–2023):** `H = 34,0550`; `df = 4`; `p < 0,001`; `ε² = 0,0353` (**Tolak H0**, ukuran efek kecil; *post-hoc* Bonferroni signifikan pada `2019 vs 2021`, `2022`, dan `2023`).
  - **Rank Spearman (Jumlah Titik Harian vs Median FRP Harian):** `ρ = 0,039`; `p = 0,226` (`n = 966`; **Gagal Menolak H0**).
  
## Isi Repositori
- `Fire Archive Indonesia 2019-2023.csv`: Dataset mentah titik panas NASA FIRMS MODIS C6.1 wilayah Indonesia tahun 2019–2023 (188.506 baris, 15 kolom).
- `README.md`: Ringkasan identitas kelompok, metodologi Jalur A (per hari), dan hasil uji statistik.
