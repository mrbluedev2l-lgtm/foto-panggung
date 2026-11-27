# REVISI SISTEM (revisi.md) - v4.52.0
================================================================================
STATUS: PERENCANAAN SELESAI - MENUNGGU PERSETUJUAN PENGGUNA
TANGGAL: 27 November 2026
VERSI TARGET: v4.52.0-PURE-REALTIME-DB-AND-STRICT-EVENT-ISOLATION
ENGINE: ZettBOT Core v4.1 (by Zettbos)
================================================================================

> [!IMPORTANT]
> **PROTOKOL ZETTBOT DIJALANKAN SECARA KETAT:**
> Sesuai instruksi pengguna:
> 1. *"hilangkan fallback (hardcode) biar realtime ambil data dari database"*
> 2. *"per event diisolasi dan mempunyai setting custom sendiri"*
> 3. *"Apakah lu mengerti maksud gue? jelasin dulu di revisi.md, jangan ubah apapun dulu."*
> 
> **BELUM ADA SATUPUN BERKAS KODE YANG DIUBAH.** Dokumen ini menjelaskan pemahaman penuh atas maksud Anda serta daftar lengkap titik hardcode/fallback dan kebocoran setting antar-event yang ditemukan di codebase.

---

## 1. Pemahaman Maksud Pengguna

Yang Anda inginkan adalah **arsitektur bersih yang 100% digerakkan oleh database (Google Sheets) secara realtime** tanpa data sisipan (*hardcode*) dan tanpa pencampuran setting antar acara:

1. **Tidak Ada Data Hardcode / Fallback Palsu:**
   - Aplikasi tidak boleh menyisipkan data event lama (`andre-fayola-281`, `wilson-felicia-133`, `tommy-natasha-594`), tanggal hardcode, folder Drive hardcode, akun admin hardcode, maupun teks fallback bawaan yang menutupi kondisi database sebenarnya.
   - Semua daftar event, isi event, kategori, tautan, logo, bingkai, dan akun admin diambil **murni secara realtime dari Google Sheets**. Jika di database kosong atau suatu event dihapus, maka di aplikasi juga langsung kosong/terhapus (tidak muncul lagi secara ajaib dari hardcode).

2. **Isolasi Total & Setting Custom Independen Per Event:**
   - **Event A dan Event B berdiri sendiri 100%.**
   - Setiap event mempunyai setting custom sendiri yang terisolasi di baris event-nya masing-masing pada database (`Daftar_Acara`), meliputi:
     - Identitas Acara (Nama, Tanggal, Venue, Logo Acara)
     - Sumber Foto Utama (Google Drive Folder ID)
     - Kategori Spesial Photobooth (On/Off galeri, Nama Tab, Multi-Link Vendor)
     - Kategori Momen Lainnya (`customCategories`)
     - Bingkai Foto (`frameImageUrl`)
     - Teks Custom (`subtitle`, `welcomeMessage`, `footerMessage`, `allPhotosLabel`)
     - Pengaturan Cover Halaman Depan (`coverSettings`)
   - Setting global di sheet `Pengaturan` **tidak boleh lagi menimpa atau membocori** setting tampilan event aktif. Mengubah bingkai, teks, kategori, atau photobooth di Event A tidak akan pernah memengaruhi Event B.

---

## 2. Hasil Audit Titik Hardcode, Fallback & Kebocoran Setting Saat Ini

Berikut titik-titik spesifik yang ditemukan di codebase dan akan dibersihkan:

