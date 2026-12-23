<p align="center">
  <img src="assets/icon.png" width="120" alt="Yaad app icon" />
</p>

<h1 align="center">Yaad</h1>

<p align="center"><b>Staff attendance and payroll for Pakistani businesses.</b><br/>
Designed and built solo by <a href="https://github.com/UmairJailani">Umair Jailani</a>, with AI coding tools.</p>

<p align="center">
  <a href="https://yaad.dpdns.org">yaad.dpdns.org</a> · <a href="https://yaad.dpdns.org/ur/">اردو</a> · <a href="https://yaad.dpdns.org/app">Console</a>
</p>

> The source code is private. This page shows what Yaad does and how it was made. © 2026 Umair Jailani, all rights reserved. Nothing here may be copied or reused without written permission.

![Yaad website](assets/screens/website-home.jpg)

## The problem

Small businesses in Pakistan track staff with paper registers, fingerprint machines and WhatsApp. Attendance gets disputed, leave gets lost in chat, and payroll is worked out by hand at the end of the month.

## What Yaad does

**Staff use the Android app.** It checks them in when they reach a work site, by GPS or the site's Wi-Fi, and out when they leave. There's no clock-in button to forget. Home shows at a glance whether you're checked in, where, and since when, plus today's tasks, your shifts, your requests and your payslips.

**Managers and HR use the web console.** They see who's on site, plan shifts, approve leave and requests, run monthly reviews, and turn real hours into payslips. Visits that look wrong (fake GPS, a rough reading, a late check-out) wait for a manager's OK before they count.

**Families use home mode**, in the same app: shared lists with roles for each person.

| Phone app | Console |
|---|---|
| ![Phone home](assets/screens/phone-home.png) | ![Attendance](assets/screens/console-attendance.jpg) |
| ![Payroll](assets/screens/console-pay.jpg) | ![Requests](assets/screens/console-requests.jpg) |

The website has pages for staff attendance, payroll software for Pakistan, shift scheduling, fake-GPS attendance, pricing, and an Urdu home page.

![Attendance page](assets/screens/website-attendance.jpg)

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
- **Testing in the real world.** For example, I walked out of a test site on a cold night, three times, until the cause of a late check-out was found in the phone's own logs: the phone maker freezes apps in the background. The fix, being tested now, checks people out the moment they leave the site's Wi-Fi.
- **Shipping safely.** A code and security review before each release, access rules tested against real scenarios, and no secrets in the code.
- **Running the release.** Play Console setup, store policies, closed testing with real users.

## Contact

Want a walkthrough? Reach me through my [GitHub profile](https://github.com/UmairJailani) or [portfolio](https://umairjailani.github.io/).
