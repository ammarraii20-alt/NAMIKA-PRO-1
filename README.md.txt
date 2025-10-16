# NAMIKA • MHCS 3T (Firestore Edition) — Prototype

Repository ini berisi prototype web-app NAMIKA yang terhubung ke **Google Firestore**.
Aplikasi ini siap di-deploy via **GitHub Pages**. Data tersimpan di Firestore (real-time).

## File penting
- `index.html` — aplikasi utama (single-file frontend).
- `firebase-config.js` — **ISI DENGAN KONFIG FIREBASE** (lihat langkah).
- `README.md` — intruksi ini.

## Langkah cepat (Firebase & Deploy)

### 1. Buat Firebase Project
1. Buka https://console.firebase.google.com → "Add project" → ikuti langkah pembuatan project.
2. Setelah project dibuat, buka **Firestore Database** → Create database → pilih **Production** atau **Start in test mode** (untuk development pilih "Start in test mode", ingat ubah rules sebelum produksi).

### 2. Tambah web app (Get config)
1. Di Firebase Console → Project Overview → klik ikon web `</>` **Add app**.
2. Isi nama (mis. `namika-web`) → register app.
3. Firebase akan menampilkan konfigurasi Web SDK (object dengan apiKey, projectId, dll).
4. Copy konfigurasi tersebut.

### 3. Tambahkan `firebase-config.js`
Buat file `firebase-config.js` di root repo dan paste:
```js
window.__FIREBASE_CONFIG = {
  apiKey: "API_KEY",
  authDomain: "PROJECT_ID.firebaseapp.com",
  projectId: "PROJECT_ID",
  storageBucket: "PROJECT_ID.appspot.com",
  messagingSenderId: "SENDER_ID",
  appId: "APP_ID"
};
