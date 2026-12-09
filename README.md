# Nusantara in ASCII

**English** | [Bahasa Indonesia](#bahasa-indonesia)

An animation of the Indonesian archipelago drawn entirely in text characters, timed to the song "Dari Sabang Sampai Merauke".

Live page: https://claude.ai/artifact/82pASZ3NEjQdtzwEXRwCKX

## Preview

[![Preview of the animation: ASCII globe, unrolled map and island tour](preview.gif)](Nusantara%20in%20ASCII.mp4)

The GIF plays a sped-up preview without sound. Click it to open the full video with the song (`Nusantara in ASCII.mp4`, 1:45).

## What it shows

1. **Globe.** A spinning ASCII globe turns to face Indonesia.
2. **Unroll.** The camera pulls back and the globe unrolls into a flat map.
3. **Island tour.** The camera visits the 25 largest islands of Indonesia from west to east, framing each island's full width. A 26th stop, "Other islets", covers Kei, Aru, Banda, Natuna, Sangihe and Talaud and other smaller islands.
4. **Finale.** The islands lift off, orbit and spin, then merge back into one map before the loop returns to the globe.

The whole sequence is stretched to the length of the song (1:47), so it ends when the song ends, then loops.

## Telemetry panel (HUD)

| Field | Meaning |
| :--- | :--- |
| Rank | Position among the 25 largest islands by area |
| Area | Total island area, plus the Indonesian part for shared islands |
| Province | Provinces the island belongs to |
| Position | Latitude and longitude of the camera |
| Altitude | Camera height above the map, in km |
| View | Width of the visible area, in km |

It also shows a short note about the island and a progress bar with the song time. During the globe, unroll and finale phases it shows overview text instead.

## Controls

- **Tap to start with the song.** Browsers block sound until you interact, so playback starts after one tap.
- **Pause / Play.** Pauses the animation and the song together.
- **Load song.** Replaces the built-in song with an audio file from your device. The animation re-times itself to the new length.
- **Globe, Islands, Merge.** Jump to that part of the sequence, and the song jumps with it. The **Islands** button opens a menu of all 26 stops grouped by region (Sumatra, Java & Bali, Nusa Tenggara, Kalimantan, Sulawesi, Maluku, Papua). The **<** and **>** buttons step to the previous or next island.
- **Bahasa / English.** Switches the whole interface (buttons, telemetry panel and About page). The first visit follows your browser language, and your choice is remembered.
- **About.** Opens the About page (`#about`). Press Escape or use "Back to the animation" to return.

If your device is set to reduce motion, the page starts paused.

## How it works

- **Rendering.** The scene is drawn with three.js (r128) into a tiny render target. Each pixel is then read back and drawn as one character (`. : - ~ = + * o a O # % & @`) on a 2D canvas, coloured by the pixel colour.
- **Globe to map.** One subdivided plane is bent between a sphere and a flat map in a vertex shader, which creates the unrolling effect.
- **Islands.** Each island is an extruded 3D shape built from simplified outlines. The camera distance for each stop is computed from the island's size and the screen aspect ratio.
- **Timing.** The timeline is measured in units (intro 9, 3 per island stop, finale 12). When a song is loaded, the song's playback position drives the timeline, which keeps the animation in sync with the music.
- **Single file.** Map data and audio are embedded in one self-contained HTML file. The audio was re-encoded from 320 kbps to 128 kbps to keep the file small.

## Data and credits

- **Maintainer:** Adnuri Mohamidi
- **Audio:** "Dari Sabang Sampai Merauke" (instrumental karaoke, minus one), from the Ghaisan Ghefira Channel on YouTube: https://www.youtube.com/watch?v=4HCrJr2brNs. The recording is used as provided and remains the work of its original creator. The licence terms have not been verified.
- **Map outlines:** [Natural Earth](https://www.naturalearthdata.com/) data via the `world-atlas` package.
- **Island facts:** ranks, areas, provinces and notes come from the list "25 Largest Islands in Indonesia" provided for this project.
- **Code:** three.js, loaded from cdnjs.

## Known limitations

- Each map shape is assigned to an island by its position, so a few small islets near island boundaries may be grouped with a neighbour.
- Very small islands below a minimum size are left out of the map.
- Island areas come from the supplied list and have not been independently checked.

---

# Bahasa Indonesia

[English](#nusantara-in-ascii) | **Bahasa Indonesia**

Animasi kepulauan Indonesia yang digambar sepenuhnya dengan karakter teks, diselaraskan dengan lagu "Dari Sabang Sampai Merauke".

Halaman langsung: https://claude.ai/artifact/82pASZ3NEjQdtzwEXRwCKX

## Pratinjau

[![Pratinjau animasi: bola dunia ASCII, peta yang membentang, dan tur pulau](preview.gif)](Nusantara%20in%20ASCII.mp4)

GIF di atas memutar pratinjau yang dipercepat tanpa suara. Klik untuk membuka video lengkap dengan lagunya (`Nusantara in ASCII.mp4`, 1:45).

## Apa yang ditampilkan

1. **Bola dunia.** Bola dunia ASCII yang berputar menghadap ke Indonesia.
2. **Membentang.** Kamera bergerak mundur dan bola dunia terbentang menjadi peta datar.
3. **Tur pulau.** Kamera mengunjungi 25 pulau terbesar di Indonesia dari barat ke timur, dengan membingkai seluruh lebar setiap pulau. Perhentian ke-26, "Other islets" (pulau-pulau kecil lainnya), mencakup Kei, Aru, Banda, Natuna, Sangihe, Talaud, dan pulau kecil lainnya.
4. **Penutup.** Pulau-pulau terangkat, mengorbit, dan berputar, lalu menyatu kembali menjadi satu peta sebelum putaran kembali ke bola dunia.

Seluruh urutan disesuaikan dengan durasi lagu (1:47), sehingga animasi berakhir saat lagu berakhir, lalu mengulang.

## Panel telemetri (HUD)

| Kolom | Arti |
| :--- | :--- |
| Rank | Peringkat di antara 25 pulau terbesar berdasarkan luas |
| Area | Luas total pulau, ditambah bagian Indonesia untuk pulau yang dibagi dengan negara lain |
| Province | Provinsi tempat pulau berada |
| Position | Lintang dan bujur kamera |
| Altitude | Ketinggian kamera di atas peta, dalam km |
| View | Lebar area yang terlihat, dalam km |

Panel ini juga menampilkan catatan singkat tentang pulau dan bilah kemajuan dengan waktu lagu. Pada fase bola dunia, pembentangan, dan penutup, panel menampilkan teks gambaran umum.

Dalam antarmuka berbahasa Indonesia, labelnya menjadi Peringkat, Luas, Provinsi, Posisi, Ketinggian, dan Pandangan.

## Kontrol

- **Tap to start with the song.** Peramban memblokir suara sampai Anda berinteraksi, jadi pemutaran dimulai setelah satu ketukan.
- **Pause / Play.** Menjeda animasi dan lagu bersamaan.
- **Load song.** Mengganti lagu bawaan dengan file audio dari perangkat Anda. Animasi menyesuaikan waktunya dengan durasi yang baru.
- **Globe, Pulau, Merge.** Melompat ke bagian urutan tersebut, dan lagu ikut melompat. Tombol **Pulau** membuka menu 26 perhentian yang dikelompokkan menurut wilayah (Sumatera, Jawa & Bali, Nusa Tenggara, Kalimantan, Sulawesi, Maluku, Papua). Tombol **<** dan **>** berpindah ke pulau sebelumnya atau berikutnya.
- **Bahasa / English.** Mengganti bahasa seluruh antarmuka (tombol, panel telemetri, dan halaman Tentang). Kunjungan pertama mengikuti bahasa peramban, dan pilihan Anda diingat.
- **Tentang (About).** Membuka halaman Tentang (`#about`). Tekan Escape atau gunakan "Kembali ke animasi" untuk kembali.

Jika perangkat Anda diatur untuk mengurangi gerakan, halaman dimulai dalam keadaan jeda.

## Cara kerja

- **Rendering.** Adegan digambar dengan three.js (r128) ke target render yang sangat kecil. Setiap piksel dibaca kembali dan digambar sebagai satu karakter (`. : - ~ = + * o a O # % & @`) pada kanvas 2D, dengan warna sesuai warna piksel.
- **Bola dunia ke peta.** Satu bidang yang dibagi menjadi banyak segmen dilengkungkan antara bentuk bola dan peta datar di vertex shader, sehingga tercipta efek membentang.
- **Pulau.** Setiap pulau adalah bentuk 3D hasil ekstrusi dari kontur yang disederhanakan. Jarak kamera untuk setiap perhentian dihitung dari ukuran pulau dan rasio aspek layar.
- **Pengaturan waktu.** Lini masa diukur dalam satuan (pembuka 9, 3 per perhentian pulau, penutup 12). Saat lagu dimuat, posisi pemutaran lagu menggerakkan lini masa, sehingga animasi tetap selaras dengan musik.
- **Satu file.** Data peta dan audio disematkan dalam satu file HTML mandiri. Audio dikodekan ulang dari 320 kbps menjadi 128 kbps agar ukuran file kecil.

## Data dan kredit

- **Pemelihara:** Adnuri Mohamidi
- **Audio:** "Dari Sabang Sampai Merauke" (karaoke instrumental, minus one), dari kanal Ghaisan Ghefira Channel di YouTube: https://www.youtube.com/watch?v=4HCrJr2brNs. Rekaman digunakan sebagaimana adanya dan tetap menjadi karya pembuat aslinya. Ketentuan lisensinya belum diverifikasi.
- **Kontur peta:** data [Natural Earth](https://www.naturalearthdata.com/) melalui paket `world-atlas`.
- **Fakta pulau:** peringkat, luas, provinsi, dan catatan berasal dari daftar "25 Largest Islands in Indonesia" yang disediakan untuk proyek ini.
- **Kode:** three.js, dimuat dari cdnjs.

## Keterbatasan

- Setiap bentuk pada peta dikelompokkan ke sebuah pulau berdasarkan posisinya, sehingga beberapa pulau kecil di dekat batas pulau mungkin tergabung dengan tetangganya.
- Pulau yang sangat kecil di bawah ukuran minimum tidak disertakan dalam peta.
- Luas pulau berasal dari daftar yang diberikan dan belum diperiksa secara independen.
