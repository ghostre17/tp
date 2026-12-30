# TUGAS BESAR TEORI PELUANG
## Analisis Penerapan Distribusi Poisson pada Berbagai Dataset
##  Kelompok Satria Baja Hitam IF-05-02

## Anggota Kelompok:
1. Rafidh Fitrah Uluelang - 108072530012
2. Haziel Agalio Sapury - 108072530007
3. M. Daffa Aulia Albar - 108072530028
4. Muhammad Reyhan Asahy - 108072500150

## 1. Bundesliga
## problem/data: 
Banyaknya gol dalam pertandingan sepak bola merupakan kejadian yang relatif jarang, terjadi secara acak, dan dihitung per satuan pertandingan, sehingga dapat dimodelkan dengan distribusi Poisson. Data yang digunakan adalah hasil pertandingan Bundesliga musim 1997 (306 pertandingan; 1 Agustus 1997 sampai 9 Mei 1998) dari dataset Bundesliga, package R vcd, via Rdatasets. Setiap pertandingan menghasilkan dua pengamatan (gol tim kandang dan tim tandang), sehingga diperoleh n = 612 pengamatan. Jumlah gol yang dicetak satu tim bernilai 0 sampai 6.

```teks
    observasi      harapan
0          153  144.592845
1          199  208.620068
2          148  150.499608
3           74   72.380803
4           26   26.107945
5           10    7.533763
6            2    1.811632
```

## Peubah acak:
X = banyaknya gol yang dicetak oleh satu tim dalam satu pertandingan. X adalah peubah acak diskrit dengan X ∈ {0, 1, 2, ...}, dan diasumsikan X ~ Poisson(λ).

## Parameter
λ = rata-rata gol per tim per pertandingan. Dari data, total gol = 883 sehingga λ̂ = 883/612 ≈ 1,4428.

## Peluang

```teks
Peristiwa	Peluang Poisson	Proporsi data
P(X = 0)	0,2363	153/612 = 0,2500
P(X = 2)	0,2459	148/612 = 0,2418
P(X ≥ 3)	0,1769	112/612 = 0,1830
```

Peluang suatu tim tidak mencetak gol sebesar 23,63%, mencetak tepat 2 gol sebesar 24,59%, dan mencetak 3 gol atau lebih sebesar 17,69%. 
Nilai-nilai ini dekat dengan proporsi pada data.

## Mean dan variansi:
Secara teoretis, E(X) = Var(X) = λ ≈ 1,4428. Dari data: mean sampel = 1,4428, variansi sampel = 1,5074, dengan rasio variansi/mean ≈ 1,045.Rasio yang mendekati 1 menunjukkan asumsi Poisson (equidispersion) cukup beralasan.






# 2. Discoveries

## Permasalahan dan eksperimen (data yang digunakan)
Penelitian ini bertujuan untuk mengamati pola frekuensi kejadian dalam periode tahunan menggunakan distribusi Poisson. Data yang digunakan merupakan data observasi selama 40 tahun, mulai dari tahun 1890 hingga 1929. Setiap observasi menunjukkan jumlah kejadian yang tercatat dalam satu tahun. Eksperimen dilakukan dengan mengamati jumlah kejadian pada setiap tahun, kemudian menggunakan distribusi Poisson untuk memodelkan probabilitas terjadinya sejumlah kejadian dalam satu tahun.

```teks
Jumlah Kejadian (X) | Frekuensi Observasi |	Frekuensi Harapan
0	                                  2	                0.965
1	                                  0	                3.593
2	                                 11	                6.692
3	                                  8	                8.309
4	                                  6	                7.738
5	                                  4	                5.765
6	                                  5	                3.579
7	                                  3	                1.904
8	                                  1	                0.887
9	                                  0	                0.367
10	                                  0	                0.137
11	                                  0	                0.046
```

## Peubah acak:
X = banyaknya kejadian yang tercatat dalam satu tahun.
X merupakan peubah acak diskrit dengan nilai X = {0,1,2,3,...} dan diasumsikan mengikuti distribusi Poisson

## Parameter
λ = rata-rata jumlah kejadian dalam satu tahun.
Berdasarkan data, total kejadian adalah 149 dengan jumlah pengamatan sebanyak 40 tahun. Oleh karena itu, estimasi parameter Poisson diperoleh dari rata-rata jumlah kejadian:
λ = 149/40 = 3,725.
Dengan demikian, parameter distribusi Poisson yang digunakan adalah λ = 3,725.

