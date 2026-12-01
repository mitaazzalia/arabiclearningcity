# MULAI DI SINI — Arabic Learning City v0.7

Versi ini sudah membawa tampilan dark navy dan halaman masuk/daftar. Ikuti langkah singkat berikut.

## A. Membuka website di komputer

1. Ekstrak ZIP ke folder yang mudah ditemukan.
2. Buka folder `arabic-learning-universe` di VS Code.
3. Cara paling mudah: klik dua kali file `JALANKAN_WEBSITE.bat` di folder proyek. File ini akan memasang paket yang diperlukan (jika belum ada), lalu menjalankan website.
4. Buka alamat `http://localhost:5173` jika belum terbuka otomatis. Jangan tutup jendela hitam selama website digunakan.
5. Sebelum Supabase disambungkan, tekan **Jelajahi pratinjau tanpa akun** untuk melihat isi website.

## B. Mengaktifkan login sungguhan

1. Di folder utama proyek, salin `.env.example`, lalu ubah nama salinannya menjadi `.env.local`.
2. Buka Supabase → Project Settings → API.
3. Isi `.env.local` dengan Project URL dan Publishable key dari proyek Supabase milikmu:

   ```env
   VITE_SUPABASE_URL=https://PROJECT_REF.supabase.co
   VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_xxxxxxxxx
   ```

4. Di Supabase → SQL Editor, jalankan `supabase/schema.sql` jika belum pernah dijalankan.
5. Jalankan juga `supabase/migrations/20261201_auth_stage1.sql`.
6. Matikan server Vite jika masih berjalan, lalu jalankan lagi `npm.cmd run dev`.

Setelah itu, siswa bisa mendaftar menggunakan nama lengkap, email, kata sandi, dan jenjang SMP/MTs atau SMA/MA. Guru dapat mengajukan akses, tetapi hak guru harus disetujui administrator.

## C. Memperbarui website Vercel

1. Masukkan `VITE_SUPABASE_URL` dan `VITE_SUPABASE_PUBLISHABLE_KEY` pada Vercel → Project → Settings → Environment Variables.
2. Push folder proyek ini ke repository GitHub yang digunakan oleh Vercel.
3. Jalankan redeploy di Vercel.

**Penting:** Jangan pernah memasukkan Supabase `service_role` key ke file frontend atau GitHub.

## Yang belum dikerjakan pada tahap ini

Dashboard guru, pengelolaan kelas, kode gabung kelas, dan sinkronisasi progres siswa ke Supabase akan dibuat pada tahap berikutnya. Untuk sekarang, progres belajar masih tersimpan di browser.
