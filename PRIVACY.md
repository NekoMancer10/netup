# Nekonect privacy policy

Last updated: December 11, 2026

Nekonect is a VPN client for Android that routes your traffic through free public proxies, or through the Tor network. This page explains what Nekonect does with data. In short: **Nekonect has no server of its own, no accounts and no analytics. We do not collect, store or sell any data about you.**

## What Nekonect does not do

- No sign-up, no account, no e-mail, no phone number.
- No analytics or crash reporting in the app. Ads are described in the Advertising section below.
- No server operated by us. Nekonect cannot send us your traffic, your IP address or your browsing history, because there is nowhere to send it.
- No logs of the sites you visit.

## Where Nekonect connects (the app itself)

The app makes only these connections of its own. Your own traffic goes only to the proxy or Tor route you chose.

| Address | Why | How |
|---|---|---|
| Public proxy lists: `raw.githubusercontent.com`, `cdn.jsdelivr.net`, `api.proxyscrape.com`, `proxylist.geonode.com`, `free-proxy-list.net`, `www.sslproxies.org` | Download lists of free proxies | Normal mode: directly. Stealth mode: through Tor only |
| The proxies themselves, `1.1.1.1`, `ipinfo.io` (through the proxy) | Check that a proxy works and which country it is in | Through the proxy being tested |
| `ipinfo.io` | Show your current IP address on the main screen | Normal mode: directly. Stealth mode: not used |
| Tor network and Tor bridges, `bridges.torproject.org` (through Tor) | Stealth mode, and downloading app updates | Encrypted Tor connection |
| `github.com`, `cdn.jsdelivr.net` (through Tor) | Check for and download Nekonect updates | Always through Tor with a bridge |
| Adsterra ad servers (domains change; set in the signed update file) | Show banners and the "Support the developer" page | Directly, outside the VPN. Not in stealth mode |

You can verify this list yourself with a traffic monitor such as PCAPdroid or NetGuard.

## Important: free proxies

Free public proxies are run by unknown third parties. A proxy can see which sites you connect to and the content of unencrypted (HTTP) connections. HTTPS content stays encrypted. Do not use Nekonect for banking or other sensitive accounts over unencrypted connections.

## Data stored on your phone

- Settings and the list of recently used proxies (stored encrypted with a key kept in Android Keystore).
- Downloaded update files, deleted after the update is installed.

Nothing of this leaves your phone. Uninstalling Nekonect deletes it.

## Updates

Nekonect checks for updates through Tor. GitHub and jsDelivr see a request from a Tor exit node, not your IP address. Every update is signed: the app installs only files signed by the Nekonect developer.

## Advertising

Nekonect is free and is paid for by ads from **Adsterra** (adsterra.com). Ads can be switched on or off by a signed update file, without a new app version.

- **Banners.** A 320×50 banner marked "Ad" may appear on the Locations and Settings screens.
- **"Support the developer".** A button in Settings opens an Adsterra ad page inside the app. It may show adult (18+) ads. Pressing it is voluntary and gives no reward.
- **Real IP address.** Ads load directly from your phone, outside the VPN tunnel, because the ad network does not accept traffic through proxies. Adsterra therefore sees your real IP address, your device model and browser version (as any website does), and that the request came from Nekonect.
- **What we do not pass.** Nekonect does not pass any user ID, advertising ID, location or other personal data to Adsterra. Ad views use no cookies and no stored data between views; everything is wiped after each view.
- **Stealth mode.** In stealth mode banners are not loaded or refreshed, and the "Support the developer" button is unavailable.

Adsterra's own privacy policy applies to the ads: https://adsterra.com/privacy-policy/

## Children

Nekonect is not intended for children under 13.

## Changes

Changes to this policy are published in this repository with the app update that introduces them.

## Contact

Open an issue in this repository.
