# Reserve Intel Monitor Report

Run time: **2026-12-16T23:59:16Z**

## Source check cadence

- Checked this run: 7
- Skipped until configured interval: 4

## New potentially relevant items

### Operational Toolkit

- Source: **MyNavyHR Reserve Officer Boards**
- Type: `reserve_board`
- URL: https://www.mynavyhr.navy.mil/References/Operational-Toolkit/
- Reserve signals: RESERVE OFFICER, TAR, PROMOTION
- Category hints: Admin, Policy, Training & Readiness

**Human review required. Detection does not mean this item should be published.**

### Operational Toolkit

- Source: **MyNavyHR Reserve Officer Continuation and Retention**
- Type: `reserve_board`
- URL: https://www.mynavyhr.navy.mil/References/Operational-Toolkit/
- Reserve signals: CONTINUATION, RETENTION, TAR, RESERVE OFFICER
- Category hints: Policy, Admin, Retirement

**Human review required. Detection does not mean this item should be published.**

### Operational Toolkit

- Source: **MyNavyHR Serving on a Reserve Board**
- Type: `reserve_board`
- URL: https://www.mynavyhr.navy.mil/References/Operational-Toolkit/
- Reserve signals: RESERVE BOARD, SPOT PROMOTION, COMMAND
- Category hints: Admin, Training & Readiness

**Human review required. Detection does not mean this item should be published.**

## Source-check errors

- **Navy Reserve RESPERSMAN — RPM Acronyms** — HTTP Error 404: Not Found
- **Navy Reserve RESPERSMAN — RESPERMAN Authorization Letter** — HTTP Error 404: Not Found
- **Navy Reserve RESPERSMAN — RESPERSMAN Table of Contents** — HTTP Error 404: Not Found

## Publishing safety

IT-2D.2 is detection-only. The monitor does **not** edit `reserve-content-feed.json`.
Nothing reaches the app until it is separately reviewed and approved.

