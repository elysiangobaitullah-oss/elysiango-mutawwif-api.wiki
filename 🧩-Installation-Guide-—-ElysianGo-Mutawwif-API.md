Selamat datang di panduan instalasi resmi ElysianGo Mutawwif API — FaithTech AI Engine yang menjalankan Mutawwif 25 Bahasa, Voice Mode, Shopify Activation, dan B2 Storage.

Panduan ini membantu developer men-setup server dalam 3–5 menit.

🚀 1. System Requirements
Minimum Requirements

Node.js v18+

NPM v9+

MongoDB Atlas Account

OpenAI API Key

Backblaze B2 Bucket

(Opsional) Shopify Webhook Secret

Linux VPS / Cloud server (DigitalOcean, Vultr, AWS, GCP, Hetzner)

Optional but Recommended

PM2

Nginx Reverse Proxy

SSL (Let’s Encrypt)

📥 2. Clone Repository
git clone https://github.com/elysiangobaitullah-oss/elysiango-mutawwif-api.git
cd elysiango-mutawwif-api

📦 3. Install Dependencies
npm install


Dependencies utama:

express

openai

mongoose

jsonwebtoken

multer

axios

pm2

dotenv

🔧 4. Setup File .env

Buat file baru:

PORT=3020
OPENAI_API_KEY=your_openai_key
MONGODB_URI=your_mongo_uri

# JWT
JWT_SECRET=elysiango_super_secret
PRO_DEFAULT_DAYS=30

# Limits
BASIC_DAILY_LIMIT=7
BASIC_MAX_TOKENS=400
PRO_MAX_TOKENS=2000

# Backblaze B2
B2_KEY_ID=your_key_id
B2_APPLICATION_KEY=your_application_key
B2_BUCKET_NAME=elysiango-storage
B2_BUCKET_REGION=us-west-004
B2_ENDPOINT=https://s3.us-west-004.backblazeb2.com

# Shopify
SHOPIFY_WEBHOOK_SECRET=your_shopify_secret

🎛️ 5. Run in Development Mode
npm run dev


Jika muncul pesan:

Server running at http://localhost:3020


berarti API berhasil jalan.

🛰️ 6. Run in Production (PM2)
Start
pm2 start pm2.config.js

Save PM2
pm2 save

Auto-start saat server reboot
pm2 startup

🔐 7. Setup Reverse Proxy (Opsional tapi Sangat Disarankan)
Nginx config:
server {
    server_name api.elysiango.com;

    location / {
        proxy_pass http://localhost:3020;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}


Reload:

sudo systemctl restart nginx

🔎 8. Verify Installation

Test endpoint:

curl -X GET https://api.elysiango.com/


Jika benar, output:

{
  "status": "ok",
  "service": "ElysianGo Mutawwif API",
  "languages": ["id", "en", "ar", ...]
}

🧪 9. Optional: Test Mutawwif Endpoint
Basic Mode
curl -X POST https://api.elysiango.com/api/mutawwif/basic \
  -H "Content-Type: application/json" \
  -d '{"message":"Apa doa masuk masjidil haram?","language":"id"}'

Pro Mode

Butuh JWT.

🏁 10. Done!

Server siap digunakan oleh:

ElysianGo Superapp

Mutawwif AI Engine

Voice Mode

Travel Partner Dashboard

Shopify Pro Activation

Global pilgrims