# Template PDF (HTML → PDF)

Folder ini berisi template HTML 1-file (CSS inline + assets lokal) untuk dibuat menjadi PDF dengan layout yang konsisten.

## File yang dipakai

- `cover.html` (cover)
- `template-konten-01.html` (konten 01)
- `template-konten-02.html` (konten 02: kiri gambar, kanan teks)
- `template-konten-03.html` (konten 03)
- `last.html` (halaman penutup / ucapan)
- `assets/` (background & logo)

## Cara isi konten

Semua template sengaja dibuat sederhana: konten tinggal diganti langsung di HTML.

- Untuk memastikan layout tidak berubah, setiap template sudah punya marker:
  - `<!-- CONTENT_START:... -->` dan `<!-- CONTENT_END:... -->`
- Saat mengisi dengan AI (Claude), instruksikan untuk **hanya mengubah isi di antara marker** dan tidak mengubah bagian lain.

- `template-konten-01.html`: isi area putih di `<section class="content">...</section>`
- `template-konten-02.html`:  
  - teks di `<div class="text">...</div>`  
  - gambar di `<div class="media-frame">` → isi `src` pada tag `<img>` lalu tambahkan class `has-image` ke `.media-frame`
- `template-konten-03.html`: isi area putih di `<section class="content">...</section>`

Catatan: semua template sudah memakai font **Inter** via Google Fonts.

## Export ke PDF (manual)

1. Buka file HTML di Chrome/Edge (mis. `cover.html`)
2. Print (`Ctrl+P`)
3. Set:
   - Destination: **Save as PDF**
   - Margins: **None**
   - Scale: **100**
   - Options: matikan **Headers and footers**
4. Save

Karena background dipasang sebagai `<img class="bg">`, biasanya tidak perlu opsi “Background graphics”.

## Export ke PDF (otomatis / batch)

Ada beberapa opsi. Yang paling mudah biasanya headless Chrome.

### Opsi A — Chrome headless (contoh)

Jalankan per file:

```powershell
chrome --headless --disable-gpu --print-to-pdf="cover.pdf" "file:///E:/HTML/template/cover.html"
```

Ulangi untuk:

- `template-konten-01.html`
- `template-konten-02.html`
- `template-konten-03.html`
- `last.html`

Catatan:
- Nama executable bisa `chrome` / `msedge` tergantung instalasi & PATH.
- Path file URL harus menyesuaikan lokasi folder kamu.

## Penting: ukuran halaman (page size)

Setiap template sudah punya aturan `@page` di CSS (`@media print`) untuk mengunci ukuran saat PDF.

- Template konten + last: `1440px x 810px`
- Cover: mengikuti ukuran yang ada di `cover.html`

Kalau kamu ingin semua page dalam 1 PDF memiliki ukuran identik, samakan `@page size` di semua file.

## Dipakai sebagai preset/instruction di Claude (personal)

Bisa dipakai sebagai “preset” dengan cara:

1. Buat Project / ruang kerja baru di Claude
2. Upload folder ini (minimal: file HTML + folder `assets/`)
3. Tambahkan instruksi proyek (contoh di bawah)

### Contoh instruksi proyek (copy-paste)

```
Gunakan template HTML di folder ini untuk membuat halaman PDF.
Aturan:
- Jangan ubah posisi background & logo (hanya ganti isi konten).
- WAJIB: Jangan ubah apapun di luar marker `CONTENT_START/CONTENT_END`.
- Isi konten hanya di area yang disediakan (section/div content).
- Output selalu HTML final yang siap diprint ke PDF.
File yang digunakan:
- cover.html
- template-konten-01.html
- template-konten-02.html
- template-konten-03.html
- last.html
```

### Contoh prompt saat generate

```
Buat 1 halaman memakai template-konten-02.html.
Konten kiri: gambar (pakai URL ini: ...).
Konten kanan: judul + 3 paragraf.
Kembalikan hasil sebagai HTML lengkap (1 file), tetap memakai struktur template.
```
