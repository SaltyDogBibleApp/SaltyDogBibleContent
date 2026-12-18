# Reserve Intel Monitor Report

Run time: **2026-12-18T05:12:29Z**

## Source check cadence

- Checked this run: 7
- Skipped until configured interval: 4

## New potentially relevant items

### RESPERSMAN 1160-010

- Source: **Navy Reserve RESPERSMAN**
- Type: `reserve_guidance`
- URL: https://www.navyreserve.navy.mil/Portals/35/RESPERSMAN 1160-010  CH-12 9DEC2026.pdf
- Reserve signals: Curated source change
- Category hints: Policy, Training & Readiness, Admin, Pay & Benefits
- Detection: `new_linked_document`
- Source fingerprint: `88a2f77494146111764f2e828974070fcec00c5d66790f4f0666fbbc225b95ab`

**Human review required. Detection does not mean this item should be published.**

## Source-check errors

- **Navy Reserve RESPERSMAN — RPM Acronyms** — HTTP Error 404: Not Found
- **Navy Reserve RESPERSMAN — RESPERMAN Authorization Letter** — The read operation timed out
- **Navy Reserve RESPERSMAN — RESPERSMAN Table of Contents** — HTTP Error 404: Not Found

## Publishing safety

IT-2D.2 is detection-only. The monitor does **not** edit `reserve-content-feed.json`.
Nothing reaches the app until it is separately reviewed and approved.