## Peluang
Dengan menggunakan parameter λ=3,725, beberapa peluang kejadian dapat dihitung menggunakan fungsi probabilitas distribusi Poisson.
```teks
Peristiwa	Peluang Poisson	Proporsi Data
P(X=0)	0,0241	2/40 = 0,0500
P(X=2)	0,1673	11/40 = 0,2750
P(X>=3)	0,7188	27/40 = 0,6750
```
Berdasarkan perhitungan tersebut, peluang tidak terjadinya kejadian dalam satu tahun adalah sekitar 2,41%, peluang terjadinya tepat 2 kejadian adalah sekitar 16,73%, sedangkan peluang terjadinya 3 kejadian atau lebih adalah sekitar 71,88%.

Nilai peluang teoretis tersebut dapat dibandingkan dengan proporsi aktual pada dataset. Terdapat beberapa perbedaan antara keduanya, tetapi hal tersebut dapat terjadi karena distribusi Poisson merupakan model probabilitas teoretis, sedangkan data yang digunakan hanya terdiri dari 40 pengamatan.

## Mean dan Variansi
Secara teoretis, distribusi Poisson memiliki nilai mean dan variansi yang sama dengan parameternya:E(X)=Var(X)=λ

Karena parameter yang diperoleh adalah λ=3,725, maka:
- Mean teoretis = 3,725
- Variansi teoretis = 3,725
Sementara itu, berdasarkan perhitungan terhadap data aktual diperoleh:
- Mean sampel = 3,725
- Variansi sampel = 3,7942

Rasio variansi terhadap mean adalah: 3,7942/3,725 = 1,0186

Rasio variansi terhadap mean yang mendekati 1 menunjukkan bahwa variansi data aktual relatif dekat dengan mean-nya. Hal ini sesuai dengan salah satu karakteristik distribusi Poisson, yaitu memiliki mean dan variansi yang sama (equidispersion).

Dengan demikian, distribusi Poisson dapat digunakan sebagai pendekatan untuk memodelkan jumlah kejadian tahunan pada dataset tersebut.





# 4. Epl Match
Perhitungan gol di sepak bola premier leage adalah kejadian acak tetapi kita disini menghitung satuan angka (1,2,3... gol) per pertandingan. Sehingga data ini dapat dimodelkan dengan poisson. Data yang digunakan adalah data pertandingan premier league dari tahun 2000-2025 dengan total 9.380 pertandingan.

## Peubah Acak
x = Banyaknya gol yang dicetak dalam 1 pertandingan

## Parameter
λ = rata-rata jumlah gol yang didapat.

## Mean dan Varian
```teks
Home goals: mean = 1.54 , varian = 1.70
Away goals: mean = 1.18 , varian = 1.34
Total goals (home + away): mean = 2.72 
Total goals (home + away): Var(x + y) = var(x) + var(y) + 2*Cov(x,y)
Cov(x,y) = -0.1286 
sehingga var(x + y) = 1.70 + 1.34 + 2(-0.1286) = 2.79
```

Bisa dilihat pada data ini varian dan mean memiliki total yang hampir sama. Polaini sangat mendekati ciri-ciri poisson yang memiliki twin number yaitu mean dan varian yang mendekati sama.

## Peluang
```teks
Rumus: P(x) = (e^(-λ)*λ^x) / x!
Jadi: p(x) = (e^(-2.72)*2.72^0) / 0! = 0.0659 
Jadi: p(x) = (e^(-2.72)*2.72^1) / 1! = 0.1792
Jadi: p(x) = (e^(-2.72)*2.72^2) / 2! = 0.2437
Jadi: p(x) = (e^(-2.72)*2.72^3) / 3! = 0.2209
```

Berdasarkan perhitungan tersebut dapat diartikan peluang terjadinya 0 gol dalam 1 pertandingan adalah 6.59%, peluang terjadinya 1 gol dalam pertandingan adalah 17.92% begitupun seterusnya. Dan dari situ jika kita kalikan dengan jumlah seluruh pertandingan maka didapat 0.0659 * 9380 = 618.14 dibulatkan ke yang terbesar manjadi 619. berarti poisson menebak 619 pertandingan dari 9380 pertandingan hasilnya 0-0. dan fakta yang terdapat di data adalah 692 (cukup dekat) dari 9380 pertandingan. Dari 0-3 gol dengan begitu didapatkan data secara keseluruhan:

```teks
0 gol | Fakta = 692 pertandingan |Poisson = 619 pertandingan
1 gol | Fakta = 1626 pertandingan |Poisson = 1683 pertandingan
2 gol | Fakta = 2238 pertandingan |Poisson = 2287 pertandingan
3 gol | Fakta = 2057 pertandingan |Poisson = 2072 pertandingan
```

