# Deployment Plan

---

## Hosting
- **Firebase Hosting** for SPA frontend
- **Firebase Functions** for backend API

## CI/CD
- **GitHub Actions** build & deploy workflow
- On push to `main`: build frontend + deploy Hosting & Functions
- On push to `develop`: deploy to staging preview channel

## Environments
- **Local Dev:** Firebase Emulator Suite
- **Staging:** Firebase preview channel
- **Production:** Firebase Hosting (skillswap-prod project)

## Deployment Scripts
- Frontend: `flutter build web --release`
- Backend: `npm run lint && npm run build && firebase deploy --only functions,hosting`
