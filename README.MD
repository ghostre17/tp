# Tugas Besar Teori Peluang

**Analisis Penerapan Distribusi Poisson pada Berbagai Dataset**
Kelompok Satria Baja Hitam, IF-05-02

| Nama | NIM |
|---|---|
| Rafidh Fitrah Uluelang | 108072530012 |
| Haziel Agalio Sapury | 108072530007 |
| M. Daffa Aulia Albar | 108072530028 |
| Muhammad Reyhan Asahy | 108072500150 |

## Ringkasan

| Kasus | n | λ | Variansi sampel | Kesesuaian |
|---|---|---|---|---|
| 1. Gol Bundesliga | 612 | 1,4428 | 1,5074 | Sesuai |
| 2. Kematian pesepeda London | 208 | 0,5673 | 0,5268 | Sesuai |
| 3. Penemuan ilmiah besar | 40 | 3,725 | 3,7942 | Cukup sesuai |
| 4. Gol Premier League | 9.380 | 2,718 | 2,787 | Sesuai |

Kesesuaian dinilai dari kedekatan mean dengan variansi serta peluang Poisson dengan proporsi data.

Fungsi peluang: P(X = x) = e^(−λ) λ^x / x!, dengan λ diduga dari rata-rata sampel.

## Kasus 1: Gol Bundesliga

Data: musim 1997 (306 pertandingan, 1 Agustus 1997 sampai 9 Mei 1998), dataset `Bundesliga` dari package R `vcd` via Rdatasets.

X = banyaknya gol satu tim dalam satu pertandingan. Total 883 gol dari 612 pengamatan.

| Peristiwa | Peluang Poisson | Proporsi data |
|---|---|---|
| P(X = 0) | 0,2363 | 0,2500 |
| P(X = 2) | 0,2459 | 0,2418 |
| P(X ≥ 3) | 0,1769 | 0,1830 |

## Kasus 2: Kematian Pesepeda di London

Data: `CyclingDeaths` dari package R `vcdExtra` via Rdatasets, tahun 2005–2012.

X = banyaknya pesepeda yang meninggal dalam satu periode 2 minggu. Total 118 kematian dari 208 periode.

| Peristiwa | Peluang Poisson | Proporsi data |
|---|---|---|
| P(X = 0) | 0,5671 | 0,5481 |
| P(X = 1) | 0,3217 | 0,3606 |
| P(X = 2) | 0,0912 | 0,0673 |
| P(X ≥ 3) | 0,0200 | 0,0240 |

## Kasus 3: Penemuan Ilmiah Besar per Tahun

Data: dataset `discoveries` dari R, dibatasi pada tahun 1890–1929.

X = banyaknya penemuan ilmiah besar dalam satu tahun. Total 149 penemuan dari 40 tahun.

| Peristiwa | Peluang Poisson | Proporsi data |
|---|---|---|
| P(X = 0) | 0,0241 | 0,0500 |
| P(X = 2) | 0,1673 | 0,2750 |
| P(X ≥ 3) | 0,7188 | 0,6750 |

## Kasus 4: Gol Premier League

Data: 9.380 pertandingan, 19 Agustus 2000 sampai 5 Mei 2025.

X = total gol dalam satu pertandingan.

| Peristiwa | Peluang Poisson | Proporsi data |
|---|---|---|
| P(X = 0) | 0,0660 | 0,0738 |
| P(X = 1) | 0,1794 | 0,1733 |
| P(X = 2) | 0,2438 | 0,2386 |
| P(X = 3) | 0,2209 | 0,2193 |

Mean (2,718) dan variansi (2,787) berdekatan, dan peluang Poisson mendekati proporsi data. Selisih terbesar pada tabel ada di 0 gol.

## Struktur Repo

| File | Isi |
|---|---|
| `bundesliga.ipynb` | Analisis Bundesliga |
| `pesepeda_london.ipynb` | Analisis kematian pesepeda |
| `jumlah_penemuan.ipynb` | Analisis penemuan ilmiah |
| `data/` | Dataset, termasuk data Premier League (`epl_final(1).csv`) |

## Cara Menjalankan

```bash
pip install pandas numpy scipy matplotlib seaborn notebook
jupyter notebook
```