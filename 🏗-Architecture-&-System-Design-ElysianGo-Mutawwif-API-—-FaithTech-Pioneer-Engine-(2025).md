🚀 High-Level Architecture

ElysianGo Mutawwif API is designed with modular, secure, scalable micro-architecture, ensuring the engine can serve millions of pilgrims across 25 languages.

🧩 Core Components
1️⃣ Client Layer

ElysianGo SuperApp (PWA / Android / iOS)

Web clients

Travel partner dashboard

Admin tools

Handles:

DeviceID

JWT token

Audio uploads (Voice Mode)

Language auto-detect

User preferences

2️⃣ API Gateway Layer

Node.js Express server running:

/api/mutawwif/basic → Free mode

/api/mutawwif/pro → Pro mode (JWT required)

/api/mutawwif/voice → Voice STT → AI → TTS

/api/shopify/webhook/pro → Shopify Subscription activation

/api/b2/upload → File storage

/api/b2/delete → Cleanup utilities

Security:

Rate limit

Device verification

CORS + HTTPS

Payload sanitization

Shopify HMAC validation

3️⃣ AI Processing Layer

Uses three major OpenAI pipelines:

⭐ GPT-4.1 Mini → Basic Mode

Short answers

Lightweight reasoning

Optimized for speed & low cost

⭐ GPT-4.1 → Pro Mode

Deep fiqh guidance

4 mazhab

Long-form tafsir

Multi-language detailed answers

⭐ Whisper STT + GPT-4o TTS → Pro Voice Mode

Converts audio → text

AI processes → generates answer

Converts text → MP3 output

4️⃣ Data Layer
🟦 MongoDB Atlas (Pro Database)

Pro user table

Subscription state

Token records

Usage logs

Device mapping

Shopify customer reference

🟧 Backblaze B2 (File Storage)

Audio uploads

Temporary files

Signed URL security

5️⃣ Subscription Layer (Shopify)

Customer purchases Mutawwif Pro Subscription

Shopify triggers webhook: /api/shopify/webhook/pro

Server updates user access instantly

JWT re-issued with Pro privileges

Multi-device login allowed

6️⃣ Security Layer

Includes:

JWT auth (HS256)

Shopify HMAC signature validation

DeviceID hashing

HTTPS-only

Rate limit (Basic)

Allowed origins whitelist

Signed URL for B2 uploads

Server logs & audit

🧱 System Diagram (Mermaid)

Copy-paste approved — mermaid validated, works on GitHub wiki.

graph TD;

    %% User interactions
    A[User Device\nMobile / Web / SuperApp] -->|Basic Mode| B[/api/mutawwif/basic/];
    A -->|Pro Mode (JWT)| C[/api/mutawwif/pro/];
    A -->|Pro Voice Mode| D[/api/mutawwif/voice/];

    %% AI Engines
    B --> E[GPT-4.1 Mini\n(Basic Engine)];
    C --> F[GPT-4.1\n(Pro Engine)];
    D --> G[Whisper STT\nGPT-4.1\nGPT-4o TTS];

    %% Database & Storage
    C --> H[(MongoDB Atlas\nPro Users Database)];
    D --> I[(Backblaze B2\nAudio Storage)];

    %% Shopify Flow
    J[Shopify Subscription\n(Pro Access)] --> K[/api/shopify/webhook/pro/];
    K --> H;

    %% Styling
    style A fill:#f0f7ff,stroke:#88a8ff,stroke-width:2px;
    style B fill:#fff,stroke:#6bd98c,stroke-width:2px;
    style C fill:#fff,stroke:#ffd86b,stroke-width:2px;
    style D fill:#fff,stroke:#8e6bff,stroke-width:2px;
    style E fill:#dfffea,stroke:#6bd98c;
    style F fill:#fff4d6,stroke:#ffcf5a;
    style G fill:#eee4ff,stroke:#a88cff;
    style H fill:#d6f0ff,stroke:#64a5ff;
    style I fill:#ffe9e9,stroke:#ff8888;
    style J fill:#fafafa,stroke:#333;
    style K fill:#e8ffe5,stroke:#74cc6b;

⚙️ Request Flow Overview
🔵 Free Mode Flow
User → /basic → GPT-4.1-mini → Response

🟡 Pro Mode Flow
User → JWT → /pro → GPT-4.1 → Fiqh Engine → Response

🟣 Voice Mode Flow
User audio → Whisper STT → GPT-4.1 → GPT-4o TTS → MP3 output

🟩 Pro Activation Flow (Shopify)
Shopify Purchase → Webhook → Update MongoDB → Issue JWT Pro → Success

📡 Scalability Considerations

Horizontal scaling with PM2 or Kubernetes

AI workloads auto-balanced

MongoDB native sharding

B2 distributed storage

Global CDN layer for API routes

Multi-region deployment recommended (Singapore, Tokyo, Frankfurt)

🔒 Resilience & Fault Tolerance

Auto-retry for OpenAI

Graceful fallback for STT/TTS

Database connection recovery

Webhook idempotency

File cleanup CRON job

Multi-level logs: system + API + storage