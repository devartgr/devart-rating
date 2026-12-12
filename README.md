# DevArt Rating for Joomla

Independent star ratings for Joomla 6 articles (and multi-context DevArt hosts),
designed for production sites that need guest email OTP, optional anonymous
article voting, soft host ACL, SSR aggregates, and Cloudflare-friendly behaviour.

![Joomla](https://img.shields.io/badge/Joomla-6.x-blue)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-green)
![Release](https://img.shields.io/badge/Version-1.1.1-orange)
![License](https://img.shields.io/badge/License-GPLv2%2B-red)

---

## Overview

DevArt Rating is a Joomla 6 package with:

- `com_devartrating` — administrator component + site vote / OTP / aggregate APIs
- `plg_content_devartrating` — article stars UI (gated by `enable_articles`)
- `plg_extension_devartrating` — Options ↔ Settings params merge
- `plg_user_devartrating` — user delete cleanup
- `plg_privacy_devartrating` — Privacy export / remove
- `plg_task_devartrating` — scheduled OTP / session / IP-hash cleanup
- `mod_devartrating_top` — top-rated list module (one host context)

Ratings are keyed by `context` + `item_id` so articles ship first and Events /
Business / Video / Documents / Gallery / Shop can attach without schema forks.
Host products stay thin: Rating owns ACL, OTP, storage, and markup.

The extension targets Joomla 6, PHP 8.3+, Full Page Cache, and Cloudflare.
It replaces native Joomla article vote (`plg_content_vote` / `#__content_rating`)
and does not hard-depend on Article Tools or DevArt Comments.

---

## Version 1.1.1

DevArt Rating **1.1.1** expands packaging and hardens frontend language loading
and session recovery on top of the first public **1.1.0** line.

### Highlights

- Packaged languages expanded to **15** (parity with other DevArt apps):
  `en-GB`, `el-GR`, `fr-FR`, `de-DE`, `es-ES`, `it-IT`, `pt-BR`, `cs-CZ`,
  `nl-NL`, `pl-PL`, `ru-RU`, `uk-UA`, `ja-JP`, `tr-TR`, `zh-CN`
- Settings → Delivery / cache: plain-language note that switches with Aggregate
  delivery (`ssr_snapshot` vs `shell_json`)
- Site language INI parse fixes for the eight new packs (`OTP_MAIL_BODY` single
  line with literal `\n`); `validate.php` guards against unparsable `.ini` files
- `site.js`: one fetch redirect retry for all POST tasks on expired session
  (`Session::checkToken`), matching 1.0.47; no retry on `!ok` / non-JSON
- Continues 1.1.0 product surface: article stars, guest OTP, optional anonymous
  voting, soft hosts, themes/templates, admin Tools, top-rated module

### Requirements

- Joomla 6.0+
- PHP 8.3+

### Safe update

Install or update using the full `pkg_devartrating` package only. Safe update
from **1.1.0** (and late `1.0.x` development builds).

---

## Requirements

- Joomla 6.0+
- PHP 8.3.0+
- MySQL / MariaDB with utf8mb4

No Joomla 3/4/5 or PHP 8.2-and-below compatibility.

---

## Installation

1. Download:

   `pkg_devartrating_v1.1.1.zip`

2. Open Joomla administrator.

3. Go to:

   `System → Install → Extensions`

4. Upload and install the package.

5. Open:

   `Components → DevArt Rating → Settings`

6. Enable articles (`enable_articles`) and configure voting / guest OTP /
   captcha as needed.

7. Optionally place **DevArt Rating - Top rated** in a module position.

Keep host `enable_*` switches Off until the matching thin host plugin is
installed and pair-QA passes.

---

## Updating

DevArt Rating uses the standard Joomla update system.

Before updating a production website:

- Create a complete backup
- Test on staging
- Verify registered vote, guest OTP, and (if enabled) anonymous article voting
- Clear page cache / CDN cache when necessary

Install or update using the full `pkg_devartrating` package only. Do not
install individual package members by hand.

Default aggregate delivery is SSR snapshot (avg/count in HTML; freshness follows
page-cache TTL). Prefer that mode for Cloudflare / Full Page Cache sites.

---

## Download

Latest release:

`pkg_devartrating_v1.1.1.zip`

GitHub releases:

https://github.com/devartgr/joomla-devart-rating/releases

Direct download:

https://github.com/devartgr/joomla-devart-rating/releases/download/v1.1.1/pkg_devartrating_v1.1.1.zip

SHA-256:

`98f1e7e6f7586c5a67b666ce46780112bd3726f6c04cdae483a5bd77ffa247a0`

---

## Support

Project repository:

https://github.com/devartgr/joomla-devart-rating

Website:

https://devart.gr

Before reporting an issue, include:

- Joomla version
- PHP version
- Database type and version
- DevArt Rating version
- Registered, guest OTP, or anonymous path
- Captcha mode (if used)
- Relevant error message
- Steps to reproduce

Do not include passwords, private keys, access tokens, or other sensitive information.

---

## License

DevArt Rating is released under the GNU General Public License version 2 or later.

See the included license files for complete licensing information.

---

## Author

**Kostas Stathopoulos — DevArt**

Website: https://devart.gr
