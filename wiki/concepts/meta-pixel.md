---
type: concept
title: "Meta pixel"
product: finfluencer-trade
project: finfluencer-tracker
created: 2026-12-03
updated: 2026-12-03
tags: [meta-ads, pixel, conversion-tracking, consent, marketing]
---

# Meta pixel

## Definition

Browser Meta pixel on `https://finfluencers.trade` so a Meta campaign can bid on a completed registration.

- **Sign up** is `CompleteRegistration`, once per new account, from `AuthCallback.maybeTrackSignUp`. The same function fires GA4 `sign_up`. A listed internal account skips Meta. The event carries no email, account id, or click id.
- **Page view** is sent by `fbevents.js` on history changes. The app does not queue `PageView` itself, and it does not install the `<noscript>` image. `autoConfig` is off.
- **Consent** uses the same gate as the Reddit and X pixels (`isRedditPixelAllowed`). Production host only. A stored advertising decline never installs `fbq` and never requests `fbevents.js`. With no stored choice, the pixel loads outside the EEA and stays off in the EEA or when the region is unresolved.
- **Hosts that stay dark:** `localhost`, `127.0.0.1`, `*.vercel.app`, and `preview.*`.

Pixel ID `1560676719158810`. Dataset `finfluencers.trade`, in the Botastico OÜ Meta business portfolio, supplied 2026-11-23. The id is a constant in `src/lib/metaPixel.ts`, not a `VITE_*` variable.

## Relevance

Same signup moment and advertising cookie category as [[concepts/reddit-ads-conversion-tracking]] and [[concepts/google-ads-conversion-tracking]]. There is no Conversions API. Andres did not create a token, and Meta's automatic server connection was left off. A signup whose browser never loads `fbevents.js` is not retried from the server. The token, if one is created later, stays out of git.

There is no Meta ad account, budget, or spend in this install. An account and any spend still need Andres's OK. Google Ads campaign and ad-group ids on sign-up rows are still open, and that spend still waits on them.

On 2026-12-03, `finfluencers.trade` with advertising consent stored requested `fbevents.js` and the pixel config. The development preview, with the same consent stored, did not. The check did not complete a registration, so it did not send `CompleteRegistration`. Meta Events Manager was not opened. GA4 recorded 32 `sign_up` events on `finfluencers.trade` from 2026-11-24 through 2026-12-03. Those share the registration function. That count is not a Meta event count.

`/privacy` names Meta as a conversion-measurement recipient and says the app does not send Meta an email or an account id.

## Which projects use it

- [[projects/finfluencer-tracker]] — installed 2026-11-23 (`d740d13`); PageView left on 2026-11-30 (`ab6a997`); wrapped 2026-12-03

## Related pages

- Permanent doc: [meta-pixel.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/meta-pixel.md)
- [[projects/finfluencer-tracker]]
- [[products/finfluencer-trade]]
- [[concepts/reddit-ads-conversion-tracking]]
- [[concepts/google-ads-conversion-tracking]]
- [[synthesis/gtm-growth]]
