# Al-Fath

**Quran, prayer times, adhkar and tasbih in one calm app.** Works offline, in Arabic and English.

`com.stayfen.alfathapp` · Flutter · Android · v3.0.3

[⬇️ Download the latest APK](https://github.com/Stayfen/stayfen-apps/releases/tag/alfath-v3.0.3%2B17)

![Al-Fath](screenshots/alfath-feature-graphic.png)

## What it does

| Feature | Details |
|---|---|
| **Prayer times** | Calculated on the phone from your location, checked against the official Algiers times (within one minute). Adhan notifications, even when the app is closed. |
| **Quran** | Mushaf reader, surah list, search, and it remembers where you stopped. |
| **Adhkar** | Morning, evening and after prayer adhkar with a guided player. |
| **Tasbih** | Digital counter with saved sessions and daily totals. |
| **Qibla** | Compass that points to Makkah using the phone's sensors. |
| **Quiz** | Questions on Quran and Seerah to learn while you play. |
| **Hijri calendar** | Hijri date next to the Gregorian one. |

## Screenshots

| | | | |
|---|---|---|---|
| ![](screenshots/alfath-01.png) | ![](screenshots/alfath-02.png) | ![](screenshots/alfath-03.png) | ![](screenshots/alfath-04.png) |
| ![](screenshots/alfath-05.png) | ![](screenshots/alfath-06.png) | ![](screenshots/alfath-07.png) | ![](screenshots/alfath-08.png) |

## Architecture

Everything runs on the device. No account, no server, no data leaves the phone.

```mermaid
flowchart TB
    subgraph UI[Screens]
        H[Home] --- Q[Quran reader]
        H --- AD[Adhkar player]
        H --- T[Tasbih]
        H --- QB[Qibla]
        H --- QZ[Quiz]
    end
    subgraph State[Providers]
        P[Settings, progress, tasbih state]
    end
    subgraph Services
        PR[Prayer service: adhan]
        LOC[Location: GPS + geocoding]
        N[Notifications + timezone]
        BG[Background tasks: workmanager]
    end
    subgraph Data[On device]
        HV[(Hive + shared prefs)]
        RC[Verified religious content]
    end
    UI --> State --> Services
    State --> HV
    UI --> RC
    LOC --> PR --> N
    BG --> N
```

### How a prayer notification happens

```mermaid
sequenceDiagram
    participant U as User
    participant L as Location service
    participant P as Prayer service
    participant B as Background task
    participant N as Notifications
    U->>L: Allow location (once)
    L->>P: Coordinates + timezone
    P->>N: Schedule today's five prayers
    B->>P: Every day, recalculate
    P->>N: Reschedule
    N-->>U: Adhan at the right minute
```

## Quality

Religious content is never typed by hand. It comes from verified sources and is guarded by tests.

| Test suite | What it protects |
|---|---|
| `religious_content_test` | Quran verses and adhkar match the verified text |
| `data_integrity_test` | Surah metadata, counts and ordering |
| `mushaf_spans_test` | Quran page layout |
| `quiz_questions_test` | Every quiz answer is valid |
| `settings_store_test` | User settings survive restarts |
| `app_smoke_test` (on device) | The full app opens and runs on a real phone |

## Stack

Flutter · Provider · Hive · adhan · geolocator · flutter_local_notifications · workmanager · sensors_plus · ARB localization (ar, en)

## Changelog

| Version | Notes |
|---|---|
| 3.0.3 | Audited release: religious content checks and full test suite |
| 3.0.1 | New version of the app |
