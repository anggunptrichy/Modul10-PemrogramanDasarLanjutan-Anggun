# Modul 10 - Magic Methods pada Python

Repositori ini berisi contoh program praktikum Modul 10 Pemrograman Dasar Lanjutan. Materi utamanya adalah **magic methods** (juga disebut *dunder methods*), yaitu metode khusus Python yang namanya diawali dan diakhiri dua garis bawah, seperti `__init__` dan `__add__`.

Magic methods memungkinkan kita menentukan cara objek buatan sendiri berperilaku saat dipakai dengan operasi Python yang umum. Contohnya, ekspresi `point1 + point2` dapat dijalankan jika class `Point` mendefinisikan metode `__add__`.

## Tujuan pembelajaran

Setelah mempelajari contoh-contoh ini, pemula diharapkan dapat:

- memahami class, objek, atribut, dan parameter `self`;
- menginisialisasi objek dengan `__init__`;
- menentukan tampilan objek dengan `__str__` dan `__repr__`;
- mengatur perbandingan objek dengan `__eq__`;
- mendefinisikan operasi `+` dan `*` melalui `__add__` dan `__mul__`;
- membuat `len(objek)` berfungsi dengan `__len__`;
- membaca dan menjalankan contoh program Python sederhana.

## Daftar file

| File | Materi |
| --- | --- |
| `MagicMethod_init.py` | Menginisialisasi atribut objek dengan `__init__`. |
| `MagicMethod_str.py` | Membuat tampilan objek yang mudah dibaca dengan `__str__`. |
| `MagicMethod_repr.py` | Membuat representasi objek yang informatif dengan `__repr__`. |
| `MagicMethod_len.py` | Menentukan nilai yang dikembalikan oleh `len(objek)` dengan `__len__`. |
| `MagicMethod_eq.py` | Membandingkan isi dua objek dengan `__eq__`. |
| `MagicMethod_add.py` | Menjumlahkan dua objek `Point` dengan `__add__`. |
| `Latihan_MagicMethod.py` | Menggabungkan beberapa magic methods pada class `Rectangle`. |
| `Implementasi_MagicMethods.py` | Contoh operasi penjumlahan, perkalian skalar, dan panjang vektor. |
| `StudiKasus_ImplementasiMagicMethods.py` | Contoh studi kasus `Vector` dengan beberapa magic methods. |
| `Tugas_MagicMethod.py` | Studi kasus class `Time`, termasuk tampilan, perbandingan, dan penjumlahan waktu. |

## Ringkasan konsep

### Class, objek, atribut, dan `self`

**Class** adalah cetak biru untuk membuat objek. Objek adalah hasil yang dibuat dari class. Sebagai contoh, `Person` dapat menjadi class, sedangkan `person1` adalah objek yang dibuat darinya.

`self` merujuk kepada objek yang sedang digunakan. Baris `self.name = name` menyimpan nilai ke atribut `name` milik objek tersebut.

### Magic methods yang digunakan

| Metode | Kapan Python memanggilnya | Contoh penggunaan |
| --- | --- | --- |
| `__init__(self, ...)` | Saat objek baru diinisialisasi | `Person("Adi", 35)` |
| `__str__(self)` | Saat objek diubah menjadi tampilan untuk pengguna, misalnya `str(objek)` atau `print(objek)` | `print(person1)` |
| `__repr__(self)` | Saat representasi objek diminta, misalnya dengan `repr(objek)`; juga menjadi tampilan cadangan jika `__str__` tidak tersedia | `repr(person1)` |
| `__eq__(self, other)` | Saat dua objek dibandingkan dengan `==` | `person1 == person2` |
| `__add__(self, other)` | Saat objek di sebelah kiri dijumlahkan dengan `+` | `point1 + point2` |
| `__mul__(self, other)` | Saat objek di sebelah kiri dikalikan dengan `*` | `vector * 3` |
| `__len__(self)` | Saat `len(objek)` dipanggil | `len(book1)` |

Magic methods memberikan makna untuk operasi pada objek sesuai aturan yang ditulis di dalam class. Misalnya, `__add__` pada `Point` menjumlahkan koordinat `x` dan `y` lalu menghasilkan objek `Point` baru.

## Menjalankan program

Pastikan Python sudah terpasang, lalu buka terminal di folder repositori. Jalankan salah satu file dengan perintah:

```bash
python MagicMethod_add.py
```

Ganti nama file untuk mencoba contoh lainnya. File-file ini adalah contoh yang berdiri sendiri dan tidak memerlukan paket tambahan.

## Contoh keluaran

Contoh menjalankan `MagicMethod_add.py`:

```text
Point(4, 6)
```

Contoh menjalankan `Tugas_MagicMethod.py`:

```text
10:45:30
Time(hours=10, minutes=45, seconds=30)
False
13:16:10
```

## Catatan untuk dipelajari

- `__str__` biasanya digunakan untuk tampilan yang nyaman dibaca, sedangkan `__repr__` berguna untuk menunjukkan representasi objek yang lebih informatif.
- `__len__` harus menghasilkan bilangan bulat nonnegatif. Pada contoh `Vector`, panjang dihitung dengan rumus akar dari `x² + y²`, lalu dikonversi ke bilangan bulat. Jika hasilnya pecahan, konversi `int(...)` membuang bagian desimalnya.
- Contoh `__add__` dan `__eq__` mengasumsikan objek pembanding memiliki atribut yang sesuai. Menggunakan tipe objek yang tidak sesuai dapat menyebabkan error.
- Penjumlahan pada class `Time` mengasumsikan jam, menit, dan detik awal sudah dalam rentang yang wajar (menit dan detik antara 0 sampai 59).

## Urutan belajar yang disarankan

1. Pelajari `MagicMethod_init.py` untuk memahami objek dan atribut.
2. Bandingkan `MagicMethod_str.py` dengan `MagicMethod_repr.py`.
3. Coba `MagicMethod_eq.py`, `MagicMethod_add.py`, dan `MagicMethod_len.py` satu per satu.
4. Lanjutkan ke `Latihan_MagicMethod.py` dan `Tugas_MagicMethod.py` untuk melihat beberapa metode bekerja bersama.
5. Baca `Implementasi_MagicMethods.py` dan `StudiKasus_ImplementasiMagicMethods.py` untuk mempelajari operasi pada vektor.

## Teknologi

- Bahasa: Python
- Pustaka eksternal: tidak ada
