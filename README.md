# Zhang Animation Skills

Kumpulan skill animasi Shorts dalam satu repo. Kirim link repo ini ke Muse / Claude Code, lalu bilang skill mana yang mau dipasang — atau pasang semuanya sekaligus.

## Isi

| Skill | Folder | Buat apa | Butuh |
|---|---|---|---|
| Beta Version Blox Studio | `skills/beta-version-blox-studio/` | Ide 1 baris jadi Shorts 9:16 tokoh blok 3D (Blender), suara Kokoro gratis, caption per kata | Blender 5.2, Python 3.11+, ffmpeg |
| What If Animation | `skills/what-if-animation/` | Episode "What if..." stickman 15–25 detik, digambar kode SVG + Remotion | Node 18+, ffmpeg, API key ElevenLabs |
| Stick Figure Shorts | `skills/stick-figure-shorts/` | Video stickman 20–60 detik digambar kode Remotion, tanpa model AI | Node 18+, ffmpeg, ElevenLabs |
| Stickman Video Director | `skills/stickman-video-director/` | Video stickman 16 gaya (termasuk Ghibli & mitologi Yunani), mesin model video atau kode | Model video / pipeline lokal |

## Cara pasang

Salin folder skill yang dipilih ke folder custom skills agent kamu, contoh:

```
cp -r skills/what-if-animation ~/.claude/skills/
cp -r skills/stick-figure-shorts ~/.claude/skills/
cp -r skills/stickman-video-director ~/.claude/skills/
cp -r skills/beta-version-blox-studio/skill ~/.claude/skills/beta-version-blox-studio
```

Untuk Blox Studio, folder `kit/` adalah pipeline Blender-nya — baca `skills/beta-version-blox-studio/SETUP.md` sebelum menjalankan.

## Catatan

- Setiap skill tetap milik pembuat aslinya; lisensi masing-masing ada di foldernya (MIT untuk Blox Studio, What If Animation, dan Stickman Video Director).
- Suara ElevenLabs paket gratis tidak boleh dipakai untuk monetisasi — cek syaratnya sebelum upload untuk cari uang.
- Repo asal:
  - https://github.com/BetaVersionHQ/beta-version-blox-studio
  - https://github.com/kelano86/what-if-animation
  - https://github.com/deenukhan/stick-figure-shorts
  - https://github.com/CryptoYuyyy02/stickman-video-director
