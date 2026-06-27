# Gaushakti Feed App

React Native CLI TypeScript app for Gaushakti Feed.

## Setup

1. Copy `.env.example` to `.env` and add your Firebase config.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run Android:
   ```bash
   npx react-native run-android
   ```

## App structure

- `src/config` for theme and environment config
- `src/store` for Redux Toolkit state
- `src/locales` for Hindi / English translations
- `src/utils` for AsyncStorage, network helpers, and i18n
- `src/screens` for splash, login, OTP verification, dashboard
- `src/components` for reusable order / UI components

> Note: This repository contains the React Native CLI project skeleton. If native folders are missing, run the init command from the project root:
> `npx react-native init GaushaktiFeedApp --template react-native-template-typescript`
