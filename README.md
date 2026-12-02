Sistem Pengambilan Keputusan
1. Deskripsi
Proyek ini merupakan Sistem Pendukung Keputusan (SPK) yang bertujuan untuk menentukan prioritas penanganan kesehatan mental Generasi Z berdasarkan jenjang dan rumpun studi menggunakan kombinasi metode Analytical Hierarchy Process (AHP) dan Technique for Order Preference by Similarity to Ideal Solution (TOPSIS).
Metode AHP digunakan untuk menentukan bobot setiap kriteria berdasarkan matriks perbandingan berpasangan, sedangkan metode TOPSIS digunakan untuk melakukan pemeringkatan alternatif berdasarkan kedekatannya dengan solusi ideal positif dan jaraknya dari solusi ideal negatif.
Penelitian ini menggunakan tujuh kriteria, yaitu:
C1: Kecemasan akademik.
C2: Tekanan finansial.
C3: Tekanan masa depan karier.
C4: Kesepian dan isolasi sosial.
C5: Frekuensi keluhan somatik mingguan.
C6: Durasi tidur harian.
C7: Resiliensi psikologis.
Alternatif yang digunakan terdiri dari sembilan rumpun studi, yaitu Ekonomi & Bisnis, Hukum, Ilmu Komputer & IT, Ilmu Sosial & Politik, Kedokteran & Kesehatan, MIPA & Sains Murni, Pendidikan & Keguruan, Sastra & Seni Desain, serta Teknik & Rekayasa.
Program menghasilkan bobot kriteria AHP, nilai Consistency Ratio (CR), matriks keputusan, nilai preferensi TOPSIS, dan peringkat prioritas penanganan.

2. Sumber Dataset
Dataset yang digunakan dalam proyek ini adalah:
indonesia_kesehatan_mental_gen_z_akademik_enriched_2026.csv
Dataset berisi informasi responden mengenai kondisi kesehatan mental Generasi Z berdasarkan jenjang dan rumpun studi.
Beberapa informasi yang digunakan dalam pengolahan data meliputi:
ID responden.
Jenjang dan rumpun studi.
Skor kecemasan akademik.
Skor tekanan finansial.
Skor tekanan masa depan karier.
Skor kesepian dan isolasi sosial.
Frekuensi keluhan somatik mingguan.
Durasi tidur harian.
Skor resiliensi psikologis.
Indeks beban stres kumulatif.
Kategori keparahan depresi dan kecemasan.
Dataset digunakan untuk proses preprocessing, pembentukan matriks keputusan, perhitungan bobot kriteria, pemeringkatan alternatif, dan validasi hasil.

3. Struktur Folder
Struktur folder proyek:
Project_SPK/
│
├── dataset/
│   └── indonesia_kesehatan_mental_gen_z_akademik_enriched_2026.csv
│
├── notebook/
│   └── Project_SPK.ipynb
│
└── Website Projek.html
    └── README.txt

4. Cara Menjalankan
A. Menjalankan Program Website
Pastikan file Website Projek.html dan dataset CSV sudah tersedia.
Buka file Website Projek.html menggunakan browser seperti Google Chrome atau Microsoft Edge.
Setelah halaman AHP–TOPSIS terbuka, pilih bagian Unggah Dataset CSV.
Klik Choose File dan pilih dataset CSV yang akan digunakan.
Klik tombol Baca Dataset untuk membaca data.
Pastikan dataset berhasil dibaca dan jumlah baris serta kolom ditampilkan.
Pada bagian Kriteria Penelitian, periksa nama kolom CSV dan arah setiap kriteria (Benefit atau Cost). Sesuaikan apabila diperlukan.
Pada bagian Matriks Perbandingan AHP, periksa nilai perbandingan setiap kriteria. Nilai dapat diubah sesuai penilaian atau acuan penelitian. Nilai kebalikan akan diperbarui secara otomatis.
Klik tombol Hitung AHP + TOPSIS untuk menjalankan proses perhitungan.
Setelah perhitungan selesai, periksa hasil yang ditampilkan, meliputi:
Hasil AHP dan bobot setiap kriteria.
Nilai Lambda Maksimum, Consistency Index (CI), dan Consistency Ratio (CR).
Matriks keputusan.
Hasil TOPSIS dan peringkat setiap alternatif.
Untuk menyimpan hasil pemeringkatan, klik tombol Unduh Peringkat CSV.

