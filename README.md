# FarmAI — Smart Livestock Health, IoT Telemetry & Vision Diagnostic Platform

FarmAI is a cyber-physical livestock monitoring and veterinary decision-support platform combining IoT smart-collar telemetry, multimodal computer-vision disease screening, dialectal speech-to-text, and WebRTC tele-veterinary consultations.

---

## System Architecture

```text
farm-ai/
├── apis/                 # NestJS backend API, Prisma ORM, PostgreSQL, WebSockets & WebRTC signaling
├── flutter/              # Cross-platform mobile & desktop client (Android, iOS, Web, Linux, macOS, Windows)
├── web/                  # Static web landing & documentation entry point
├── docs/                 # Technical reference documents and architectural diagrams
├── screenshots/          # Captured application UI screens and model evaluation charts
├── test_endpoints.sh     # Automated API integration smoke tests
└── test_endpoints_fix.sh # Regression test script for endpoint fixes
```

---

## Core Modules

### 1. Backend Microservices (`apis/`)
Built with **NestJS**, **TypeScript**, **Prisma ORM**, and **PostgreSQL**, organized into modular domains under `apis/src/modules/`:

- **Livestock & Health (`livestock`, `health`, `vaccinations`):** Herd inventory, physiological baseline tracking, immunization schedules, and clinical history records.
- **IoT Smart Collar Ingestion (`smart-collars`, `maps`):** Real-time ingestion of GPS coordinates, battery voltage, activity/rumination metrics, online/offline heartbeats, and geofence boundary alerts.
- **AI Diagnostics (`ai-tools`):** Automated symptom analysis and image-based disease screening (e.g., Foot-and-Mouth Disease, Lumpy Skin Disease) backed by fine-tuned vision and speech models.
- **Tele-Veterinary Care (`vet-profiles`, `tele-consultations`, `webrtc`, `chat`):** Veterinarian discovery, appointment scheduling, real-time messaging, and peer-to-peer WebRTC video consultations.
- **Farm Operations (`financial-records`, `weather`, `community`, `users`):** Expense/revenue ledger, localized weather advisories, farmer community forum, and role-based user authentication.

### 2. Cross-Platform Client (`flutter/`)
Built with **Flutter** and **Dart**, providing:
- Live herd dashboard, smart-collar battery/status telemetry, and interactive pasture mapping.
- Image capture and symptom scanner for rapid AI-assisted triage.
- Vaccination reminders, veterinary medicine reference database, and tele-consultation booking.
- Offline-capable local persistence with background synchronization.

---

## Getting Started

### Prerequisites
- **Node.js** >= 18 and **npm**
- **PostgreSQL** (or **Docker** + **Docker Compose**)
- **Flutter SDK** (for running the mobile/web client)

### 1. Backend API (`apis/`)

```bash
cd apis
cp .env.example .env
# Configure DATABASE_URL and environment variables in .env

npm install
npx prisma generate
npx prisma migrate dev

# Start in development mode
npm run start:dev
```

Or launch via Docker Compose:

```bash
cd apis
docker compose up --build
```

### 2. Flutter Client (`flutter/`)

```bash
cd flutter
flutter pub get
flutter run
```

### 3. API Verification

```bash
./test_endpoints.sh
```

---

## Documentation & Evaluation Assets
- `FarmAI_Complete_Feature_Guide_and_Documentation.md` — Comprehensive system architecture and veterinary reference manual.
- `FarmAI_Complete_Documentation.pdf` / `FarmAI_Project_Problem_and_Solution.pdf` — Technical project reports.
- `screenshots/` — Application UI captures and model evaluation benchmarks.
