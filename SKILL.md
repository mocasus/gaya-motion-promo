---
name: gaya-motion-promo
description: Membuat atau menyunting video promo vertikal bergaya motion graphic (tipografi kinetik, mockup perangkat 3D, transisi kamera dan wipe blok warna). Gunakan saat pengguna meminta iklan, promo aplikasi/produk, reels, atau video Remotion "dengan gaya editing seperti biasa/referensi", meski tidak menyebut nama gayanya.
---

# Gaya Motion Promo

Skill ini mengatur gaya editing saja. Isi, naskah, merek, dan tema mengikuti permintaan pengguna.

## Sebelum mulai
Pastikan ada: pesan utama, aset (tangkapan layar, logo), warna merek, dan audio. Kalau warna tidak ada, pakai palet default.

## Format
- 1080x1920, 30 fps, 20-30 detik.
- 5-7 blok adegan, masing-masing 4-6 detik (blok jembatan boleh 1-2 detik).
- Pola tiap blok: masuk cepat, tahan agar terbaca, keluar cepat. Selalu ada satu gerakan yang berjalan.

## Urutan
1. Hook: teks muncul bertahap, objek besar di depan.
2. Masalah: kamera zoom out ke pemandangan luas.
3. Solusi: perangkat 3D masuk.
4. Langkah/manfaat: interaksi di layar, kartu info.
5. Hasil: dunia 3D, satu atau dua kata per momen.
6. Penutup: nama, deskripsi, CTA, detail, lalu mockup perangkat.

## Tipografi
- Sans geometris tebal (mis. Plus Jakarta Sans 700-800).
- Rata kiri, di sepertiga atas, margin kiri konsisten.
- Kalimat 1-4 kata, maksimal 3 baris. Satu kata kunci boleh diperbesar dan diberi warna aksen.
- Masuk dan keluar dengan mask reveal vertikal, 6-8 frame. Hindari fade saja.

## Transisi (variasikan, jangan satu jenis terus)
| Transisi | Kapan dipakai | Durasi kira-kira |
|---|---|---|
| Zoom out kontinu | dari detail ke konteks, tanpa potongan | 0,5 dtk |
| Ganti latar langsung + perangkat berputar masuk | masuk ke solusi | 0,5 dtk |
| Zoom-through menembus layar | dari UI ke dunia 3D (momen utama, sekali saja) | 0,25 dtk |
| Lompatan kamera sudut rendah ke tinggi | menunjukkan perjalanan/skala | 0,25 dtk |
| Wipe blok warna / layar terbelah | ganti bab, membandingkan dua pilihan | 0,2-0,3 dtk |

## Gerak
- Perangkat 3D tidak pernah diam total: miring, membesar, membuka, atau mendekat.
- Info penting (harga, angka) "pop" keluar dari UI sebagai kartu dengan skala pegas, lalu kembali atau turun saat adegan selesai.
- Gunakan easing ease-out untuk masuk dan ease-in untuk keluar.

## Warna
- Default: kuning #F5C813, navy #0A2F60, putih kebiruan #E8EEF5.
- Satu warna latar dominan per blok; pergantian warna menandai bab baru.
- Teks navy di latar terang; putih/kuning di latar navy.

## Audio
- Volume rata, target sekitar -17 LUFS, dengan jeda singkat antarbagian.
- Tempo acuan sekitar 120 BPM. Usahakan transisi utama jatuh di ketukan (perbaikan atas referensi).

## Jika memakai Remotion
Satu komposisi 1080x1920; tiap blok satu Sequence. Buat komponen ulang pakai untuk mask reveal, wipe, kartu pop, dan mockup perangkat. Animasi digerakkan oleh frame (interpolate, spring), bukan animasi CSS.

## Cek sebelum selesai
- Semua teks sempat terbaca dan tidak tertutup perangkat.
- Penutup diam paling lama 2,5 detik; lebih dari itu, potong atau beri gerakan halus.
- Render beberapa frame di titik transisi dan periksa tidak ada teks terpotong yang tertahan.
