# PW Coffee — Website Menu Digital

Website menu untuk **PW Coffee** (Coffee · Food & Chill), kafe di Semarang Barat. Pengunjung bisa melihat menu minuman dan makanan lengkap dengan harga, jam buka, alamat, dan link Instagram langsung dari smartphone. Tampilannya mengambil motif heksagon dari logo PW, dengan foto produk asli tanpa background.

## Fitur

**Tampilan**
- Hero dengan klaster foto produk berbentuk sarang lebah (honeycomb), status **Buka / Tutup** otomatis (WIB), dan pita berjalan "Good Food · Good Drink · Good Time"
- Bagian **Menu Andalan** dengan foto besar, harga dalam lencana heksagon, dan tombol *Lihat di daftar menu* yang menggulir lalu menyorot barisnya
- Jam buka dalam bentuk **jam melingkar 24 jam** dengan penanda waktu saat ini
- Bagian Tentang, angka animasi, alamat, tombol rute Google Maps, dan link Instagram

**Daftar menu yang mudah dipahami**
- Harga ditulis dalam **K (ribuan rupiah)**: `20` berarti Rp20.000, dengan keterangan di bagian atas dan di setiap kartu
- Legenda singkat: arti K, ukuran **Reg / Large**, penanda **Large only**, dan penanda **Habis**
- Filter **Semua / Minuman / Makanan**, deretan kategori yang menempel di atas saat menggulir, dan kolom pencarian
- Harga Reg dan Large selalu sejajar dalam kolom, dengan garis titik-titik dari nama menu ke harga
- Foto kecil di samping menu yang sudah punya foto; ketuk untuk memperbesar

**Lainnya**
- Responsif untuk desktop, tablet, dan smartphone
- Menghormati pengaturan *reduce motion* pada perangkat pengunjung
- Meta tag SEO dan data terstruktur (JSON-LD) untuk kafe

## Teknologi

- **HTML5** untuk struktur halaman
- **CSS3** untuk tampilan (clip-path heksagon, grid/flexbox, animasi, tema gelap dengan aksen emas dan hijau matcha)
- **JavaScript** (vanilla, tanpa framework) untuk render menu, filter, pencarian, status buka, dan jam melingkar
- Font dari Google Fonts (Fraunces, Plus Jakarta Sans, Caveat)
- Tanpa backend dan tanpa API berbayar; di-deploy sebagai situs statis di **Vercel**

## Struktur Proyek

```
pw-coffee-menu/
├── index.html   # seluruh halaman (HTML, CSS, JS, dan foto produk)
└── README.md
```

Foto produk saat ini disimpan di dalam `index.html` sebagai gambar WebP transparan (base64) pada blok `<script id="photos">`, sehingga hanya satu file yang perlu di-deploy.

## Menjalankan Secara Lokal

Buka `index.html` langsung di browser, atau jalankan server statis sederhana:

```bash
npx serve .
```

## Memperbarui Menu

Semua data menu ada di `<script>` terakhir pada `index.html`, tepat di bawah komentar `DATA — ubah di sini saja`.

- Harga selalu dalam K. Format item: `['Nama Menu', harga]` atau `['Nama Menu', reg, large]`
- Tambahkan `'x'` di akhir item untuk menandai menu **Habis**, misalnya `['Hot Cappuccino', 17, 'x']`
- Jika suatu ukuran tidak tersedia, isi `null` (tampil sebagai tanda –), misalnya Americano yang hanya punya ukuran Reg: `['Americano', 14, null]`
- `cols` menentukan nama kolom harga (`['Reg','Large']`, `['Large']`, atau `['Harga']`)
- Jam buka diatur lewat `OPEN` dan `CLOSE` (24 jam, WIB); status Buka/Tutup dan jam melingkar mengikuti nilai ini
- Menu andalan diatur di `SPOT`, dan isi klaster foto di hero diatur di `CLUSTER`

## Menambah Foto Produk Baru

1. Siapkan foto produk **tanpa background** (PNG atau WebP transparan), lalu simpan di folder `img/` di samping `index.html`, misalnya `img/coffee-latte.webp`
2. Daftarkan fotonya di `PHOTOS`: `'coffee-latte': 'img/coffee-latte.webp'`. Isi `THUMBS` dengan foto kecil yang sama atau versi ringan; jika dikosongkan, foto utama dipakai
3. Hubungkan nama menu ke foto di `PHOTO`: `'Coffee Latte': 'coffee-latte'`
4. Atur bentuknya di `SHAPE`: `'tall'` untuk gelas atau botol yang tinggi, `'wide'` untuk piring atau cangkir (bawaannya `wide`)

Setelah itu menu tersebut otomatis mendapat foto kecil di daftar menu dan bisa diperbesar saat diketuk. Menu yang dipakai di `SPOT` atau `CLUSTER` wajib punya foto.

## Deployment

1. Unggah source code ke repository GitHub (**Public**)
2. Import repository di Vercel (**Add New → Project**), pilih konfigurasi static tanpa build command
3. Klik **Deploy**, lalu salin URL `.vercel.app` yang dihasilkan

Setiap `git push` ke branch `main` akan memicu deployment ulang secara otomatis:

```bash
git add .
git commit -m "Update menu"
git push
```

## Catatan

Foto produk saat ini masih sebagian dan akan dilengkapi bertahap. Harga dan ketersediaan menu dapat berubah sewaktu-waktu.
