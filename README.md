# Falcı HanımAİ

**A native iOS app for Turkish coffee, tarot and palm readings: SwiftUI client, serverless backend, multimodal AI.**

![App screens](screens.jpg)

> **Status:** coming soon to the App Store (Türkiye) · iPhone · iOS 17+
> This repository is a project showcase. The source code is private; a code walkthrough is available on request.

## What it does

- **Coffee cup reading from photos.** The user sends three cup photos and one saucer photo. The backend finds shapes in the coffee grounds, and the app draws them on the photo as tappable marks with their meaning.
- **Card readings.** Tarot with ready-made and user-built spreads, a 65-card Katina deck and inspiration cards. The user shuffles and draws the cards; shaking the phone shuffles the deck.
- **Palm reading, dream interpretation and astrology**, each with its own guided flow.
- **Chat-style experience.** Replies stream in word by word, with a typing indicator and an optional read-aloud button.
- **Predictions.** A reading can produce dated predictions. The app schedules a local notification when one is due and asks whether it came true.
- **Symbol album.** Every symbol found in the user's cups is collected into an album of 221 symbols.
- **Social feed.** Readings can be shared anonymously or publicly, with report, block and content filtering.
- **Volunteer readers.** Members can ask other members to read their cup. Rewards use in-app tokens that cannot be bought; they are earned by playing a memory mini-game.
- **Daily extras.** A daily card, a moon-phase calendar, zodiac compatibility and a yes/no pendulum.
- **Story image export.** Any reading can be turned into a 1080×1920 image for Instagram or WhatsApp stories, with the user's name removed.
- Face ID lock, haptics, VoiceOver labels and full Turkish localisation.

## Architecture

```mermaid
flowchart LR
  A["iOS app<br/>SwiftUI · async/await"] -- "HTTPS · JSON + SSE" --> B["Cloudflare Worker<br/>REST API"]
  B --> C[("D1<br/>SQLite")]
  B --> D[("KV<br/>photo storage")]
  B --> E["Gemini API<br/>vision + text"]
  B --> F["App Store Server API<br/>JWS verification"]
  A -- "StoreKit 2" --> G["App Store"]
```

## Technical highlights

- **Two-stage photo pipeline.** A fast vision model first turns the photos into structured JSON: each symbol with its type and its outline on a specific photo. A second model writes the reading from those notes and from a curated dictionary of about 220 symbols. Codes such as `[[a1]]` in the reply are mapped back to the marks on the photos.
- **Streaming.** Server-Sent Events are read into an `AsyncThrowingStream` and rendered incrementally, with an adjustable typing speed.
- **Subscription infrastructure, switched off for launch.** StoreKit 2 on the device. On the server, App Store JWS payloads are verified with the certificate chain pinned to Apple Root CA G3, and App Store Server Notifications are handled. Pricing can be turned on later from the admin panel without an app update.
- **Security.** Session tokens are stored hashed. Per-minute and daily rate limits, origin checks, in-app account deletion and a privacy manifest are in place.
- **Moderation.** Report and block, automatic filtering of contact details in user content, a review queue in the admin panel, and an 18+ gate for the volunteer-reader feature.
- **On-device features.** The daily card is chosen with an FNV-1a hash of the user and the date. Moon phases are calculated from the mean synodic month. Zodiac compatibility uses an element table. None of these need the network.
- **Remote control.** A status endpoint lets the backend require a minimum app version or put the app into maintenance mode.

## Tech stack

| Layer | Technologies |
| --- | --- |
| iOS | Swift, SwiftUI, Observation (`@Observable`), Swift Concurrency, StoreKit 2, PhotosUI, UserNotifications, LocalAuthentication, AVFoundation |
| Backend | Cloudflare Workers (JavaScript), D1 (SQLite), KV, cron triggers |
| AI | Google Gemini API (multimodal) |
| Tooling | Xcode, Wrangler, Git |

## By the numbers

- About 13,300 lines of Swift in 41 files
- About 8,900 lines of backend JavaScript (shared platform API and reading dictionaries)
- 19 database migrations

## Privacy

- Photos and messages are used only to generate the reading. There are no ads, no tracking and no data sales.
- Users give explicit consent before anything is sent to the AI provider.
- Readings are presented as entertainment.

## Author

**Erdem Ceylan** · [airdem.xyz](https://airdem.xyz)

## License

© 2026 Erdem Ceylan. All rights reserved. See [LICENSE](LICENSE).
