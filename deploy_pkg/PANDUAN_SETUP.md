# SMID Dashboard v2 — Panduan Setup Lengkap

## ⚡ Quick Start (Tanpa Konfigurasi)
Buka `SMID_Dashboard_v2.html` di browser → langsung bisa dipakai dengan akun demo.

**Akun demo:**
| Role | Email | Password |
|------|-------|----------|
| Admin | admin@kbmapp.id | Admin1234! |
| Marketing | marketing@kbmapp.id | Marketing1! |
| Viewer | viewer@kbmapp.id | Viewer123! |

---

## 🚀 Deploy ke Vercel

### Cara 1 — Upload langsung (paling cepat)
1. Rename `SMID_Dashboard_v2.html` → `index.html`
2. Buka https://vercel.com/new
3. Klik **"Deploy without Git"** → drag & drop file `index.html`
4. Selesai! Dapat URL seperti `smid-dashboard-xyz.vercel.app`

### Cara 2 — Via GitHub (recommended, auto-deploy)
1. Buat repo baru di GitHub
2. Upload `index.html` dan `vercel.json` ke repo
3. Buka https://vercel.com → Add New Project → Import repo
4. Klik Deploy — tidak perlu setting apapun
5. Setiap push ke GitHub = otomatis re-deploy

---

## 🔥 Setup Firebase (Login Permanen)

### 1. Buat Project Firebase
- Buka https://console.firebase.google.com
- Klik "Add project" → beri nama (misal: smid-kbmapp)
- Disable Google Analytics (opsional) → Create project

### 2. Aktifkan Authentication
- Klik Authentication → Get Started
- Sign-in method → Email/Password → Enable → Save
- (Opsional) Google → Enable → masukkan email support → Save

### 3. Buat Firestore Database
- Klik Firestore Database → Create database
- Pilih "Start in production mode" → Next
- Pilih lokasi server: `asia-southeast1` (Singapore) → Enable

### 4. Set Firestore Security Rules
Di Firestore → Rules → Replace semua dengan:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
Klik Publish.

### 5. Dapatkan Firebase Config
- Project Settings (⚙️) → Your apps → Web (</>)
- Register app → beri nama → Register App
- Copy `firebaseConfig` object

### 6. Paste ke HTML
Buka `index.html`, cari bagian `APP_CONFIG.firebase` (baris ~30), ganti:
```javascript
firebase: {
  apiKey: "PASTE_API_KEY_DISINI",
  authDomain: "project-id.firebaseapp.com",
  projectId: "project-id",
  storageBucket: "project-id.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
},
```

---

## 🤖 Setup Claude AI

1. Buka https://console.anthropic.com/api-keys
2. Klik "Create Key" → beri nama → copy key
3. Di dashboard: **Settings → Konfigurasi API → Claude AI API Key** → paste → Simpan
4. Atau langsung edit di `index.html`: `claudeApiKey: "sk-ant-api03-..."`

**Catatan biaya:** Claude Sonnet ~$3/1M token. Untuk penggunaan normal dashboard, biaya sangat minimal (<$1/bulan).

---

## 📸 Setup Instagram API

1. Buka https://developers.facebook.com/apps/
2. Create App → Consumer → Next
3. Add Product → Instagram Basic Display → Set Up
4. Basic Display → Create New App
5. Di "User Token Generator" → Add Instagram Testers → masukkan akun IG kamu
6. Accept invitation di akun IG → kembali ke developer console
7. Generate Token → copy token dan User ID
8. Di dashboard: **Settings → Instagram Access Token** → paste → Simpan

---

## 📘 Setup Facebook API

1. Buka https://developers.facebook.com/apps/
2. App yang sama → Add Product → Facebook Login → Set Up
3. Tools → Graph API Explorer
4. Pilih app kamu → Get Page Access Token
5. Permission yang dibutuhkan: `pages_read_engagement`, `pages_show_list`, `read_insights`
6. Generate token → copy
7. Di dashboard: **Settings → Facebook Page Access Token** → paste → Simpan

---

## ▶️ Setup YouTube API

1. Buka https://console.cloud.google.com
2. Buat project baru atau pilih project existing
3. APIs & Services → Enable APIs → cari "YouTube Data API v3" → Enable
4. Credentials → Create Credentials → API Key → copy key
5. (Opsional) Restrict key ke YouTube Data API v3 saja
6. Di dashboard: **Settings → YouTube Data API Key** → paste → Simpan

---

## 🔒 Keamanan Production

### Untuk Firebase
Di Firebase Console → Authentication → Settings → Authorized domains → tambahkan domain Vercel kamu (misal: `smid-dashboard.vercel.app`)

### Untuk API Keys
**JANGAN** simpan API key langsung di kode yang di-commit ke GitHub publik.
Gunakan Vercel Environment Variables:
1. Vercel Dashboard → Project → Settings → Environment Variables
2. Tambahkan: `CLAUDE_KEY`, `IG_TOKEN`, dll.
3. Di `index.html` gunakan: `claudeApiKey: "%%CLAUDE_KEY%%"` (jika menggunakan Vercel Edge Config)

Untuk single-file HTML yang sederhana, menyimpan di `localStorage` (via Settings dashboard) sudah cukup aman karena hanya tersimpan di browser pengguna.

---

## 📊 Struktur Data (Roadmap ke Real API)

Saat ini data ditampilkan dari `MOCK` object di dalam file.
Untuk menghubungkan ke data real dari setiap platform, ganti nilai di fungsi render dengan data dari `fetchAllPlatformData()`.

Urutan prioritas integrasi yang disarankan:
1. **Instagram** (paling lengkap datanya)
2. **YouTube** (API paling mudah)
3. **Facebook** (perlu review Facebook App)
4. **TikTok** (proses approval lebih lama)

---

Pertanyaan? Buka Issue di GitHub atau hubungi tim KBM App.
