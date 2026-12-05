# Shopmate — Small-Seller Operations Desk

**Code Relay 5.0 · IIT Bhubaneswar · Web2 Track (AI for Bharat · Sub-track 04: Mobility, Trade & Infrastructure)**  
**Team:** Phantom Troupe (Trident Academy Of Technology)

Shopmate is a voice-first, offline-capable AI operations desk for small kirana & produce sellers that tracks inventory, normalizes local units (`bora`, `peti`, `pav`, `katta`), detects stockout/expiry/overstock risks, prepares supplier order drafts with mandatory seller approval (no auto-ordering), and escalates uncertain cases to a human coordinator.

## Implemented Features
- **4 Languages:** Marathi (`मराठी`), Hindi (`हिन्दी`), Odia (`ଓଡ଼ିଆ`), and English (Judge View) across UI, voice samples, unit normalizer, and browser TTS.
- **Voice-First + Quick Tap Ledger:** Web Speech API capture + one-tap sample voice phrases + quick tap stock updates.
- **Local-Unit Normalization & Confidence Check:** Converts `bora`, `peti`, `pav`, `katta`, `kg`, `L`, `packet` into base units; flags unknown units or ambiguous multi-item phrases for coordinator escalation.
- **Offline-First PWA & IndexedDB Sync:** Service Worker shell caching + IndexedDB offline queue (`Offline (2G/3G Sim)` toggle) that auto-syncs to SQLite when reconnected.
- **Context-Aware Demand & Risk Engine:** Combines live stock cover, Open-Meteo weather context (with offline fallback), and regional weekly haat/festival calendar (`backend/data/festivals.json`).
- **Human-in-the-Loop & Auditability:** Mandatory seller approval before generating supplier order drafts, coordinator escalation resolution desk, privacy/consent onboarding & withdrawal, and full audit history.

## Run Locally
```powershell
cd C:\Users\shiv\shopmate
python -m backend.app 8000
```
Open `http://127.0.0.1:8000` in Chrome or Edge.

## Run Tests
```powershell
cd C:\Users\shiv\shopmate
python -m unittest discover -s tests -v
```
