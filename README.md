# Simulasi Deterministic Finite Automaton (DFA)

## Tentang Proyek Kelompok 9 - A

Proyek ini merupakan sebuah website interaktif yang dibuat untuk membantu pengguna memahami cara kerja 
**Deterministic Finite Automaton (DFA)** dalam mengenali dan memeriksa pola sintaks dari sebuah pernyataan kode sederhana.

Melalui website ini, pengguna dapat memasukkan kode dan melihat bagaimana DFA membaca setiap bagian kode secara berurutan. 
Setiap bagian tersebut akan dikenali sebagai token, kemudian diproses berdasarkan aturan perpindahan state yang sudah ditentukan.

Website ini dibuat agar materi DFA yang biasanya dipelajari melalui teori dan diagram dapat dipahami dengan lebih mudah melalui simulasi secara langsung.
Pengguna juga dapat melihat proses perpindahan state hingga sistem menentukan apakah kode yang dimasukkan termasuk valid atau tidak.

<img width="1350" height="768" alt="image" src="https://github.com/user-attachments/assets/d7fb0808-2494-44aa-bc55-d1e11e7ef253" />


## Fitur Website

Beberapa fitur yang tersedia pada website ini antara lain:

- **Input Kode:** Pengguna dapat memasukkan pernyataan kode yang ingin diperiksa melalui kolom yang tersedia.
- **Pengaturan Kecepatan:** Pengguna dapat memilih kecepatan animasi simulasi, mulai dari lambat, normal, hingga cepat.
- **Contoh Kode:** Tersedia beberapa contoh pernyataan kode yang dapat digunakan untuk mencoba simulasi.
- **Tokenisasi:** Kode yang dimasukkan akan dipecah menjadi beberapa token dan dikelompokkan berdasarkan jenisnya.
- **Visualisasi DFA:** Menampilkan diagram state beserta jalur perpindahan yang dilalui selama proses pemeriksaan.
- **Animasi Simulasi:** Memperlihatkan bagaimana DFA membaca token satu per satu dan berpindah dari satu state ke state lainnya.
- **Hasil Pemeriksaan:** Menampilkan hasil akhir berupa diterima atau ditolak berdasarkan aturan yang telah ditentukan.

## Teknologi yang Digunakan

Dalam pembuatannya, website ini menggunakan beberapa teknologi dasar pengembangan web, yaitu:

- **HTML5**, digunakan untuk menyusun struktur halaman dan menyediakan elemen yang dibutuhkan oleh website.
- **CSS3**, digunakan untuk mengatur tampilan, mulai dari warna, tata letak, ukuran elemen, hingga animasi.
- **JavaScript**, digunakan untuk menjalankan logika DFA, membaca token, mengatur perpindahan state, dan menghubungkan berbagai fitur agar dapat berfungsi.
- **SVG (Scalable Vector Graphics)**, digunakan untuk membuat diagram DFA yang menampilkan state dan jalur perpindahannya.

## Struktur File

Berikut merupakan susunan file utama yang terdapat dalam repository ini:

```text
IMK/
├── index.html
├── style.css
├── script.js
└── README.md
```

### Penjelasan Masing-Masing File

**1. index.html**

File ini berisi struktur utama dari website. Di dalamnya terdapat bagian judul, kolom untuk memasukkan kode, pilihan kecepatan simulasi, tombol untuk menjalankan proses, serta area yang digunakan untuk menampilkan token, diagram DFA, dan hasil pemeriksaan.

**2. style.css**

File ini mengatur seluruh tampilan website agar lebih menarik dan mudah digunakan. Beberapa pengaturan di dalamnya meliputi warna, jenis dan ukuran teks, tata letak, desain kartu, tampilan token, serta animasi yang muncul selama simulasi berlangsung. CSS juga digunakan agar tampilan website dapat menyesuaikan ukuran layar perangkat.

**3. script.js**

File ini berisi logika utama yang menjalankan simulasi DFA. JavaScript bertugas mengenali jenis token dari kode yang dimasukkan, menentukan perpindahan antarstate berdasarkan tabel transisi, menjalankan animasi, dan menampilkan hasil akhir pemeriksaan.

