# Latihan CSS dasar

Halo halo, ini adalah lanjutan dari [Html dasar](https://github.com/laLafid/Lab1Web) dan [CSS dasar](https://github.com/laLafid/lab2web)
Sekarang disini akan mempelajari List, Table dan Form.

## Langkah-langkah

1. **Siapkan Editor**
    - Saya akan pakai Visual Studio Code.
    ![alt text](gambar/vs.png)

2. **Buat kerangka baru**
    - Buat file baru `lab3_list.html` dan masukkan struktur HTML dasar:
    ![alt text](gambar/1.png)

3. **Masukan code untuk list**
    - Di bagian `<body>`:
    Tambahin code untuk ordered list:
    ![alt text](gambar/2.png)
    Tambahin code untuk unordered list:
    ![alt text](gambar/3.png)
    Tambahin code untuk description list
    ![alt text](gambar/4.png)

4. **Buat kerangka baru lagi**
    - Buat file baru `lab3_table.html` dan masukkan struktur HTML dasar:
    ![alt text](gambar/6.png)

5. **Masukan code untuk table**
    - Di bagian `<body>`:
    Tambahin code table: 
    ![alt text](gambar/7.png)
    Lalu atur atributnya:
    ![alt text](gambar/8.png)
    Kemudian gabungkan sel:
    ![alt text](gambar/9.png)

6. **Buat lagi kerangka baru**
    - Buat file baru `lab3_form.html` dan masukkan struktur HTML dasar:
    ![alt text](gambar/10.png)

7. **Tambahkan table**
    - Tambahkan table sederhana di bagian `<body>`:
    ![alt text](gambar/11.png)

8. **Tambahin style untuk form**
    - Tambahin ini ke dalam `<head>`:
    ![alt text](gambar/12.png)
    
## Contoh Akhir

'file lab3_list.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Lanjutan</title>
</head>
<body>
    <header>
        <h1>Membuat List</h1>
    </header>
    <section id="order-list">
    <h2>Ordered List</h2>
    <ol>
        <li>Pemrograman Web</li>
        <li>Sistem Informasi</li>
        <li>Basis Data 2</li>
    </ol>
    </section>
    <section id="unorder-list">
    <h2>Unordered List</h2>
    <ul type="square">
        <li>Jaringan Komputer</li>
        <li>Struktur Data</li>
        <li>Algoritma &amp; Pemrograman</li>
    </ul>
    </section>
    <section id="unorder-list">
    <h2>Description List</h2>
    <dl>
        <dt>Fakultas Teknik</dt>
        <dd>Teknik Industri</dd>
        <dd>Teknik Informatika</dd>
        <dd>Teknik Lingkungan</dd>
        <dt>Fakultas Ekonomi dan Bisnis</dt>
        <dd>Akuntansi</dd>
        <dd>Manajemen</dd>
        <dd>Bisnis Digital</dd>
    </dl>
    </section>
</body>
</html>
```

'file lab3_table.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Lanjutan</title>
</head>
<body>
    <header>
        <h1>Membuat Table</h1>
    </header>
    <table border="1" cellpadding="4" cellspacing="0">
    <thead>
        <tr>
            <th>No.</th>
            <th>Fakultas</th>
            <th>Program Studi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1.</td>
            <td rowspan="3">Teknik</td>
            <td>Teknik Informatika</td>
        </tr>
        <tr>
            <td>2.</td>
            <td>Teknik Industri</td>
        </tr>
        <tr>
            <td>3.</td>\
            <td>Teknik Lingkungan</td>
        </tr>
    </tbody>
    </table>
</body>
</html>
```

'file lab3_form.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Lanjutan</title>
    <style>
        form p>label {
            display: inline-block;
            width: 100px;
        }

        form input[type="text"],
        form textarea {
            border: 1px solid #197a43;
        }

        form input[type="submit"] {
            border: 1px solid #197a43;
            background-color: #197a43;
            color: #ffffff;
            font-weight: bold;
            padding: 5px 15px;
        }
    </style>
</head>
<body>
    <header>
        <h1>Membuat Form</h1>
    </header>
    <form action="proses.php" method="post">
        <fieldset>
            <legend>Data Pelanggan</legend>
            <p>
                <label for="nama">Nama</label>
                <input type="text" id="nama" name="nama">
            </p>
            <p>
                <label for="alamat">Alamat</label>
                <textarea id="alamat" name="alamat" cols="20" rows="3"></textarea>
            </p>
            <p>
                <label>Jenis Kelamin</label>
                <input id="jk_l" type="radio" name="kelamin" value="L" /><label for="jk_l">Laki-laki</label>
                <input id="jk_p" type="radio" name="kelamin" value="P" /><label for="jk_p">Perempuan</label>
            </p>
            <p><input type="submit" value="Login"></p>
        </fieldset>
    </form>
</body>
</html>
```

---
*Selamat mencoba*