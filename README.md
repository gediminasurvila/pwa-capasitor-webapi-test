# PWA Capacitor App

This app is a Progressive Web App (PWA) built with [Vite](https://vitejs.dev/) and [Capacitor](https://capacitorjs.com/). It demonstrates Web APIs (Storage, Geolocation, Camera, Push Notifications) and is ready for deployment to iOS using Capacitor.

## Project Structure

- `src/` — All source files (HTML, JS, CSS, manifest, service worker, assets)
- `dist/` — Vite build output (used by Capacitor)
- `capacitor.config.json` — Capacitor configuration
- `ios/` — iOS native project

## Running Locally (Web)

```bash
cd my-app
npm install
npm run dev
```

## Building for Production

```bash
npm run build
```

The build will be output to the `dist/` folder.

## Running on iOS (Capacitor)

```bash
npx cap copy ios
npx cap open ios
```

Open in Xcode and run on your device or simulator.

## Features

- Local & Session Storage
- Geolocation
- Camera
- Push Notifications (PWA)

## Notes

- All assets and source files are in `src/` and referenced with Vite-style paths (e.g., `/css/style.css`).
- Service worker and manifest are configured for PWA functionality.
