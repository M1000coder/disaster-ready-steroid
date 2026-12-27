# 🧭 Disaster Ready Steroid

**Water, food and power counted before you need them.**

Built for households, carers and neighbourhood groups: twelve calculators that answer in seconds, plus a local **Kit & contacts checklist** board for the real follow-through — in one file, entirely in your browser, with no account and nothing uploaded.

![Disaster Ready Steroid](assets/hero.svg)

## Why it helps

Big platforms bury simple questions behind sign-ups and subscriptions. Here the number you need is one tap away, your inputs never leave your device, and the board remembers what you decided to do next.

## How it works (the proof)

Every tool shows its inputs with editable assumptions — factors, rates and prices are fields, not hidden constants — and recomputes live from standard formulas. Favourites, copyable summaries and JSON import/export are built in; the board persists in localStorage on this device only. The same formulas are exercised by automated tests (`node tests/test.js`), including that each result actually reacts when its first input changes.

## Try it in 60 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/disaster-ready-steroid/

Pick a tool, replace the example numbers with yours, read the result, then add one entry to the Kit & contacts checklist board (for example: Water stored / garage shelf).

## The 12 tools

- **Water to store** (L) — fields: People, Days, Litres per person/day
- **Food cover from stored calories** (days) — fields: Stored calories (kcal), People, kcal per person/day
- **Kit completeness** (% ready) — fields: Items ready, Items on list
- **Battery runtime** (hours) — fields: Battery (Wh), Load (W)
- **Solar recharge time** (hours of sun) — fields: Battery (Wh), Panel (W), Efficiency (%)
- **Cash reserve target** (€) — fields: Daily essentials (€), Days
- **Medication cover** (days) — fields: Doses stored, Doses per day
- **Evacuation fuel range** (km) — fields: Fuel in tank (L), Consumption (L/100km)
- **Generator fuel cover** (days) — fields: Fuel stored (L), Use (L/hour), Hours run per day
- **Pet food cover** (days) — fields: Pet food stored (kg), Use per day (kg)
- **Document copies ready** (%) — fields: Documents copied, Documents needed
- **Check-in contacts each** (contacts/person) — fields: People on contact list, Household members

## Honest limits

- Follow your local authorities' guidance first — needs differ by hazard, climate, health and household. This counts supplies, it is not an official plan.
- Local-first means no shared multi-user sync, no payments and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load. Avoid storing sensitive personal details in the board.

## Run the tests

```bash
node tests/test.js
```
