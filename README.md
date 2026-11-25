<p align="center">
  <img src="assets/icon.png" width="120" alt="Yaad app icon" />
</p>

<h1 align="center">Yaad</h1>

<p align="center"><b>One shared app for family life and work teams.</b><br/>
Android app built solo with React Native, Expo, TypeScript and Firebase, using AI coding tools.</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-Google%20Play%20testing-C2603A?style=flat-square" />
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-2563EB?style=flat-square" />
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" />
</p>

> The source code is private because the app has real users and live backend configuration. This page shows what it does and how it was built.

---

## The problem

Families and small teams in Pakistan run their day on WhatsApp groups, sticky notes and spreadsheets. Shopping lists get lost in chat, and small businesses track staff attendance and pay by hand.

Yaad puts both into one app with two modes.

## What it does

### 🏠 Home mode
- Shared grocery, pharmacy and general lists
- Roles with different permissions: Owner, Admin, Member, Teen
- Location reminders: "you're near the pharmacy, 3 items on your list"
- Split-bill tracking

### 💼 Work mode
- Tasks with priority levels and assignment
- Org chart with real reporting lines (Boss → Manager → Staff), departments and a company directory
- Site check-in using GPS, with automatic payout calculation
- HR console, weekly leaderboards and shareable performance reports

### Across both
- Works offline and syncs when back online
- Fingerprint or face unlock
- Voice input for adding items
- Free map picker (OpenStreetMap), no paid map API

## How it's built

| Area | What's used |
|---|---|
| App | React Native + Expo, TypeScript |
| Backend | Firebase Auth and Firestore |
| Security | Firestore security rules covering roles, companies and departments, tested against local scenarios before each deploy |
| Builds | GitHub Actions + Expo EAS: type checks on every push, automated Android builds |
| Monitoring | Sentry crash reporting, verified with real events |
| Release | Completed Google Play's 14-day closed testing, including the background-location disclosure Play policy requires |

**In numbers:** 300+ commits since May 2026 · version 1.1.0 · built and maintained solo.

## How I built it

I come from 7+ years of operations work, not a computer science degree. I built Yaad with AI coding tools (Claude Code, Codex, ChatGPT), and my job was the parts AI doesn't do for you:

- **Product decisions.** Deciding what the app is for, who uses it, and what each role is allowed to see and do.
- **Testing on real devices.** Finding bugs by using the app, then working through the cause instead of patching symptoms (for example, a map crash caused by a library version, and a login loop when starting offline).
- **Shipping safely.** Security reviews before each release, fixing access-rule gaps before they reached users, and keeping secrets out of the repository.
- **Running the release.** Play Console setup, store policy requirements, closed testing with real users.

## Contact

Questions, or want a walkthrough of the app? Reach me through my [GitHub profile](https://github.com/UmairJailani) or [portfolio](https://umairjailani.github.io/).
