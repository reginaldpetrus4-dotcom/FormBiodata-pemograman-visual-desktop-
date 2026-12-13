# Form Biodata

Tugas Individu Pertemuan 02: form biodata sederhana menggunakan HTML, CSS, dan JavaScript.

## Fitur
- Input nama, NIM, email, no. HP, tanggal lahir, jenis kelamin, program studi, dan alamat
- Validasi setiap kolom disertai pesan error
- Data yang valid ditampilkan di bawah form
- Tombol Reset untuk mengosongkan form

## Struktur File
| File | Fungsi |
|---|---|
| `index.html` | Struktur form |
| `style.css` | Tampilan |
| `script.js` | Event, logika, dan validasi |

## Cara Menjalankan
1. Clone atau download repository ini (jika ZIP, ekstrak dulu).
2. Buka `index.html` di browser.

## Aturan Validasi
| Kolom | Ketentuan |
|---|---|
| Nama | Minimal 3 karakter, tanpa angka |
| NIM | 8-15 digit angka |
| Email | Format email yang valid |
| No. HP | Diawali 08, total 10-13 digit |
| Tanggal Lahir | Wajib diisi dan sudah lewat |
| Jenis Kelamin | Wajib dipilih |
| Program Studi | Wajib dipilih |
| Alamat | Minimal 10 karakter |

## Tangkapan Layar

### Validasi Input
![Validasi input](screenshot-validasi.png)

### Data Berhasil Disimpan
![Data berhasil disimpan](screenshot-berhasil.png)

> Catatan: data hanya ditampilkan di halaman, tidak disimpan permanen.
