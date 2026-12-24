# Rockstar Creative Digital

Aplikasi web untuk mengelola request content harian Tim Digital Media. Board membaca dan menulis request bersama ke GitHub Issues repository ini.

## Fitur

- Membuat dan mengedit request: Content, Due Date, Brief, Asset, PIC, dan Status.
- Ringkasan jumlah request, yang belum published, due hari ini, dan terlambat.
- Pencarian, filter status, urutan berdasarkan deadline, dan tautan ke GitHub Issue/asset.
- Tampilan responsif; data request tersimpan di GitHub Issues agar dapat dilihat bersama oleh anggota yang memiliki akses repository.

## Menjalankan web

Web ini berupa halaman statis tanpa proses build atau dependency tambahan. Jalankan server statis dari folder repository, misalnya:

```sh
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000` di browser.

## Akses GitHub

Setiap anggota tim menghubungkan token GitHub sendiri. Buat **fine-grained personal access token** yang dibatasi hanya ke repository `Rockstar-Creative-Digital`, dengan izin:

- **Metadata: Read-only** (default)
- **Issues: Read and write**

Tempel token di halaman aplikasi untuk menghubungkan. Token hanya disimpan di memori halaman selama tab terbuka; aplikasi tidak menaruh token di source code, local storage, atau session storage. Jangan membagikan token melalui chat atau menyimpannya di file bersama. Gunakan hanya browser/perangkat tepercaya.

Aplikasi menyimpan setiap request sebagai GitHub Issue dengan marker terstruktur di body. Status workflow (Backlog, On Progress, Review, Revision, Scheduled, Published) disimpan di body Issue. Jangan menghapus marker `DIGITAL_MEDIA_REQUEST_V1` secara manual bila request ingin tetap tampil di board.

## Hosting

`index.html` dapat dipublikasikan sebagai situs statis (misalnya GitHub Pages atau static hosting lain). Hosting belum diaktifkan; repository ini private. Sebelum mengaktifkan hosting, pastikan pengaturan visibilitas dan kebijakan akses situs sesuai kebutuhan tim. Aplikasi tidak menyertakan token atau data request dalam berkas situs.
