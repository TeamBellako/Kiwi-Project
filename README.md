# GrowTale

**A digital-wellbeing RPG for Android: real-world healthy habits and less screen time become progress in a fantasy adventure.**

[![Backend CI/CD](https://github.com/TeamBellako/Kiwi-Project/actions/workflows/prod-backend-workflow.yml/badge.svg?branch=main)](https://github.com/TeamBellako/Kiwi-Project/actions/workflows/prod-backend-workflow.yml)
[![Mobile CI/CD](https://github.com/TeamBellako/Kiwi-Project/actions/workflows/prod-mobile-workflow.yml/badge.svg?branch=main)](https://github.com/TeamBellako/Kiwi-Project/actions/workflows/prod-mobile-workflow.yml)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack_Compose-7F52FF?logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-deployed-326CE5?logo=kubernetes&logoColor=white)
![License](https://img.shields.io/badge/license-all_rights_reserved-lightgrey)

🌐 [growtale.app](https://growtale.app) · Status: **closed beta**

## Demo

| Daily objectives | World map | Combat |
|:---:|:---:|:---:|
| <img src="docs/screenshots/objectives.webp" width="220" alt="Daily objectives screen"> | <img src="docs/screenshots/map.webp" width="220" alt="World map with daily progress"> | <img src="docs/screenshots/combat.webp" width="220" alt="Turn-based combat"> |
| **Skill deck** | **Story events** | **Daily progress** |
| <img src="docs/screenshots/skills.webp" width="220" alt="Skill deck"> | <img src="docs/screenshots/dialogue.webp" width="220" alt="Story dialogue"> | <img src="docs/screenshots/progress.webp" width="220" alt="Daily progress"> |

## The problem

Phones constantly break attention: studying, focus and rest all get interrupted. Screen-time tools show you the numbers, but knowing the numbers rarely changes the habit, and blockers rely on restriction instead of motivation.

## What it does

GrowTale rewards what you do *off* the screen instead of punishing what you do on it.

- **Personalized start**: an onboarding personality test assigns an RPG build (Berserker, Shaman or Monk), and the player marks which apps are "good" or "bad" for them.
- **Daily real-world challenges**: sleep, exercise, focus, gratitude, disconnecting from chosen apps and more. App-usage goals are measured on-device with Android usage stats.
- **A world that grows when you disconnect**: completed challenges unlock nodes on the map of Mindveil: main and side quests, story events, wellbeing tips and fights.
- **Turn-based combat against distractions**: enemies such as the Scroll Serpent (endless scrolling) or the Slug (procrastination), fought with skill decks that recharge when you meet your goals.
- **Narrative**: branching conversations with Liria and other characters, in English and Spanish.

## My role

I'm **co-founder and CTO** of Bellako Tech. I led product discovery and execution and wrote most of the code (about 560 of the ~880 commits in this repo) across the Android app, the backend and the infrastructure. Specifically, I:

- Set up the delivery pipeline: test-driven development, GitHub Actions, Docker and Kubernetes, with every service deployed automatically from push to a ready Kubernetes rollout.
- Built the account system: JWT authentication in Spring Security, with Cloudflare in front of the cluster.
- Designed the Firebase metrics layer used to test our value hypotheses.

GrowTale is a team effort:

- **Charlie Sánchez**: narrative, art and design direction
- **Sergio Ruiz**: business
- **Roberto Díaz**: sound and music
- **Andrea Calvar** and **Ismael Ruiz**: art
- **Raquel Mas**, **Ignacio Martínez** and **David Muñoz**: engineering

## How it's built

| Layer | Stack |
|---|---|
| **Mobile** | Kotlin, Jetpack Compose, MVVM, Hilt, Room, Retrofit + Moshi, Media3, Firebase Analytics and Crashlytics, ktlint and detekt |
| **Backend** | Java 17, Spring Boot 3.5, Spring Security + JWT, Bucket4j + Caffeine rate limiting, Flyway, MySQL 8 |
| **Web** | React 19, Vite, Tailwind (landing page, work in progress) |
| **Infra** | Docker, Kubernetes (separate dev and prod namespaces), Cloudflare, GitHub Actions, DockerHub, Firebase App Distribution, Google Play |

```mermaid
flowchart LR
    subgraph Device
        APP[Android app<br/>Kotlin · Compose]
    end
    APP -- HTTPS + JWT --> CF[Cloudflare<br/>DNS · proxy · TLS]
    CF --> API
    subgraph K8S[Kubernetes cluster]
        API[Spring Boot API] --> DB[(MySQL 8<br/>Flyway migrations)]
        WEB[Web landing<br/>React]
    end
    APP -- events & crashes --> FB[Firebase<br/>Analytics · Crashlytics]

    subgraph CI[GitHub Actions]
        PR[PR: tests + lint] --> CD[Push: build & deploy]
    end
    CD -- image --> HUB[DockerHub] --> K8S
    CD -- APK, develop --> FAD[Firebase App Distribution]
    CD -- signed AAB, main --> PLAY[Google Play internal track]
```

### Key decisions

- **Automated delivery from day one.** `develop` deploys to dev and `main` deploys to prod. Each push builds, publishes and rolls out every service to Kubernetes with no manual steps, in about 45 seconds. Pull requests are gated by backend tests, Android unit tests, instrumented tests on an emulator, and detekt. Production mobile builds get a version tag, are signed and are uploaded to Google Play automatically. With a part-time team, shipping has to cost nothing.
- **A metrics layer to validate hypotheses, not just to count users.** The app sends pirate-metric (AARRR) events and logs each step of the signup funnel to Firebase. This lets us check during the beta whether people activate and come back, before investing in more content.
- **A small attack surface.** Cloudflare provides DNS, proxying and TLS, so the cluster is never exposed directly. The API is stateless (JWT) and rate-limited, and Kubernetes startup, readiness and liveness probes restart unhealthy pods.
- **Positive reinforcement over restriction** (product). GrowTale never blocks apps or shames the player. Progress comes from what you do away from the phone, and the distractions themselves become the enemies.

## Results

- In **closed beta**. Production builds ship through the Google Play internal track (latest tag: `v0.1.5`).
- An independent professional evaluation from the social-work field is available [here (PDF, Spanish)](https://growtale.app/docs/AnalisisMdm.pdf).
- Engineering: ~880 commits and 150+ pull requests since April 2025. The backend has 61 versioned database migrations and the codebase has 100+ test files across backend and mobile.

## Getting started

> Access to the private configuration (`.env` files) is required. These files are not committed.

**Prerequisites:** Docker (on Windows, Docker Desktop with WSL), JDK 17, and Android Studio for the mobile app.

1. **Create the environment files** (ask the team for the values):

   | File | Variables |
   |---|---|
   | `.env.dev` | `MYSQL_DATABASE`, `MYSQL_ROOT_PASSWORD`, `MYSQL_ENV`, `BACKEND_DB_URL`, `BACKEND_DB_USERNAME`, `BACKEND_DB_PASSWORD`, `TEAM_ROLE`, `TEAM_0X_USERNAME` / `TEAM_0X_PASSWORD` |
   | `backend/.env.dev` | `BACKEND_DB_URL`, `BACKEND_DB_USERNAME`, `BACKEND_DB_PASSWORD`, `MYSQL_ROOT_PASSWORD`, `MYSQL_ENV`, `MYSQL_DATABASE`, `JWT_SECRET` |
   | `frontend/.env.dev` | `VITE_FRONT_API_URL`, `VITE_FRONT_ENV`, `VITE_LOGGING` |

2. **Start MySQL, the backend and the web app:**

   ```bash
   # Windows (starts Docker Desktop if needed; pass "clean" to wipe volumes)
   run_dev.bat

   # Any OS
   docker compose -f docker-compose-dev.yml --env-file .env.dev up --build -d
   ```

   This exposes the API at `localhost:8080` (remote debug on `5005`), the web app at `localhost:5173` and MySQL at `localhost:3307`.

3. **Run the Android app:** open `mobile/` in Android Studio and run the `app` configuration. The API base URL is set in `mobile/app/build.gradle.kts` (`mobileApiUrl`).

4. **Run the tests:**

   ```powershell
   # All suites: backend tests, Android unit tests, instrumented tests on an emulator, detekt
   ./run_tests.ps1
   ```

   ```bash
   cd backend && ./mvnw test                          # backend
   cd mobile && ./gradlew testDebugUnitTest detekt    # Android unit tests + static analysis
   ```

## What's next

- Pilots with schools and parent associations to validate GrowTale for concentration and digital wellbeing.
- Use the closed-beta metrics to decide on the core loop and on onboarding changes.
- The first complete commercial release.

---

This repository is published only for demonstration and educational purposes. You are welcome to view the code and take inspiration from the project, but **you may not copy, modify, distribute, reuse, or incorporate any part of it into another project or product without explicit written permission**.

## License Notice

**Growtale is not open source.**

All rights reserved © 2026 Daniel Cano, Sergio Ruiz, Carlos Sánchez, Andrea Calvar, Roberto Diaz, Ignacio Martinez, Raquel Mas, David Muñoz, and Ismael Ruiz.

No license is granted to use, reproduce, modify, distribute, sublicense, or commercially exploit this codebase or any portion of it.

Unauthorized use of this repository, in whole or in part, is strictly prohibited.

For permissions or inquiries, please contact: bellakotech@gmail.com
