# Nova — Website

Official website for **Nova: Space Pilot**, a hold-to-thrust space-flying game for iOS built
around piloting, fuel management, and the stardust/Hangar ship economy. Hosts the homepage,
FAQ, and privacy policy required for the App Store submission.

---

## Live site

| Page | URL |
| --- | --- |
| Homepage | https://novaspacepilot.github.io/ |
| FAQ | https://novaspacepilot.github.io/faq.html |
| Contact | https://novaspacepilot.github.io/contact.html |
| Privacy Policy | https://novaspacepilot.github.io/privacy.html |

**App Store Connect → Privacy Policy URL:** `https://novaspacepilot.github.io/privacy.html`

---

## Hosting

- **Platform:** GitHub Pages (free, HTTPS enforced)
- **Organization:** `novaspacepilot` — a free GitHub org owned from the personal account
  `philippebaier`. Deliberately hosted under the org (not the personal username) so no
  personal username appears in the public URL.
- **Repository:** `novaspacepilot/novaspacepilot.github.io`
  - The repo name matches the org so the site serves from the **root** URL
    (`novaspacepilot.github.io`) with no `/repo` path.
- **Source branch:** `main`, root (`/`) directory
- **Local copy:** `/Users/philippebaier/Documents/nova-website/`

---

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Homepage — hero, tagline, feature grid, call-to-action |
| `faq.html` | FAQ — 9 collapsible questions (gameplay, price, accounts, leaderboards, audio/haptics, devices, data, contact) |
| `contact.html` | Contact page with a form (submissions handled by Web3Forms) |
| `privacy.html` | Privacy policy — used for the App Store privacy URL |
| `styles.css` | Shared stylesheet for all pages |
| `README.md` | This file |

Plain static HTML/CSS — **no build step, no dependencies, no framework.** Just edit and push.

---

## Design

- Dark "space" theme matching the Nova app: NOVA wordmark, floating rocket, twinkling
  CSS starfield, blue / violet / amber accents (from the in-game pill buttons).
- Fully responsive (mobile → desktop); sticky top nav shared across pages.
- Footer year auto-updates via a small inline script.
- Self-contained: no external fonts, scripts, or CDN requests.

---

## Content summary

**Homepage** — positions Nova as a space-flying game built on three interlocking systems:
hold-to-thrust piloting, fuel management, and the stardust economy. Six feature cards:
hold-to-thrust piloting, fuel management, the stardust economy, 5 unlockable ships, the
hand-drawn galaxy, and Game Center leaderboards. Matches the App Store description in
`STORE.md` (in the app repo) so the listing and site tell the same story — this framing is
also what the app's 4.3(a) resubmission leans on, so keep the site and the App Store copy in
sync going forward.

**FAQ** — how to play (hold-to-thrust, fuel, stardust), what stardust/the Hangar are, cost
(free, no IAP/ads), no account required, local + Game Center score storage, leaderboard
troubleshooting, sound/haptics notes, device support (iPhone, iOS 16+, portrait), data
collection, and contact.

**Privacy policy** (accurate to the actual app):
- No personal data collected; no ads, analytics, or third-party tracking/SDKs.
- Best score stored **locally** on device.
- Scores optionally submitted to **Apple Game Center** (controlled by Apple, optional).
- No own servers; nothing transmitted to the developer.
- Sections: data not collected, on-device storage, Game Center, no third parties,
  children's privacy, data security, changes, contact.
- Maps to a clean **"Data Not Collected"** App Store privacy label.

---

## How to update the site

Edit any file, then commit and push — GitHub Pages rebuilds automatically (~1 min):

```bash
cd /Users/philippebaier/Documents/nova-website
git commit -am "Describe your change"
git push
```

Check build status:

```bash
gh api repos/novaspacepilot/novaspacepilot.github.io/pages --jq '.status'
```

---

## Contact form

The contact page uses **Web3Forms** (https://web3forms.com) to forward submissions to the
owner's inbox without exposing any email address on the site. The access key in
`contact.html` is tied to an email account, not to a domain, so the same key can be reused
across multiple sites. Submissions are labelled `from_name: "Nova Website"` so they're easy
to distinguish from other sites sharing the key. Free tier covers 250 submissions/month.

To change where messages go, generate a new key at web3forms.com and replace the
`access_key` hidden input value in `contact.html`.

## Open items / TODO

- [ ] **App Store button** — the homepage "Download on the App Store" button links to `#`.
      Replace with the real App Store URL once the app is published.

---

## Related

- App source: `/Users/philippebaier/Documents/Nova/` (SwiftUI + SpriteKit, no third-party
  dependencies; Game Center leaderboard ID `nova.highscore`).
