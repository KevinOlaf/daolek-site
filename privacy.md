---
title: Privacy policy — เดาเลข (Daolek)
---

# Privacy policy — เดาเลข (Daolek)

Effective date: 18 December 2026.

This describes what the iOS app does. Where something starts with a later
version, the text names that version. It is not a description of
what Google or Apple do with data they receive; their own policies are
linked below.

## What the app itself stores

Nothing the app stores leaves the device.

The app does not send your data anywhere. Draw archives, the birth-place
list, and ranking tables ship inside the app. From version 1.0.1 the app
also downloads newer draw results and keeps them on the device; see
[Draw results](#draw-results). There is no account.

What you type for ดวง stays on this install:

- birth date (required for a chart)
- optional birth time and birth place (the place list is bundled with
  the app, not looked up on a map service)
- name
- phone digits

Those fields, and the wallet of kept ใบ, are saved only on the device.
They are not uploaded.

The tracking prompt, in Thai, says the request is so ads can be more
relevant, and that the app does not collect your birth date or ดวง.
That matches the storage above.

## What you can see and delete

You can read and change the ดวง fields in the app (ดวง). You can read
and remove kept ใบ in เดา and ตรวจ.

Deleting the app deletes everything it stored on that device: the ดวง
profile, the ใบ wallet, downloaded draw results, the remembered market
and กอง, the ads-off flag, and the last-interstitial time. There is no
server copy to erase, because none was sent.

There is no account and no export of that data from a server. What you
can access is what you can see on the device.

## Draw results

From version 1.0.1 the app downloads new results when you open it, return
to it, change ตลาด, or pull to refresh. Buying ปิดโฆษณา does not change
this. It reads them from:

- `www.glo.or.th`, the Government Lottery Office, for the Thai markets
- `raw.githubusercontent.com`, run by GitHub, for หวยฮานอย

The app asks only for results: a draw date, or the newest part of a
results file. It sends no ดวง details, no kept ใบ, no advertising
identifier and no account, and it keeps no cookies from these servers.

As with any internet request, the server receives your IP address and
basic technical details such as the app's name and version. What happens
to them there is up to whoever runs the server:

- [Government Lottery Office](https://www.glo.or.th/)
- [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)

## Children

เดาเลข is a lottery-result simulation. It is not directed at children
and is not intended for anyone under 17.

Advertising is not requested as child-directed. If you are under 17, do
not use the app. If you are a parent or guardian and believe a child
has used it, delete the app from that device.

## Advertising (Google)

If you have not bought ปิดโฆษณา, the first launch asks for advertising
consent, then for App Tracking Transparency permission, then starts
Google’s ads SDK. No ad is requested until that sequence finishes.

The SDK — not the app — then collects advertising identifiers and
device data in order to show a banner and, on some board changes, a
full-screen ad. The app declares fifty ad-network identifiers Apple
requires for that. Device ID is declared for third-party advertising.

Google may process that data on servers outside the country you are in.

Declining consent or tracking does not close the app. You still get the
app; the ads are non-personalised rather than absent.

If you are in a region that requires a privacy-options entry, ตั้งค่า
has จัดการความยินยอม, which reopens Google’s consent form.

Google’s policies (what they do with the data the SDK sends):

- [Google Privacy Policy](https://policies.google.com/privacy)
- [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites)
- [Advertising](https://policies.google.com/technologies/ads)

## Purchases (Apple)

ปิดโฆษณา is a one-time purchase. Apple handles the payment. The app
sees only whether you own it. It never sees card numbers or Apple ID
details.

Buying ปิดโฆษณา, or restoring it, stops the ads SDK from starting at
all. The consent form does not run, the tracking prompt is not shown,
and no banner or full-screen ad is created. After that purchase the
ads SDK collects nothing on this install, because it is not started.

The app remembers “ads off” on the device so a paying user does not
see a banner flash while Apple confirms the purchase at launch.

Apple’s policy: [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

## Contact

เดาเลข is published by the developer named as its seller on the app's
App Store page.

Questions about this policy or the app: open an issue at
[github.com/KevinOlaf/daolek-site/issues](https://github.com/KevinOlaf/daolek-site/issues).
See also [Support](support).
