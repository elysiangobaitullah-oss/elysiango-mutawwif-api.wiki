Dokumen ini menjelaskan arsitektur UI/UX lengkap dari ElysianGo Superapp — Superapp FaithTech pertama di dunia yang menggabungkan:

Mutawwif AI (Basic & Pro)

Voice Guidance

Travel Partner ecosystem

Multilingual interface (25 bahasa)

Subscription & Affiliate

Knowledge Center

Mobile-first PWA structure

UI/UX dirancang untuk jamaah global dengan prinsip:
simplicity, clarity, accessibility, emotional comfort, and zero friction.

⭐ 1. UX Philosophy: “Ibadah-Centric, Not Tech-Centric”

Mutawwif UI dirancang berdasarkan 5 prinsip utama:

🟩 1) Zero Cognitive Load

User tidak boleh bingung. Semua pilihan harus jelas & sederhana.

🟦 2) Guidance First, UI Second

Yang terpenting: kebutuhan jamaah saat ibadah, bukan estetika.

🟨 3) Emotional Comfort

Warna tenang, tone spiritual, copywriting lembut, icon religius minimalis.

🟧 4) Fastest Access

UI harus:

2 klik menuju Mutawwif

1 klik menuju Pro Upgrade

1 klik menuju Travel Help

🟥 5) Global Inclusiveness

UI harus dapat digunakan oleh:

lansia

non-tech-savvy

jamaah keluarga

jamaah internasional

🧩 2. Superapp Structure Overview

Struktur UI Superapp:

Home
│
├── Mutawwif AI (Basic)
│     └── Chat interface
│
├── Mutawwif Pro
│     ├── Voice Mode
│     └── Long-form navigation
│
├── Travel Partners
│     ├── Travel list
│     ├── Verify travel
│     └── Contact quick links
│
├── Knowledge Center
│     ├── Daily Articles
│     └── FAQ Haramain
│
├── Language Settings (25 languages)
│
└── Subscription (Shopify)

💠 3. Home Page Architecture (UI/UX)

Home Page adalah pusat navigasi:

Elemen utama:

Top bar: logo ElysianGo

CTA utama: “Mulai Mutawwif”

Mode indicator: Basic / Pro

Quick tiles:

Mutawwif

Voice Pro

Travel Partners

Knowledge Center

Settings

Footer: language switch + global nav

Prinsip UI:

Big buttons → easier for jamaah lansia

Minimal text → no confusion

Color coding:

Emerald (spiritual calm)

Gold (Pro premium)

White/black (balance)

🎤 4. Mutawwif Chat UI (Basic)
Basic UI features:

Text-only

Short answers

Daily limit indicator

Language-aware layout

Simple message bubbles

Layout:
Top: Mode BASIC
Center: Chat window
Bottom: Text input + Send
Footer: Upgrade Pro

UX decisions:

Input bar fixed on bottom

Automatic scroll-to-bottom

Show “7/7 daily limit” indicator

Gray background for calm visual

🟨 5. Mutawwif Chat UI (PRO)
Pro UI upgrades:

Gold PRO badge

Long-form messages

Mazhab comparison

Dalil & Doa blocks

Step-by-step tiles

“Switch to Voice Mode” button

Layout:
Top: PRO badge + Duration left ("28 days remaining")
Center: Chat Pro UI
Below: Scrollable long answers with sections
Bottom: Input + Voice Toggle

Additional Components:

Expandable fiqh answers

Collapsible doa blocks

Language-locked responses

🎙 6. Voice Mode UI

Voice Mode paling kritikal untuk jamaah:

UX Priorities:

Large microphone button

Real-time waveform

Upload audio preview

Loading indicator jelas

Play audio response (TTS)

Flow:

User tekan mic

Record → waveform tampil

Audio terkirim

AI → jawab → TTS muncul

User klik Play

UI Model:
Top: PRO Voice Mode
Center: Microphone (big circle)
Below: “Tap to speak”
Footer: Back to Text Mode

🌍 7. Language System (25 Languages)

Superapp mendukung:

Auto-detect

Dropdown switch

LocalStorage persistence

RTL mode (Arabic/Urdu)

UI for RTL:
html[lang="ar"] {
  direction: rtl;
  text-align: right;
}


Doa tampil RTL-friendly secara otomatis.

🧭 8. Navigation Structure

Superapp menggunakan:

✔ Soft navigation (PWA style)

Tidak reload page

Transition smooth

Instant route switching

✔ Modular pages

index.html

home.html

mutawwif.html

settings.html

knowledge.html

voice.html

✔ Route state via LocalStorage:
eg_plan = "basic" or "pro"
eg_lang = "id"
eg_token = "<jwt>"

📦 9. Component System

UI dibuat dengan komponen reusable:

headerBar()

footerNav()

proBadge()

chatBubble()

audioPlayer()

limitCounter()

languageSelector()

Modularisasi ini memudahkan:

Update visual

Reuse across pages

Single source of truth

🟧 10. UI Elements for Islamic Context
Doa rendering:

Font Arabic suportive

Harakat full

Unicode safe

Block format:

┌───────────────────────┐
│  اللَّهُمَّ افْتَحْ لِي │
│   أَبْوَابَ رَحْمَتِكَ │
└───────────────────────┘

Ritual steps:

Step-by-step card

Minimal icons

Avoid excessive illustration

Use haram-safe imagery

🟫 11. Accessibility Considerations

Mutawwif AI harus dapat digunakan:

oleh lansia

oleh pengguna buta huruf digital

oleh jamaah dari 25 negara

oleh jamaah dengan low-end phones

UX Enhancements:

✔ Large buttons
✔ High contrast
✔ Simple sentences
✔ Clear color scheme
✔ Avoid overly complex UI

🔐 12. Security UX Patterns

Pro badge jelas → user aware role

Logout button hidden but accessible

Prevent accidental mic activation

Visual confirmation for recording

🧪 13. Testing UX Checklist

Sebelum live:

✔ Bahasa UI benar
✔ Dropdown bahasa berfungsi
✔ Basic limit tampil dengan benar
✔ Voice Mode bekerja di iOS & Android
✔ Pro activation recognized
✔ Buttons tidak overlap
✔ RTL tampil sempurna
