

# Proyek 2 — Aplikasi Navigasi Multi Tujuan

**Mata Kuliah:** Struktur Data dan Analisa Algoritma 
**Nama:** Muhamad Ilyas  
**NRP:** 5024251037

---

## Deskripsi Proyek
Aplikasi web interaktif berbasis peta untuk mensimulasikan navigasi multi-tujuan (seperti fitur *multi-stop* pada Grab atau Gojek) di area Surabaya Timur / Kampus ITS. Pengguna dapat memilih satu **titik jemput** dan beberapa **titik antar**, lalu membandingkan rute perjalanan berdasarkan urutan manual maupun urutan otomatis menggunakan **Algoritma Greedy** dan **Dijkstra**.

## Fitur Utama
1. **Peta Interaktif Berbasis Graph:** Memetakan 14 lokasi (node) dan 21 ruas jalan berbobot dalam satuan kilometer (edge) di sekitar ITS menggunakan Leaflet.js dan OpenStreetMap.
2. **Pemilihan Titik Fleksibel:** Klik satu titik sebagai **Titik Jemput (J)** dan 2–5 titik lain sebagai **Titik Antar (1, 2, 3, dst.)**.
3. **Mode Sesuai Urutan:** Menghitung dan menampilkan rute perjalanan mengikuti urutan klik yang dimasukkan pengguna.
4. **Mode Otomatis (Greedy Algorithm):** Mengabaikan urutan input pengguna; dari posisi saat ini, aplikasi selalu mencari dan menuju titik tujuan yang paling dekat lebih dulu hingga semua titik terkunjungi.
5. **Mode Bandingkan:** Menampilkan rute *Sesuai Urutan* dan *Otomatis (Greedy)* secara bersamaan di peta lengkap dengan rincian jarak tiap ruas, urutan kunjungan, total jarak, serta selisih penghematan jarak.

## Implementasi Struktur Data & Algoritma
* **Weighted Undirected Graph:** Direpresentasikan menggunakan *Adjacency List* di JavaScript, di mana setiap node menyimpan koordinat `(lat, lng)` dan setiap edge menyimpan jarak antar lokasi (`km`).
* **Algoritma Dijkstra:** Digunakan untuk mencari jalur terpendek (*shortest path*) antar dua titik yang dipilih pada graph jalan yang tersedia.
* **Algoritma Greedy (Nearest Neighbor):** Digunakan pada mode **Otomatis**. Pada setiap langkah, algoritma mengevaluasi jarak terpendek (hasil Dijkstra) ke seluruh titik tujuan yang belum dikunjungi, lalu memilih titik dengan jarak minimum sebagai tujuan berikutnya.

## Teknologi yang Digunakan
* **HTML5, CSS3, JavaScript (Vanilla):** Single-page web app tanpa perlu proses *build* atau instalasi dependensi.
* **Leaflet.js & Esri World Street Map:** Untuk rendering peta interaktif, marker node, dan garis rute (*polyline*).

## Vidio Demo Aplikasi 
* **https://youtu.be/mC3n6v0HQYU
