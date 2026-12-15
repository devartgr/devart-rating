# DevArt Rating

Independent star ratings for Joomla 6 articles (and multi-context DevArt hosts),
designed for production sites that need guest email OTP, optional anonymous
article voting, soft host ACL, SSR aggregates, and Cloudflare-friendly behaviour.

![Joomla](https://img.shields.io/badge/Joomla-6.x-blue)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-green)
![Release](https://img.shields.io/badge/Version-1.1.4-orange)
![License](https://img.shields.io/badge/License-GPL--3.0--or--later-blue)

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

## Version 1.1.4

DevArt Rating **1.1.4** fixes the post-vote star UI so clicking again shows
already-voted instead of repeating “Thank you for your rating,” and rejects
array `item_id[]` / `score[]` on public API endpoints without HTTP 500.

### Requirements

- Joomla 6.0+
- PHP 8.3+

### Safe update

Install or update using the full `pkg_devartrating` package only. Safe update
from **1.1.3** / **1.1.2** / **1.1.1** / **1.1.0** (and late `1.0.x`
development builds).

## Version 1.1.3

DevArt Rating **1.1.3** moves to GPL-3.0-or-later, points update metadata at the
renamed GitHub repo `devartgr/devart-rating`, and adds Dashboard GitHub / JED /
Demo hubs (Support-style).

### Highlights

- SPDX `GPL-3.0-or-later` on manifests, PHP, JS, and asset metadata
- Full GNU GPL v3 text as `LICENSE.txt` in the repository and installable package
- Update server / changelog / info URLs use `https://github.com/devartgr/devart-rating`
- Administrator Dashboard: GitHub, JED, and Demo hubs plus a project support note
- Continues 1.1.2 OTP UX and 1.1.1 language / cache surface

### Requirements

- Joomla 6.0+
- PHP 8.3+

### Safe update

Install or update using the full `pkg_devartrating` package only. Safe update
from **1.1.2** / **1.1.1** / **1.1.0** (and late `1.0.x` development builds).

---

## Version 1.1.2

DevArt Rating **1.1.2** hardens the guest email OTP UI on themes that force
full-width inputs, and makes Verify/vote wait states safe and visible.

### Highlights

- OTP digit boxes stay horizontal against theme `input { width:100% }` rules
- Enter in OTP fields no longer submits a parent form (which dropped visitors
  back to Send after the code email arrived)
- Pending Verify UI survives re-clicks on stars / guest path choice
- `verifyOtp` is single-flight (`aria-busy` + disabled Verify through
  otpVerify and the follow-up vote; Cancel clears busy immediately)
- During Verify + vote: panel stays open with **Verifying…** and a spinner
- Continues 1.1.1 surface: 15 languages, Delivery/cache notes, INI hardening,
  all-POST session redirect retry

### Requirements

- Joomla 6.0+
- PHP 8.3+

### Safe update

Install or update using the full `pkg_devartrating` package only. Safe update
from **1.1.1** / **1.1.0** (and late `1.0.x` development builds).

---

## Requirements

- Joomla 6.0+
- PHP 8.3.0+
- MySQL / MariaDB with utf8mb4

No Joomla 3/4/5 or PHP 8.2-and-below compatibility.

---

## Installation

1. Download:

   `pkg_devartrating_v1.1.4.zip`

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

`pkg_devartrating_v1.1.4.zip`

GitHub releases:

https://github.com/devartgr/devart-rating/releases

Direct download:

https://github.com/devartgr/devart-rating/releases/download/v1.1.4/pkg_devartrating_v1.1.4.zip

SHA-256:

`f44e85355f7c505a068667d2f05df9ec647610056ba353adf5399f91857423e8`

---

## Support

Project repository:

https://github.com/devartgr/devart-rating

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

DevArt Rating is released under the GNU General Public License version 3 or later.

See the included license files for complete licensing information.

---

## Author

**Kostas Stathopoulos — DevArt**

Website: https://devart.gr

> DevArt is not affiliated with or endorsed by the Joomla! Project or Open Source Matters, Inc.
> Joomla! is a registered trademark of Open Source Matters, Inc.
