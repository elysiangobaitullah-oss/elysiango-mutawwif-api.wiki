ElysianGo Mutawwif API — Pro Activation via Shopify

Halaman ini menjelaskan bagaimana Mutawwif Pro bekerja menggunakan Shopify Subscription Engine, bagaimana webhook divalidasi, bagaimana server mengaktifkan Pro, dan bagaimana token JWT diberikan kepada user.

🟩 1. Overview

ElysianGo menggunakan Shopify sebagai sistem pembayaran global untuk Mutawwif Pro.
Ketika user membeli paket Mutawwif Pro di Shopify:

Shopify mengirim webhook ke server

Server memverifikasi HMAC

Server mengaktifkan user sebagai Pro

Pro status disimpan di MongoDB

User bisa login Pro di aplikasi (multi-device)

Semua terjadi otomatis tanpa input manual.

🛒 2. Supported Shopify Events

ElysianGo Mutawwif API mendukung:

✔ orders/paid

Event ketika pembayaran berhasil → Mengaktifkan Pro

✔ orders/updated

Event perubahan pesanan → Sync durasi Pro

❌ Tidak ada event cancellation (opsional)

(Nanti bisa ditambahkan untuk downgrade otomatis)

🔗 3. Webhook Endpoint
Endpoint
POST /api/shopify/webhook/pro

Headers dari Shopify
X-Shopify-Topic: orders/paid
X-Shopify-Hmac-Sha256: <signature>
X-Shopify-Shop-Domain: <domain>

Body (contoh)
{
  "customer": {
    "email": "user@example.com",
    "first_name": "Ali",
    "last_name": "Hassan"
  },
  "line_items": [
    {
      "title": "Mutawwif Pro Subscription (30 days)"
    }
  ]
}

🔐 4. HMAC Security

Sebelum server menerima webhook, harus diverifikasi:

Rumus:
signature = HMAC_SHA256(body, SHOPIFY_WEBHOOK_SECRET)

Best Practice:

Jika signature salah → reject 401 Unauthorized

Sangat penting untuk mencegah spoofing

🧠 5. Server Logic — Pro Activation Flow

Setelah signature valid, server menjalankan:

Step 1 — Extract customer email
const email = body.customer.email;

Step 2 — Hitung masa aktif Pro

Durasi default:

PRO_DEFAULT_DAYS = 30


Atau berdasarkan produk (jika ada paket berbeda).

Step 3 — Masukkan ke MongoDB
await ProUser.updateOne(
  { email },
  {
    email,
    active: true,
    plan: "mutawwif_pro",
    subscribed_at: new Date(),
    expires_at: new Date(Date.now() + 30*24*60*60*1000)
  },
  { upsert: true }
);

Step 4 — Log event (opsional)

Save ke logs

Send Telegram/Slack admin alert

Step 5 — Reply success ke Shopify
⚙️ 6. Client Logic — How App Enables Pro

User menekan tombol:

“Saya sudah berlangganan / I already subscribed”

App akan:

Menanyakan email user

Request ke server:

POST /api/mutawwif/check-pro

Example request
{ "email": "user@example.com" }

Response
{
  "pro": true,
  "expires_at": "2025-05-01T00:00:00Z"
}


Jika pro == true → UI otomatis berubah ke MODE PRO:

Voice Mode aktif

Long answers active

Unlimited chat

Badge PRO muncul

🔑 7. JWT Token Issuance

Begitu user Pro:

App meminta:

POST /api/auth/get-pro-token


Server akan membuat JWT dengan:

{
  "email": "user@example.com",
  "role": "pro",
  "expires_at": "2025-05-01T00:00:00Z"
}


Token ini digunakan untuk:

/api/mutawwif/pro

/api/mutawwif/voice

JWT ini bisa digunakan di banyak device.

📉 8. Pro Expiration Logic

Setiap request ke endpoint Pro → server mengecek:

expires_at < Date.now()


Jika expired:

akses diblokir

UI kembali ke Basic Mode

user diminta renew subscription

🔁 9. Renewal Logic

Jika user renew:

Shopify kirim webhook baru

Durasi diperpanjang 30 hari lagi

Database update

JWT baru dikeluarkan

⚠️ 10. Troubleshooting Guide
❌ Shopify webhook tidak masuk

Periksa firewall VPS

Pastikan URL webhook HTTPS

Cek di Shopify → Settings → Notifications → Webhook logs

❌ HMAC error

Pastikan ENV SHOPIFY_WEBHOOK_SECRET benar

Jangan decode payload sebelum verifikasi

Gunakan raw body bukan JSON stringified ulang

❌ User sudah bayar tapi tidak Pro

Cek email spelling mismatch

Cek MongoDB collections

Cek webhook logs

❌ Voice Mode error

Biasanya karena JWT expired

Atau user belum masuk kategori Pro

📦 11. Future Extensions (Roadmap)

Auto-downgrade jika order refunded

Pro plan duration variants (7/14/30/90 days)

Webhook retry improvement

Full Shopify GraphQL integration

In-app purchase for iOS & Google Play

