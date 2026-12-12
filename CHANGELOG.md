# Changelog

Product change history for this repository.

## Unreleased

- (none)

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
