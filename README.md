# 🧵 Busana Lab — Media Pembelajaran Interaktif TKA Program Keahlian Busana (SMK/MAK)

Media pembelajaran interaktif untuk persiapan **TKA Dasar-Dasar Program Keahlian Busana
(Desain Produksi Busana)**, berbasis *Kerangka Asesmen TKA Program Keahlian Busana —
Pusmendik, Kemendikdasmen* (muatan merujuk Capaian Pembelajaran Keputusan Kepala BSKAP
No. 046/H/KR/2025).

## ✨ Fitur

| Modul | Isi |
|---|---|
| 📘 Materi & Matriks | Definisi, 2 elemen muatan resmi (dunia kerja fesyen & basic job skills), level Knowing–Applying–Reasoning, matriks asesmen lengkap |
| ⭐ Bank Soal Resmi | **6 contoh soal resmi Pusmendik** berbasis kasus garmen/butik (PG, PGK-MCMA, PGK-Kategori) + pembahasan |
| ✏️ Latihan Mandiri | 20 soal pengembangan: custom made vs massal, sustainable fashion, warna, pola & konstruksi, tusuk jahit, mesin jahit, cutting, finishing |
| ⏱️ Simulasi TKA | 12 soal acak berwaktu 18 menit + laporan per level kompetensi |
| 🃏 Glosarium | 50+ istilah busana & fesyen + mode flashcard |
| 🎨 Warna Lab | Roda warna interaktif (komplementer, analogus, triad + kode hex) dan kuis harmoni warna acak |
| 🏅 Kemajuan | Rapor progres, riwayat simulasi, ekspor CSV |

- 100% statis & offline-capable (satu `index.html`, tanpa CDN/dependency).
- Progres tersimpan di `localStorage` perangkat.
- Responsif: sidebar di desktop, bottom-navigation di HP.

## 🚀 Deploy ke Vercel (via GitHub)

1. **Buat repository baru** di GitHub, mis. `tka-busana-lab`.
2. **Isi repo dengan isi ZIP ini** (file di akar repo):
   - Termudah: **Add file → Upload files** → unggah `index.html`, `vercel.json`, `README.md` → commit.
   - Atau lewat Git:
     ```bash
     git init
     git add .
     git commit -m "Busana Lab: media pembelajaran interaktif TKA Busana"
     git branch -M main
     git remote add origin https://github.com/USERNAME/tka-busana-lab.git
     git push -u origin main
     ```
3. Buka **[vercel.com](https://vercel.com)** → **Add New… → Project** → pilih repo → **Import**.
4. Vercel otomatis mendeteksi *static site* (Framework Preset: **Other**) → klik **Deploy**.
5. Selesai! Tayang di `https://nama-project.vercel.app`; setiap push ke `main` otomatis redeploy.

## 💻 Menjalankan secara lokal

Cukup buka `index.html` di browser (double-click) — tidak butuh server/internet.
Atau: `python3 -m http.server` lalu buka `http://localhost:8000`.

## 📄 Sumber

Kerangka Asesmen TKA Program Keahlian Busana — Pusmendik, Kemendikdasmen
(6 contoh soal resmi) + materi pengembangan sesuai CP BSKAP No. 046/H/KR/2025.
