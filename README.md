# App Kit for web apps

> **This kit has moved.** It is now developed in [App Kit](https://github.com/OscarLawrence/app-kit), in
> [`kits/pwa`](https://github.com/OscarLawrence/app-kit/tree/main/kits/pwa), with its full history. This repository is
> archived and stays available for existing links and releases.

A small starter for installable web apps that keep their data on the device. No account, no server, no
tracking, and no request to anyone else. It comes with one example, a list of notes, which exercises everything
below. A new app starts as a copy of this repository.

The sibling kits [for Qt](https://github.com/OscarLawrence/app-kit-for-qt) and
[for GPUI](https://github.com/OscarLawrence/app-kit-for-gpui) are for native apps. This one shares the Qt kit's design roles
and working principles, but no code.

## What it does

- **Offline:** after the first visit, the app starts and works without a network.
- **Updates:** a new version is downloaded in the background and announced. The old one stays in use until the
  person agrees, even if they close and reopen the app. Nothing is offered while a note is being written.
- **Data:** a typed layer over IndexedDB with migrations. A write counts only once it is stored, and a failed one
  is shown. The browser is asked to protect the data from automatic clearing.
- **Backup:** everything in one JSON file. Import checks the whole file, shows what it replaces and asks first.
- **Screen:** a setting keeps the screen on while the app is visible, where the browser supports it.
- **Language:** German or English, following the browser. A missing German text is a type error.
- **Design:** light and dark follow the system, text follows the chosen size, touch targets are 48 px or more.

## Run it

Needs Node.js 24 or newer.

```sh
npm ci
npm run dev                                   # Development, without service worker and security policy
npm run build && npm run preview              # The real app on http://localhost:4173
npm run check                                 # Lint, types, unit tests and build
npx playwright install --no-shell chromium    # Once, for the browser tests
npm run test:browser                          # Production build in Chromium, and new images in screenshots/
```

## Try it on an Android phone

Browsers allow installing and service workers only over HTTPS or on `localhost`. An address like
`http://192.168.1.5:4173` won't do. Over USB, the phone can reach your computer as its own `localhost`:

1. On the phone, turn on USB debugging in the developer options and connect the cable.
2. Run `npm run build && npm run preview`.
3. In Chrome or Chromium on the computer, open `chrome://inspect/#devices` and allow the connection on the phone.
   Under **Port forwarding**, add port `4173` with the address `localhost:4173` and enable it.
   With `adb` installed, `adb reverse tcp:4173 tcp:4173` does the same.
4. On the phone, open `http://localhost:4173` in Chrome. In its menu, choose the entry for installing, in German
   **Installieren und Verknüpfung erstellen**, and then **Installieren**.

For everyday use, put the content of `dist/` on any static host with HTTPS. A subfolder works, too. Moving to
another address means starting with empty data, so save a backup before and load it there.

## Start an app from it

From the folder that contains `pwa-app-kit`:

```sh
mkdir my-app
git -C pwa-app-kit archive HEAD | tar -x -C my-app
cd my-app
npm pkg set name=my-app description="What it does"
npm install
git init
```

Then change:

1. `APP_ID` in `src/app/data.ts`. It names the database and the backups, so it must stay the same after release.
2. The name in `public/manifest.webmanifest` and the `<title>` in `index.html`.
3. `icons/icon.svg`, followed by `npm run icons`. The script adds `background_color` from the manifest behind the
   picture and leaves room for the shapes that Android cuts.
4. The rest of `src/app` and its tests: your data, checks, screens and German texts. `e2e/notes.ts` belongs to the
   example, `e2e/fixtures.ts` to the kit.
5. This README. Keep `AGENTS.md` and adjust it.

`src/kit` stays as it is. If a fix or something reusable comes up there, bring it back to this repository.

When data changes after release, add a migration to `MIGRATIONS`. If the backup looks different as a result,
raise its version and convert older files in `parseBackup`.

## Dependencies

Only Preact reaches the person's device. All versions are exact.

| Package            | Why                                                           |
| ------------------ | ------------------------------------------------------------- |
| `preact`           | Keeps the page in step with the data, in a few kilobytes      |
| `vite`             | Development server and production build                       |
| `typescript`       | Strict types, including the check for missing translations    |
| `@biomejs/biome`   | Lint and format in one tool                                   |
| `vitest`           | Unit tests with the same configuration as Vite                |
| `fake-indexeddb`   | Tests migrations and failed writes without a browser          |
| `@playwright/test` | Tests the production build in Chromium, and renders the icons |
| `@types/node`      | Types for the build configuration and the tests               |

The service worker, the database layer and the translations are small enough not to need a package.

## What has been verified

On 27 December 2026 on Linux, in Playwright's Chromium 161 with the profile of a Pixel 7: starting offline with the
server stopped, updating between two builds, export, import and damaged files, failed writes, both languages, light
and dark, text at 200 %, keyboard use, names for screen readers and the security policy. The unit tests check the
contrast of all color roles.

On the same day on a DOOGEE Fire 6 with Android 14 and Chrome 159, over USB with `adb reverse`: installing from Chrome's
menu, starting the installed app without the server, updating it with consent, protected storage, saving and
loading a backup, the back button, light and dark, and Android's text size setting at 130 %. The screen stayed on
past the phone's timeout, and the lock came back after leaving the app and returning.

That phone also showed what the browser tests can't:

- Without a file type filter, loading a backup first asks for permission to use the camera.
- The bar with Android's navigation buttons takes its color from the manifest, which has only one for light and
  dark. It is dark, because a light bar is glaring at night.
- Android's file picker may open on an empty list of recent files. The settings therefore name the folder.

Not verified:

- Other phones, especially ones with a notch or gesture navigation, where safe areas matter.
- The port forwarding in `chrome://inspect`, and hosting over HTTPS.
- Any screen reader. Only the names and roles it would receive were checked.
- iPhones, Firefox and Safari.
