# Portal Rasmi Bidang Teknik dan Vokasional

Laman statik (HTML tunggal) dengan Firebase Firestore dan Firebase Auth (projek `locked-in-spm-2027-110101`).

- `public/index.html`: laman utama.
- `firestore.rules`: peraturan Firestore. Tampal dalam Firebase Console > Firestore > Rules, atau deploy dengan Firebase CLI.
- `vercel.yaml`: konfigurasi Vercel (Static Site, terbit dari folder `public`).

Selepas deploy di Vercel, tambah domain Vercel (cth. `portal-teknik-vokasional.onvercel.com`) dalam
Firebase Console > Authentication > Settings > Authorized domains, supaya log masuk Google berfungsi.
