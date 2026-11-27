# Portfolio — Landing Page

Halaman perkenalan pribadi bergaya poster editorial: pita foto di atas, blok abu terang bertekstur grain, nama dalam huruf raksasa, profil singkat, dan tabel link ke akun sosial. Font: Plus Jakarta Sans.

Satu file saja (`index.html`), tanpa build tool, tanpa dependensi. Rapi di desktop maupun HP.

## Cara mengedit

Buka `index.html`, lalu cari komentar berhuruf kapital (**UBAH DI SINI**, **FOTO**, **NAMA BESAR**, **PROFIL SINGKAT**, **LINK SOSIAL**):

1. **Foto** — simpan foto Anda sebagai `foto.jpg` di folder ini. Foto otomatis jadi hitam-putih; hapus baris `filter:` di `.photo img` jika ingin berwarna.
2. **Potongan foto** — atur `--photo-focus` di CSS (mis. `50% 30%`) supaya bagian wajah/mata yang terlihat.
3. **Warna poster** — ubah `--poster` (contoh: abu terang `#f0f1f0` (sekarang), merah `#ff2d1a`, pink `#ff8fc0`).
4. **Nama besar** — ganti teks di `<h1 class="name">`; ukurannya menyesuaikan otomatis selebar layar.
5. **Profil, info kecil, fakta** — ganti teks contoh sesuai diri Anda.
6. **Link sosial & email** — ganti setiap `USERNAME` dan `email@anda.com`. Hapus `<li>…</li>` yang tidak dipakai.

## Publikasi gratis via GitHub Pages

1. Push ke branch `main`.
2. Di GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pilih `main` dan folder `/ (root)`.
3. Tunggu ±1 menit, situs tersedia di `https://<username>.github.io/Portfolio/`.

Ingin URL `https://<username>.github.io/` tanpa `/Portfolio`? Ganti nama repo menjadi `<username>.github.io`. Domain sendiri (mis. `namaanda.com`) juga bisa diatur di halaman Settings → Pages yang sama.
