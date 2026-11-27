# Balaghah Academy — Vercel Ready

Website statis pembelajaran Ilmu Balaghah. File `index.html` sudah berada langsung di root proyek sehingga Vercel dapat menemukannya tanpa proses build.

## Deploy ke Vercel melalui GitHub
1. Ekstrak ZIP ini.
2. Buat repository GitHub baru (atau gunakan repository lama).
3. Unggah **isi folder hasil ekstrak**, bukan folder pembungkusnya. Pastikan `index.html`, `style.css`, dan `app.js` terlihat langsung di halaman utama repository.
4. Di Vercel pilih **Add New → Project**, lalu impor repository tersebut.
5. Pada pengaturan proyek pilih:
   - Framework Preset: **Other**
   - Root Directory: `./`
   - Build Command: kosong / **Override** dinonaktifkan
   - Output Directory: `.`
   - Install Command: kosong / **Override** dinonaktifkan
6. Klik **Deploy**.

## Deploy dengan Vercel CLI
Di terminal, masuk ke folder hasil ekstrak lalu jalankan:

```bash
npx vercel
```

Ikuti pertanyaan CLI. Untuk production:

```bash
npx vercel --prod
```

## Menjalankan secara lokal
Buka `index.html` di browser. Tidak memerlukan database, backend, atau instalasi paket.

## Fitur
- 3 cabang Balaghah: Ma'ani, Bayan, dan Badi'.
- 12 topik pengantar dengan penjelasan sederhana, analogi, rumus cepat, contoh Arab, terjemahan, dan analisis.
- Pencarian dan filter materi.
- Glosarium.
- Kuis evaluasi 10 soal dengan koreksi dan pembahasan.
- Arena permainan: Detektif Balaghah, Pasang-Pasangan Konsep, dan Tantangan 60 Detik.
- XP, level, dan progres belajar tersimpan di browser melalui localStorage.

## Catatan
Progres disimpan lokal di browser/perangkat yang digunakan dan tidak otomatis tersinkronisasi antarperangkat. Materi merupakan pengantar; untuk kajian akademik, cocokkan analisis dengan kitab atau referensi Balaghah yang digunakan di kelas.
