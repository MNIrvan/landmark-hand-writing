# Landmark Hand Writing 🎨

Sebuah demo sederhana berbasis browser yang menggunakan penanda pelacakan tangan untuk memungkinkan pengguna menulis di udara. Aplikasi ini mendeteksi titik-titik tertentu pada tangan dan menggunakan ujung jari telunjuk sebagai pena virtual, memungkinkan Anda menggambar tanpa menyentuh permukaan apa pun.

## 🧠 Teknologi yang Digunakan

- **Hand Landmark** – Memanfaatkan model deteksi titik-titik kunci (landmarks) pada tangan, misalnya melalui MediaPipe atau library serupa. Titik pada ujung jari telunjuk diambil sebagai referensi untuk menggambar.
- **Air Writing** – Teknik menggambar "di udara" dengan melacak posisi jari. Ketika pengguna menahan tombol SHIFT, aplikasi menganggap bahwa jari sedang menulis.
- **WebRTC / Camera API** – Untuk menangkap video stream dari webcam.
- **Canvas API** – Untuk menggambar garis berdasarkan koordinat jari yang terdeteksi.

## 🚀 Fitur Utama

1. Kamera menangkap gerakan tangan secara real-time.
2. Penulis virtual diaktifkan dengan menahan tombol **SHIFT**.
3. Lepaskan tombol untuk memindahkan posisi tanpa menggambar.
4. Tekan **spasi** untuk menghapus layar jika terjadi kesalahan.
5. Warna, ketebalan, dan algoritma smoothing mudah diubah di kode.

## 🛠️ Cara Menjalankan Proyek

1. **Live Server** unduh extension tersebut di VS Code
2. **Run Live Server** 
    a. buka project di vs code, buka file index lalu klik kanan dan cari opsi "Open with Live Server"
    b. atau di pojok kanan bawah terdapat tulisan "Go Live" lalu klik, tunggu beberapa saat sampai muncul *port:5500*
3. **Buka browser** dan buka URL:
   ```
   http://localhost:nomor-port
   ```
   atau kalau opsi a. berhasil biasanya langsung auto menuju ke web browser.
4. **Izinkan akses kamera** saat diminta.
5. Ikuti instruksi di layar untuk mulai menulis di udara.

> ⚠️ Pastikan koneksi internet aktif jika aplikasi memuat model dari CDN.

## 🎨 Kustomisasi

- Anda dapat mengubah logika smoothing, warna tinta, atau menambahkan fitur seperti menyimpan gambar.
- Cek `index.html` dan/atau file JavaScript terkait untuk menyesuaikan.

## 📁 Struktur Sederhana

```
index.html
README.md
``` 

Proyek ini sangat ringan dan hanya memerlukan browser yang mendukung kamera dan canvas.

Selamat mencoba dan semoga proyek ini menginspirasi eksperimen Anda! ✨
