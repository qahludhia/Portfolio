# Portfolio — Landing Page

Halaman landing sederhana (gaya "link in bio") yang mengarahkan pengunjung ke akun sosial: Behance, LinkedIn, Instagram, Dribbble, GitHub, dan Email.

Satu file saja (`index.html`), tanpa build tool, tanpa dependensi. Otomatis mendukung mode terang & gelap, dan rapi di HP.

## Cara mengedit

Buka `index.html`, lalu cari komentar bertanda **UBAH DI SINI** / **PROFIL** / **LINK SOSIAL**:

1. **Nama, peran, bio** — di bagian `<header class="profile">`.
2. **Foto profil** — simpan foto (mis. `foto.jpg`) di folder ini, lalu ganti `NA` di dalam `<div class="avatar">` dengan `<img src="foto.jpg" alt="Nama Anda">`.
3. **Link sosial** — ganti setiap `USERNAME` di atribut `href` dengan username Anda. Hapus blok `<li>…</li>` yang tidak dipakai.
4. **Link utama** — tambahkan class `featured` pada link yang ingin ditonjolkan (default: Behance).
5. **Warna aksen** — ubah `--accent` di bagian `:root` pada CSS.
6. **Judul tab & deskripsi** — di bagian `<head>` paling atas.

## Publikasi gratis via GitHub Pages

1. Push ke branch `main`.
2. Di GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pilih `main` dan folder `/ (root)`.
3. Tunggu ±1 menit, situs tersedia di `https://<username>.github.io/Portfolio/`.

Ingin URL `https://<username>.github.io/` tanpa `/Portfolio`? Ganti nama repo menjadi `<username>.github.io`. Domain sendiri (mis. `namaanda.com`) juga bisa diatur di halaman Settings → Pages yang sama.
