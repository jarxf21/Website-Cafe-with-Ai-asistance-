☕ Cafe Order System: AI-Integrated (Laravel, Filament, Livewire, Reverb, Gemini AI)

🎯 Ringkasan Proyek

Sistem pemesanan kafe online yang modern dan responsif, dibangun di atas ekosistem Laravel. Proyek ini menonjolkan penggunaan Filament untuk dasbor admin yang efisien dan integrasi AI Assistant berbasis Google Gemini API yang cerdas, serta fitur Real-time untuk pengalaman pengguna yang mulus.

🚀 Tumpukan Teknologi (Tech Stack)

| Kategori | Teknologi | Peran |
| :--- | :--- | :--- |
| **Backend Framework** | **Laravel (PHP)** | Logika inti aplikasi, API handling, Job Queues, dan integrasi database. |
| **Admin Dashboard** | **Filament** | Panel admin CRUD untuk manajemen Menu, Pesanan, Kasir, dan KDS (Kitchen Display System). |
| **Frontend UI** | **Tailwind CSS** | Kerangka kerja CSS untuk desain yang responsif, modern, dan cepat. |
| **Interaktivitas** | **Livewire** | Interaksi real-time di frontend (Keranjang & Chatbot) tanpa full page refresh. |
| **Real-time** | **Laravel Reverb** | WebSocket server untuk notifikasi instan (Pesanan Masuk, Status Berubah) tanpa polling. |
| **Database** | **MySQL** | Penyimpanan data utama (Produk, Pesanan, Pengguna). |
| **AI Assistant** | **Google Gemini API** | Model AI sebagai asisten pelanggan/kasir virtual (diproses via Job Queue). |

🌟 Fitur Utama

### 1. Sistem Pemesanan Frontend (Tailwind + Livewire)

*   **Menu Interaktif**: Tampilan menu yang clean dengan filter kategori dan pencarian real-time.
*   **Keranjang Real-time**: Pengelolaan item keranjang belanja yang instan.
*   **Checkout Sederhana**: Pelanggan memesan via HP, mendapatkan "Nomor Antrian/Meja", dan status awal "Pending Payment".

### 2. Sistem Pembayaran & Kasir (Tradisional)

*   **Bayar di Kasir**: Alur pembayaran tetap dilakukan secara fisik di kasir untuk mengurangi kompleksitas gateway pembayaran.
*   **Cashier Approval**: Pesanan yang masuk dari HP pelanggan **TIDAK** langsung muncul di dapur. Kasir harus memverifikasi pembayaran terlebih dahulu dan menekan "Terima Pesanan".
*   **Keamanan Anti-Spam**:
    *   **Blokir Meja**: Admin dapat memblokir input dari QR Code meja tertentu jika terdeteksi spam.
    *   **Fingerprinting**: Pembatasan pesanan berdasarkan perangkat untuk mencegah "boom order".

### 3. Kitchen Display System (KDS) & Bar Display

*   **Tampilan Khusus Dapur**: Layar real-time (bukan sekadar tabel admin) yang menampilkan tiket pesanan yang *sudah dibayar*.
*   **Pemisahan Stasiun**: Pesanan otomatis dipisah berdasarkan kategori: "Minuman" ke layar Bar, "Makanan" ke layar Dapur.
*   **Manajemen Status**: Koki/Barista cukup menekan satu tombol "Selesai" untuk mengubah status pesanan menjadi "Ready to Serve" dan menotifikasi pelayan/pelanggan.

### 4. AI Assistant (Integrasi Gemini API + Job Queues)

*   **Virtual Waiter**: Menjawab pertanyaan seputar menu, rekomendasi, dan jam operasional.
*   **Smart Ordering**: AI dapat memproses pesanan dari bahasa natural (misal: "Saya mau kopi susu gula aren satu dan pisang goreng dua").
*   **Non-Blocking**: Pemrosesan AI menggunakan **Laravel Queues (Database Driver)** agar UI pengguna tidak lemot saat menunggu respons dari Google Gemini.

### 5. Dasbor Administrasi (Filament)

*   **Manajemen Menu Lengkap**: CRUD Produk, Kategori, Stok.
*   **Laporan Penjualan**: Grafik pendapatan harian/bulanan.
*   **Manajemen Meja**: Generate QR Code untuk meja dan status meja (Kosong/Terisi).

🗄️ Arsitektur Alur Kerja

**A. Alur Pemesanan (Aman & Efisien)**

1.  **Scan & Order**: Pelanggan scan QR Meja -> Pilih Menu -> Checkout (Status: *Pending Payment*).
2.  **Verifikasi Kasir**: Notifikasi masuk ke POS Kasir. Kasir terima uang -> Klik "Approve" (Status: *Paid/Preparing*).
3.  **Real-time KDS**: Pesanan otomatis muncul di layar Dapur/Bar via WebSocket (Laravel Reverb).
4.  **Updates**: Saat dapur selesai masak, notifikasi dikirim ke Pelayan/HP Pelanggan.

⚙️ Persiapan Lokal (Langkah Singkat)

1.  **Clone Repository**:
    ```bash
    git clone [repository-url]
    cd cafe-order-system
    ```

2.  **Instalasi Dependensi**:
    ```bash
    composer install
    npm install && npm run build
    ```

3.  **Konfigurasi Environment**:
    *   Salin `.env.example` ke `.env`.
    *   Atur koneksi DB.
    *   Isi `GEMINI_API_KEY`.
    *   Atur `QUEUE_CONNECTION=database`
    *   Atur konfigurasi Reverb (WebSocket).

4.  **Setup Database & Reverb**:
    ```bash
    php artisan migrate --seed
    php artisan reverb:start
    php artisan queue:work
    ```

5.  **Jalankan Server**:
    ```bash
    php artisan serve
    ```

Akses dasbor admin di `http://127.0.0.1:8000/admin` dan frontend di `http://127.0.0.1:8000`.