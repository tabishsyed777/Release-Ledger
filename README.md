# Release Ledger

**A release evidence workspace for assigning verification owners, recording outcomes, and connecting a ship decision to review notes.** Turn a Change Radar impact report into a reviewable checklist that a team can complete together.

## What it does

- Import a `change-radar-report` JSON file or explore the explicitly labeled sample release.
- Add or remove checks and assign an accountable owner to each one.
- Record `Not run`, `Pass`, `Fail`, `Blocked`, or `N/A` plus an evidence link or note.
- Track record completeness and export a portable `release-ledger-record` JSON file.
- Require every check to have an owner, a `Pass` or `N/A` outcome, and evidence before recording a ready decision.

## Run it

Open `index.html` in a current browser. There is no build step, server, account, or external service. Import the report exported by [Change Radar](https://github.com/tabishsyed777/Change-Radar), or choose **Explore sample** to see the review flow.

## Privacy and scope

The record is stored in this browser's `localStorage` until you clear it. Export the JSON file to share or preserve a release review. The sample evidence is synthetic and labeled `SAMPLE`. Evidence fields are not checked, and marking the record ready does not run tests or deploy software; it records a human decision for the release review.

Released under the MIT License.

---

## Architecture & Repository Map

```mermaid
flowchart TD
    root["Release-Ledger"]
    root --> n0["app.js: JavaScript module"]
    root --> n1["index.html: Web application entry page"]
    root --> n2["style.css: Stylesheet"]
```

## Project Overview

| Attribute | Details |
| --- | --- |
| **Repository** | `Release-Ledger` |
| **Status** | Active repository |
| **Files (tracked scope)** | 6 |
| **Primary Languages** | HTML (1), CSS (1), JavaScript (1) |
| **Tests** | None detected |
| **CI / Workflows** | Not configured |
| **License** | Present (`LICENSE`) |

## Repository Structure

| Path | Type | Files | Purpose |
| --- | --- | ---: | --- |
| `.gitignore` | File | 1 | Git ignore rules |
| `app.js` | File | 1 | JavaScript module |
| `index.html` | File | 1 | Web application entry page |
| `LICENSE` | File | 1 | License terms |
| `README.md` | File | 1 | Project documentation |
| `style.css` | File | 1 | Stylesheet |

## Quick Reference Commands

| Task | Command |
| --- | --- |
| **Local preview** | `python3 -m http.server 8000` |
