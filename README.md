# Invoicely

**Invoice rapi, pembayaran lebih cepat.**

**Coba sekarang: https://toharizalahmad.github.io/invoicely/**

Invoicely adalah aplikasi web gratis untuk membuat invoice, kuitansi, nota, dan penawaran harga. Tidak perlu daftar atau login: buka, isi, lalu simpan sebagai PDF. Bisa dipakai di HP maupun komputer, dan bisa di-install seperti aplikasi (PWA).

## Fitur

- Unggah logo usaha (PT, CV, toko) dan isi data usaha serta klien
- Jenis dokumen: invoice, proforma invoice, faktur, kuitansi, nota, penawaran harga
- Nomor dokumen otomatis
- Item barang/jasa dengan jumlah, satuan, dan harga (bisa duplikat, urutkan, hapus dan urungkan)
- Hitung otomatis diskon (% atau nominal), pajak/PPN, ongkir, uang muka, dan sisa tagihan
- Terbilang dalam Bahasa Indonesia untuk mata uang Rupiah
- Banyak rekening bank atau e-wallet untuk pembayaran
- Status belum lunas, dibayar sebagian, atau lunas (dengan stempel)
- Tanda tangan digambar langsung atau diunggah
- 8 desain invoice dengan gambar mini, 4 pilihan font, dan pilihan warna
- Preview A4 langsung saat mengetik, sama persis dengan PDF
- Unduh PDF, bagikan, kirim ringkasan tagihan via WhatsApp, atau salin teks
- Riwayat invoice, duplikat, dan pencarian
- Cadangan dan pemulihan data (.json)
- Bisa dipakai offline setelah dibuka sekali

## Privasi

Semua data disimpan di browser perangkat pengguna (localStorage). Tidak ada data yang dikirim ke server.

## Menjalankan di komputer

Project ini hanya berisi file statis (HTML, CSS, JavaScript) tanpa proses build.

```bash
python -m http.server 8765
```

Lalu buka http://localhost:8765.

## Struktur file

| File | Fungsi |
|---|---|
| `index.html` | Seluruh aplikasi: tampilan, gaya, dan logika |
| `manifest.webmanifest` | Pengaturan agar bisa di-install sebagai aplikasi |
| `sw.js` | Service worker untuk mode offline |
| `icon.svg` | Logo dan ikon aplikasi |

## Teknologi

- HTML, CSS, dan JavaScript murni
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) untuk membuat PDF
- Google Fonts: Red Hat Display, Red Hat Text, Playfair Display, Lora, Nunito, IBM Plex Sans
