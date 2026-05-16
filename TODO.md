# LifeManager: User Setup TODO

This file tracks manual configuration steps required by the user to enable the LifeManager app.

## Phase 1: Infrastructure Setup
- [ ] Create a **Google Cloud Project** (e.g., "LifeManager-Personal").
- [ ] Enable the following APIs:
    - [ ] Google Drive API
    - [ ] Google Sheets API
    - [ ] Google Tasks API
    - [ ] Gmail API (for weekly summaries)
- [ ] Configure **OAuth Consent Screen** (Internal/Test mode).
- [ ] Create **OAuth 2.0 Client IDs** (Web Application).
- [ ] Save `credentials.json` securely (DO NOT COMMIT THIS FILE).

## Phase 2: AI & Messaging
- [ ] Generate a **Google Gemini API Key** (via Google AI Studio).
- [ ] (Optional) Set up a dedicated Gmail "App Password" if using SMTP for summaries.

## Phase 3: Garmin (Phase 2 Feature)
- [ ] Securely store Garmin Connect credentials (Username/Password) in a local `.env` or password manager.

## Learning & Research
- [ ] Learn more about **Server-Side Rendering (SSR)** and how it specifically applies to **Streamlit** (execution model, state management).
