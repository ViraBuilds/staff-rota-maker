# Staff Rota Maker

A free, offline-first weekly staff rota and schedule maker that runs completely in your browser. No sign-up, no server, no subscription.

**Live demo:** <https://virabuilds.github.io/staff-rota-maker/>

## Who it's for

Built for small independent teams — hair & beauty salons, cafés, bakeries, barbers, and small retail shops — that just need to plan a Mon–Sun week, check hours and daily coverage, print a clean sheet for the back room, or paste the rota into WhatsApp.

## Why this exists (price comparison)

Many small shops only need a weekly schedule grid, not full HR/payroll suites:

- **Deputy Lite** is $5.50/user/month with a $30/month minimum, and admins count as users — so even a 4-person salon pays the $30 minimum.
- **When I Work** is $2.50–$5/user with no free plan.

Staff Rota Maker is free, needs no account, and keeps all data in your own browser (`localStorage`).

## Features

- Week starting date picker (defaults to the current week's Monday) with Mon–Sun columns and dates
- Add / remove / rename staff, with optional roles (e.g. stylist, barista)
- Clearly labelled fictional sample rota on first visit, with one-click **Clear / start blank**
- Per person × day: shift start + end time or **Off**, optional unpaid break minutes, quick presets (9–5, 10–6, 8–4, 12–8, Off)
- Weekly hours total per person (breaks deducted), total scheduled hours, and per-day staff coverage counts
- Inline validation: end must be after start; invalid shifts are flagged and excluded from totals — never silently wrong
- **Copy this week to next week** (advances 7 days, keeps shifts), clear week, autosave to `localStorage`
- **Print / Save as PDF**: A4 landscape-friendly print layout with editor controls hidden
- **Copy as WhatsApp text**: plain-text week summary ready to paste into WhatsApp/Telegram, with copied confirmation
- **Shareable read-only link**: rota encoded in the URL hash (`#r=...`); opens a clean read-only view with a "Start your own copy" button
- **JSON export/import** backup
- Accessible (labels, `aria-live` confirmations, visible focus), keyboard-friendly, and mobile-friendly at 390px with no horizontal page overflow (the grid scrolls inside its own container)

## How to use

1. Open the [live demo](https://virabuilds.github.io/staff-rota-maker/) — or download this repo and open `index.html` in any modern browser. No build step, no dependencies, works offline after load.
2. Pick the week starting date, edit staff names/roles, and set each day's shift (or use a preset).
3. Check the hours totals and daily coverage at the bottom of the grid.
4. Print it, copy it as WhatsApp text, or share the read-only link with your team.
5. Use **Copy to next week** to roll the rota forward, and **Export JSON** for a backup.

## Honest limits

This is deliberately a simple weekly grid, not a workforce platform:

- No clock-in / time tracking
- No shift swaps or time-off requests
- No payroll
- No notifications or reminders
- Single browser only: data lives in that browser's `localStorage` (clearing site data deletes it — export a JSON backup)
- The share link is a snapshot, not live sync: edits after sharing are not reflected in an already-sent link

## Donate

If this saved your shop a subscription, tips are welcome:

- **TON:** `UQAdlJHWw-2wkhmYEQDVb-bfsNdwKEFfF5T4MtuBSw5GJrdD`
- **EVM:** `0xf38cAF0757B611fD625cA2c392b24D79025D62c9`

## License

[MIT](LICENSE) © 2026 ViraBuilds
