# CepBütçe

**CepBütçe** ("Pocket Budget") is a mobile personal-finance app that puts expense tracking, subscription management and receipt scanning in one place. Turkish and English.

> **Status: work in progress (v0.0.1).** The core screens and local data layer are in place; cloud sync and Firebase auth are designed but not wired yet.

## Features

- **Expenses and income**: quick entry with a custom amount keypad, categories, dates, and a transaction list
- **Budgets**: monthly budget with per-category limits, progress rings and budget alerts, configurable reset day
- **Dashboard**: spending trend, income vs. expense and category donut charts, plus insight cards
- **Subscriptions**: track recurring services with billing cycles, colours, reminders and upcoming-renewal cards
- **Receipt scanning**: camera capture with on-device text recognition (ML Kit) and a receipt parser; a Gemini Vision path is stubbed in for a future premium tier
- **Import and export**: CSV import, CSV / PDF export and sharing
- **Privacy**: local-first storage, optional biometric lock
- **Settings**: currency, language (TR / EN), light / dark theme

## Tech stack

| Layer | Choice |
|---|---|
| Framework | React Native CLI (bare, New Architecture), TypeScript (strict) |
| UI | NativeWind, Reanimated, Gesture Handler, Gorhom Bottom Sheet, FlashList, Gifted Charts, Lottie |
| State and storage | Zustand, MMKV, op-sqlite with migrations |
| Device | Vision Camera, ML Kit text recognition, biometrics, file system, share, HTML-to-PDF |
| i18n | i18next + react-native-localize |
| Tests | Jest (unit tests for CSV, currency, date and ID utilities) |

## Project structure

```
src/
  components/   UI by feature (budgets, dashboard, subscriptions, transactions, scanner, profile)
  screens/      app screens and bottom sheets
  services/     auth, biometrics, budget alerts, camera, OCR, file system
  db/           SQLite connection and migrations
  i18n/         en.json, tr.json
  constants/    categories, currencies, popular services
__tests__/      Jest unit tests
docs/           design specs and implementation plans
```

## Running locally

```bash
npm install
npx react-native start
npx react-native run-android   # or: run-ios (macOS)
npm test
```

## How it was built

Planned and built with **Claude Code**: each phase starts as a written design spec and plan (see `docs/`), then is implemented, type-checked with `tsc --noEmit` and tested.
