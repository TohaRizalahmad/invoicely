# Invoicely

**Invoice rapi, pembayaran lebih cepat.**

**Coba sekarang: https://toharizalahmad.github.io/invoicely/**

Invoicely adalah aplikasi web gratis untuk membuat invoice, kuitansi, nota, dan penawaran harga. Tidak perlu daftar atau login: buka, isi, lalu simpan sebagai PDF. Bisa dipakai di HP maupun komputer, dan bisa di-install seperti aplikasi (PWA).

## Fitur

- Unggah logo usaha (PT, CV, toko) dan isi data usaha serta klien
- Jenis dokumen: invoice, proforma invoice, faktur, kuitansi, nota, penawaran harga
- Nomor dokumen otomatis
- Item barang/jasa dengan jumlah, satuan, dan harga (bisa duplikat, urutkan, hapus dan urungkan)
- Katalog barang/jasa otomatis: item yang pernah disimpan tinggal dipilih, harga terisi sendiri
- Hitung otomatis diskon (% atau nominal), pajak/PPN, potongan PPh (misalnya PPh 23), ongkir, uang muka, dan sisa tagihan
- Terbilang untuk mata uang Rupiah
- Invoice dalam Bahasa Indonesia atau Inggris
- Banyak rekening bank atau e-wallet, plus gambar QRIS untuk dibayar dengan scan
- Status belum lunas, dibayar sebagian, atau lunas (dengan stempel)
- Tanda tangan digambar langsung atau diunggah
- 8 desain invoice dengan gambar mini, 4 pilihan font, dan pilihan warna
- Preview A4 langsung saat mengetik, sama persis dengan PDF
- Ubah dokumen dengan satu ketukan: penawaran jadi invoice, invoice jadi kuitansi lunas, atau duplikat
- Unduh PDF, bagikan, kirim ringkasan tagihan via WhatsApp atau email, atau salin teks
- Riwayat dengan pemantau tagihan: total belum dibayar, label jatuh tempo dan terlambat, filter, dan tandai lunas
- Ekspor riwayat ke Excel (CSV)
- Cadangan dan pemulihan data (.json), dengan pengingat untuk mengunduh cadangan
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
- Google Fonts: Inter (tampilan aplikasi), Red Hat Display, Red Hat Text, Playfair Display, Lora, Nunito, IBM Plex Sans
