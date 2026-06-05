# Bamboo Oracle — App Store legal pages (GitHub Pages)

Published at: **https://donalcheung.github.io/bamboo-oracle-legal/**

## App Store Connect — paste these

| Field | URL |
|--------|-----|
| **Privacy Policy URL** | https://donalcheung.github.io/bamboo-oracle-legal/privacy.html |
| **Support URL** | https://donalcheung.github.io/bamboo-oracle-legal/support.html |
| **Terms of Use URL** | https://donalcheung.github.io/bamboo-oracle-legal/terms.html |
| **Marketing URL** (optional) | https://donalcheung.github.io/bamboo-oracle-legal/ |
| **Copyright** | `© 2026 Donal Cheung` |

## One-time publish

From Terminal (creates the public **`bamboo-oracle-legal`** repo, pushes files, enables Pages):

```bash
# Sign in once (opens browser)
gh auth login

# Create repo + push + enable Pages
chmod +x docs/push-to-github.sh && ./docs/push-to-github.sh
```

If `gh` is not installed: [cli.github.com](https://cli.github.com)

Wait 1–2 minutes, then open the Privacy and Support URLs in Safari to confirm they load.

Contact email on the pages: **donal.cheung@gmail.com**
