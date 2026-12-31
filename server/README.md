# Setup Push Notifikasi (chat & panggilan)

## 1. google-services.json
Firebase Console → project `hearde-87636` → Project settings → tambah Android app dengan package `com.sync.xxx`. Download `google-services.json`, lalu:
- Lokal: taruh di `android/app/google-services.json`
- CI: simpan isinya sebagai secret GitHub `GOOGLE_SERVICES_JSON`

## 2. Deploy Cloud Functions
    cd server/functions
    npm install
    firebase deploy --only functions

Function yang dibuat:
- `onChatPush` : kirim notif saat ada `pushQueue/{id}` baru
- `onCallPush` : kirim notif panggilan saat ada `callInbox/{uid}/{callId}` baru

Kalau project Functions sudah ada, salin dua fungsi itu ke `index.js` yang ada.

## 3. Rules Realtime Database
Tambahkan/pastikan aturan ini (gabung dengan rules yang sudah ada):

    "pushQueue": {
      "$id": {
        ".write": "auth != null",
        ".read": false
      }
    }

Dan pastikan user boleh menulis token miliknya sendiri:

    "users": {
      "$uid": {
        ".write": "auth != null && auth.uid === $uid"
      }
    }

## 4. Catatan
- Notif panggilan pakai full-screen intent. Di Android 14+ user perlu mengizinkan sekali (app akan membuka pengaturannya).
- Isi pesan (preview) ikut dikirim lewat FCM. Kalau mau privat, kosongkan `body` di `queuePush`.
- `pushQueue` dihapus otomatis setelah dikirim.

## 5. Aturan untuk panggilan (wajib agar pop-up panggilan muncul)
Pastikan aturan Realtime Database mengizinkan user membaca inbox panggilannya sendiri dan status panggilan:

    "callInbox": {
      "$uid": {
        ".read": "auth != null && auth.uid === $uid",
        "$callId": { ".write": "auth != null" }
      }
    },
    "calls": {
      "$callId": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    }

Gabungkan dengan aturan yang sudah ada. Kalau ada error "Gagal memantau panggilan masuk", biasanya aturan `callInbox` belum sesuai.

## 6. Aturan untuk notif umum (notifInbox)
App Android membaca dan menghapus salinan notif di `notifInbox/{uid}` supaya notif tetap muncul saat app di background. Tambahkan:

    "notifInbox": {
      "$uid": {
        ".read": "auth != null && auth.uid === $uid",
        "$id": { ".write": "auth != null" }
      }
    }

Gabungkan dengan aturan yang sudah ada. Pastikan `users/{uid}/settings` dan `groups/{gid}/name` bisa dibaca user yang login.

## 7. Lokasi user (hanya admin yang bisa membaca)
App menyimpan posisi terakhir tiap user di `userLoc/{uid}` (hanya saat izin lokasi di HP sudah ON). Admin melihatnya lewat Kelola User → klik user → Cek Lokasi. Gabungkan aturan ini dengan rules yang sudah ada:

    "userLoc": {
      "$uid": {
        ".write": "auth != null && auth.uid === $uid",
        ".read": "root.child('users').child(auth.uid).child('role').val() === 'admin' || auth.uid === $uid"
      }
    }

Jangan biarkan `userLoc` terbaca publik, dan beri tahu user lewat kebijakan privasi bahwa lokasi dikirim saat izin lokasi aktif.

### Catatan lokasi latar belakang
- Lokasi real-time dikirim dari service native (`ChatPoller`). Mulai otomatis saat app dibuka dan diperbarui tiap ±5 detik atau tiap bergerak 2 meter. Tetap jalan walau app ditutup, selama izin lokasi dan "Lokasi latar belakang" (Izinkan sepanjang waktu) sudah ON.
- Admin melihat lokasi secara live (listener Firebase) selama sheet Cek Lokasi terbuka.
- Di Android 11 ke atas, user harus memilih "Izinkan sepanjang waktu" di Pengaturan app. Dialog biasa tidak menampilkan pilihan ini.
- Build APK baru lewat GitHub Actions (`.github/workflows/build.yml`) agar perubahan native ikut terpasang.
