# LA7 — Rekayasa Perangkat Lunak 2 (Pertemuan 7)

**Nama:** Arief Rachman Fikri
**NPM:** 50423203
**Kelas:** 4IA14
**Mata Praktikum:** Rekayasa Perangkat Lunak 2
**Materi:** Dokumentasi Pengembangan Perangkat Lunak Terpadu, Version Control System, Git, dan GitHub

## File di repository ini

- `ACT7_RPL2_ARIEF_RACHMAN_FIKRI_50423203.pdf` — file Activity Pertemuan 7. Isinya screenshot langkah-langkah pengerjaan activity: implementasi Pertemuan 7 pada aplikasi **AplikasiMahasiswa** (Java Swing + Hibernate + Spring) — `git init`, `git add`, `git commit -m "Implementasi Pertemuan 7"`, `git branch -M main`, `git remote add origin`, dan `git push -u origin main`. Repository aplikasinya: https://github.com/ariefrachmanf-dev/ApplikasiMahasiswa

## Apa itu Git?

Git adalah **Version Control System (VCS)** terdistribusi — alat yang mencatat setiap perubahan pada file (biasanya file kode) dari waktu ke waktu. Setiap perubahan tersimpan sebagai versi, jadi kalau ada kesalahan, file bisa dikembalikan ke versi sebelumnya, perubahan bisa dibandingkan, dan pekerjaan beberapa orang bisa digabungkan.

Git bekerja secara **offline** di komputer sendiri. **GitHub** adalah layanan cloud untuk menyimpan dan mengelola repository Git secara online, supaya repository bisa diakses dari mana saja dan dikerjakan bersama.

## Bagaimana Git membantu kerja sama tim?

- **Kerja bareng tanpa tabrakan:** tiap anggota bisa kerja di branch masing-masing (fitur baru, perbaikan bug, eksperimen) tanpa mengganggu kode utama. Setelah selesai, branch digabungkan kembali (merge).
- **Semua perubahan tercatat:** siapa yang mengubah apa, kapan, dan kenapa (pesan commit). Jadi gampang meninjau perubahan, debugging, dan mempertanggungjawabkan pekerjaan.
- **Aman kalau ada yang rusak:** setiap versi tersimpan, jadi kode bisa dikembalikan ke versi sebelumnya kapan saja.
- **Satu sumber yang sama:** semua anggota mengambil (pull) dan mengirim (push) ke repository yang sama, jadi tidak ada lagi file "final", "final revisi", "final revisi terakhir" yang berserakan.
