# 📚 Pengingat Tugas Sekolah

Aplikasi web sederhana untuk mengelola dan mengingat tugas-tugas sekolah. Tidak memerlukan server atau database — semua data tersimpan di browser (localStorage).

## ✨ Fitur

- ➕ **Tambah tugas** — input nama tugas, mata pelajaran, dan deadline
- 📋 **Daftar tugas** — tampil terurut berdasarkan deadline
- 🔴 **Notifikasi otomatis** — muncul jika deadline hari ini, besok, atau sudah terlewat
- ✅ **Tandai selesai** — centang tugas yang sudah dikerjakan
- 🗑️ **Hapus tugas** — hapus tugas yang tidak diperlukan
- 🔍 **Filter** — saring berdasarkan Semua / Belum Selesai / Mendesak / Selesai
- 📊 **Statistik** — ringkasan total, mendesak, dan selesai
- 💾 **Data tersimpan** — otomatis tersimpan di browser (localStorage)

## 📁 Struktur File

```
pengingat-tugas/
└── pengingat-tugas.html   ← satu file, langsung bisa dibuka
```

## 🚀 Cara Pakai

1. **Download** file `pengingat-tugas.html`
2. **Buka** di browser (klik dua kali, atau drag ke browser)
3. Langsung bisa digunakan — tidak perlu internet setelah didownload!

### Atau lewat GitHub Pages:
1. Upload file ke repository GitHub
2. Aktifkan **GitHub Pages** di Settings → Pages → Deploy from branch
3. Akses lewat `https://username.github.io/repo-name/pengingat-tugas.html`

## 🎓 Mata Pelajaran yang Didukung

Matematika, IPA, IPS, B. Indonesia, B. Inggris, PKN, Seni Budaya, PJOK, Lainnya

## ⚠️ Sistem Pengingat

| Kondisi | Notifikasi |
|---|---|
| Deadline < 0 hari | 🚨 Tugas Terlewat |
| Deadline = 0 hari | 🔥 Hari ini! |
| Deadline = 1 hari | ⏰ Besok! |
| Deadline ≤ 3 hari | ⚡ X hari lagi |
| Deadline > 3 hari | ✓ Normal |

## 🛠️ Teknologi

- HTML5, CSS3, JavaScript (Vanilla)
- localStorage untuk penyimpanan data
- Google Fonts (Nunito + Sora)
- Tidak memerlukan library/framework tambahan

## 📝 Lisensi

Bebas digunakan dan dimodifikasi untuk keperluan belajar.
