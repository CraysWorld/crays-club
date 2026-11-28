# CRAYS Club

CRAYS Club brings community, hospitality and member experiences together. This repository contains the Club website's original pages, navigation, language versions and public assets.

The shared Member application is developed in [crays-platform/apps/web](https://github.com/CraysWorld/crays-platform/tree/main/apps/web). Its web release composition is maintained in the private [crays-web](https://github.com/CraysWorld/crays-web) repository.

## Source navigation

- `index.html`, route directories and language directories: retained static site.
- `assets/`: original public website assets.
- `api/` and `scripts/`: retained API/capture code.
- `package.json` and `package-lock.json`: original package records.

## Development and publication

Use the existing authorised AWS development/build and release process. Older Vercel exports and `vercel.json` describe source history, not the current hosting target. Do not import this snapshot into Vercel as a new deployment or replace the selected current Club/Member release with this static capture.

The original `node scripts/mirror-craysclub.mjs` command is a capture operation, not deployment or evidence of the latest source. Preserve newer code, assets, account entry paths and the existing shared Member authentication. This documentation update did not run the mirror, build or publish a website.