## Cara Kerja DFA

Dalam simulasi ini, terdapat enam state yang digunakan untuk memproses input, yaitu q0, q1, q2, q3, q4, dan q5. Setiap state memiliki fungsi yang berbeda sesuai dengan urutan token yang sedang dibaca.

| State | Keterangan |
|---|---|
| q0 | State awal sebelum membaca input |
| q1 | State setelah membaca keyword |
| q2 | State setelah membaca identifier |
| q3 | State setelah membaca tanda assignment atau operator |
| q4 | State setelah membaca nilai |
| q5 | State akhir yang menandakan input diterima |

Selain state, sistem juga mengenali beberapa jenis token yang digunakan dalam proses pemeriksaan:

- `KEYWORD`: Kata kunci seperti let, var, dan const.
- `ID`: Nama variabel atau identifier.
- `NUM`: Nilai berupa angka.
- `STR`: Nilai berupa teks atau string.
- `ASSIGN`: Operator penugasan (=).
- `OP`: Operator aritmatika seperti +, -, *, dan /.
- `SEMI`: Tanda titik koma (;).
- `UNKNOWN`: Bagian input yang tidak dikenali oleh sistem.

Adapun aturan sintaks yang digunakan dalam simulasi ini adalah:

```text
deklarasi : (let | var | const) nama = nilai ;

penugasan : nama = nilai ;

nilai : angka | "string" | nama,
        boleh disambung dengan + - * /
```

Sistem akan menerima input apabila seluruh token berhasil dibaca sesuai aturan perpindahan state dan proses berakhir pada state q5. Jika ditemukan token yang tidak sesuai atau proses berakhir pada state yang bukan merupakan state akhir, input akan dinyatakan ditolak.

## Alur Penggunaan Website

Untuk menggunakan website ini, pengguna dapat mengikuti langkah-langkah berikut:

1. Buka website melalui browser. <br>
   **Link Website:** [https://simulasi-dfa.vercel.app/](https://simulasi-dfa.vercel.app/)
3. Masukkan pernyataan kode pada kolom input yang tersedia atau pilih salah satu contoh kode.
4. Tentukan kecepatan animasi sesuai keinginan.
5. Tekan tombol **Jalankan** untuk memulai simulasi.
6. Perhatikan bagaimana sistem memecah kode menjadi token dan memprosesnya melalui perpindahan state.
7. Setelah proses selesai, hasil pemeriksaan akan ditampilkan pada halaman website.

## Menjalankan Proyek Secara Local (Opsional)

Website ini dibuat menggunakan HTML, CSS, dan JavaScript sehingga tidak memerlukan instalasi framework maupun database tambahan.

Untuk menjalankannya secara lokal, ikuti langkah berikut:

1. Clone repository dari GitHub:

```bash
git clone https://github.com/Syamm1410/IMK.git
```

2. Masuk ke folder proyek:

```bash
cd IMK
```

3. Buka file `index.html` menggunakan browser.

Selain itu, pengguna juga dapat membuka folder proyek melalui Visual Studio Code dan menjalankannya menggunakan ekstensi Live Server.

## Tujuan Pembuatan

Website ini dibuat sebagai media pembelajaran untuk memahami konsep Deterministic Finite Automaton (DFA), terutama dalam mengenali pola dan memeriksa sintaks dari sebuah pernyataan kode sederhana.

Dengan adanya animasi dan visualisasi perpindahan state, pengguna tidak hanya melihat hasil akhir pemeriksaan, tetapi juga dapat mengikuti setiap tahapan yang dilakukan DFA dalam memproses input. Hal ini diharapkan dapat membantu pengguna memahami hubungan antara token, state, dan aturan transisi dalam teori automata.

## Batasan Sistem

Website ini hanya dapat memeriksa pernyataan kode yang mengikuti aturan sintaks sederhana yang telah ditentukan dalam sistem DFA. Oleh karena itu, website ini belum dapat digunakan untuk memeriksa seluruh aturan sintaks dari bahasa pemrograman JavaScript secara lengkap.
