# My Time Sheet

Personal attendance + salary tracker. Runs entirely in the browser: all data lives in
`localStorage` on the device, nothing is sent to a server.

## Use it

Open the GitHub Pages URL and add it to your home screen (it is an installable PWA and works offline).

- **iPhone / iPad:** Safari → Share → *Add to Home Screen*.
- **Android:** Chrome → ⋮ menu → *Install app*.

## Features

- Salary cycle (start day / end day), e.g. 21 → 20.
- Per-day status: present (+ late-night allowance, + transport allowance, optional hours), annual leave, unpaid absence, official holiday.
- Live totals: base after absence deduction, late allowance, transport allowance, total.
- Annual leave balance, cycle progress.
- Backup: export / import JSON from the settings sheet.
- Offline support through a service worker.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (UI + logic, single file) |
| `manifest.webmanifest` | PWA metadata |
| `sw.js` | Service worker / offline cache |
| `icons/` | App icons |

## Data format

```json
{
  "version": 1,
  "settings": { "base": 5000, "late": 75, "transport": 60, "leave": 12, "startDay": 21, "endDay": 20 },
  "months": { "2026-12": { "days": { "2026-12-28": { "type": "present", "late": true, "transport": true, "hours": 8 } } } }
}
```

Backups exported by the original `Salary Tracker` page can be imported as well.
