# Woven Management

**The seller app of [WovenDZ](https://wovendz.com).** Open your online store from your phone, add products, take orders, and stop losing sales in DMs.

`com.stayfen.wovenseller` · Flutter · Android · v1.0.10 · Arabic, French, English

[⬇️ Download the latest APK](https://github.com/Stayfen/stayfen-apps/releases/tag/woven-seller-v1.0.10%2B15)

![Woven Management](screenshots/woven-feature-graphic.png)

## What it does

| Feature | Details |
|---|---|
| **Create a store** | Name, link, logo and colors in a few steps. The theme can be picked from the logo's own colors. |
| **Products** | Step by step product wizard: photos, sizes, variants, categories, stock. |
| **Orders** | Every order in one list, with status, customer details and delivery wilaya. Export to CSV. |
| **Delivery** | Set your delivery prices per wilaya, home or desk. |
| **Overview** | Charts of visits, orders and sales, plus a launch checklist. |
| **Store pages** | Edit your storefront and extra pages, add a tracking pixel. |
| **Notifications** | Push notification with a sound for every new order. |
| **Security** | Order protection against fake orders and spam, verification, account security. |

## Screenshots

Taken with a demo store and invented data.

| | | | |
|---|---|---|---|
| ![](screenshots/woven-01.png) | ![](screenshots/woven-02.png) | ![](screenshots/woven-03.png) | ![](screenshots/woven-04.png) |
| ![](screenshots/woven-05.png) | ![](screenshots/woven-06.png) | ![](screenshots/woven-07.png) | ![](screenshots/woven-08.png) |

## Architecture

```mermaid
flowchart LR
    subgraph App[Woven Management app]
        S[Merchant shell] --> OV[Overview + charts]
        S --> PR[Products]
        S --> OR[Orders]
        S --> ST[Store settings]
    end
    subgraph Backend[Supabase]
        AUTH[Auth]
        DB[(Postgres + row level security)]
        STO[Storage: product photos]
    end
    API[Server routes on wovendz.com]
    FCM[Firebase Cloud Messaging]
    WEB[Storefront on wovendz.com]
    BUY[Buyers]

    App --> AUTH
    App --> DB
    App --> STO
    BUY --> WEB --> DB
    WEB --> API --> FCM --> App
```

### What happens when a buyer orders

```mermaid
sequenceDiagram
    participant B as Buyer
    participant W as Storefront (web)
    participant D as Database
    participant F as Server route
    participant M as Seller app
    B->>W: Places an order
    W->>D: Order saved (spam checks first)
    W->>F: Notify the store owner
    F->>M: Push notification
    M->>D: Seller confirms, ships, updates status
```

### Data model (main tables)

```mermaid
erDiagram
    PROFILES ||--o{ STORES : owns
    STORES ||--o{ PRODUCTS : sells
    PRODUCTS ||--o{ PRODUCT_SIZES : has
    STORES ||--o{ ORDERS : receives
    STORES ||--o{ STORE_PAGES : shows
    STORES ||--o{ STORE_DELIVERY_RATES : ships_with
```

## Stack

Flutter · go_router · Supabase (auth, Postgres, storage) · Next.js API routes · Firebase Messaging · webview · ARB localization (ar, fr, en)

## Changelog

| Version | Notes |
|---|---|
| 1.0.10 | Current release (closed testing on Google Play) |
