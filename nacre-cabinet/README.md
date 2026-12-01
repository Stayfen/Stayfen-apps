# Nacre Cabinet

**The clinic app for dentists, by [Brandz](https://brandz.tech).** Patients, appointments, the dental chart, reminders and money for an Algerian dental practice, built for a doctor who reads without glasses.

`tech.brandz.nacre` · Flutter · Android · v1.0.0 · French

[⬇️ Download the latest APK](https://github.com/Stayfen/stayfen-apps/releases/tag/nacre-cabinet-v1.0.0%2B1)

![Nacre Cabinet](screenshots/nacre-feature-graphic.png)

It is the companion of **Nacre**, the Brandz website template for dental clinics: same look, same demo practice. The site brings the patient in, the app runs the day.

## What it does

| Feature | Details |
|---|---|
| **Today** | The day's progress, today's timeline with a live "now" line, "Arrivé" and "Terminer" in one tap, money cashed today, what is still owed, tomorrow's WhatsApp reminders, absent patients to call back. |
| **Patients** | Search by name or phone, filters (upcoming, owes money, medical alerts, implants, aesthetics, gums), call on every row, create, edit, delete with undo. |
| **Patient file** | Call, WhatsApp, SMS, book. Medical alerts in red wherever the patient appears. Treatments, payments and balance, appointment history. |
| **Dental chart** | FDI numbering, both arches, 8 tooth states. Tap a tooth to change it; the nearest tooth is picked, so a big finger still lands. |
| **Booking** | Four steps: patient, reason, day, time. Taken slots are crossed out, Friday is closed, the length follows the reason. After saving, the WhatsApp or SMS confirmation is already written. |
| **Agenda** | Day timeline (tap an empty hour to book it), week grid Saturday to Thursday, month heat map. |
| **End of visit** | Price, "paid now" in one tap, cash, BaridiMob, CCP or CIB, and a live "il restera X DA". |
| **Finances** | Net profit, income against expenses, still to collect, average per act, six month chart, expenses by category, revenue per specialty. |
| **Reminders** | A phone notification 1 hour before each patient and a morning summary at 8:00, even with the app closed. |
| **Google Calendar** | Each new appointment opens Google Calendar already filled in. No login inside the app. |
| **Readable** | Three text sizes on top of the phone's own, 17 px body text, large buttons, a label under every icon. Phone and tablet layouts. |

## Screenshots

Taken with a fictional practice and invented patients.

| | | | |
|---|---|---|---|
| ![](screenshots/nacre-01.png) | ![](screenshots/nacre-02.png) | ![](screenshots/nacre-03.png) | ![](screenshots/nacre-04.png) |
| ![](screenshots/nacre-05.png) | ![](screenshots/nacre-06.png) | ![](screenshots/nacre-07.png) | ![](screenshots/nacre-08.png) |

## Architecture

```mermaid
flowchart LR
    subgraph App[Nacre Cabinet]
        UI[Screens: today, patients, agenda, finances] --> ST[AppStore: one ChangeNotifier]
        ST --> P[(On device storage)]
        ST --> N[Local notifications]
    end
    UI --> GC[Google Calendar: prefilled new event]
    UI --> WA[WhatsApp and SMS: message prefilled]
    UI --> TEL[Phone call]
    N --> PH[Phone notification 1 h before + 8:00 summary]
```

### What happens when the doctor books a patient

```mermaid
sequenceDiagram
    participant D as Doctor
    participant A as App
    participant S as Store
    participant N as Notifications
    participant G as Google Calendar
    participant P as Patient (WhatsApp)
    D->>A: Patient, reason, day, free slot
    A->>S: Save, check the slot is still free
    S->>N: Schedule the reminder 1 h before
    A->>G: Open the new event, already filled
    A->>P: Confirmation message, ready to send
```

### Data model

```mermaid
erDiagram
    PATIENT ||--o{ APPOINTMENT : books
    PATIENT ||--o{ TREATMENT : receives
    PATIENT ||--o{ PAYMENT : pays
    PATIENT ||--o{ TOOTH : has
    APPOINTMENT ||--o| TREATMENT : ends_with
    EXPENSE }o--|| CLINIC : spends
```

## Stack

Flutter · Dart 3 · ChangeNotifier + InheritedNotifier · shared_preferences · flutter_local_notifications (Africa/Algiers) · url_launcher · a native Android intent for Google Calendar · 27 tests, including every screen on 320 px to tablet at text sizes up to 1.6x, failing on any overflow.

## Changelog

| Version | Notes |
|---|---|
| 1.0.0 | First release |

---

A product of **Brandz** · [brandz.tech](https://brandz.tech) · [@brandz.tech](https://instagram.com/brandz.tech) · contact@brandz.tech
Developed by Mustapha Bouzig ([stayfen.com](https://stayfen.com))
