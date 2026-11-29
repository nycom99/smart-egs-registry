# Smart EGS Registry v4.0

A free, offline registry for emergency general surgery programs. One HTML file, no network connections.

- **Page and guide:** [egsminute.com/registry](https://www.egsminute.com/registry)
- **Live demo (300 sample patients):** [nycom99.github.io/smart-egs-registry/demo/](https://nycom99.github.io/smart-egs-registry/demo/)
- **Download:** [Smart-EGS-Registry-v4.0.zip](https://github.com/nycom99/smart-egs-registry/releases/download/v4.0/Smart-EGS-Registry-v4.0.zip) (ZIP, 267 KB)
- **License:** [Creative Commons BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Free to use and change for your own program: credit The EGS Minute, and do not sell it.

Built November 28, 2026, by The EGS Minute.

## What it does

The registry runs in Microsoft Edge or Google Chrome on Windows or Mac. It tracks every emergency general surgery case from ED arrival to 30-day outcome:

- Case entry with date and time checks
- Core and Below-the-Line diagnoses
- Method of arrival, with your own lists of EMS agencies and referring hospitals
- Level 1 activations and missed Level 1 activations
- 30-day outcomes and a closeout queue
- Weekly and monthly reports, saved as PDF

It saves every change to an Excel file in a folder you choose and keeps daily backups. It has no free-text fields. It does not track M&M or Clavien-Dindo.

## Screenshots

All three screenshots show demo data. No real patient appears in them.

![Reports tab for October 2026 with tiles for cases, operative rate, Level 1, morbidity, deaths, timing medians and length of stay](screenshots/registry-01-monthly-report.png)

*The monthly report: volume, timing medians, outcomes and arrival, filtered in one click (demo data).*

![Case entry screen with the Method of Arrival help box open](screenshots/registry-02-case-entry-help.png)

*Every field has a ? button that explains it (demo data).*

![Needs Closeout tab listing open records with discharge dates, days since discharge and diagnoses](screenshots/registry-03-closeout-queue.png)

*Open records discharged more than 30 days ago wait here to be closed out (demo data).*

## Files in this repository

| File | What it is |
|---|---|
| `src/egs_registry_v4.html` | The registry, for real cases after your hospital approves it |
| `src/egs_registry_v4_DEMO_300_patients.html` | A practice copy with 300 sample patients |
| `docs/Smart-EGS-Registry-User-Manual.pdf` | Step-by-step manual, data dictionary and report definitions |
| `docs/Smart-EGS-Registry-IT-Privacy-Review.pdf` | One page for your IT and privacy offices |
| `docs/IT-request-email.txt` | An email you can send to ask for approval |
| `demo/index.html` | The live demo that GitHub Pages serves |
| `SHA256SUMS.txt` | Checksums to confirm no file was altered |
| `LICENSE.txt` | Creative Commons BY-NC 4.0 |

The release ZIP holds the two registry files, the two PDFs, the request email, the checksums and the license in one folder.

## Getting started

1. Send the IT and Privacy Review Sheet and the request email to your IT and privacy offices.
2. Ask IT for an approved network folder for the registry.
3. Copy `egs_registry_v4.html` into that folder and open it in Microsoft Edge or Google Chrome.
4. Follow "1. First-time setup" in the User Manual.

Practice first with the demo file. It keeps its data separate from the real registry. Never enter real patient information in the demo.

## Verify a file

Each release lists a SHA-256 checksum for every file in `SHA256SUMS.txt`. On Windows, open Command Prompt in the folder that holds the file and type:

```
certutil -hashfile egs_registry_v4.html SHA256
```

The result should match the line for that file in `SHA256SUMS.txt`. On a Mac, use `shasum -a 256 egs_registry_v4.html`.

| File | SHA-256 |
|---|---|
| `Smart-EGS-Registry-v4.0.zip` | `f92807a7cef2991ba3635462cf3261ff3e3dea718add910a7885e18627f126bb` |
| `egs_registry_v4.html` | `c278d0d23364be65167adaa451ec331d31528851f527d3c87a93101e48c8ed0a` |

## Security

This is a summary of the IT and Privacy Review Sheet in `docs/`.

- **No network.** The registry file sets a Content-Security-Policy of `default-src 'none'` with no `connect-src`. The browser blocks every fetch, upload, websocket, image, font and form post. To check: open the file, press F12, choose the Network tab and use the registry. No requests appear.
- **No outside code.** All program code is inside the one file and can be read in any text editor. It uses no third-party libraries, no cookies and no analytics.
- **No free text.** Pick lists, numbers and dates only. It stores no names, medical record numbers, account numbers, birth dates or addresses. A Study ID links each case to the patient only in the hospital's own system.
- **What it stores.** Age, sex, method of arrival, EMS agency, referring hospital, dates and times, diagnoses, procedures, staff surgeon names and 30-day outcomes. Because it holds dates, the data is PHI under HIPAA (a limited data set).
- **Where data is kept.** An Excel file in a folder the user chooses, a Backups subfolder, and the browser's own storage on that workstation. The registry does not encrypt files itself. It relies on the hospital's drive permissions, workstation encryption and access controls.
- **No vendor access.** The author never receives, hosts or can see registry data.

Your hospital's IT and privacy offices decide where the registry may be stored and who may use it.

## About the live demo

`demo/index.html` is the 300-patient demo with folder saving, import and save reminders turned off. A red bar at the top says it is a demo. Nothing typed into it leaves the browser.

## License

Copyright (c) 2026 RC Surgical Consulting. Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Provided as-is, without warranty of any kind. See `LICENSE.txt`.

The EGS Minute is not affiliated with the American College of Surgeons.