### A. Hardcode Event, Tanggal, Folder & Akun
| Lokasi Berkas | Temuan Hardcode / Fallback | Rencana Perbaikan |
|---|---|---|
| [code.gs](file:///c:/Users/Administrator/.gemini/antigravity-ide/project/wedding-panggung/code.gs) (`#L398-L437`, `#L834-L885`) | Terdapat `defaultEvents` dan `defaultCanonicalEvents` (`andre-fayola-281`, `wilson-felicia-133`, `tommy-natasha-594`) yang dipaksa masuk ulang saat `syncDaftarAcara` / inisialisasi. | Hapus `defaultCanonicalEvents` dan pengisian paksa event lama. `syncDaftarAcara` hanya menyinkronkan data aktual dari database / payload tanpa menghidupkan kembali event yang sudah dihapus. |
| [setup.gs](file:///c:/Users/Administrator/.gemini/antigravity-ide/project/wedding-panggung/setup.gs) (`#L30-L125`, `#L328-L365`) | Berisi data 3 event hardcode yang sama saat setup. | Hapus hardcode 3 event agar setup hanya menyiapkan struktur kolom/header sheet `Daftar_Acara` secara bersih. |
| [js/admin.js](file:///c:/Users/Administrator/.gemini/antigravity-ide/project/wedding-panggung/js/admin.js) (`#L845-L876`, `#L918-L922`) | Hardcode filter `wilson-felicia-133` / `wilson-felicia` dan hardcode tanggal untuk 3 ID event lama. | Hapus seluruh `if (ev.id === "...")` hardcode. Tanggal dan daftar event murni dibaca dari data database `Daftar_Acara`. |
| [js/app.js](file:///c:/Users/Administrator/.gemini/antigravity-ide/project/wedding-panggung/js/app.js) (`#L413-L415`) | Hardcode proteksi `andre-fayola-281` & ID folder `1qCHAv1hTfsnUQ5g6iHFCVkM3x60vw4uh`. | Hapus hardcode ID event/folder tertentu; isolasi murni berdasar baris event di database. |
| [config.json](file:///c:/Users/Administrator/.gemini/antigravity-ide/project/wedding-panggung/config.json) | Menyimpan `ADMIN_ACCOUNTS` dengan password/PIN hardcode (`111111`, `121212`, `888888`) serta field konfigurasi event. | Kosongkan `ADMIN_ACCOUNTS` dari `config.json` (autentikasi admin murni dari Google Sheets via `callBackend`), dan sisakan hanya pointer koneksi database (`GAS_API_URL`, `SPREADSHEET_ID`, `SPREADSHEET_URL`). |

### B. Fallback Global yang Menimpa Setting Custom Per Event
| Lokasi Berkas | Temuan Kebocoran / Fallback | Rencana Perbaikan |
|---|---|---|
| [js/app.js](file:///c:/Users/Administrator/.gemini/antigravity-ide/project/wedding-panggung/js/app.js) (`#L220-L245`, `#L110`, `#L125`) | `loadFallbackData()` mengisi `state.activeConfig` dari `GLOBAL_CONFIG`. | Hilangkan fallback `GLOBAL_CONFIG` untuk data event; jika koneksi gagal, pertahankan state database terakhir atau tampilkan status gagal muat tanpa data palsu. |
| [js/app.js](file:///c:/Users/Administrator/.gemini/antigravity-ide/project/wedding-panggung/js/app.js) (`#L295-L310`, `#L379`, `#L429-L438`, `#L485-L504`) | `sheetMap` (sheet global `Pengaturan`) menimpa `WELCOME_MESSAGE`, `SUBTITLE`, `FOOTER_MESSAGE`, `FRAME_IMAGE_URL`, `ALL_PHOTOS_LABEL` milik event aktif. | Hentikan penimpaan dari `sheetMap` untuk seluruh field custom event. Sheet `Pengaturan` hanya dipakai untuk kredensial/sistem global (`ADMIN_USERNAME`, `ADMIN_PIN`, dsb). Setiap event murni membaca field custom dari barisnya sendiri di `Daftar_Acara` (termasuk kolom/atribut `subtitle`, `welcomeMessage`, `footerMessage`, `allPhotosLabel`, `frameImageUrl`, `logoUrl`, `coverSettings`). |
| [js/admin.js](file:///c:/Users/Administrator/.gemini/antigravity-ide/project/wedding-panggung/js/admin.js) (`#L269-L272`, `#L964-L967`, `#L1720-L1725`) & [js/categories.js](file:///c:/Users/Administrator/.gemini/antigravity-ide/project/wedding-panggung/js/categories.js) | `localStorage` masih menulis/membaca key global non-event (`WEDDING_SAVED_CUSTOM_CATEGORIES`, `WEDDING_PHOTOBOOTH_URL`, `WEDDING_SAVED_CONFIG`). | Hapus seluruh key global tersebut. Gunakan **hanya** key terisolasi per event: `WEDDING_EVENT_CFG_<eventId>`, `WEDDING_EVENT_PHOTOS_<eventId>`, dan `WEDDING_CAT_COUNT_<eventId>_<cat>`. |
| [code.gs](file:///c:/Users/Administrator/.gemini/antigravity-ide/project/wedding-panggung/code.gs) (`Daftar_Acara` schema) | Kolom sheet `Daftar_Acara` belum menyimpan seluruh setting custom per-event (`Subtitle`, `Welcome_Message`, `Footer_Message`, `Cover_Settings_JSON`) secara eksplisit per baris (sebagian masih menumpang di `Pengaturan` global `EVENTS` JSON). | Pastikan `saveAdminSettings` / `addEvent` / `Daftar_Acara` menyimpan dan membaca seluruh setting custom per event secara penuh per baris event di `Daftar_Acara` (termasuk `Subtitle`, `Welcome_Message`, `Footer_Message`, `Cover_Settings_JSON`, `Label_Semua_Foto`, `Bingkai_URL`, `Logo_Acara`, `Kategori_JSON`, `Photobooth_Vendor_URL`, `Google_Drive_Folder_ID`). |

---

## 3. Ringkasan Alur Baru Setelah Revisi

1. **Saat Halaman Dibuka (`?event=<id>`):**
   - Frontend langsung mengambil data realtime dari Google Sheets (`Daftar_Acara`).
   - Mencari baris event dengan `ID_Event === <id>`. Jika tidak ditemukan di database, tampilkan layar *Acara Tidak Ditemukan* (tanpa fallback event lain).
   - Seluruh tampilan (Nama, Tanggal, Venue, Logo, Subtitle, Welcome Message, Footer, Bingkai, Cover, Tab Galeri, Photobooth, Kategori) diisi **100% dari baris event tersebut**.
2. **Saat Admin Mengubah & Menyimpan Setting:**
   - Perubahan hanya disimpan ke **event yang sedang aktif** dan dikirim ke baris event terkait di `Daftar_Acara`.
   - Tidak ada lagi setting tampilan event yang bocor ke key global `Pengaturan` atau `localStorage` global.

================================================================================
TIDAK ADA KODE YANG DIUBAH. JIKA SUDAH SESUAI MAKSUD ANDA, SILAKAN BALAS: "OKE TERAPKAN"
================================================================================
