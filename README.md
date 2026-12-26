<p align="center">
  <img src="assets/icon.png" width="120" alt="Yaad app icon" />
</p>

<h1 align="center">Yaad</h1>

<p align="center"><b>Staff attendance and payroll for Pakistani businesses.</b><br/>
Designed and built solo by <a href="https://github.com/UmairJailani">Umair Jailani</a>, with AI coding tools.</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.umair.yaad"><b>Get it on Google Play</b></a> · <a href="https://yaad.dpdns.org">yaad.dpdns.org</a> · <a href="https://yaad.dpdns.org/ur/">اردو</a> · <a href="https://yaad.dpdns.org/app">Console</a>
</p>

> The source code is private. This page shows what Yaad does and how it was made. © 2026 Umair Jailani, all rights reserved. Nothing here may be copied or reused without written permission.

![Yaad on a phone and in the web console](assets/screens/banner.png)

## The problem

Small businesses in Pakistan track staff with paper registers, fingerprint machines and WhatsApp. Attendance gets disputed, leave gets lost in chat, and payroll is worked out by hand at the end of the month.

## What Yaad does

**Staff use the Android app.** It checks them in when they reach a work site, by GPS or the site's Wi-Fi, and out when they leave. There's no clock-in button to forget, and a manager can clock someone in from the console if they left their phone at home. Home shows at a glance whether you're checked in, where, and since when, plus today's tasks, your shifts, your requests and your payslips.

**Managers and HR use the web console.** They see who's on site, plan shifts, approve leave and requests, run monthly reviews, and turn real hours into payslips. Visits that look wrong (fake GPS, a rough reading, a late check-out) wait for a manager's OK before they count.

**Families use home mode**, in the same app: shared lists with roles for each person, and shopping bills split between them.

### Phone app

<p align="center">
  <img src="assets/screens/phone-home.png" width="32%" alt="Home: checked in at the main warehouse, with today's tasks" />
  <img src="assets/screens/phone-shifts.png" width="32%" alt="Shifts: the week ahead and a swap request" />
  <img src="assets/screens/phone-payslip.png" width="32%" alt="Pay: last pay and payslips line by line" />
  <img src="assets/screens/phone-requests.png" width="32%" alt="Requests: a leave request and who approved it" />
  <img src="assets/screens/phone-profile.png" width="32%" alt="Profile: score, reviews and time on site" />
  <img src="assets/screens/phone-split.png" width="32%" alt="Split the bill: who owes what at home" />
</p>

### Web console

![Today: who is at work, who is late and what needs a decision](assets/screens/console-today.jpg)

![Attendance: check-ins with place, time and hours](assets/screens/console-attendance.jpg)

![Requests: visits and shift times waiting for a manager](assets/screens/console-requests.jpg)

<sub>The people and the company in these pictures are made up, and the faces are AI-made.</sub>

The website has pages for staff attendance, payroll software for Pakistan, shift scheduling, fake-GPS attendance, pricing, and an Urdu home page.

## How it's built

| Area | What's used |
|---|---|
| Phone app | React Native and Expo, TypeScript |
| Console and website | The same codebase built for the web, on Cloudflare Pages |
| Data | Firebase Auth and Firestore, with access rules for every role, tested before each deploy |
| Server jobs | A Cloudflare Worker for payments (Paddle, Google Play), PIN sign-in and team rosters |
| Builds | Expo EAS for Android |
| Monitoring | Sentry crash reporting |

**In numbers:** about 600 commits since May 2026 · version 1.1.0 · built and maintained solo.

## How I built it

I come from 7+ years of operations and legal admin work, not a computer science degree. I built Yaad with AI coding tools (Claude Code, Codex, ChatGPT). My job was the parts AI doesn't do for you:

- **Product decisions.** What the app is for, who uses it, and what each role can see and do.
- **Testing in the real world.** For example, I walked out of a test site on a cold night, three times, until the cause of a late check-out was found in the phone's own logs: the phone maker freezes apps in the background. Now the server wakes the app to check. On a later walk it checked me out and back in without my opening it.
- **Shipping safely.** A code and security review before each release, access rules tested against real scenarios, and no secrets in the code.
- **Running the release.** Play Console setup, store policies, closed testing, then the public release on Google Play in December 2026.

## Contact

Want a walkthrough? Reach me through my [GitHub profile](https://github.com/UmairJailani) or [portfolio](https://umairjailani.github.io/).
