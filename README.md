# Stayfen Apps

Mobile apps I design, build and ship for the Algerian market. Every app here is a real build you can install.

| App | What it does | Platform | Latest | Download |
|---|---|---|---|---|
| [**Al-Fath**](alfath/) | Quran, prayer times, adhkar, tasbih and qibla, offline first, Arabic and English | Android (Flutter) | 3.0.3 | [APK](https://github.com/Stayfen/stayfen-apps/releases/tag/alfath-v3.0.3%2B17) |
| [**Woven Management**](woven-seller/) | The seller app of WovenDZ: open an online store, manage products and orders, see your numbers | Android (Flutter) | 1.0.10 | [APK](https://github.com/Stayfen/stayfen-apps/releases/tag/woven-seller-v1.0.10%2B15) |
| [**Nacre Cabinet**](nacre-cabinet/) | The clinic app for dentists, by Brandz: patients, appointments, dental chart, reminders and finances, in French | Android (Flutter) | 1.0.0 | [APK](https://github.com/Stayfen/stayfen-apps/releases/tag/nacre-cabinet-v1.0.0%2B1) |

## How to install

1. Open the app's release page and download the `.apk`.
2. On your Android phone, allow "Install unknown apps" for your browser or file manager.
3. Open the file and install.

> If you already installed the app from Google Play, uninstall it first. The Play version and this APK are signed differently, so Android will not update one over the other.

## How these are built

```mermaid
flowchart LR
    A[Idea from a real need] --> B[Flutter app]
    B --> C[Tests: content, data, on device]
    C --> D[Signed release build]
    D --> E[Google Play testing]
    D --> F[This repo: APK in Releases]
```

Built by **Mustapha Bouzig** ([stayfen.com](https://stayfen.com)), software engineer and M.Sc AI student.
