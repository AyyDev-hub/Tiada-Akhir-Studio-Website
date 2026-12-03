FOLDER: data/  —  DATA WEBSITE (edit di sini, tanpa menyentuh index.html)

PENTING: file .json dibaca lewat fetch, jadi website harus dijalankan lewat server
(hosting, atau lokal: npx serve -s .). Tidak berfungsi jika index.html dibuka via file://.
Setelah mengedit, cukup refresh halaman. Pastikan format JSON valid (tanda kutip ganda,
koma antar item, tanpa koma setelah item terakhir).

== config.json  (objek; pengaturan umum website) ==
studio       : name, slogan, developer, tagline, email (email "" = tampil "belum diisi" di Contact)
social       : array { "name": "...", "url": "https://..." }; url "" = tombol nonaktif
gamesApi     : URL Worker itch.io (/api/games). "" = tidak memakai itch.io
paths        : lokasi folder aset (biasanya tidak perlu diubah)
pattern      : light/dark = link gambar monogram; mark = ukuran (px); gap = jarak; opacity = 0-1.
               Kosongkan light/dark untuk mematikan pattern
pressAssets  : array { "file": "key-art.png", "label": "..." } untuk aset di assets/press-kit/
logos        : file logo di assets/logos/ beserta label (jangan ubah jika file logo tidak diganti)
colors       : array [nama, hex, kegunaan] untuk palet di Press Kit
CATATAN: warna tema (CSS) tetap di index.html. config.json hanya memuat data.

== games.json  (array; satu objek per game) ==
slug         : id unik untuk URL /games/<slug>. Huruf kecil dan tanda hubung.
               Game dari itch.io dicocokkan lewat judul -> slug (mis. "KARU: JOB!" = karu-job)
title        : nama game
genre        : genre (itch.io tidak menyediakan genre)
status       : Released | In Development | Concept / Planned (bebas; dipakai sebagai filter)
platform     : array, mis. ["Android"]
cover        : nama file di assets/games/ atau URL penuh. "" = pakai cover itch.io / placeholder
summary      : deskripsi singkat untuk kartu
overview     : deskripsi lengkap untuk halaman detail
screenshots  : array nama file di assets/screenshots/
trailer      : URL embed YouTube (mis. https://www.youtube.com/embed/ID) atau ""
links        : array { "label": "...", "url": "https://..." }; url "" = tombol nonaktif
Entri di sini yang slug-nya sama dengan game dari itch.io akan MELENGKAPI/menimpa datanya.
Game yang hanya ada di sini (belum rilis) tetap tampil.

== news.json  (array; satu objek per berita) ==
slug    : id unik untuk URL /news/<slug>
date    : format YYYY-MM-DD
title   : judul
image   : nama file di assets/news/ atau ""
summary : ringkasan untuk kartu
body    : isi berita (teks biasa)
