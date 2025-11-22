Halaman ini berisi pertanyaan paling sering muncul dari jamaah, developer, travel partner, dan tester selama penggunaan Mutawwif AI BASIC & PRO.

Tujuan halaman ini:

Membantu debug cepat

Menjawab masalah umum pengguna

Memberi solusi teknis untuk engineer

Mengurangi tiket CS

Memberi panduan untuk travel partner global

🟩 FAQ — User (Jamaah)
1. Mengapa Mutawwif AI menjawab dalam bahasa Inggris?

Karena:

Bahasa browser = EN

User belum memilih bahasa manual

LocalStorage belum tersimpan

Parameter language tidak dikirim ke API

Solusi:

Ganti bahasa dari toggle

Refresh halaman

Cek apakah mutawwif page memuat translations.js

2. Kenapa saya mendapat pesan “Limit harian Basic telah habis”?

Mode Basic dibatasi 7 pertanyaan/hari.

Solusi:

Tunggu reset 24 jam

Upgrade ke Mutawwif Pro (unlimited)

Clear deviceID jika menggunakan mode debug (developer)

3. Kenapa Voice Mode tidak berfungsi?

Karena Voice Mode hanya tersedia untuk Mutawwif PRO.

Solusi:

Upgrade Pro

Pastikan browser mendukung microphone

Izinkan mic di browser

Gunakan format audio .wav atau .webm

4. Mutawwif tidak menjawab atau loading terus

Biasanya karena:

Koneksi internet lambat

Server padat (peak hours)

Browser cache terlalu penuh

Solusi:

Refresh halaman

Tutup & buka ulang aplikasi

Pastikan koneksi kuat

5. Apakah Mutawwif AI mengikuti mazhab tertentu?

Mutawwif menjawab berdasarkan:

4 mazhab Sunni

Dalil Al-Qur’an & Hadits

Fatwa Makkah & Madinah (umum)

🟦 FAQ — Pro Subscription & Shopify
6. Saya sudah bayar Mutawwif Pro, tapi belum aktif

Penyebab:

Webhook Shopify belum masuk

Email berbeda

Pembayaran sedang pending

Spam filter gagal menerima webhook

Solusi:

Buka menu “Saya sudah berlangganan”

Masukkan email saat checkout

Server akan cek /api/mutawwif/check-pro

Jika tetap tidak aktif → hubungi CS

7. Berapa lama Mutawwif Pro aktif setelah pembayaran?

Instan: 1–10 detik
Tergantung delay Shopify webhook.

8. Apakah bisa login di banyak perangkat?

Ya.
Mutawwif Pro → multi-device login.

🟧 FAQ — Voice Mode
9. Mengapa audio saya ditolak?

Penyebab:

File > 10MB

Format tidak didukung: .m4a, .ogg, .amr

Tidak ada audio (file kosong)

Solusi:

Gunakan .webm atau .wav

10. Mengapa suara saya tidak dikenali?

Whisper error bisa terjadi jika:

Background noise

Mic jelek

Bahasa campuran

Kata terlalu cepat

Solusi:

Bicara lebih jelas

Gunakan mic HP

Gunakan WiFi stabil

🟨 FAQ — Travel Partner
11. Kenapa jamaah saya tidak muncul sebagai PRO?

Penyebab:

Email checkout tidak sama dengan email aplikasi

Pembayaran belum masuk

Webhook Shopify delay

Solusi:

Minta jamaah masukkan email yang benar

Cek Shopify → Orders → Timeline

Tunggu 1–2 menit

12. Travel agent ingin jual Mutawwif Pro? Bisa?

Ya.
Travel bisa menjadi affiliator & mendapat komisi.

🟥 Developer Troubleshooting (Server/API)
13. Error: “Unauthorized: invalid HMAC signature”

Webhook Shopify tidak valid.

Solusi:

Cek SHOPIFY_WEBHOOK_SECRET

Pastikan raw body digunakan saat verifikasi

Jangan parse JSON sebelum validasi

14. Error: “Missing JWT token”

Request ke /pro atau /voice tanpa token.

Solusi:

Pastikan header:
Authorization: Bearer <token>

15. Basic mode unlimited? Kok tidak ke-limit?

Reset logic error.

Solusi:

Pastikan server cek deviceID & IP

Pastikan BASIC_DAILY_LIMIT=7

Tambahkan CRON reset harian

16. Whisper STT Error “audio decoding failed”

Penyebab:

Format salah

File corrupt

Tidak ada extension

Solusi:

Kirim .wav atau .webm

Cek mimetype sebelum upload

17. TTS tidak keluar (no audio)

Penyebab:

TTS model down

Response timeout

MIME type tidak sesuai

Solusi:

Set header
Content-Type: audio/mpeg

Pastikan kirim replyText ke GPT-4o TTS

🟫 Backend Errors & Fixes
18. MongoDB “Cannot connect”

Cek:

IP whitelist

Password benar

Database hidup

Network allow: Anywhere

19. B2 Upload error

Cek:

Key expired

Region salah

Endpoint salah

Bucket deleted

20. API Timeout

Periksa:

OpenAI rate limit

Bandwidth server

Latency tinggi ke Singapore region

PM2 logs

🟩 Production Best Practices

Gunakan HTTPS

Rotate JWT secret tiap 90 hari

Rotate MongoDB password tiap 60 hari

Aktifkan B2 lifecycle delete (7 days)

PM2 cluster mode untuk load tinggi

Backup otomatis MongoDB

