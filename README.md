# ID Siswa — SD Negeri 58 ULO

Generator kartu pelajar berbasis web untuk domain **idsiswa.my.id**.

## Fitur

- Template kartu depan & belakang SD Negeri 58 ULO
- Input nama, NISN (validasi 10 digit), dan kelas
- Upload foto siswa dengan kontrol perbesar dan geser posisi
- QR code otomatis berisi nama, NISN, dan kelas
- Unduh kartu depan/belakang sebagai PNG resolusi tinggi
- Cetak / simpan PDF ukuran kartu 54 × 86 mm
- Daftar siswa, impor & ekspor CSV (`nama,nisn,kelas`)
- Semua data diproses lokal di browser; foto tidak diunggah ke server

## Teknologi

Situs statis murni (HTML/CSS/JavaScript) — tanpa build step.
Deploy: Cloudflare Pages terhubung ke repo GitHub ini.

- Build command: *(kosong)*
- Output directory: `/` (root repo)
