# Reserve Intel Monitor Report

Run time: **2027-01-01T19:46:29Z**

## Source check cadence

- Checked this run: 11
- Skipped until configured interval: 0

## New potentially relevant items

### Navy Personnel Command

- Source: **MyNavyHR Reserve Officer Continuation and Retention**
- Type: `reserve_board`
- URL: https://www.mynavyhr.navy.mil/About-MyNavy-HR/Commands/Navy-Personnel-Command/
- Reserve signals: CONTINUATION, RETENTION, TAR, RESERVE OFFICER
- Category hints: Policy, Admin, Retirement

**Human review required. Detection does not mean this item should be published.**

### DFAS Military Pay Tables — source content changed

- Source: **DFAS Military Pay Tables**
- Type: `pay_tables`
- URL: https://www.dfas.mil/militarymembers/payentitlements/Pay-Tables/
- Reserve signals: DRILL PAY, BASIC PAY, AVIATION INCENTIVE PAY, BAS, ALLOWANCE
- Category hints: Pay & Benefits
- Detection: `source_changed_in_place`
- Source fingerprint: `902a04da447fbdf4f86532b2ddd09c407cfe99cec1340027cfa1497a8719df48`
- Previous fingerprint: `f3f8a2b1133c0d29cbd8a19e456fff56e435c8c80b953598cf7ee003897bd87d`

**Human review required. Detection does not mean this item should be published.**

## Official sources changed in place

- **DFAS Military Pay Tables** — https://www.dfas.mil/militarymembers/payentitlements/Pay-Tables/

These pages changed without exposing a clean new linked item. Review the official source before drafting Intel.

## Source-check errors

- **Navy Reserve RESPERSMAN — RPM Acronyms** — HTTP Error 404: Not Found
- **Navy Reserve RESPERSMAN — RESPERMAN Authorization Letter** — HTTP Error 404: Not Found
- **Navy Reserve RESPERSMAN — RESPERSMAN Table of Contents** — HTTP Error 404: Not Found

## Publishing safety

IT-2D.2 is detection-only. The monitor does **not** edit `reserve-content-feed.json`.
Nothing reaches the app until it is separately reviewed and approved.

