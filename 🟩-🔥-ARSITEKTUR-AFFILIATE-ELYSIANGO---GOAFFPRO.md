Affiliate ElysianGo itu berada di tiga alur:

1) Affiliate Umrah-Haji (melalui GoAffPro)

affiliate.elysiango.com

Tracking link (per affiliator)

Komisi: Rp500rb – Rp700rb per jamaah

Powered by GoAffPro dashboard

2) Mutawwif Pro Affiliate (Digital Product)

Mutawwif Pro bisa dijual via Shopify

Affiliate bisa mendapat komisi (opsional)

3) Travel Partner Affiliate (Travel Agent mendapat komisi rujukan dari jamaah)

Beda skema → tidak passing ke jamaah

Tercatat ke PKS Travel

🔥 GoAffPro sangat cocok untuk AFFILIATE #1

🟦 CARA KERJA GOAFFPRO → ELYSIANGO SUPERAPP
1️⃣ Affiliate share link:
https://affiliate.elysiango.com/?ref=AFFCODE

2️⃣ User klik → masuk ke:

Landing Page Umrah

List Travel Resmi

Mutawwif Basic/Pro

Promo Travel Partner

3️⃣ GoAffPro men-tracking:

referral code

IP

cookie

order recheck (by webhook)

Shopify order ID → affiliator ID

4️⃣ User beli paket Umrah di:

Travel Partner official

Marketplace Travel ElysianGo (next phase)

Shopify (untuk Pro & digital)

5️⃣ Komisi otomatis masuk dashboard affiliate:

Real-time

Bisa withdraw

Bisa lihat summary

🔥 Tidak perlu modifikasi server.js
(Tracking dilakukan oleh GoAffPro & Shopify)

🟧 INTEGRASI AMAN DENGAN SUPERAPP
Apa yang perlu Superapp lakukan?

✔ Tampilkan referral code pada UI (opsional)
✔ Jika user beli Mutawwif Pro → Shopify akan tangani affiliate credit
✔ Jika user beli paket Umrah via Travel Partner → travel agent yang transfer komisi ke ElysianGo (bukan GoAffPro)

Apa yang TIDAK PERLU Superapp lakukan?

❌ Tidak perlu mem-parsing affiliate code manual
❌ Tidak perlu menghitung komisi sendiri
❌ Tidak perlu tracking cookie

Yang penting hanyalah:

🔎 Pastikan GoAffPro terpasang di Shopify Store
🔎 Pastikan domain affiliate diarahkan ke GoAffPro page
🔎 Pastikan Mode Referral = Automatic Tracking

🟫 Tambahan untuk Mutawwif API

Mutawwif API TIDAK BUTUH perubahan untuk integrasi affiliate.

Semua affiliate & komisi ditangani di:

Shopify

GoAffPro

Dashboard Affiliate admin

Superapp ElysianGo cukup melakukan:

✔ Redirect dengan referral intact
✔ UI tambahan untuk “Affiliator Login”
✔ Menampilkan referensi “Your referrals → Travel Partners”

🟨 BESTIE, SEKARANG AKU BUATKAN VERSI WIKI PAGE 9

Copy–paste ini ke GitHub Wiki:

📎 Affiliate Integration (GoAffPro) — ElysianGo Superapp
🛒 Overview

ElysianGo menggunakan GoAffPro sebagai platform resmi untuk mengelola:

Affiliate Umrah-Haji

Referral link tracking

Komisi per jamaah

Dashboard affiliator

Withdrawal & reporting

Integrasi ini digunakan oleh:

Muslimpreneur Affiliate

Travel Influencer

Global ElysianMarketers

🔗 Architecture — Affiliate x Superapp x Shopify
graph TD;

    A[Affiliator] -->|Share Link| B[affiliate.elysiango.com];
    B --> C[Landing Page];
    C --> D[Shopify Store\n(Mutawwif Pro / Digital)];
    C --> E[Travel Partner Pages];

    D --> F[GoAffPro Tracking];
    E --> G[Travel Partner CRM\n(Manual komisi)];

    F --> H[Affiliate Dashboard GoAffPro];
    G --> I[ElysianGo Admin / Finance];

    H --> J[Affiliator Payout];
    I --> J;

🟦 How Tracking Works
1️⃣ Affiliator share link:
https://affiliate.elysiango.com/?ref=AFFCODE

2️⃣ User click → set cookie

GoAffPro menyimpan:

affiliate code

IP

first touch attribution

last-click priority

3️⃣ User membeli:
A. Mutawwif Pro / Digital Product → Shopify

→ GoAffPro otomatis menghubungkan order ke affiliator.

B. Paket Umrah Travel Partner

→ Komisi dihitung berdasarkan PKS
→ Dibayarkan ke affiliator oleh ElysianGo Travel Partner admin

🟥 Important! Travel Partner Commission = NOT via GoAffPro

Karena:

Komisi dibayarkan travel agent → ElysianGo → affiliator

Tidak masuk Shopify

Tidak bisa di-track oleh GoAffPro

Solusi:

Google Sheet dashboard

Server API (optional future)

Manual/automated CRM integration

🟩 Affiliate Features (GoAffPro)

Dashboard lengkap

Link generator

Komisi otomatis

Withdraw request

Coupon tracking

Multi-tier affiliate (optional)

Real-time analytics

🟦 Superapp Responsibilities
Superapp hanya melakukan:

✔ Menampilkan referral code (opsional)
✔ Redirect link tanpa memutus param ?ref=
✔ Menjelaskan cara kerja affiliate
✔ Memberikan CTA ke dashboard affiliate

Superapp TIDAK melakukan:

❌ Tidak memproses komisi
❌ Tidak menyimpan affiliate data (GoAffPro sudah handle)
❌ Tidak memverifikasi pembayaran affiliate

🛡 Security in Affiliate Flow

Cookie disimpan oleh GoAffPro → aman

Tracking berbasis HMAC Shopify untuk digital

Tidak ada data sensitif dikirim ke Mutawwif API

Mutawwif API tidak perlu memproses affiliate

⭐ Future Expansion (Optional)

API /api/affiliates/check

Tracking events in Mutawwif (XP system)

Affiliate leaderboard

Multi-country affiliate

Rewards gamification
