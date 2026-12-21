<div align="center">

# R,K,A CHAT

**Ruang percakapan yang lebih personal.**

Chat, media, sosial, video, panggilan, komunitas, dan bot — dalam satu aplikasi Android.

[![Latest Version](https://img.shields.io/badge/version-5.2.16-blue?style=for-the-badge&logo=android&logoColor=white)](https://rkachat.rkadesignpanel.my.id)
[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://rkachat.rkadesignpanel.my.id)
[![Developer Portal](https://img.shields.io/badge/Developer-Portal-6f42c1?style=for-the-badge&logo=readthedocs&logoColor=white)](https://rkachat.rkadesignpanel.my.id/developers/)
[![Privacy](https://img.shields.io/badge/Privacy-Policy-555?style=for-the-badge&logo=shield&logoColor=white)](https://rkachat.rkadesignpanel.my.id/privacy.html)

</div>

---

## Apa ini?

**R,K,A CHAT** adalah aplikasi pesan Android yang dirancang agar percakapan terasa dekat, rapi, dan mudah dikendalikan — dengan dukungan **bot dan API pesan terstruktur** untuk developer.

Repositori ini berisi source / rilis yang dapat dipublikasikan. Untuk build APK siap pasang dan riwayat versi, kunjungi halaman unduhan resmi.

> **Catatan keamanan:** Versi source saat ini menggunakan **TLS/WSS** untuk data dalam perjalanan. Enkripsi end-to-end produksi **belum diaktifkan**; server masih memproses pesan dalam bentuk yang dapat dibaca layanan[reference:1].

---

## Fitur

| Kategori | Yang tersedia |
|---|---|
| **Obrolan & media** | Teks, foto, video, dokumen, stiker, lokasi, pesan terjadwal |
| **Sosial & R,K,A VIDEO** | Status, postingan, feed video, saluran |
| **Panggilan** | Panggilan suara & video, label terenkripsi |
| **Liquid Glass Studio** | Atur opacity, blur, tint, dan preset kaca untuk seluruh tampilan |
| **Premium & Profile Studio** | Ikon aplikasi khusus, koleksi profil, efek avatar |
| **Bot & developer** | Bot terpisah atau akun tertaut, API untuk pesan terstruktur |
| **Moderasi & banding** | Jenis pembatasan terlihat, alur banding dengan ID dan PIN |

Fitur lengkap dengan tangkapan layar ada di [situs resmi](https://rkachat.rkadesignpanel.my.id)[reference:2].

---

## Mulai cepat

### Untuk pengguna

1. Buka [halaman unduhan resmi](https://rkachat.rkadesignpanel.my.id) — tersedia APK Android dan persyaratan perangkat[reference:3].
2. Pasang APK, lalu masuk dengan akun yang sudah terdaftar.
3. Untuk mengaktifkan bot: **Profil → Bot saya → Bot terpisah** (dari aplikasi Android)[reference:4].

### Untuk developer (bot & integrasi)

Dokumentasi resmi: **https://rkachat.rkadesignpanel.my.id/developers/** [reference:5]

Alur singkat:

1. **Buat bot** — dari Android: *Profil → Bot saya → Bot terpisah*; atau lewat web untuk **akun tertaut**.
2. **Pairing** — buat kode pairing (berlaku 10 menit, sekali pakai).
3. **Tukar token** — tukar kode melalui backend untuk mendapat token bot; simpan di environment server.
4. **Terima pesan** — polling update, atau pasang **webhook HTTPS dengan verifikasi signature**.

> Semua request memakai HTTPS dan token bot. **Jangan pernah membagikan atau meng-commit token.**[reference:6]

**Batas API yang perlu diketahui:**

- Status `sendable` → validator API menerima tipe tersebut.
- `schema_only` → belum tersedia untuk pengiriman publik.
- `internal` → control-plane privat, **tidak boleh** dibuat oleh bot[reference:7].
- Media harus diunggah lebih dulu agar API mengeluarkan `media_id`[reference:8].

---

## Referensi pesan

Skema pesan R,K,A CHAT (`rka.chat.v2`) mendefinisikan **228+ tipe pesan** — dari teks dan media, hingga kartu AI, workflow bot, dan event sistem.

- **Schema explorer** (aturan validator, field payload, contoh envelope teruji): [message-types.html](https://rkachat.rkadesignpanel.my.id/developers/message-types.html)
- **Prinsip utama:** jangan menebak format pesan — periksa skema.

---

## Tech stack & kompatibilitas

- **Klien:** Android (APK)
- **Transport:** TLS/WSS
- **API bot:** HTTPS + token bot, polling atau webhook dengan verifikasi signature[reference:9]
- **Versi saat ini:** v5.2.16

> Daftar dependensi teknis yang tepat (framework, bahasa, library) dapat kamu isi di bagian ini sesuai isi repositori — belum saya cantumkan karena tidak terlihat dari halaman publik.

---

## Keamanan

- Laporkan celah keamanan **secara privat** — jangan buka issue publik untuk vulnerability.
- Jangan sertakan token bot, kredensial, atau data pengguna dalam issue/PR.
- Kebijakan privasi: [privacy.html](https://rkachat.rkadesignpanel.my.id/privacy.html)

---

## Kontribusi

Kontribusi terbuka setelah repositori dipublikasikan. Sebelum mengirim PR:

1. Buka issue untuk mendiskusikan perubahan besar.
2. Pastikan tidak ada token/secret yang ikut ter-commit.
3. Ikuti gaya kode yang sudah ada.

---

## Lisensi

Lisensi belum ditetapkan di repositori ini. Tambahkan file `LICENSE` sebelum menerima kontribusi publik — tanpa lisensi, secara default semua hak dilindungi.

---

<div align="center">

**R,K,A CHAT** · [Situs resmi](https://rkachat.rkadesignpanel.my.id) · [Developer Portal](https://rkachat.rkadesignpanel.my.id/developers/) · [Kebijakan Privasi](https://rkachat.rkadesignpanel.my.id/privacy.html)

</div>
