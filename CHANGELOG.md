# Changelog

Product change history for this repository.

## Unreleased

- Planned: Settings ID filter mode **include** (inverse of current exclude
  lists) so Rating appears only on selected article / host item IDs

## 1.1.4 — 2026-12-15

### Product

- Stop repeating “Thank you for your rating” on every star click after a vote:
  client blocks same-score / no-change re-submit; API maps idempotent
  `unchanged` to already-voted instead of VOTE_SAVED
- `api.state` / vote / OTP / anonymous unlock: reject array `item_id[]` /
  `score[]` as scalar defaults instead of TypeError HTTP 500 with path
  (audit RT-01)

### Packaging

- Empty update SQL marker `1.1.4.sql` (no schema delta)

## 1.1.3 — 2026-12-13

### Product

- Administrator Dashboard: GitHub / JED / Demo hubs and support note
  (same pattern as DevArt Support)

### Packaging

- Relicensed first-party code to GNU GPL version 3 or later (`GPL-3.0-or-later`)
- Ship the full GPL-3.0 license text in the repository, package ZIP, and every
  inner extension ZIP
- GitHub repository renamed to `devartgr/devart-rating` — update server,
  changelog, and info URLs updated
- Empty update SQL marker `1.1.3.sql` (no schema delta)

## 1.1.2 — 2026-12-13

### Product

- OTP digit CSS resists theme overrides (`input { display:block; width:100% }`)
  so the six code boxes stay in one horizontal row
- Enter inside OTP email/digit fields no longer submits a parent article/search
  form (reload was dropping visitors back to the Send step after the mail arrived)
- Keep Verify UI when the visitor re-clicks stars while a code is already pending
  (guest path choice must not call `showOtp(false)` mid-verify)
- OTP Send success advances to Verify using the OTP attempt lifecycle, not
  captcha-attempt alone (email may already have been sent)
- `verifyOtp` is single-flight: ignore further Verify clicks while running,
  disable the Verify button with `aria-busy` through otpVerify + follow-up vote
  (`finally` clears busy; `showOtp(false)` does not), and Cancel clears busy
  immediately (avoids a used-code false failure)
- During Verify + follow-up vote: keep the OTP panel open, show existing
  “Verifying…” status (`data-msg-pow`), and a CSS spinner on the Verify button
  so the two-request wait is not a blank gap

### Packaging

- Empty update SQL marker `1.1.2.sql` (no schema delta)

## 1.1.1 — 2026-12-12

### Product

- Expanded packaged languages from 7 to 15 (parity with other DevArt apps)
- Added: cs-CZ, nl-NL, pl-PL, ru-RU, uk-UA, ja-JP, tr-TR, zh-CN
- Full coverage across package, component (`admin` + `site`),
  `mod_devartrating_top`, and all five plugins
- Settings → Delivery / cache: plain-language cache explanation note that
  switches with Aggregate delivery (`ssr_snapshot` vs `shell_json`)
- Fixed site `com_devartrating.ini` for the eight new languages:
  `COM_DEVARTRATING_OTP_MAIL_BODY` is one line with literal `\n`
  (Joomla `parse_ini_file` / `INI_SCANNER_RAW`)
- `site.js`: one fetch redirect retry for **all** POST tasks when the session
  expired (`Session::checkToken` redirects before the controller runs), matching
  1.0.47; no retry on `!ok` / non-JSON; `invalid_token` retry unchanged

### Packaging / tooling

- `scripts/validate.php` rejects unparsable `.ini` files and en-GB key /
  placeholder mismatches
- Empty update SQL marker `1.1.1.sql` (no schema delta)

## 1.1.0 — 2026-12-12

First public release for Joomla 6 / PHP 8.3+.

### Product

- Star ratings (fixed 1–5 scale) for `com_content` articles, replacing native
  Joomla article vote (`plg_content_vote` / `#__content_rating`)
- Shared contract everywhere: `context` + `item_id`
- Voting paths: registered users, guest email OTP, optional anonymous article
  voting (signed cookie; captcha trio PoW / reCAPTCHA v2 / Turnstile; default Off)
- Soft progressive hosts with Settings `enable_*` (default Off; greyed when the
  host component is missing): Events, Business, Video, Documents, Gallery, Shop
- Item ID exclusions per host; article/category exclusions for content
- Appearance: DevArt themes, 14 display templates, size/icon options, SSR
  aggregate snapshots that follow page-cache TTL (Cloudflare-friendly)
- Admin: Dashboard, Aggregates, Votes, Settings, Tools (rebuild / maintenance)
- Privacy export/erase, user-delete cleanup, scheduled OTP/session/IP-hash cleanup
- Site module `mod_devartrating_top` (top-rated list for one host context)
- Packaged languages: en-GB, el-GR, fr-FR, de-DE, es-ES, it-IT, pt-BR

### Packaging

- Full `pkg_devartrating` installable package with Joomla update server +
  changelog metadata
- Empty update SQL marker `1.1.0.sql` (no schema delta for this release)
- Safe install on a new site, or update from late `1.0.x` development builds
