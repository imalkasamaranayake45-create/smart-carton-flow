# Smart Carton Flow Andon Control Tower

A single-file, browser-based React and Tailwind application for visualizing and operating a Smart Carton Flow / Andon control tower.

## Features

- Manual-first operational workflow with no seeded operational records.
- Optional **Auto Demo: OFF / ON** presentation mode for a deterministic 36-line floor.
- Module scope for **LC001-LC076** and shifts **Shift A** and **Shift B**.
- Four sections: **Section 1** through **Section 4**.
- Module TL, Cutting, RM Store, Quality AQL, Traveler AGV, Mechanic, Bonding, SAW, and Management views.
- Module daily targets, dispatched carton tracking, line balance, AQL decisions, traveler dispatch, and breakdown histories.
- Collapsible Management line-balance breakdown and full Dashboard notification mirroring.
- Responsive module cards, 6-bulb Andon status towers, traffic route, and AGV route animations.
- Scoped notification read state persisted in browser `localStorage`.

## Roles and PINs

| Role | PIN |
|---|---|
| Module Team Leader | `1111` |
| Cutting | `2222` |
| RM Store | `3333` |
| Quality AQL | `4444` |
| Traveler AGV | `5555` |
| Mechanic | `6666` |
| Bonding | `7777` |
| SAW | `8888` |
| Management / Dashboard | `9999` |

Operational role inboxes remain scoped by role, shift, and module as applicable. Management receives all emitted floor notifications and filters them with the shift selector.

## Manual vs. Auto Demo

The application starts with neutral idle module records and empty operational histories. Targets, packed quantities, requests, AQL outcomes, dispatches, breakdowns, and AGV state require manual interaction.

Auto Demo is **OFF** by default. Enabling it runs a presentation-only rotating simulation over `LC001-LC036` across Shift A / Shift B and all four sections. Turning it off or using Reset Demo stops the simulation immediately.

## Run locally

No build step or package install is required:

1. Open `index.html` directly in a modern browser, or
2. From this folder, run a local static server:

```powershell
python -m http.server 4173
```

Then open `http://localhost:4173/`.

## Repository contents

- `index.html` - Single self-contained application
- `README.md` - Project documentation
- `.gitignore` - Repository ignore rules
