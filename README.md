# NR SPORT Viral Clip

Skill Muse untuk mengubah video highlight pertandingan menjadi klip
vertikal 9:16 yang siap posting: momen terbaik jadi hook di depan,
narasi dan caption Bahasa Indonesia, logo channel sendiri, sampul,
dan caption posting siap salin.

Dibuat dari alur kerja channel **NR SPORT** ("Media & Seputar Olahraga")
oleh Yasir alsundawi.

## Cara pasang

```bash
git clone https://github.com/yasiralsundawi1990/nr-sport-viral-clip.git ~/.claude/skills/nr-sport-viral-clip
```

Untuk memperbarui:

```bash
cd ~/.claude/skills/nr-sport-viral-clip && git pull
```

## Cara pakai

Kirim link highlight pertandingan ke Muse, misalnya:

> "Buatkan klip NR SPORT dari pertandingan ini, durasi 90 detik"

Muse akan mengonfirmasi durasi, bahasa, dan format, lalu mengerjakan
semuanya: memilih momen, menyusun hook di depan, menulis dan merekam
narasi Bahasa Indonesia, membakar caption, memasang logo channel dan
outro, membuat sampul, dan menulis caption posting.

## Hasil akhir

- Klip vertikal 1080x1920, 30 fps, tanpa watermark pihak ketiga
- Sampul vertikal dengan momen terbaik, skor, dan logo channel
- Caption posting Bahasa Indonesia siap salin
- Laporan singkat: durasi, urutan momen, dan hal yang belum terverifikasi

## Keamanan

| Hal | Keterangan |
|---|---|
| Membaca | Video/link yang kamu berikan dan caption-nya |
| Menulis | Berkas klip, sampul, dan caption di workspace kamu |
| Terhubung ke | YouTube (unduh video yang kamu berikan) via yt-dlp |
| Tidak melakukan | Mengunggah/posting otomatis, mengirim data ke server lain, meminta password atau token |

## Batasan

- Gunakan hanya footage yang berhak kamu pakai atau olah. Narasi dan
  editing harus membuat klip menjadi karya komentar yang baru; risiko
  posting tetap keputusanmu dan tunduk pada aturan platform serta
  pemegang hak siar.
- Butuh yt-dlp, ffmpeg dengan libass, dan suara TTS Bahasa Indonesia.

## Lisensi

MIT — bebas dipakai, diubah, dan dibagikan. Lihat [LICENSE](LICENSE).
