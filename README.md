# Praktikum 5: Javascript

## Pengenalan Javascript

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Mengenal JavaScript</title>
</head>
<body>
    <h1>Pengenalan JavaScript</h1>
    <h3>Contoh document.write dan console.log</h3>
    <script>
        document.write("Hello World");
        console.log("Hello World");
    </script>
</body>
</html>
```

- Kode ini merupakan contoh dasar penggunaan JavaScript di dalam dokumen HTML.
- Tag `<!DOCTYPE html>` menandakan bahwa dokumen menggunakan standar HTML5.
- Tag `<head>` berisi judul halaman yang akan tampil di tab browser.
- Tag `<body>` menampilkan konten utama halaman, yaitu judul dan subjudul.
- Di dalam tag `<script>` terdapat dua perintah JavaScript:

  * `document.write("Hello World")` → menampilkan teks langsung di halaman web.
  * `console.log("Hello World")` → menampilkan teks di konsol pengembang (console) browser.
* Kode ini bertujuan untuk memperkenalkan cara menampilkan output JavaScript baik di halaman web maupun di konsol.

Hasil pada browser

<img width="604" height="299" alt="image" src="https://github.com/user-attachments/assets/defd65d9-f610-4c2b-a441-1d9312b0727e" />

## Javascript Dasar

```html
<script>
        // Pemakaian Alert
        alert("Halo! Ini contoh penggunaan alert di JavaScript.");

        // Pemakaian Prompt
        let nama = prompt("Siapa namamu?");
        document.write("Halo, " + nama + "!<br>");

        // Membuat fungsi
        function salam(nama) {
            return "Selamat datang, " + nama + "!";
        }

        // Memanggil fungsi
        let hasil = salam(nama);
        document.write(hasil);
    </script>
```

* `alert("Halo! Ini contoh penggunaan alert di JavaScript.");`
  Menampilkan kotak pesan (popup alert) di browser dengan teks “Halo! Ini contoh penggunaan alert di JavaScript.”

* `let nama = prompt("Siapa namamu?");`
  Menampilkan kotak input (prompt) yang meminta pengguna memasukkan nama. Nilai yang diketik pengguna disimpan dalam variabel `nama`.

* `document.write("Halo, " + nama + "!<br>");`
  Menampilkan sapaan “Halo, [nama pengguna]!” langsung di halaman web. Tag `<br>` digunakan untuk membuat baris baru.

* `function salam(nama) { return "Selamat datang, " + nama + "!"; }`
  Mendefinisikan fungsi bernama `salam` yang menerima parameter `nama` dan mengembalikan teks “Selamat datang, [nama]!”.

* `let hasil = salam(nama);`
  Memanggil fungsi `salam` dengan argumen dari variabel `nama`, lalu menyimpan hasilnya ke dalam variabel `hasil`.

* `document.write(hasil);`
  Menampilkan hasil dari fungsi `salam` di halaman web, yaitu pesan “Selamat datang, [nama]!”.

  Hasil di browser
  <img width="426" height="275" alt="image" src="https://github.com/user-attachments/assets/3891f629-19e4-440f-bad6-5f466b2749d1" />

## Pemrograman Dasar di Javascript

```html
<script>
        // --- Operasi Aritmatika ---
        let a = 10;
        let b = 5;

        document.write("<h3>Operasi Aritmatika</h3>");
        document.write("a = " + a + ", b = " + b + "<br>");
        document.write("Penjumlahan (a + b) = " + (a + b) + "<br>");
        document.write("Pengurangan (a - b) = " + (a - b) + "<br>");
        document.write("Perkalian (a * b) = " + (a * b) + "<br>");
        document.write("Pembagian (a / b) = " + (a / b) + "<br>");
        document.write("Sisa bagi (a % b) = " + (a % b) + "<br><br>");

        // --- Seleksi Kondisi if..else ---
        document.write("<h3>Seleksi Kondisi if..else</h3>");
        let nilai = prompt("Masukkan nilai ujianmu:");
        if (nilai >= 75) {
            document.write("Selamat, kamu lulus!<br>");
        } else {
            document.write("Maaf, kamu belum lulus.<br>");
        }

        // --- Operator Switch ---
        document.write("<h3>Seleksi Kondisi switch</h3>");
        let grade = prompt("Masukkan grade (A/B/C/D):");
        switch (grade) {
            case "A":
                document.write("Nilai kamu sangat baik!<br>");
                break;
            case "B":
                document.write("Nilai kamu baik.<br>");
                break;
            case "C":
                document.write("Nilai kamu cukup.<br>");
                break;
            case "D":
                document.write("Nilai kamu kurang.<br>");
                break;
            default:
                document.write("Grade tidak valid!<br>");
        }
    </script>
