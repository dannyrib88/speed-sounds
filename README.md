# Speed Sounds Tracker

A small iPad-friendly web app for logging phonics **speed sound** assessments and showing a pupil's progress over time. It is built for teaching assistants and teachers who assess a child on the same set of sounds week after week.

**Live app:** https://dannyrib88.github.io/speed-sounds/

- One HTML file (`index.html`): no build step, no dependencies, no server code.
- All pupil data stays **on the device**, encrypted with a PIN. The page is blocked from making any network request.
- Works offline once opened, and can be added to the iPad Home Screen so it opens like an app.

---

## Contents

- [Using the app](#using-the-app)
- [Installing on an iPad](#installing-on-an-ipad)
- [How progress is measured](#how-progress-is-measured)
- [Exports and backups](#exports-and-backups)
- [Privacy and security](#privacy-and-security)
- [Development](#development)
- [Deployment](#deployment)
- [Known limitations](#known-limitations)

---

## Using the app

Tap **?** next to the app title for a guided tour of every screen.

| Tab | What it's for |
|---|---|
| **Assess** | Start a session (dated today, editable) and log each sound. Reopen, correct or delete earlier sessions. |
| **Progress** | Stage counts, *Sounds secure over time* chart, *Sound journey* grid (with a *Raw results* view), *Milestones* log, score per session, and the **Progress report**. |
| **Pupils** | Add, rename or delete pupils. Use initials or a nickname. |
| **Sounds** | The list of sounds used in every session: add, rename, reorder, remove (removed sounds keep their history). |
| **Data** | CSV exports, encrypted backups and restore, change PIN, demo pupils, delete everything. |

### Logging a session

Each sound has two independent questions:

- **Said the sound**: ✓ Correct / ✗ Incorrect. Did the pupil say it **from the letters, without the picture card**?
- **Picture card**: ✓ Knew it / ✗ Didn't. Did the pupil recognise the picture card?

One attempt per sound per session. Tapping a selected button again clears it. Everything is saved as you tap. Sessions can have an optional note.

### Progress report

**Progress → Progress report** produces a one-page, printable summary for a chosen date range (for example, a term):

- a summary sentence, e.g. *"Over this period T.S. went from 3 to 13 of 30 sounds secure without the picture card, securing 10 new sounds."*
- stage counts at the end of the period
- the *Sounds secure over time* chart for the period
- which sounds are at each stage
- milestones in the period
- definitions of each stage

**Print or save as PDF** hides the app's controls. On iPad: tap Share in the print screen, then **Save to Files**.

### Demo pupils

**Data → Add demo pupils** adds two clearly labelled, made-up pupils with 12 weeks of generated sessions, for demonstrating the app:

- **DEMO – Steady progress**
- **DEMO – Up and down**: includes a dip after half term, to show the "forgets some weeks" pattern.

**Data → Remove demo pupils** deletes only those two pupils and their sessions. Demo pupils appear in exports and backups until removed.

---

## Installing on an iPad

iOS won't run an HTML file opened from Files, Mail, Messages or AirDrop: it shows a preview with scripts turned off. Instead:

1. Open https://dannyrib88.github.io/speed-sounds/ in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Open the app from the new icon from then on.

Records are tied to that web address and to the way the app is opened. The Home Screen icon, a Safari tab and another device each keep **separate** records. To move records, make a backup on one and **Restore** it on the other.

To pick up a new version after an update, close the app fully and reopen it. GitHub Pages can take up to 10 minutes to serve the new copy.

---

## How progress is measured

Weekly scores go up and down, so progress is measured per sound, by **stage**, using that sound's most recent assessments. Each sound moves through four stages:

| Stage | Rule (based on the last 5 times the sound was assessed) |
|---|---|
| **Secure without card** | Said correctly in at least 80% of the last 5 (4 of 5, or 3 of 3 early on) **and** correct in the most recent one. Needs at least 3 assessments. |
| **Wobbly** | Said correctly more than 20% of the time, but not secure. |
| **Picture card only** | Rarely said from the letters (20% or less), but recognised the picture card in at least 60% of its last 5. |
| **Not yet** | Anything else. |
| *Not assessed yet* | No results for this sound so far. |

The **end goal** is every sound *Secure without card*.

- **Sounds secure over time**: a stacked chart of how many sounds were at each stage after every session. A single bad week shows as a small dip rather than a crash.
- **Sound journey**: one row per sound, one column per session, coloured by stage. Faded squares mean the sound wasn't assessed in that session.
- **Milestones**: the date each sound first became secure, plus any that later *slipped* back and were *regained*. This is the written evidence.

The rules live in `stageFrom()` in `index.html` and are easy to change, for example to 5 of the last 6.

---

## Exports and backups

### CSV exports (Data tab)

CSV files open in Excel and Numbers. **They are not encrypted.**

1. **All results**: one row per sound per session, for all pupils.
   Columns: `Pupil, Date, Sound, Said the sound, Said correctly (1/0), Picture card, Knew picture card (1/0), Session notes`
2. **Grid for the selected pupil**: one row per sound, with its current stage, then two columns per session (`said`, `card`, as 1/0), and a total row.

### Backups

**Back up data (.json)** saves an **encrypted** backup, locked with the PIN in use at the time. **Restore from a backup…** asks for that PIN and replaces everything on the device.

Restore also accepts older, unencrypted backups (`.json`, or `.html` files saved by earlier versions).

On iPad and iPhone, exports and backups open the **share sheet** (Save to Files, AirDrop, Mail), because Home Screen web apps can't do normal downloads. On computers they download normally.

---

## Privacy and security

### What protects the data

| Measure | Detail |
|---|---|
| **Data stays on the device** | Records are kept in the browser's `localStorage` on the device. Nothing is sent to GitHub or anywhere else. |
| **No network access** | A Content Security Policy (`default-src 'none'; connect-src 'none'; form-action 'none'; …`) stops the page from loading or sending anything. Only the page's own inline script and styles run. |
| **Encrypted at rest** | Records are encrypted with **AES-GCM (256-bit)**. The key is derived from the PIN with **PBKDF2-SHA-256, 310,000 iterations**, with a random 16-byte salt. A fresh 12-byte IV is used for every save. |
| **Only in memory while unlocked** | Decrypted records exist only in memory. Locking discards both the key and the records. |
| **Auto-lock** | After 10 minutes without a tap, or 2 minutes after leaving the app. There is also a **Lock** button. |
| **Wrong-PIN delay** | After 5 wrong attempts, a 30-second wait that doubles with each further wrong attempt. |
| **Not indexed** | `noindex` meta tag, `robots.txt` disallow and `no-referrer`. |

### What the repository contains

Only the empty app: `index.html`, `robots.txt` and this README. **No pupil data is ever in the repository or on GitHub.** Anyone with the link can open the empty app, but they only ever see their own blank copy.

### Browser storage keys

| Key | Contents |
|---|---|
| `speedSoundsTracker.vault` | The encrypted records (pupils, sessions, sounds, settings) |
| `speedSoundsTracker.fails` | Wrong-PIN counter and wait-until time |
| `speedSoundsTracker.ui` | Last tab, selected pupil and session ids, view toggles and report dates. No names or results. |
| `speedSoundsTracker.v1` | Unencrypted records from versions before the PIN lock. Encrypted and deleted when a PIN is first set. |

### Responsibilities outside the app

- **Protect the GitHub account with two-factor authentication.** Whoever can change this repository can change the app that runs next to the data.
- **Use a device passcode / Face ID.** The data lives on the device.
- **Treat CSV exports and saved files as pupil data.** Store them where the school's data-protection policy allows.
- **Use initials or nicknames** for pupils, and check local data-protection requirements before use.

---

## Development

Everything is in `index.html`: HTML, CSS and one inline script (ES5-style JavaScript inside an IIFE). No frameworks, build tools or external files. Keep it that way: the CSP forbids loading anything external.

### Run locally

The encryption API (`crypto.subtle`) needs a secure context, so serve the file over `localhost` rather than opening it directly:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

To try the app quickly, set any PIN, then use **Data → Add demo pupils**.

### Data model

The decrypted record is a single JSON object:

```json
{
  "app": "speed-sounds-tracker",
  "version": 1,
  "savedAt": 1766160000000,
  "lastBackupAt": 0,
  "sounds":   [{ "id": "…", "label": "ay", "archived": false }],
  "pupils":   [{ "id": "…", "name": "J.S.", "created": 1766160000000, "demo": false }],
  "sessions": [{
    "id": "…", "pupilId": "…", "date": "2026-12-18", "created": 1766160000000, "note": "",
    "results": { "<soundId>": { "s": true, "p": false } }
  }]
}
```

- `s` is "said the sound" and `p` is "picture card": `true`, `false`, or absent if not assessed.
- Removing a sound sets `archived: true`, so its history stays.

Encrypted form (stored and used in backups):

```json
{ "app": "speed-sounds-tracker", "locked": 1, "iter": 310000, "salt": "<base64>", "iv": "<base64>", "ct": "<base64>" }
```

If you change the data shape, keep older records loading: existing users' data must still decrypt and render.

### Code map (inside `index.html`)

| Area | Key functions |
|---|---|
| Storage and PIN | `deriveKey`, `seal`, `unseal`, `save`, `tryUnlock`, `finishSetPin`, `lockNow`, `viewLock` |
| Screens | `viewAssess`, `viewSession`, `viewProgress`, `viewReport`, `viewPupils`, `viewSounds`, `viewData` |
| Progress logic | `stageFrom`, `stageMatrix`, `stageCounts`, `milestones`, `stageAreaSvg`, `journeyTable` |
| Files | `download` (share sheet on iOS, download elsewhere), `exportLong`, `exportGrid`, `parseBackup` |
| Help tour | `TOUR` steps, `startTour`, `applyTour` |
| Demo data | `addDemoPupils`, `removeDemoPupils` |

The UI is re-rendered from state with `render()`. Clicks, changes and form submits are handled centrally through `data-action`, `data-change` and `data-submit` attributes, mapped to the `actions`, `changes` and `submits` objects.

---

## Deployment

The site is served by **GitHub Pages** from the `main` branch, root folder. To release a change:

```bash
git add index.html
git commit -m "Describe the change"
git push
```

Pages rebuilds in about a minute. There is nothing else to deploy.

---

## Known limitations

- **No sync.** Each device and browser keeps its own records. Use backup and restore to move them.
- **A forgotten PIN can't be recovered.** *Forgot PIN?* can only erase the records and start again. Backups need the PIN they were made with.
- **Short PINs are weak against a determined attacker** who copies the browser data off the device. A 6-digit or longer PIN is recommended. The PIN mainly stops casual access.
- **CSV exports are not encrypted.**
- **Browser storage can be cleared** by the user or the operating system. Back up regularly. The header turns amber after 7 days without a backup.
- Printing and the share sheet have only been tested in desktop browsers, not on every iPad and iOS version.
