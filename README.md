# Tugas Minggu 11: CI untuk Repo Compose

![CI](https://github.com/RichardoAtaka-hub/compose-ci-minggu11/actions/workflows/compose-check.yml/badge.svg)

**Nama:** Richardo Costan Anone Takanyuai
**NPM:** 202557201005
**Mata kuliah:** Teknologi Open Source (TOS)

## Deskripsi
Workflow ini memvalidasi file docker-compose.yml supaya kesalahan sintaks atau indentasi YAML ketahuan otomatis setiap ada push ke main dan setiap ada Pull Request.

## Isi repositori
- .github/workflows/compose-check.yml : workflow CI
- docker-compose.yml : stack WordPress + MariaDB (tugas minggu 10)
- .env.example : contoh variabel lingkungan tanpa rahasia asli
- .gitignore : mengabaikan .env
- bukti/ : tangkapan layar bukti pengerjaan

## Cara kerja workflow
Workflow dipicu oleh push ke main dan pull_request. Ada satu job, yaitu validate, di runner ubuntu-latest, dengan langkah:
1. Checkout: mengambil kode dari repositori ke runner.
2. Siapkan .env: menyalin .env.example menjadi .env.
3. Validasi compose: menjalankan docker compose config -q untuk memeriksa file Compose.
4. Bonus: docker compose up -d, docker compose ps, lalu docker compose down (if: always() supaya stack tetap dimatikan walau ada step yang gagal).

## Bukti
1. Run hijau di tab Actions
   ![Run hijau](bukti/1-run-hijau.png)
2. Pull Request dengan check gagal (merah)
   ![PR merah](bukti/2-pr-merah.png)
3. Badge status di README
   ![Badge](bukti/3-badge.png)
4. Bonus: up, ps, down
   ![Bonus](bukti/4-bonus.png)

Tautan Pull Request (sudah hijau dan di-merge): https://github.com/RichardoAtaka-hub/compose-ci-minggu11/pull/1

## Kendala dan cara mengatasinya
Saat indentasi sengaja dirusak, check di PR menjadi merah dengan pesan error:

    yaml: line 4: mapping values are not allowed in this context

Penyebabnya satu spasi di depan baris image: dihapus, sehingga baris restart: di bawahnya terbaca sebagai lanjutan nilai image dan YAML menolaknya. Itu sebabnya error menunjuk baris 4, bukan baris 3 yang dirusak. Perbaikannya adalah mengembalikan indentasi menjadi empat spasi di branch yang sama, lalu push ulang sehingga check menjadi hijau dan PR bisa di-merge.

## Refleksi singkat
Dengan CI, kesalahan pada file Compose ketahuan beberapa menit setelah push, sebelum digabung ke main. Saya tidak perlu mengingat untuk menguji sendiri, dan status repositori langsung terlihat lewat badge.