```

Kode ini menjelaskan tiga konsep dasar dalam JavaScript, yaitu operasi aritmatika, seleksi kondisi `if..else`, dan seleksi kondisi `switch`. Pertama, program mendefinisikan dua variabel `a` dan `b` dengan nilai 10 dan 5, lalu menampilkan hasil berbagai operasi aritmatika seperti penjumlahan, pengurangan, perkalian, pembagian, dan sisa bagi menggunakan `document.write()`. Setelah itu, program meminta pengguna memasukkan nilai ujian melalui `prompt`, kemudian memeriksa apakah nilai tersebut memenuhi syarat kelulusan menggunakan struktur `if..else`. Terakhir, program meminta input berupa huruf grade (A, B, C, atau D) dan menampilkan pesan sesuai dengan nilai yang dimasukkan menggunakan struktur `switch`.

* Bagian Operasi Aritmatika: menampilkan hasil dari perhitungan `a + b`, `a - b`, `a * b`, `a / b`, dan `a % b`.
* Bagian Kondisi `if..else`: mengevaluasi nilai dari input pengguna; jika nilai ≥ 75 maka akan muncul pesan “Selamat, kamu lulus!”, jika tidak maka muncul pesan “Maaf, kamu belum lulus.”
* Bagian `switch`: menampilkan pesan berdasarkan grade yang dimasukkan — “A” untuk sangat baik, “B” untuk baik, “C” untuk cukup, dan “D” untuk kurang. Jika input tidak sesuai, maka ditampilkan pesan “Grade tidak valid!”.

Hasil di browser

<img width="679" height="293" alt="Cuplikan layar 2025-10-24 100841" src="https://github.com/user-attachments/assets/e3b82a22-bb35-428f-992d-f4cfc42c20bc" />
<img width="679" height="293" alt="Cuplikan layar 2025-10-24 100841" src="https://github.com/user-attachments/assets/4b123ba3-6854-49e3-84df-c747875e7bb5" />
<img width="486" height="565" alt="image" src="https://github.com/user-attachments/assets/3383eab3-4ee6-4951-ae7a-a8ee66cb7452" />

## Pembuatan Formulir dan Tombol

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Pembuatan Form dan Button</title>
    <script>
        // Fungsi untuk menampilkan hasil input
        function tampilkanNama() {
            let nama = document.getElementById("nama").value;
            document.getElementById("hasil").innerHTML = "Halo, " + nama + "!";
        }
    </script>
</head>
<body>
    <h2>Form Input dan Button</h2>

    <!-- Form Input -->
    <form>
        <label for="nama">Nama:</label>
        <input type="text" id="nama" placeholder="Masukkan nama kamu">
        <button type="button" onclick="tampilkanNama()">Tampilkan</button>
    </form>

    <!-- Hasil tampil di sini -->
    <p id="hasil"></p>
</body>
</html>
```

Kode di atas merupakan contoh penggunaan form input dan tombol (button) dalam JavaScript untuk menampilkan data yang dimasukkan pengguna ke halaman web. Program ini meminta pengguna mengetikkan nama, lalu ketika tombol ditekan, nama tersebut akan muncul di layar sebagai sapaan.

* Bagian `<head>`: berisi elemen `<script>` yang menyimpan fungsi `tampilkanNama()`. Fungsi ini mengambil nilai dari elemen input dengan `id="nama"` menggunakan `document.getElementById("nama").value`, kemudian menampilkan hasilnya ke elemen paragraf dengan `id="hasil"` menggunakan `innerHTML`.
* Bagian `<body>`: menampilkan judul dan form input. Di dalam form terdapat label “Nama”, kolom teks untuk memasukkan nama, serta tombol dengan atribut `onclick="tampilkanNama()"` yang memanggil fungsi JavaScript saat diklik.
* Elemen `<p id="hasil"></p>`: berfungsi sebagai tempat menampilkan hasil output dari fungsi JavaScript, yaitu teks “Halo, [nama]!”.

Hasil di browser

<img width="452" height="214" alt="image" src="https://github.com/user-attachments/assets/1d81c80c-5b06-473d-996d-917b5a4ccc28" />
<img width="429" height="255" alt="image" src="https://github.com/user-attachments/assets/3c7179c0-5015-41cb-bd7d-97b0b91a370e" />

## Html Dom (Kotak Ceklis Otomatis)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Perhitungan Otomatis dengan Checkbox</title>
    <script>
        function hitungTotal() {
            let total = 0;

            // Ambil semua checkbox
            let item1 = document.getElementById("item1");
            let item2 = document.getElementById("item2");
            let item3 = document.getElementById("item3");

            // Cek apakah dipilih
            if (item1.checked) total += parseInt(item1.value);
            if (item2.checked) total += parseInt(item2.value);
            if (item3.checked) total += parseInt(item3.value);

            // Tampilkan hasil
            document.getElementById("total").innerHTML = "Total harga: Rp " + total.toLocaleString();
        }
    </script>
