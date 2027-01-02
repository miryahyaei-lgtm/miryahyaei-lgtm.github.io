# یک سال خرد | A Year of Wisdom

A bilingual Persian/English daily reflection app. The current preview contains 63 original days; the remaining curriculum is intentionally unavailable until written and reviewed.

## Use

Open `index.html` in a modern browser or visit the project's GitHub Pages deployment if enabled. Use Previous/Next or the prepared-day number control to move among available entries. Days 64–365 remain locked until their content is written and reviewed. Use the language control to switch between Persian (RTL) and English (LTR). Save a note to mark the current day complete.

## Journal privacy and storage

- Journal notes, completion state, and the selected day are stored in the browser's `localStorage` on the current device and browser profile.
- There is no account, cloud sync, or server upload of journal notes.
- Clearing browser/site data, using private browsing, changing browser profiles, or changing devices can make local notes unavailable.
- Anyone with access to the same browser profile may be able to read local notes. Avoid storing highly sensitive information on a shared device.
- Browser storage can be disabled or run out of space; keep an external backup if the notes matter.

## Backup and restore

Use **Export journal backup** in the journal panel to download a JSON file. The file includes the app identifier, schema version, export time, selected day, completed day IDs, and journal note entries. Keep the file somewhere private and secure.

To restore, choose **Restore backup** and select a JSON file exported by this app. The app validates the identifier, schema, note keys, value types, size limits, and day IDs before writing. Restore merges completion IDs and notes; if a note key already exists, the imported value replaces it. The selected day is restored only if it is available in the current app version. A malformed file is rejected. Export a fresh backup before restoring if you want to preserve the current state separately.

The JSON file is readable text and is not encrypted. Protect it like a personal journal.

## Development and deployment verification

This is a static HTML/CSS/JavaScript app with no build step. After changes, check:
1. JavaScript syntax and browser console errors.
2. Persian RTL and English LTR rendering.
3. Day navigation at the first and last available entries.
4. Save, reload, and per-day note persistence.
5. Export and restore using a disposable test profile and a deliberately malformed JSON file.
6. Keyboard focus, button labels, and narrow-screen layout.

GitHub Pages publishing must be configured for the repository's publishing branch or a GitHub Actions workflow. After pushing, use the repository's **Settings → Pages → Visit site** link and inspect the Actions deployment run. A push may take several minutes to appear; do not infer a successful deployment from a successful Git commit alone. See [GitHub's Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

## Editorial note

Daily entries are independently written. The Daily Stoic by Ryan Holiday and Stephen Hanselman is listed only as optional further reading; its text, sequence, and exercises are not reproduced here.


## Current content status (2 January 2027)

The app currently includes 63 original bilingual daily entries. Days 64–365 remain locked until both language versions and all practice elements have been written and reviewed. The latest content increment is recorded in the roadmap.
