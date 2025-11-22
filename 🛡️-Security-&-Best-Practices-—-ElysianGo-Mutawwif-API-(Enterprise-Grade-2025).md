ElysianGo Mutawwif API dirancang sebagai FaithTech Superapp Engine yang aman, stabil, scalable, dan dapat diandalkan untuk jutaan jamaah global.
Halaman ini menjelaskan seluruh arsitektur keamanan, validasi, dan praktik terbaik untuk deployment & operasi.

🔐 1. JWT Authentication (Pro Mode)

Mutawwif Pro Mode menggunakan JWT dengan:

HS256 signature

Expiry default: 30 hari

Payload minimal (menghindari PII)

Payload aman berisi:

email

role: "pro"

expires_at

iat

Contoh payload:

{
  "email": "user@example.com",
  "role": "pro",
  "expires_at": "2025-06-01T00:00:00Z",
  "iat": 1712000000
}

Best Practices

Gunakan JWT_SECRET ≥ 32 karakter

Regenerate JWT secret setiap 90 hari

Simpan secret hanya dalam .env

Validasi token pada setiap request /pro dan /voice

Jangan simpan password atau token lain dalam payload

🧾 2. Shopify Webhook Security (HMAC Validation)

Semua webhook dari Shopify diverifikasi melalui:

Header: X-Shopify-Hmac-Sha256

Server menghitung HMAC SHA256 dan verifikasi integritas payload

Best Practices

SELALU validasi signature sebelum memproses request

Tolak request tanpa HMAC benar

Pastikan webhook-route hanya menerima POST

Pastikan webhook idempotent (hindari double-activation)

⏳ 3. Basic Mode Rate Limiting

Mutawwif Basic dibatasi:

7 pertanyaan/hari per device/IP

Penyimpanan: hashed IP + hashed deviceID

Soft limit di client-side

Enforcement limit di server-side

🔥 Tujuan:
Menghindari abuse, mendorong upgrade ke Pro Mode, menjaga biaya operasional OpenAI.

☁️ 4. Backblaze B2 Storage Security

B2 digunakan untuk:

Upload audio (voice mode)

File temp

Keamanan

Semua request memakai signed URLs

Tidak ada file yang bersifat public

File auto-expire setelah 24 jam

Tidak menyimpan data sensitif pengguna

🔒 5. Sensitive Data Protection
Jangan pernah commit:

.env

API keys

JWT secrets

MongoDB connection strings

B2 keys

Firebase/Google configs

Pastikan:

.gitignore mencakup seluruh file dengan konfigurasi sensitif

Gunakan secrets manager jika deploy ke cloud

🌐 6. HTTPS Enforcement

Semua koneksi harus:

Menggunakan HTTPS/TLS 1.2+

Memblokir HTTP (redirect 301)

HSTS enabled

SSL disediakan oleh Cloudflare + domain root redirect

🛡️ 7. Zero-Trust Access Model (Enterprise Grade)

Arsitektur ElysianGo mengikuti prinsip Zero-Trust:

Tidak ada akses internal tanpa auth/JWT

Tidak mengandalkan IP whitelist untuk validasi user

Auth, rate limit, dan origin validation wajib untuk setiap request

Semua request dianggap "untrusted" sampai diverifikasi

📜 8. Audit Logging

ElysianGo mencatat semua aktivitas kritikal:

/api/mutawwif/pro

/api/mutawwif/voice

/api/upload

Shopify webhook events

Login/activation events

Best Practices:

Log TIDAK boleh menyimpan data sensitif (no full emails)

Rotasi log: 30 hari

Hanya dapat diakses teknikal admin

🔥 9. Incident Response Plan (IRP)

Untuk menjaga SLA 99.5% uptime:

Response:

Alert otomatis via PM2 + Telegram

Down-time detection: real-time

Recovery dalam 15 menit

Recovery Steps:

PM2 restart

Clear cache

Regenerate tokens bila perlu

Restore dari Backblaze snapshot bila terjadi korupsi

🔐 10. Encryption Standards (Enterprise Level)
Data in transit:

TLS 1.2 / TLS 1.3

Data at rest:

MongoDB Atlas AES-256 encryption

Backblaze B2 encrypted by default

Password hashing:

Jika digunakan di masa depan: bcrypt ≥ 12 rounds

💻 11. PWA & Mobile Security

Untuk Superapp ElysianGo:

Service Worker hanya boleh cache static files

Jangan cache response API dynamic

Strict Content Security Policy (CSP):

script-src 'self'

no unsafe-inline

Disable eval() di semua script

Storage localStorage hanya menyimpan:

plan (basic/pro)

language

Tidak menyimpan JWT di localStorage (Pro Mode via server)

🧹 12. Input Sanitization

Semua input (Basic/Pro/Voice) harus:

Dibersihkan dari HTML tags

Disaring dari XSS

Dibersihkan dari karakter berbahaya

Validasi panjang input (maks 300 karakter user input)

🛡️ 13. MongoDB Security (Atlas Best Practices)

Gunakan IP Whitelist

Disable public access

User access minimal privilege

Limit read/write rules

Rotate DB user password tiap 90 hari

📊 14. API Abuse Protection

Rate limit tambahan via middleware

Ban otomatis jika request > threshold

Throttle per minute & per hour

Token flood protection

DeviceID hashing menggunakan SHA256

✔️ Kesimpulan

Dengan kombinasi:

Zero Trust

JWT + HMAC

Audit logs

TLS 1.3

PWA security

MongoDB encryption

Rate limiting

Incident Response Plan

🔥 ElysianGo Mutawwif API resmi menjadi salah satu sistem FaithTech paling aman di dunia.
🔥 Dokumentasi ini sudah setara perusahaan global (AirAsia, Careem, Grab).