</head>
<body>
    <h2>Perhitungan Otomatis (Checkbox)</h2>

    <form>
        <input type="checkbox" id="item1" value="15000" onclick="hitungTotal()"> Nasi Goreng (Rp 15.000)<br>
        <input type="checkbox" id="item2" value="8000" onclick="hitungTotal()"> Bakso (Rp 8.000)<br>
        <input type="checkbox" id="item3" value="12000" onclick="hitungTotal()"> Ayam Geprek (Rp 12.000)<br><br>
    </form>

    <p id="total">Total harga: Rp 0</p>
</body>
</html>
```

Kode di atas merupakan contoh program perhitungan otomatis menggunakan checkbox dengan JavaScript. Program ini menghitung total harga makanan berdasarkan pilihan pengguna, kemudian menampilkan hasilnya secara langsung di halaman tanpa perlu menekan tombol tambahan.

* Bagian `<head>`: berisi fungsi `hitungTotal()` di dalam tag `<script>`. Fungsi ini berfungsi untuk menghitung total harga dari item yang dipilih. Pertama, nilai awal `total` diatur ke 0. Kemudian program mengambil elemen checkbox menggunakan `document.getElementById()` untuk tiga item berbeda (`item1`, `item2`, dan `item3`).
* Di dalam fungsi, masing-masing checkbox diperiksa dengan kondisi `if (itemX.checked)` untuk mengetahui apakah checkbox dicentang. Jika ya, maka nilai dari atribut `value` (harga dalam bentuk angka) ditambahkan ke variabel `total` menggunakan `parseInt()` agar nilai teks diubah menjadi angka.
* Setelah semua checkbox diperiksa, hasil perhitungan total ditampilkan ke elemen dengan `id="total"` menggunakan `innerHTML`. Nilai total diformat agar memiliki pemisah ribuan dengan `toLocaleString()`, dan teks yang ditampilkan menjadi seperti “Total harga: Rp 35.000”.
* Bagian `<body>`: menampilkan form yang berisi tiga checkbox untuk pilihan menu: *Nasi Goreng*, *Bakso*, dan *Ayam Geprek*. Masing-masing checkbox memiliki atribut `onclick="hitungTotal()"`, yang berarti fungsi `hitungTotal()` langsung dijalankan setiap kali pengguna mencentang atau menghapus centang dari salah satu pilihan.
* Elemen `<p id="total">Total harga: Rp 0</p>` digunakan untuk menampilkan hasil perhitungan secara real-time di bawah daftar menu.

Hasil di browser

<img width="509" height="300" alt="image" src="https://github.com/user-attachments/assets/a7ea78f0-7b30-4713-b2b0-a5322717a1af" />

# PERTANYAAN DAN TUGAS

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Validasi Form</title>
    <script>
        function validasiForm() {
            let nama = document.getElementById("nama").value;
            let email = document.getElementById("email").value;
            let password = document.getElementById("password").value;

            // Mengecek apakah kolom kosong
            if (nama == "" || email == "" || password == "") {
                alert("Semua kolom harus diisi!");
                return false;
            }

            // Validasi format email
            let polaEmail = /^[^ ]+@[^ ]+\.[a-z]{2,3}$/;
            if (!email.match(polaEmail)) {
                alert("Format email tidak valid!");
                return false;
            }

            // Validasi panjang password
            if (password.length < 6) {
                alert("Password harus minimal 6 karakter!");
                return false;
            }

            alert("Form berhasil dikirim!");
            return true;
        }
    </script>
</head>
<body>
    <h2>Form Registrasi (Validasi dengan JavaScript)</h2>

    <form onsubmit="return validasiForm()">
        <label for="nama">Nama:</label><br>
        <input type="text" id="nama" placeholder="Masukkan nama kamu"><br><br>

        <label for="email">Email:</label><br>
        <input type="text" id="email" placeholder="contoh@email.com"><br><br>

        <label for="password">Password:</label><br>
        <input type="password" id="password" placeholder="Minimal 6 karakter"><br><br>

        <input type="submit" value="Kirim">
    </form>
</body>
</html>
```

Kode di atas adalah contoh form registrasi dengan validasi menggunakan JavaScript. Fungsi `validasiForm()` dijalankan saat tombol Kirim ditekan untuk memastikan data yang dimasukkan pengguna sudah benar. Pertama, program mengambil nilai dari input `nama`, `email`, dan `password` menggunakan `document.getElementById()`. Jika ada kolom yang kosong, akan muncul peringatan “Semua kolom harus diisi!”. Selanjutnya, format email dicek menggunakan pola regex agar sesuai dengan format umum seperti `nama@email.com`. Setelah itu, password divalidasi agar memiliki panjang minimal 6 karakter. Jika semua validasi terpenuhi, muncul pesan “Form berhasil dikirim!” dan data dapat diproses.

Hasil di browser
<img width="701" height="415" alt="image" src="https://github.com/user-attachments/assets/b2db305c-669a-49b5-a008-6bbb800667ee" />
<img width="681" height="291" alt="image" src="https://github.com/user-attachments/assets/3cb3382e-6b47-4e70-9ad4-c917e46e0d72" />
