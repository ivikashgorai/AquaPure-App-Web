# AquaPure Smart Water Systems

Unified repository containing both the Android / KMP client application and the Admin Panel web dashboard.

## Structure

- **`app/`** — Kotlin Multiplatform / Jetpack Compose Android app (`androidApp/`, `shared/`) with Firebase Auth, Firestore real-time sync, Razorpay checkout, MapTiler/OSM maps, EmailJS/TextBee alerts, FCM/live push notifications, interactive image zoom lightbox, and referral wallet.
- **`admin-panel/`** — React + Vite + Tailwind + Firebase v11 Enterprise Admin Dashboard + Vercel `/api/*` serverless functions (`send-push`, Razorpay order/verification).
