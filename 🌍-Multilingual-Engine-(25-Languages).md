ElysianGo Mutawwif API — Global FaithTech Language Framework

Mutawwif AI mendukung 25 bahasa dunia, menjadikannya mesin bimbingan ibadah paling luas dan paling mudah diakses oleh umat Muslim global.

Sistem Multibahasa ElysianGo terdiri dari:

Auto-detect browser language

UI translation engine (translations.js)

Language switcher (dropdown)

LocalStorage persistence

API language routing

AI prompt enforcement (server-side)

🟩 1. Supported Languages (25)

ElysianGo mendukung 25 bahasa:

id – Indonesian

en – English

my – Malay

sg – Singapore English

ar – Arabic

tr – Turkish

fr – French

es – Spanish

pt – Portuguese

br – Portuguese (Brazil)

de – German

ru – Russian

hi – Hindi

bn – Bengali

ur – Urdu

cn – Chinese (Simplified)

tw – Chinese (Traditional)

jp – Japanese

kr – Korean

th – Thai

vn – Vietnamese

ph – Filipino

sw – Swahili

it – Italian

nl – Dutch

🟦 2. Language Auto-Detection

lang-engine.js mendeteksi bahasa browser dengan:

let browserLang = navigator.language.substring(0, 2);


Jika tidak masuk daftar supported:

fallback → "en"


Setiap halaman yang memiliki:

data-i18n="some_key"


akan otomatis diganti saat page load.

🟧 3. Language Persistence (LocalStorage)

User yang memilih bahasa manual disimpan dengan:

localStorage.setItem("eg_lang", langCode);


Selanjutnya UI otomatis:

memuat bahasa pilihan user

tidak lagi memakai deteksi browser

Ini membuat Mutawwif konsisten di semua halaman Superapp.

🟨 4. translations.js — UI Language Dictionary

Semua teks UI berasal dari file global:

const translations = {
  "en": {
      "title": "ElysianGo Mutawwif",
      "button_start": "Start",
      "mode_basic": "Basic Mode",
      "mode_pro": "Pro Mode",
      ...
  },
  "id": {
      "title": "Mutawwif ElysianGo",
      "button_start": "Mulai",
      ...
  },
  ...
}


⚡ Keunggulan file ini:

Tidak menambah ukuran Superapp

Mudah expand

Bisa patch update harian

Satu sumber untuk seluruh UI

🟩 5. Client Request → API Language Logic

Setiap request ke API membawa parameter:

{
  "message": "Apa doa thawaf?",
  "language": "id"
}


Server memastikan AI selalu menjawab dalam bahasa pilihan user via system prompt:

"Please answer in LANGUAGE: <lang>."


Contoh:

Jika lang=ar → jawaban full bahasa Arab

Jika lang=fr → jawaban bahasa Prancis

Jika lang=id → jawaban bahasa Indonesia

🟥 6. How Server Enforces Language (VERY IMPORTANT)

Server menggunakan:

const prompt = `
You are ElysianGo Mutawwif AI.
Please answer ONLY in ${lang} language.
...
`;


Ini memastikan tidak ada campuran bahasa.

Ini sangat penting agar:

jamaah lansia mudah mengerti

jamaah internasional bisa mengakses

travel partner global bisa memberikan support

aplikasi lolos risiko salah bahasa

🎙 7. Voice Mode Language Handling

Voice Mode juga multilingual:

User upload audio

Whisper mendeteksi bahasa otomatis → text

Server override ke bahasa pilihan user (lang param)

GPT-4.1 menjawab dalam bahasa itu

GPT-4o TTS membuat audio sesuai bahasa

Ini memungkinkan:

Audio bahasa Melayu → jawab dalam Melayu

Audio bahasa Turki → jawab dalam Turki

Audio bahasa Indonesia → jawab dalam Indonesia

🟫 8. UI Language Switcher (Dropdown)

Button toggle bahasa:

<select id="langSelect">
   <option value="id">ID</option>
   <option value="en">EN</option>
   <option value="ar">AR</option>
   ...
</select>


Event listener:

document.getElementById("langSelect").addEventListener("change", (e) => {
    const lang = e.target.value;
    localStorage.setItem("eg_lang", lang);
    applyTranslations(lang);
});


UI berubah seketika tanpa reload page.

🔄 9. How to Add a New Language

Tahapan:

1️⃣ Tambahkan kode bahasa ke array:
const supportedLangs = ["id", "en", "ar", "tr", ...];

2️⃣ Tambahkan dictionary ke translations.js
3️⃣ Tambahkan <option> baru di dropdown
4️⃣ Tambah route detection (opsional)

Full dynamic.

🟦 10. Multilingual Best Practices

Untuk aplikasi global dengan jamaah multi-negara:

✔ Gunakan bahasa formal & baku
✔ Hindari slang
✔ Pastikan doa Arab tidak salah harakat
✔ Gunakan Unicode untuk huruf Arab
✔ Tes setiap bahasa minimal dengan 2 user real
✔ Cek whisper accuracy di bahasa lokal (id, tr, my, ur, hi)
✔ Pastikan font mendukung RTL (Arabic)
✔ Pastikan layout tidak rusak untuk Arabic Right-to-Left
⭐ 11. RTL Support (Arabic & Urdu)

Untuk Arabic dan Urdu, UI harus berubah:

html[lang="ar"] {
  direction: rtl;
  text-align: right;
}


Superapp sudah mendukung RTL transisi otomatis.

🧠 12. FAQs
❓Bagaimana jika user pilih bahasa yang tidak ada?

Fallback otomatis ke English.

❓Apakah Mutawwif bisa mixing languages?

Tidak. Server enforcement menjamin one-language-only.

❓Apakah AI bisa menjawab dalam logat lokal?

Ya. (Contoh Melayu → variasi Malaysia/Indonesia)

❓Apakah bahasa tambahan bisa ditambahkan?

Ya — unlimited.
