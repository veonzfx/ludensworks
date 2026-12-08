# Ludens Studio V8.5 Beta — Ganesya × Sadrajya

V8.5 Beta memperbaiki transisi box 3D Sadrajya, kemasan kartu Anvesha, navigasi, timeline enam kerajaan, banner karakter, dan bagian akhir. `index.html` tetap menjadi satu pengalaman scroll: Museum Ganesya menjadi halaman pembuka, kemudian box 3D berpindah mulus ke landing Ludens di dokumen yang sama.

## Halaman

- `index.html` — Ganesya, transisi, landing Ludens, kartu, paket Anvesha, dan seluruh section Sadrajya.
- `ganesya/index.html` — pintu masuk yang mengarah ke flow utama Ganesya.
- `memora/index.html` — game Memora mandiri dengan tombol kembali ke Ludens.

## Menjalankan preview

Buka folder ini lewat Live Server dari `index.html`, atau jalankan static server pada folder proyek. Aset font, Three.js, model kotak, kartu, dan gambar dimuat dari folder lokal.

## Interaksi utama

- Peta low-poly Ganesya dapat diputar dan diperbesar, dengan hotspot Pendopo, Galeri, dan Taman. Teks dan gambar pada tiap bagian muncul berurutan; jembatan menuju Sadrajya memberi jeda agar tiap lapisan animasi selesai sebelum langkah scroll berikutnya.
- Dari Ganesya, scroll melewati jembatan menjalankan handoff ke landing Ludens secara otomatis tanpa tombol masuk. Di landing, scroll hanya mengatur zoom kotak 3D; tombol “Eksplor Sadrajya” menjadi satu-satunya cara melanjutkan ke intro dan CharLore.
- Di akhir museum, model kotak Sadrajya yang sama membesar lalu mengecil ke posisi box pada landing Ludens tanpa berpindah halaman.
- Landing Ludens menahan scroll sampai tombol “Eksplor Sadrajya” ditekan. Selama tertahan, roda scroll, tombol arah, dan gestur sentuh hanya mengatur zoom model yang sedang tampil.
- Kotak Sadrajya dapat diputar dengan drag mouse atau tombol panah. Klik kotak untuk membuka atau menutupnya, klik papan untuk membentangkan atau merapikannya, dan klik tumpukan Dembr untuk membuka atau menutupnya. Model tidak menampilkan panel tombol tambahan.
- Sadrajya dan Anvesha berbagi area 3D landing yang melintasi area teks/logo pada layer belakang navbar. Dua tombol landing adalah “Eksplor Sadrajya” dan pemilih model “Cek Anvesha”/“Cek Sadrajya”. Kedua box tetap bisa dibuka dengan tap/klik dan diputar dengan drag; kamera menjaga tepian model tetap terlihat.
- Kemasan Anvesha membuka tutup atasnya dan menampilkan satu deck kartu yang tersusun rapat. Arahkan pointer ke kartu untuk mengangkat dan memeriksanya; klik kartu untuk memilihnya. Halaman mockup terpisah tidak dimuat sebagai halaman atau iframe di landing.
- Timeline enam kerajaan memakai panel sejarah horizontal dan deskripsi berlapis blur yang dipilih lewat warna kerajaan.
- Intro Sadrajya menumpuk karakter lalu membuka formasi kipas saat scroll, berlanjut lebih rapat ke CharLore dan THE LORE; bagian footer memakai latar `ludens_bg` satu layar.
- Kartu Jimat tampil dalam tujuh kategori kiri ke kanan, masing-masing empat kartu persegi yang dapat dibuka ke detail karakter.
- Kartu Pusaka disusun sebagai satu grid 6×6 berisi 36 token berurutan, tanpa panel per kerajaan. Token memakai `*_token_back.png`, terbuka dengan animasi flip, lalu dapat diketuk untuk melihat detail.
- Memora dibuka pada `memora/index.html` dan memiliki navigasi kembali ke landing.

## Aset dan tipografi

Font lokal yang dipakai hanya El Messiri dan Uncial Antiqua. Logo dan latar produk mengambil file dari `images/logos/` dan `images/bg/`; model 3D Sadrajya berada di `images/3d/SadrajyaBox_3DMockup.html`.