B. Menjalankan Program Jupyter Notebook
Pastikan Python dan Jupyter Notebook sudah terinstal pada komputer.
Pastikan dataset indonesia_kesehatan_mental_gen_z_akademik_enriched_2026.csv berada di dalam folder dataset.
Buka folder proyek menggunakan Visual Studio Code.
Buka file Project_SPK.ipynb yang berada di dalam folder notebook.
Pastikan kernel Python sudah dipilih.
Pastikan seluruh library yang dibutuhkan sudah terinstal.
Jalankan seluruh cell notebook secara berurutan menggunakan fitur Run All.
Tunggu hingga seluruh proses preprocessing dan perhitungan selesai.
Amati hasil pengolahan data dan analisis yang ditampilkan, meliputi:
Preprocessing dan pemeriksaan dataset.
Pembentukan matriks keputusan berdasarkan rata-rata setiap rumpun studi.
Matriks perbandingan dan pembobotan kriteria AHP.
Pengujian konsistensi menggunakan CI dan CR.
Normalisasi matriks keputusan TOPSIS.
Perhitungan solusi ideal positif dan negatif.
Perhitungan nilai preferensi dan peringkat alternatif.
Analisis sensitivitas bobot.
Validasi hasil menggunakan indeks beban stres dan kategori keparahan.
Pengujian statistik Kruskal-Wallis.
Hasil eksperimen akan disimpan secara otomatis dalam folder Hasil_Eksperimen_CSV.
Catatan:
Pada program Jupyter Notebook, path dataset yang digunakan adalah:
dataset/indonesia_kesehatan_mental_gen_z_akademik_enriched_2026.csv
Pastikan struktur folder dan nama file dataset sesuai agar proses pembacaan data berjalan dengan benar.

6. Depedensi
Proyek ini menggunakan bahasa pemrograman Python dan HTML, CSS, serta JavaScript untuk membangun program website.
Teknologi dan library yang digunakan:
Python: Bahasa pemrograman untuk pengolahan data dan perhitungan metode SPK.
HTML: Membuat struktur halaman website.
CSS: Mengatur tampilan dan desain antarmuka website.
JavaScript: Mengelola interaksi pengguna serta proses perhitungan AHP dan TOPSIS pada website.
Pandas: Membaca, mengolah, dan menganalisis dataset.
NumPy: Melakukan operasi numerik dan perhitungan matriks.
Matplotlib: Membuat grafik bobot kriteria dan hasil pemeringkatan.
Seaborn: Mendukung visualisasi data statistik.
SciPy: Melakukan analisis statistik menggunakan Kruskal-Wallis dan korelasi Spearman.
Jupyter Notebook: Lingkungan untuk menjalankan dan mendokumentasikan kode Python.
IPython: Menampilkan tabel dan hasil pengolahan data dalam notebook.
Instalasi Library:
Sebelum menjalankan notebook, pastikan seluruh library yang dibutuhkan sudah terpasang.
Jalankan perintah berikut pada terminal Visual Studio Code:
pip install numpy pandas matplotlib seaborn scipy jupyter ipykernel
Catatan:
Program website HTML dapat dijalankan langsung melalui browser tanpa instalasi library Python tambahan. Instalasi dependensi Python diperlukan untuk menjalankan program Jupyter Notebook.
Setelah seluruh persiapan selesai, program dapat digunakan untuk melakukan perhitungan dan analisis menggunakan metode AHP–TOPSIS. 
