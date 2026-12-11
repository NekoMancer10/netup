# Nekonect privacy policy

Last updated: December 11, 2026

Nekonect is a VPN client for Android that routes your traffic through free public proxies, or through the Tor network. This page explains what Nekonect does with data. In short: **Nekonect has no server of its own, no accounts and no analytics. We do not collect, store or sell any data about you.**

## What Nekonect does not do

- No sign-up, no account, no e-mail, no phone number.
- No analytics or crash reporting in the app. This version contains no advertising.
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

You can verify this list yourself with a traffic monitor such as PCAPdroid or NetGuard.

## Important: free proxies

Free public proxies are run by unknown third parties. A proxy can see which sites you connect to and the content of unencrypted (HTTP) connections. HTTPS content stays encrypted. Do not use Nekonect for banking or other sensitive accounts over unencrypted connections.

## Data stored on your phone

- Settings and the list of recently used proxies (stored encrypted with a key kept in Android Keystore).
- Downloaded update files, deleted after the update is installed.

Nothing of this leaves your phone. Uninstalling Nekonect deletes it.

## Updates

Nekonect checks for updates through Tor. GitHub and jsDelivr see a request from a Tor exit node, not your IP address. Every update is signed: the app installs only files signed by the Nekonect developer.

## Advertising (coming in a later version)

The first version of Nekonect has no advertising. Later versions will show ads. We will name the ad network here and describe what data, if any, it receives before the first version with ads is released.

## Children

Nekonect is not intended for children under 13.

## Changes

Changes to this policy are published in this repository with the app update that introduces them.

## Contact

Open an issue in this repository.
