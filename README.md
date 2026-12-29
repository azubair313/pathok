<p align="center">
  <img src="./assets/banner.png" alt="Pathok (Readr) — Offline Voice-First Reading for Blind Students & Schools" width="100%" />
</p>

> **Public Architecture & Product Showcase** — This repository documents the architecture, accessibility engineering, and delivery pipeline of **Pathok (পাঠক / Readr)**. The production Android application and publishing portal source code remain private.

---

## Why Pathok Exists

Visually impaired students in Bangladesh and Bangla-speaking communities face a steep gap in accessible reading software: mainstream e-readers assume sighted navigation, require continuous internet access, break on Bangla Unicode text normalization, or overwhelm screen-reader users with cluttered chrome.

**Pathok** is an offline-first, TalkBack-first Android library built from the ground up for blind and low-vision readers—paired with a lightweight edge delivery pipeline so schools and publishers can ship new syllabus books without shipping a new APK.

---

## Core Capabilities

- **TalkBack-First Reading UX:** Minimal, predictable Jetpack Compose layouts with clear semantics, large touch targets, and zero visual-only affordances.
- **Chunked Bangla & English TTS Pipeline:** Books are pre-normalized and split into deterministic JSON text chunks so Android TTS queues smoothly, resumes accurately at sentence/chunk boundaries, and handles long textbooks without memory spikes.
- **100% Offline After Download:** Zero user accounts, zero background sync, zero mandatory telemetry. Students explicitly request the catalog when online, download immutable book packs, and read completely offline.
- **Study Tools Built In:** One-button voice notes, camera reading support, and an offline dictionary alongside the library.
- **Integrity-Safe Book Delivery:** Every downloadable book pack is versioned and verified with `SHA-256` checksums before unpacking into local Room storage.

---

## System Architecture

```mermaid
flowchart TD
    subgraph Edge["Content & Edge Delivery"]
        direction LR
        A["Python Extraction Pipeline<br/>(Normalize & Chunk)"] --> B["Cloudflare R2<br/>(Versioned Packs + SHA-256)"]
        B --> C["Cloudflare Workers + Hono<br/>(/books/catalog.json)"]
    end
    subgraph Device["Pathok Android App (100% Offline After Download)"]
        direction LR
        D["Kotlin · Jetpack Compose · Hilt"] --> E["Room SQLite<br/>(Verified Local Packs)"]
        E --> F["Chunked Bangla/EN TTS<br/>& TalkBack UX"]
    end
    C -->|"Explicit user-triggered fetch"| D
```

### Key Engineering Decisions & Tradeoffs

1. **Explicit User-Triggered Sync (No Background Polling):**
   - *Decision:* The app never fetches the catalog silently in the background; the reader triggers catalog refresh and chooses which packs to download.
   - *Why:* Predictable data usage on low-bandwidth mobile connections and zero unexpected audio/focus interruptions for TalkBack users.
2. **Immutable Versioned Book Packs + `SHA-256` Checksums:**
   - *Decision:* Books ship as immutable versioned zip packs (`book-manifest.json` + `chunks/*.json`) stored in Cloudflare R2 and indexed by a static `catalog.json`.
   - *Why:* Enables instant rollbacks, CDN-friendly caching, zero database overhead on the server, and tamper/corruption detection on flaky downloads.
3. **Zero Accounts & Local-First Storage:**
   - *Decision:* Reading progress, bookmarks, voice notes, and downloaded packs live locally in Android Room DB.
   - *Why:* Removes onboarding friction for blind students and eliminates unnecessary personal data collection.
4. **Bilingual WCAG AAA Landing & Play Store Privacy Surface:**
   - Paired with a static bilingual (`EN | বাংলা`) landing & pilot-request page targeting WCAG AAA readability.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Android Client** | `Kotlin` · `Jetpack Compose (Material 3)` · `Room SQLite` · `Dagger Hilt` · `Navigation Compose` · `Android TTS & TalkBack` |
| **Edge Delivery API** | `TypeScript` · `Hono` · `Cloudflare Workers` · `Cloudflare R2` |
| **Content Pipeline** | `Python` (book extraction, Unicode/Bangla text normalization, chunking, manifest & checksum generation) |
| **Landing & Docs** | `React 19` · `TypeScript` · `Vite` · Bilingual (`EN | বাংলা`) static deployment |

---

## Contact

Built by **[Abu Zubair](https://github.com/azubair313)** — [LinkedIn](https://www.linkedin.com/in/abu-zubair/) · [Sylergy](https://sylergy.net)
