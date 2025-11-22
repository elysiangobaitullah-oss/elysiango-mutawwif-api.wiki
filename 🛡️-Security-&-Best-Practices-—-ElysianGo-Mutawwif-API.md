ElysianGo Mutawwif API dirancang sebagai FaithTech Superapp Engine yang aman, stabil, dan dapat diandalkan untuk jutaan jamaah global.
Halaman ini menjelaskan seluruh arsitektur keamanan, validasi, dan praktik terbaik untuk deployment & operasi.

🔐 1. JWT Authentication (Pro Mode)
Pro Mode menggunakan JWT dengan:

HS256 signature

Expiry default: 30 days

Payload aman: hanya

email

role: "pro"

expires_at

issued_at

Contoh payload:
{
  "email": "user@example.com",
  "role": "pro",
  "expires_at": "2025-06-01T00:00:00Z",
  "iat": 1712000000
}

Best Practices:

Gunakan JWT_SECRET minimal 32 karakter.

Regenerate secret setiap 90 hari.

Simpan secret hanya dalam .env.

Validasi token pada setiap request /pro & /voice.

🛡️ 2. Shopify Webhook Security (HMAC Validation)

Setiap webhook dari Shopify diverifikasi via:

X-Shopify-Hmac-Sha256


Server menggunakan HMAC SHA256 untuk memastikan payload tidak dimanipulasi.

Best Practices:

ALWAYS verify webhook signature

Reject request without correct HMAC

Ensure webhook route POST-only

Implement idempotency (hindari double activation)

🚫 3. Basic Mode Rate Limiting

Basic Mode dibatasi:

7 requests / device / day

Token limit: 400 tokens

Tracking via:

deviceID

IP address

MongoDB log (opsional)

Prevents:

Abuse

Overload

Misuse by bots

🎙 4. Voice Mode Security (File Upload)

Voice endpoint /api/mutawwif/voice hanya untuk Pengguna Pro.

Proteksi:

Hanya menerima file: .wav, .webm, .mp3

Maks ukuran default: 10MB

File disimpan sementara → lalu dihapus

Diupload ke Backblaze B2 via signed request

Best Practices:

Bersihkan semua file dengan CRON job

Tolak file dengan MIME type mencurigakan

Gunakan virus scanner (opsional)

🗃 5. MongoDB Security (Atlas)
Wajib:

IP Whitelist

mongodb+srv:// TLS 1.2+

Disable public access

Strong password + rotate setiap 60 hari

User dengan readWrite saja, bukan admin

Atur backup otomatis

🔐 6. Backblaze B2 Security

B2 digunakan untuk:

File audio

Temporary voice recordings

Best Practices:

Never expose private keys

Gunakan B2_APPLICATION_KEY khusus bucket

Aktifkan file lifecycle (hapus otomatis 24 jam)

Gunakan signed URL untuk access

🔒 7. HTTPS Enforcement

Untuk production:

Gunakan Nginx reverse proxy

Install SSL via Let’s Encrypt

Redirect HTTP → HTTPS

Nginx example:

server {
  listen 80;
  server_name api.elysiango.com;
  return 301 https://$host$request_uri;
}

🛡 8. Input Sanitization & Validation

Semua input harus melewati sanitasi:

Escape HTML

Trim whitespace

Batasi panjang input

Validasi bahasa (id, en, ar, …)

Tolak karakter berbahaya untuk file uploads

🧠 9. OpenAI API Safety Rules

Untuk menghindari misuse:

Batasi max tokens sesuai mode

Gunakan safety instruction:

Answer based on Sunni fiqh, avoid political opinions,
avoid medical advice, avoid dangerous instructions.


Terapkan guardrails untuk:

Fitnah

Kekerasan

Politic-sensitive

Medical harms

🧩 10. Logging & Monitoring

Gunakan:

pm2 logs

pm2 monit

Backup log harian

Error logs terpisah

Simpan crash log untuk debugging

Disarankan integrasi (opsional):

Logtail / BetterStack

Datadog

Grafana + Prometheus

UptimeRobot for API uptime

🔥 11. Deployment Best Practices

Gunakan PM2 cluster mode (pm2 start pm2.config.js)

Backup MongoDB harian

Jangan pernah upload .env ke GitHub

Gunakan .gitignore:

.env
node_modules/
output.log


Gunakan minimal satu backup VPS (failover mode)

🛑 12. Threat Protection List

API sudah dilindungi dari:

✔ Brute force
✔ Token forgery
✔ Webhook spoofing
✔ Rate limit bypass
✔ Unsanitized input
✔ Malicious audio uploads
✔ MITM (via HTTPS)
✔ Token replay attack
✔ Unauthorized Pro access
🔍 13. Checklist for Production Launch

Before going live:

✔ HTTPS aktif
✔ JWT_SECRET > 32 chars
✔ MongoDB IP whitelist
✔ Shopify webhook verified
✔ .env sudah benar
✔ PM2 running stable
✔ Logs berjalan tanpa error
✔ Voice Mode tested (upload + TTS)
✔ Basic limit berfungsi
✔ API DOS-safe