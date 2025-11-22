🕋 Welcome to the ElysianGo Mutawwif API Wiki
🌍 The World’s First 25-Language FaithTech AI Engine for Umrah & Hajj
✨ About This Project

ElysianGo Mutawwif API is the core intelligence engine powering
the ElysianGo FaithTech Superapp — the world’s first AI mutawwif capable of guiding millions of global pilgrims in 25 languages, with real-time:

Fiqh-based guidance (4 mazhab)

Ritual instructions (Umrah & Hajj)

Doa & dzikir

Safety & navigation tips

Voice interaction (STT → AI → TTS)

Travel assistance & spiritual support

This API is built using:

OpenAI GPT-4.1 / GPT-4.1-mini

Whisper STT

GPT-4o TTS

MongoDB Pro Session Engine

Shopify Subscription Integration

25-language automatic i18n system

ElysianGo is on a mission to redefine global FaithTech
by combining spirituality, technology, and travel into a seamless experience.

🗂 Recommended Reading Order

📘 Architecture & System Design

⚙️ Installation & Server Setup

📡 API Reference

🌐 Multilingual Engine (25 Languages)

🛒 Shopify Integration

🔒 Security Architecture

🛠 DevOps & Monitoring

💠 Key Capabilities
🟩 Basic Mode (Free)

7 Q&A per day

GPT-4.1-mini

Multilingual auto-detect

Lightweight ritual answers

🟨 Pro Mode (Subscription)

Deep fiqh analysis

Step-by-step explanations

Unlimited access

Whisper STT

GPT-4o TTS

Multi-device login

Shopify auto-activation

🟦 Voice Mode

Upload audio → AI transcribe → AI answer → TTS MP3

Accessible for elderly & disabled pilgrims

🏗 System Overview Diagram
graph TD;
    A[User Device] -->|Basic Mode| B[/api/mutawwif/basic/];
    A -->|Pro Mode (JWT)| C[/api/mutawwif/pro/];
    A -->|Pro Voice Mode| D[/api/mutawwif/voice/];

    B --> E[OpenAI GPT-4.1 Mini];
    C --> F[OpenAI GPT-4.1];
    D --> G[Whisper STT + GPT-4o TTS];

    C --> H[(MongoDB - Pro Users Database)];
    I[Shopify Subscription] --> J[/Webhook /api/shopify/webhook/pro/];
    J --> H;

🚀 Vision & Mission

ElysianGo exists to:

Make spiritual travel more accessible

Bring AI-powered guidance to every pilgrim

Support official, safe, licensed travel agencies

Provide trustworthy fiqh-aligned answers

Build a global ecosystem for Umrah & Hajj

We aim to serve:

260M+ Muslims in ASEAN

1.9B+ Muslims worldwide

Thousands of licensed travel agencies

Millions of pilgrims seeking guidance

