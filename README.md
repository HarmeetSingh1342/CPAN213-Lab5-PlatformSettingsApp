# CPAN213 – Lab 5: Platform Settings App

This lab demonstrates platform-specific UI behavior in React Native using Android’s Material Design style and Dark Mode support.

---

## 🧠 Overview

The **Platform Settings App** recreates a system-style settings screen that adapts to Android’s design language.  
It includes toggles for Notifications, Dark Mode, and Location Services, plus platform-aware buttons and dynamic themes.

Since this lab was completed on **Windows**, only the Android version was tested.  
However, the project includes both `.android.js` and `.ios.js` files to demonstrate platform-specific code structure.

---

## ⚙️ Features

- Platform-specific buttons (`PlatformButton.android.js` and `PlatformButton.ios.js`)  
- Material Design styling with elevation and uppercase text  
- Dynamic **Dark Mode** toggle  
- Reusable components and organized file structure  
- Platform information display (fonts, button shape, and depth effects)  
- Alerts and reset functionality for user settings  

---

## 📂 Folder Structure
src/
 ├── components/
 │    └── PlatformButton/
 │         ├── PlatformButton.android.js
 │         ├── PlatformButton.ios.js
 │         └── index.js
 ├── screens/
 │    └── SettingsScreen.js
 └── utils/
      └── platform.js

## 🧪 Testing & Emulator
npm install
npx react-native start --reset-cache
npx react-native run-android