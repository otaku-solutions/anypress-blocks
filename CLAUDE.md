# AnyPress Blocks: agent guide

A WordPress plugin of interactive blocks, installed on every AnyPress store and free for any WordPress site. Each block lives in `blocks/<name>/` (`block.json`, `index.js` for the editor, `render.php`, `view.js` for the page, `style.css`, `editor.css`); `anypress-blocks.php` registers them all from `blocks-manifest.php` (run `php bin/build-manifest.php` after changing a `block.json`; CI checks it). `tests/` holds the Playground check; `bin/build-zip.sh` builds the release zip.

## How blocks are built

- No build step: editor scripts are plain JavaScript on the `wp.*` globals, with an `index.asset.php` listing their dependencies. Front-end behaviour is a small `viewScriptModule` on the Interactivity API (`@wordpress/interactivity`, listed in `view.asset.php`; directives in `render.php`, `supports.interactivity` in `block.json`) that loads only where the block is used. Don't hand-roll DOM wiring the Interactivity API already does.
- Blocks save their inner blocks only and render their wrapper in `render.php`, so the wrapper markup can change without "Invalid block" errors. Changing what `save()` returns needs a deprecation.
- Styles fall back gracefully: use the theme's presets (`--wp--preset--color--base`, spacing, radius, shadow) with plain fallbacks, so blocks look right on the AnyPress theme and on any other theme. Never hard-code a brand colour.
- Block names (`anypress/<name>`) and attribute names are stable: live sites store them.
- Keep the page cheap: no jQuery, no work on pages without the block, and respect `prefers-reduced-motion`.

## Building and testing

Node 22+: `cd tests && npm ci && npm run check`. It must pass before pushing; CI runs the same check plus `php -l` on PHP 7.4, WordPress Coding Standards and PHPStan (`cd tools/qa && composer install`, then `composer phpcs` and `composer stan`; `phpcs.xml.dist`, `phpstan.neon.dist`). Add a check to `tests/blocks-check.mjs` for every new block and every behaviour you add, clicked through in a real browser at desktop and phone width.

## Releasing

Bump `Version` and `ANYPRESS_BLOCKS_VERSION` in `anypress-blocks.php`, `Stable tag` in `readme.txt` and add a changelog entry, in the same PR as the change. Merging it releases it: **Release on merge** starts the **Release** workflow (`release.yml`) when the merge raises the version, and Release tags `v<version>` and attaches `anypress-blocks.zip` and `SHA256SUMS`. Stores get a new version when the API's **Update pins** workflow moves the store template's pin to it (within the hour) and a new store template version is built, published and made production.

## Building for WordPress

Use the WordPress skills in `.claude/skills/` (list in its README): `wp-block-development` for blocks, `wp-interactivity-api` for front-end behaviour, `wp-plugin-development` for structure and security, `wp-playground` and `blueprint` for tests, `wp-plugin-directory-guidelines` before submitting to wordpress.org, `wp-performance` for speed.

## Rules for every change

- **Beads, every time.** Each piece of work gets a Beads issue in the list of the repository it changes, before it starts (check for a duplicate first). Put the id in the branch, the PR and the status, and close the issue when the PR merges or the change is live. Run `bd` in the session doing the work; the SessionStart hook in `.claude/settings.json` loads the Dolt login and sets up `.beads` from DoltHub, then `bd dolt push` syncs it. This repository's issues are in DoltHub `chowderr/anypress_blocks` (new ids `blocks-*`; issues moved here from another list keep their old ids). Each AnyPress repository has its own list. Work that also changes another repository gets an `also:<repo>` label (`api`, `plugins`, `dashboard`, `site`, `theme`, `blocks`, `fluentsuite`), and a task whose epic is in another list gets `epic:<id>`. Jobs that change no code (accounts, outreach, server and shop settings) go in AnyPress Ops (`chowderr/anypress_ops`, in the obsidian-vault repository under `1. Projects/WaaS/AnyPress Ops/`).
- **Pull requests:** open them ready for review, not as drafts, so CI runs. Merge a PR yourself once CI is green and the work was asked for.
- **No "WPCS" wording.** The old platform is gone. Say "the AnyPress API" or "the API's key and secret login". Don't add the word anywhere.
- **Public docs are for users.** READMEs and `readme.txt` explain how to use the plugin. Internal notes (server and Coolify ids, Beads, deployment steps) go in the obsidian-vault repository under `1. Projects/WaaS/`. Never put how or why AnyPress started in public copy.
- **Official SDKs, always.** Call every outside service through its official SDK or library and configure it to fit (custom storage, base URL, options), rather than writing the HTTP calls by hand. Read the SDK's options before deciding it doesn't fit. Only where no official SDK exists, write the client yourself and say so in the PR.
- **Verify before claiming.** Check npm, wordpress.org or the official docs before calling a version or spec "the latest", and check a fix on the running system before calling it fixed.
