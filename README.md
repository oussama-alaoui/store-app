# Store App — Marketplace

A React Native marketplace / store app (Expo slug: **marketplace**, bundle IDs `com.marketplace`), built with **Expo, React Navigation and Firebase**.

> Features are inferred from the code structure (`screen/`, `navigator/`) and `package.json` / `app.json`: Firebase Auth/Firestore packages, image picker (used for sharing product/user photos, per the iOS permission text in `app.json`), ratings, clipboard and AsyncStorage.

## Tech stack

- React Native 0.70 / React 18, Expo SDK 47
- React Navigation (bottom tabs + native stack)
- Firebase (App + Firestore) and the Firebase JS SDK
- EAS Build configuration included (`eas.json`, EAS project linked in `app.json`)

## Getting started

```bash
npm install
npx expo start        # then: npm run android / npm run ios / npm run web
```

Firebase configuration lives in `firebase.js` — use your own Firebase project credentials for a fresh setup.

## Project structure

```
App.js        # entry point
navigator/    # navigation setup
screen/       # app screens
assets/       # icons and images
firebase.js   # Firebase initialisation
eas.json      # EAS Build profiles
```

## License

MIT — see [LICENSE](LICENSE).
