# link-skipper-domains

Domain list for the Link Skipper browser extension (countdown and interstitial pages of link shorteners).

`domains.json` format:

```json
{ "version": 1, "updated": "2026-11-29", "hosts": ["example-short.com", "another.link"] }
```

- `hosts`: plain hostnames only (no scheme, no path). Subdomains match automatically.
- Raise `version` when you change the list.
- The extension reads this file from its second list URL box:
  `https://raw.githubusercontent.com/RED1MOOD/link-skipper-domains/main/domains.json`

The list only tells the extension where to speed up countdowns. It does not touch login pages, paywalls or captchas.
