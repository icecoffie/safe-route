# Safe Route by MATA 🌙

![Preview Fitur Safe Route](assets/fitur.png)

Aplikasi anti-begal buat mahasiswa Universitas Pamulang. Tujuannya satu: bikin pulang malem lebih aman. Caranya: rute yang lewat jalan besar & rame, peringatan kalo lo keluar jalur, dan auto-SOS kalau hp lo dirampok / mati / hilang sinyal.

Dibangun pas hackathon, jadi banyak keputusan desain dioptimalisasi buat **demo-able + works under demo conditions**, bukan buat scale.

---

## Tim MATA

![Tim MATA](assets/team.png)

| Nama | Role |
|---|---|
| **Malika Shakila** | Hipster (design & product) |
| **Muchtar Ali Anwar** | Hacker (engineering) |
| **M Tohari Maolana** | Hustler (business & strategy) |
| **Aisyah Rahmawati** | Hacker (engineering) |

---

## Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Tech Stack](#tech-stack)
- [Algoritma Routing Anti-Begal](#algoritma-routing-anti-begal)
- [Dead-Man's Switch (Auto-SOS)](#dead-mans-switch-auto-sos)
- [Safety PIN Anti-Bypass](#safety-pin-anti-bypass)
- [Skema Database](#skema-database)
- [Arsitektur Realtime](#arsitektur-realtime)
- [Struktur Project](#struktur-project)
- [Setup Local](#setup-local)
- [Setup Supabase](#setup-supabase)
- [Setup Telegram Bot](#setup-telegram-bot)
- [Setup pg_cron Auto-SOS](#setup-pg_cron-auto-sos)
- [Build APK](#build-apk)
- [Demo Flow](#demo-flow)
- [Trade-off & Limitasi](#trade-off--limitasi)
- [Catatan Lisensi & Aset](#catatan-lisensi--aset)

---

## Fitur Utama

1. **Rute Aman** — Pilih 3 rute (Teraman / Waspada / Risiko) yang dihitung dari data berita kriminal real-time. Sistem otomatis nge-avoid zona begal sambil tetep lewat jalan besar yang rame & terang.
2. **SOS Manual** — Tap satu tombol → semua kontak darurat dapet notif Telegram instant + bisa blast WhatsApp ke tiap kontak.
3. **Dead-Man's Switch** — Heartbeat tiap 20 detik selama perjalanan. Hp dirampok / mati / hilang sinyal → auto-SOS Telegram ke kontak dalam ≤2 menit, tanpa user perlu pencet apapun.
4. **Route Deviation Alert** — Modal warning + countdown 28 detik kalau user keluar dari rute aman > 150 m (skenario: dipaksa belok begal).
5. **Safety PIN 4 digit** — "Saya Aman" minta PIN. Begal yang ngerampok HP gak tau PIN → auto-SOS jalan walau dia mencet aman.
6. **Notif Berita Realtime** — Pas pipeline scraping news Groq nambah berita kriminal baru, semua user yang lagi buka app langsung dapet banner + masuk ke tab Notifikasi.

---

## Tech Stack

| Layer | Stack | Kenapa |
|---|---|---|
| Mobile | Expo SDK 56 + React Native 0.85 + TypeScript strict | Dev build, native module aman (battery, location, maps) |
| Backend | Supabase (Postgres + RLS + Realtime + Edge Functions + pg_cron) | Free tier dapet semua: DB + auth + realtime + cron + serverless |
| Routing | OpenRouteService (ORS) `driving-car` profil | Free, support `avoid_polygons` buat nge-skip zona begal |
| Geocoding | Google Places + ORS Pelias fallback | Google buat akurasi nama jalan, ORS buat free tier limit |
| LLM Pipeline | Groq (Llama 3.3 70B) | Klasifikasi berita kriminal → level bahaya, ekstrak koordinat dari teks |
| Notif Push | Telegram Bot API + Supabase Realtime | Bot Telegram = gratis + masuk meski app close (offline-friendly) |
| Crypto | `js-sha256` pure JS | Hash PIN tanpa native module → tidak butuh rebuild dev client |

---

## Algoritma Routing Anti-Begal

Bagian paling jantung dari aplikasi. Tujuannya: dari titik A ke B, pilih rute yang **lewat jalan gede + ngindarin lokasi yang ada laporan begal**.

### Pertanyaan inti

> "Kalau gua naik motor dari Pamulang ke Lebak Bulus jam 11 malem, jalan mana yang paling aman?"

Asumsi:
- Target user = mahasiswa Unpam naik motor matic
- Jam rawan = malem (penerangan minim, jalan sepi)
- Definisi "aman" = (jalan ramai + terang) ∧ (jauh dari lokasi laporan begal)

### Konsep dasar: 3 lapisan rute

| Tipe | Strategi ORS | Yang dihindari | Detour budget |
|---|---|---|---|
| **Teraman** | `recommended` (optimal waktu via jalan kelas tinggi) | Semua zona begal level ≥3 | ≤1.4× rute terpendek |
| **Waspada** | `shortest` (jarak terpendek) | Zona disertai kekerasan/fatal level ≥4 | ≤1.3× rute terpendek |
| **Risiko** | `shortest` tanpa avoid | (Tidak ada) | — (baseline) |

User boleh pilih sendiri. Default ke Teraman, tapi waktu/jarak ada di kartu biar trade-off jelas.

### Kenapa "Teraman" pake `recommended` instead of `shortest`

ORS punya 2 preference utama:
- `shortest` = jarak terpendek (gak peduli kelas jalan)
- `recommended` = optimal waktu (otomatis bias ke jalan kelas tinggi/arteri besar)

Buat malem, **jalan besar = lebih aman** karena:
- Penerangan lampu jalan
- Saksi (warga / driver / ojol lewat)
- Gak ada gang sepi
- CCTV biasanya ada di arteri besar

Jadi `recommended` (bias jalan besar) > `shortest` (bisa lewat gang potong) buat keamanan malem. Trade-off-nya jarak bisa lebih jauh sedikit — itu **fitur**, bukan bug.

### Bagaimana zona begal dihindari (GeoJSON MultiPolygon)

Untuk tiap laporan berita kriminal yang `trusted = true` dan `level >= threshold`:

1. Bikin **lingkaran 12-sisi** mengelilingi koordinat kejadian, dengan radius berdasarkan level:
