## 📊 Ekstraksi & Normalisasi Tanggal Data Majalah

Proyek ini bertujuan untuk mengekstrak dan menstandarisasi informasi tanggal dari berbagai format teks pada kolom **Keterangan** di dataset majalah. Tantangan utama berasal dari format data yang **tidak konsisten**, seperti adanya nomor edisi, rentang tanggal, hingga perbedaan struktur antar majalah.

### 🔍 Pendekatan Utama
- Menggunakan **Regular Expression (Regex)** untuk mengambil informasi penting:
  - Tahun (`\d{4}`)
  - Tanggal + bulan (berbasis konteks)
- Menggunakan **dictionary bulan (`mapBulan`)** untuk mengonversi nama bulan menjadi format numerik
- Mengabaikan angka yang tidak relevan (seperti nomor edisi)

### 🧠 Logika yang Digunakan
- **Context-aware extraction** → hanya mengambil angka yang berhubungan dengan bulan
- **Handling multiple formats**:
  - Tahun saja → `YYYY`
  - Bulan + tahun → `YYYY-MM`
  - Rentang tanggal → `YYYY-MM-DD`
- **Cross-year detection**:
  - Jika bulan awal > bulan akhir (contoh: Desember → Januari)
  - Maka dianggap melewati tahun baru

### ⚙️ Proses Pengolahan
1. Ekstraksi informasi tanggal dari teks
2. Konversi ke format standar:
   - `YYYY`
   - `YYYY-MM`
   - `YYYY-MM-DD`
3. Konversi ke tipe **datetime**
4. Sorting data berdasarkan waktu
5. Export hasil ke file Excel

### ✅ Hasil
- Data menjadi **terstruktur dan konsisten**
- Siap digunakan untuk:
  - Analisis tren waktu
  - Visualisasi data
  - Pengolahan lanjutan

### 🚀 Keunggulan
- Fleksibel terhadap berbagai format teks
- Mampu menangani kasus kompleks (termasuk lintas tahun)
- Mengurangi kesalahan akibat data tidak terstruktur

---
💡 *Pendekatan ini cocok untuk data semi-struktural seperti majalah, laporan, atau arsip berbasis teks.*