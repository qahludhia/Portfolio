# Portfolio — Landing Page

Halaman perkenalan pribadi: foto, profil singkat, fakta singkat, dan link ke akun sosial (LinkedIn, Behance, Instagram, Dribbble) serta email.

Satu file saja (`index.html`), tanpa build tool, tanpa dependensi. Otomatis mendukung mode terang & gelap, dan rapi di HP.

## Cara mengedit

Buka `index.html`, lalu cari komentar bertanda **UBAH DI SINI** / **PROFIL** / **LINK SOSIAL**:

1. **Foto** — simpan foto Anda dengan nama `foto.jpg` di folder ini (foto potret/tegak paling bagus). Selama belum ada, tampil placeholder.
2. **Nama, kalimat pembuka, bio, lokasi** — di bagian `PROFIL SINGKAT` dan label lokasi di atas foto.
3. **Fakta singkat** — tiga kolom "Saat ini / Pengalaman / Fokus".
4. **Link sosial & email** — ganti setiap `USERNAME` dan `email@anda.com`. Hapus `<li>…</li>` yang tidak dipakai.
5. **Warna aksen** — ubah `--accent` di bagian `:root` pada CSS.
6. **Judul tab & deskripsi** — di bagian `<head>` paling atas.

## Publikasi gratis via GitHub Pages

1. Push ke branch `main`.
2. Di GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pilih `main` dan folder `/ (root)`.
3. Tunggu ±1 menit, situs tersedia di `https://<username>.github.io/Portfolio/`.

Ingin URL `https://<username>.github.io/` tanpa `/Portfolio`? Ganti nama repo menjadi `<username>.github.io`. Domain sendiri (mis. `namaanda.com`) juga bisa diatur di halaman Settings → Pages yang sama.
