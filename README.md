# ID Siswa — SD Negeri 58 ULO

Generator kartu pelajar dan dashboard inventaris siswa berbasis web untuk domain **idsiswa.my.id**.

## Fitur

### Generator kartu
- Template kartu depan & belakang SD Negeri 58 ULO
- Input nama, NISN (validasi 10 digit), dan kelas
- Upload foto siswa dengan kontrol perbesar dan geser posisi
- QR code otomatis berisi nama, NISN, dan kelas
- Unduh kartu depan/belakang sebagai PNG resolusi tinggi
- Cetak / simpan PDF ukuran kartu 54 × 86 mm

### Dashboard admin (inventaris siswa)
- Data siswa tersimpan otomatis di browser perangkat (localStorage), termasuk foto yang dikompres
- Statistik: total siswa, kelas/rombel, belum ada foto, data lengkap
- Pencarian nama/NISN, filter kelas, pengurutan, status kelengkapan & peringatan NISN duplikat
- Impor CSV (`nama,nisn,kelas`, NISN sama = perbarui) dan template CSV
- Ekspor CSV hasil filter (siap dibuka di Excel), termasuk kolom `id_qr_code` berisi teks persis yang terkandung dalam QR code kartu
- Backup & restore JSON seluruh inventaris termasuk foto dan field `id_qr_code` per siswa
- Foto massal: nama file memuat NISN 10 digit, otomatis terpasang ke siswa yang cocok
- Unduh semua kartu hasil filter sebagai ZIP (depan + belakang, terkelompok per kelas)
- Cetak massal hasil filter ukuran 54 × 86 mm

Semua data diproses dan disimpan lokal di browser; tidak ada data siswa yang diunggah ke server.
Untuk akses bersama dari banyak perangkat, tahap berikutnya adalah backend Cloudflare (D1 + R2 + login admin).

## Teknologi

Situs statis murni (HTML/CSS/JavaScript) — tanpa build step.
Deploy: Cloudflare Pages terhubung ke repo GitHub ini.

- Build command: *(kosong)*
- Output directory: `/` (root repo)
