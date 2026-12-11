# Nekonect

Nekonect is a free VPN client for Android. It finds working free public proxies and routes your phone's traffic through them, or through the Tor network.

- No account, no server of our own, no analytics. See [PRIVACY.md](PRIVACY.md).
- Updates are signed and downloaded through Tor.
- Android 7.0 or newer.

## Install

1. Download `Nekonect-<version>.apk` from [Releases](../../releases/latest).
2. Open it on your phone and allow installing from your browser or file manager.
3. Check the file (optional, see below).

Android may show **Google Play Protect: App scan recommended**, because Nekonect is not from Google Play. Choose **Scan app** or **More details → Install anyway**.

Later updates download inside the app, through Tor. Android asks you to confirm each update with one tap: **Update**.

## Check that the APK is genuine

Signing certificate SHA-256:

```
b6:9e:e0:88:f7:9d:2b:3f:00:c5:cb:c4:a8:fa:ee:4c:18:7a:a5:f5:2e:cd:01:0d:06:4e:59:2a:d2:b4:89:b0
```

Verify with Android build-tools:

```
apksigner verify --print-certs Nekonect-<version>.apk
```

The `Signer #1 certificate SHA-256 digest` must match the value above. The SHA-256 of each APK is listed in its release notes.

## Free proxies: what to know

Free proxies are run by unknown third parties. They can see which sites you visit and the content of unencrypted (HTTP) pages. HTTPS content stays encrypted.

## Source code

Nekonect will be partly open source under GPL-3.0. The open part of the code will be published in this repository.

## License

GPL-3.0. See [LICENSE](LICENSE).
