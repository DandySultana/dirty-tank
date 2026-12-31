<div align="center">

# 🪖 PANTAI BAJA — Campaign Edition

**Game aksi tank isometrik 3D bergaya *stylized* dengan *destructible terrain*, *combined-arms battlefield*, dan audio perang PCM prosedural — dikemas 100% offline dalam satu file HTML.**

![Single File](https://img.shields.io/badge/Build-Single--File%20HTML%20(~902%20KB)-ffd76a?style=for-the-badge)
![Three.js](https://img.shields.io/badge/Engine-Three.js%20r149%20Embedded-4fae2e?style=for-the-badge)
![Offline](https://img.shields.io/badge/Mode-100%25%20Offline%20%7C%20No%20Server-2ee6c8?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Desktop%20%26%20Mobile%20Touch-5b3d99?style=for-the-badge)

<br>

![Pantai Baja Gameplay — Pendaratan Pantai](assets/screenshots/gameplay-beach.png)

</div>

---

## 📖 Tentang Game

**PANTAI BAJA** (*Dirty Tank*) adalah game *isometric tank action* tentang operasi pendaratan amfibi dari garis pantai menuju desa hingga benteng kincir angin. Pembeda utamanya adalah **medan perang sebagai senjata taktis**: setiap ledakan menggali kawah permanen yang makin dalam jika ditembak berulang, menciptakan *cover* bagi tank dan infanteri, meruntuhkan bangunan desa menjadi puing, memicu ranjau berantai, hingga membuka rahasia tersembunyi.

Seluruh engine grafis (Three.js r149), tekstur *hand-painted* prosedural, sistem PBR, efek partikel, dan sintesis audio PCM perang tertanam langsung di dalam satu file [`index.html`](index.html) tanpa dependensi eksternal maupun koneksi internet.

---

## 🚀 Cara Bermain

### 1. Langsung dari Komputer / HP (Tanpa Server)
1. Clone repositori ini:
   ```bash
   git clone https://github.com/DandySultana/dirty-tank.git
   cd dirty-tank
   ```
2. Buka [`index.html`](index.html) langsung di browser modern (Chrome, Edge, Firefox, Safari, atau WebView Android/iOS).

### 2. Jalankan via Local Server (Opsional)
```bash
# Menggunakan Node.js
npx serve .

# Atau menggunakan Python
python -m http.server 8080
```
Lalu buka `http://localhost:8080` di browser.

> **Tips GitHub Pages:** Repositori ini siap diaktifkan langsung melalui **Settings → Pages → Deploy from branch (`main` / root)** sehingga dapat dimainkan online di `https://dandysultana.github.io/dirty-tank/`.

---

## 🖼️ Galeri Tampilan

| Pendaratan Pantai (Desktop) | Pertempuran Desa (C3-M1) | Mode Sentuh Portrait (Mobile) |
| :---: | :---: | :---: |
| ![Pendaratan Pantai](assets/screenshots/gameplay-beach.png) | ![Pertempuran Desa](assets/screenshots/gameplay-village.png) | <img src="assets/screenshots/gameplay-portrait.png" alt="Mobile Portrait UI" width="210"> |

---

## ✨ Fitur Utama

### 🗺️ Campaign & Replayability
- **5 Bab, 15 Misi Utama, & 8 Misi Sampingan:** Variasi objektif *destroy, capture, defend* (dengan gelombang serangan balik), *escort* konvoi, *survive, investigate,* dan *disable*.
- **3 Ending & New Game+:** Keputusan akhir di bawah kincir angin membuka 3 ending berbeda (**Kincir Berputar**, **Baja untuk Sekutu**, **Pasang Terakhir**) dan **New Game+** (musuh +35% lebih tangguh dengan *reward* Baja NG+ terpisah).
- **Mode Bebas (*Endless Waves*):** Terbuka setelah menamatkan campaign untuk bertahan melawan gelombang musuh tanpa batas.
- **8 Rahasia (*Easter Egg*) & 13 Pencapaian:** Termasuk Kawah Harta, Bunker Tersembunyi, Tank Hantu (flare malam/fajar), Kincir Terbalik, Radio Lagu Frekuensi 3-3-3, Prajurit Nelayan, Monumen Bukit, dan Celah Bawah Gereja.

### 💥 Terrain Destruktif Taktis
- **Kawah Permanen Dinamis:** Kedalaman kawah dipengaruhi jenis amunisi, kaliber tank, dan material tanah (*pasir, tanah ladang, jalan padat, tanah desa*), lengkap dengan *cover* terarah (`-45%` damage) dan badge indikator aktif.
- **Lingkungan Hidup:** 9 bangunan desa & gereja destruktif (4 tahap keruntuhan → puing cover), parit pertahanan, banjir kawah saat pasang naik, efek *water splash* saat peluru jatuh ke laut, ladang ranjau dengan ledakan berantai berbatas antrean, serta cuaca/waktu (*cerah, berawan, hujan, badai, kabut, pagi–malam*) yang memengaruhi visibilitas, kelunakan tanah, dan pergeseran awan asap.

### ⚔️ Combined-Arms, AI, & Progresi
- **Sistem Tempur Taktis:** Amunisi **AP** (penetrasi, tak terbatas), **HE** (area, bangunan, kawah besar), **Smoke** (menutup *line of sight*), MG koaksial (*heat/cooldown*), *flank/rear critical hit* (`1.32×` sisi / `1.6×` belakang), serta 5 dukungan komando (**Artileri Kapal, Serangan Udara, Repair Drop, Reinforcement, Flare**).
- **AI Berbasis Persepsi:** Musuh (*tank ringan/sedang/berat/ace, bunker, meriam pantai, AT gun, mortar, sniper, pesawat, infanteri AT*) mematuhi jarak pandang, asap, kebisingan, dan penghalang bangunan; tank kritis masuk state mundur taktis, sementara infanteri sekutu (*rifle, medic, engineer*) merespons perintah **Squad Rally** (`SERBU` / `IKUT`) dan mencari kawah perlindungan.
- **Damage Komponen & Garage:** Kerusakan terpisah pada *Track, Turret, Optik,* dan *Mesin* (dapat dipulihkan dengan **Repair Kit**), 7 jalur upgrade Garage (Armor, Mesin, Turret, Optik, Radio, Dozer Blade, Snorkel), serta ekonomi **Baja** anti-farming.

### 🎨 Visual PBR HD & 🔊 Audio Perang PCM Prosedural
- **Grafik 3D Stylized PBR:** Material `MeshStandardMaterial` + IBL prosedural (`PMREMGenerator`), tekstur *hand-painted* canvas 512px dengan *anisotropic filtering* hingga 8×, bayangan `2048×2048` *texel-snapped*, *3D muzzle flash*, lontaran selongsong kuningan 3D, suspensi hentakan tank, dan *auto-tier* grafis (`Rendah / Sedang / Tinggi / Auto`) dengan manajemen memori WebGL (`disposeObject`).
- **Audio Fisik 100% WebAudio (0 File Eksternal):** Pre-rendered PCM mesin diesel V12 transmisi 3-gigi otomatis, derak & decit rantai baja, putaran kubah turret, gelombang kejut *N-wave* meriam AP/HE/Howitzer/Smoke + pantulan selongsong kuningan 3×, reverb konvolusi, spatial pan, *compressor + limiter*, *music ducking*, serta musik dinamis 7 state (*briefing, exploration, contact, combat, critical, victory, defeat*).

### 💾 Save Berversi & Aksesibilitas
- Penyimpanan `localStorage` berversi (`schemaVersion: 2`) dengan validasi ketat, backup otomatis, pemulihan save rusak, deteksi *storage quota*, serta fallback in-memory (`SafeStore`) untuk WebView offline.
- Pengaturan sensitivitas bidik, *invert aim*, *auto-aim* sentuh, skala HUD, 4 slider volume terpisah (Musik, SFX, Radio, Ambience), slider *camera shake* & *flash/partikel*, serta toggle subtitle radio.

---

## 🛡️ Kelas Tank Pemain

| Tank | Peran | HP / Armor | Kecepatan | Reload | Daya Hancur | Keunggulan Utama |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Tank Pendarat** | Seimbang | `100` / `1.00×` | `13.5` | `1.15s` | AP `72` · HE `54` | Stabil, amfibi dangkal, serba guna |
| **Tank Cepat** | *Flanking* | `78` / `0.78×` | `17.5` | `0.82s` | AP `65` · HE `49` | Mobilitas & DPS tertinggi untuk *flank crit* |
| **Tank Berat** | *Frontline* | `165` / `1.45×` | `10.0` | `1.55s` | AP `97` · HE `68` | Armor sangat tebal & *alpha damage* `+35%` |
| **Tank Howitzer** | *Area Denial* | `92` / `0.90×` | `11.5` | `2.10s` | AP `76` · HE `89` | HE `+65%` dmg, radius `12.8m`, kawah `1.7×` |

---

## 🎮 Kontrol

### Desktop (Keyboard & Mouse)
| Tombol | Aksi | Tombol | Aksi |
| :--- | :--- | :--- | :--- |
| `W` `A` `S` `D` / Panah | Gerak & mundur taktis | `Q` / `Tab` | Panggil / ganti jenis dukungan |
| `Mouse` | Bidik turret | `H` | Gunakan Repair Kit |
| `Klik Kiri` / `Spasi` | Tembak meriam utama | `G` | Perintah pasukan (`SERBU` / `IKUT`) |
| `Klik Kanan` / `F` | Tembak MG koaksial | `E` / `T` | Interaksi / cek frekuensi radio |
| `1` / `2` / `3` | Ganti amunisi (AP / HE / Smoke) | `N` / `M` / `Scroll` | Toggle minimap / Mute / Zoom |
| `P` / `Esc` | Jeda / tutup panel modal | `F9` | Overlay performa (FPS, draw calls, tris) |

### Mobile / Layar Sentuh
- **Joystick Kiri:** Mengemudi & mundur taktis.
- **Geser Area Kanan:** Membidik turret (dilengkapi *auto-aim* opsional di Pengaturan).
- **Tombol `TEMBAK`:** Ketuk atau tahan untuk menembak meriam utama.
- **Panel Aksi Sentuh (≥ 44×44 px):** `AMMO`, `MG` (tahan), `DUKUNGAN`, `↻ DUK` (ganti jenis dukungan), `REPAIR`, `SERBU/IKUT`, `E AKSI`, dan `MAP` dengan counter status langsung.
- **Pinch / Tombol `+` `−`:** Zoom kamera.

---

## 📂 Struktur Repositori

```text
dirty-tank/
├── index.html                           # Game lengkap standalone (Three.js r149 + gameplay + audio + UI)
├── README.md                            # Dokumentasi utama repositori
├── .gitignore                           # Aturan file yang diabaikan Git
├── assets/
│   └── screenshots/
│       ├── gameplay-beach.png           # Screenshot gameplay pantai (desktop)
│       ├── gameplay-village.png         # Screenshot pertempuran desa (desktop)
│       ├── gameplay-portrait.png        # Screenshot tata letak mobile portrait
│       └── archive-v1.png               # Screenshot arsip versi sebelumnya
└── docs/
    ├── GDD-PANTAI-BAJA-v1.1.md          # Game Design Document lengkap (spesifikasi & 40 item DoD)
    ├── CHECKLIST-GDD-100.md             # Checklist verifikasi Definition of Done GDD
    ├── LAPORAN-AKHIR-GDD.md             # Ringkasan implementasi arsitektur & cakupan GDD
    └── QA.md                            # Catatan pengujian & metrik performa
```

### Dokumentasi Terkait
- 📘 [Game Design Document (GDD v1.1)](docs/GDD-PANTAI-BAJA-v1.1.md)
- ✅ [Checklist Definition of Done](docs/CHECKLIST-GDD-100.md)
- 📋 [Laporan Akhir Implementasi](docs/LAPORAN-AKHIR-GDD.md)
- 🧪 [Catatan QA & Performa](docs/QA.md)

> **Catatan QA/Debug:** API inspeksi baca-saja tersedia melalui `window.GAME.campaign` (`state()`, `objectives()`, `perf()`, `invariants()`). Aksi debug yang mengubah state (`grantBaja`, `teleport`, `fireAt`) terkunci secara default dan hanya aktif bila dibuka dengan `?debug=1` atau `window.GAME_DEBUG = true`.

---

## 📜 Riwayat Pembaruan & Audit Teknis

<details>
<summary><strong>2026-12-29 — Audit Menyeluruh & Perbaikan 31 Bug (Stabilisasi Rilis)</strong></summary>

- **Geometri & Level Design:** Penyatuan 9 bangunan desa destruktif tanpa tumpang-tindih, relokasi Depot dari dalam Kincir Angin, reposisi seluruh spawn musuh 15 misi (0 tabrakan collider), dan 3-point terrain + building/bunker LOS.
- **Campaign, Misi Sampingan, NG+, & Rahasia:** Perbaikan `S3` (penambahan ranjau & pelacakan tembakan bersih), konvoi fisik untuk `C2-M3`/`S4`, marker capture `S6`, gelombang serangan balik pada fase `defend`, perbaikan *double-scaling* HP NG+ + reward NG+ terpisah + konfirmasi modal, Mode Bebas *endless waves* tanpa bocor objektif, serta implementasi penuh seluruh 8 rahasia termasuk `EE-03` Tank Hantu.
- **Balance, AI, & Ekonomi:** Penyesuaian *damage/radius* Tank Berat & Howitzer sesuai deskripsi, penutupan celah farming Baja & peti supply, perbaikan AI agar menghormati persepsi + state `retreat` + infanteri AT + *collider* infanteri/sipil, serta perlindungan *friendly fire* konvoi.
- **Checkpoint, Save, Memori, & Audio:** Pemulihan penuh state bangunan/ranjau/konvoi/depot/pasukan di `retryCheckpoint()`, deteksi *storage quota* & sanitasi XSS `escHtml()`, manajemen memori WebGL `disposeObject()`, *water splash* & *wrap* hujan, optimasi GC `_fftBuf` + *voice cap* + musik *victory/defeat*.
- **UI/UX & Mobile:** Penambahan tombol ganti dukungan (`↻ DUK`) & counter dinamis di mobile, *hold-to-fire* sentuh, ukuran minimum 44×44 px, tata letak nol overlap terverifikasi di `1280×720`, `720×560`, dan `390×844`, serta aktivasi penuh pengaturan *Invert aim*, *Auto-aim*, *HUD scale*, dan auto-pause saat *blur*.

</details>

<details>
<summary><strong>2026-12-28 — Upgrade PBR HD, Audio Tank PCM Realistis, & Visual Overhaul</strong></summary>

- **Upgrade Grafik PBR HD & Anti-Flare:** Material `MeshStandardMaterial` + PMREM IBL prosedural, tekstur 512px + anisotropic filtering 8×, bayangan `2048×2048` *texel-snapped*, koreksi warna vertex `sRGB → Linear`, histeresis `autoTier` anti-flicker, fade partikel dekat kamera, dan `polygonOffset` anti Z-fighting.
- **Audio Tank & Perang Prosedural (WebAudio):** Sintesis PCM mesin V12 diesel 3-gigi otomatis, rantai baja & decit pin, motor turret, *N-wave* meriam AP/HE/Howitzer/Smoke + pantulan selongsong kuningan 3×, spatial pan + delay jarak, reverb konvolusi, compressor + limiter, dan 4 bus volume terpisah.
- **Visual Overhaul Stylized:** Palet hangat *hand-painted* prosedural, model tank/prajurit/bunker/rumah chunky yang mudah terbaca dari kamera isometrik, properti lingkungan instanced, UI ungu-emas, dan *action dock* taktis.

</details>
