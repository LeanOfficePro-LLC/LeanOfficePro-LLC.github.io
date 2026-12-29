# LeanOfficePro.com website

Static site for Lean Office Pro LLC, served free by GitHub Pages. Plain HTML and one CSS file, no build step needed to publish.

| Page | Path | Why it exists |
|---|---|---|
| Home | `/` | Who the company is (Apple organization enrollment needs a working site) |
| About Us | `/about/` | Who we are, the 2028 goal, the grand plan, what we sell and our rules (every buy button links here) |
| Apps | `/apps/` | Know Your Loop (iPhone) and LeanOfficePro 5S (Windows) |
| Services | `/services/` | Consulting offer for small businesses |
| Support | `/support/` | App Store **support URL** |
| Privacy | `/privacy/` | App Store **privacy policy URL** |

## Rules

- Never push to `main`. Every change is a branch and a pull request that James merges.
- Public repo: nothing private goes here (no EIN, addresses, account numbers, keys).
- One accent color plus grays; never red and green together; meaning never depends on color alone.
- Contact address everywhere: support@leanofficepro.com.

## Going live on leanofficepro.com (not done yet)

The site is first checked at https://leanofficepro-llc.github.io. The custom domain is a separate, later step:

1. Add a `CNAME` file containing `leanofficepro.com`.
2. Change **only** the website DNS records (apex A/AAAA records to GitHub Pages, `www` CNAME to `leanofficepro-llc.github.io`). **Do not touch the MX or mail records**, so @leanofficepro.com email keeps working.
3. In repo Settings → Pages, set the custom domain and turn on **Enforce HTTPS**.
