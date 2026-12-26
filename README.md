# Diaspove

Diaspove is a cross-platform React Native social app built with Expo. It combines social networking features such as posts, profiles, friends, and chat with a dashboard for discovering nearby hospitals, schools, motels, and restaurants.

## Features

- Email and password authentication
- User profiles and profile photo uploads
- Posts with image uploads, likes, and comments
- Friend requests and suggestions
- Nearby-friend discovery using device location and Firebase GeoFire
- One-to-one chat
- Directory listings for hospitals, schools, motels, and restaurants
- Community listing submissions with photos

## Tech Stack

- Expo and React Native
- React Navigation
- Firebase Authentication, Firestore, Realtime Database, and Storage
- MobX
- Expo Location and Image Picker
- React Native Maps
- React Native Gifted Chat
- Formik and Yup

## Prerequisites

- Node.js and npm
- Expo CLI
- An Android emulator, iOS simulator, or Expo-compatible mobile device
- A Firebase project

This project targets Expo SDK 41. Using a compatible Node.js version and the legacy Expo tooling is recommended.

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/SagnikHajra/AndroidProject.git
   cd AndroidProject
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create or select a Firebase project and enable:

   - Email/Password authentication
   - Cloud Firestore
   - Realtime Database
   - Firebase Storage

4. Update `src/config/firebase.js` with the web app configuration from your Firebase project:

   ```js
   export default {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_PROJECT.firebaseapp.com",
     databaseURL: "https://YOUR_PROJECT-default-rtdb.firebaseio.com",
     projectId: "YOUR_PROJECT",
     storageBucket: "YOUR_PROJECT.appspot.com",
     messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
     appId: "YOUR_APP_ID",
   };
   ```

5. Add a Google Maps API key to `app.json` for Android map support:

   ```json
   "googleMaps": {
     "apiKey": "YOUR_GOOGLE_MAPS_API_KEY"
   }
   ```

6. Configure appropriate Firestore, Realtime Database, and Storage security rules before using the app with real users.

## Running the App

Start the Expo development server:

```bash
npm start
```

Then use one of the available platforms:

```bash
npm run android
npm run ios
npm run web
```

The app requests location, camera, and image-library permissions as features require them.

## Project Structure

```text
App.js                   Application providers and navigation entry point
assets/                  Images, fonts, splash assets, and animations
constants/               Shared colors, fonts, icons, and image constants
data/                    Seed data for dashboard and directory screens
src/components/          Reusable UI components
src/config/              Firebase and GeoFire configuration
src/context/             Firebase and application context providers
src/screens/             Authentication, social, profile, and dashboard screens
src/stacks/              React Navigation stacks
src/store/               MobX stores
src/utils/               Shared utilities
```

## Notes

- `app.json` contains Android package and permission configuration.
- The repository's existing Firebase configuration is not a substitute for configuring a project you control.
- Keep API keys and Firebase configuration values out of source control where environment-specific secrets are required.
