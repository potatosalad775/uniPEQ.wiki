# uniPEQ Privacy Policy

**Effective date:** October 22, 2026

uniPEQ is an open-source app for adjusting the parametric EQ of USB and other audio devices. It is
developed by Jinwoo Lee (potatosalad775). This policy covers the uniPEQ Android app and the uniPEQ
web app at <https://unipeq.com>.

## Summary

- uniPEQ does not collect, store or sell personal data. There is no account, no sign-in, no
  advertising, no analytics and no crash reporting.
- Your EQ settings, presets and app preferences stay on your device.
- The app connects to the internet only to download device data, to check for updates (GitHub
  builds only) and, if you choose to use it, for the modernGraphTool link. None of these send
  information about you.

## Data stored on your device

uniPEQ stores the following locally, in the app's own storage:

- EQ presets you save, and your app settings (language, theme and similar)
- A cached copy of the device database, so the app works offline
- Small flags, such as whether you have seen the introduction or dismissed an update notice

This data never leaves your device unless you export it yourself. You can delete it in
**Settings** or by clearing the app's storage or uninstalling the app.

The diagnostics log in Settings is held in memory only and is cleared when the app closes.

## Connecting to audio devices

uniPEQ talks to your audio device directly over USB (or the connection the device supports) to
read and write its EQ. Android asks for your permission before the app can use a USB device.
Information read from the device, such as its name and EQ settings, is used only on your device.

## Network connections

uniPEQ makes the following connections. They contain no personal information, but, like any
internet request, they reveal your IP address to the server that receives them.

| Connection | When | What is sent | Operated by |
| --- | --- | --- | --- |
| Device database (eqcaps) | At launch | A request for the list of supported devices and their EQ limits | GitHub Pages |
| Update check | At launch, only in the APK from GitHub Releases (not the Google Play version) | A request for the latest release number | GitHub |
| modernGraphTool link | Only when you start a link and approve it | See below | Cloudflare |

### modernGraphTool link

The link is an optional feature that lets a modernGraphTool web page edit your EQ through uniPEQ.
It starts only when you open a link, scan its QR code or type its code, and it does nothing until
you approve it in the app.

- The server at `link.unipeq.com` only introduces the two sides. It does not store the link's
  content, and each link session is single-use.
- Once connected, your EQ bands and basic device information (its name and EQ capabilities) pass
  directly between uniPEQ and the modernGraphTool page over an encrypted WebRTC connection. When a
  direct connection isn't possible, the encrypted traffic is relayed through Cloudflare's servers,
  which cannot read it.
- While a link is active, Android shows a notification so you can end it at any time.

The server runs on Cloudflare, which may keep standard technical request logs (such as IP addresses)
for a short period to operate and protect its network. See
[Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/).

## Files you export

When you export a preset, uniPEQ saves the file or opens Android's share sheet. Where the file goes
is your choice, and the app you share it with handles it under its own privacy policy.

## Third-party services

uniPEQ contains no third-party SDKs for advertising, analytics or tracking. The services it
connects to are listed above, and are governed by their own privacy policies:

- GitHub: <https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>
- Cloudflare: <https://www.cloudflare.com/privacypolicy/>

## Children

uniPEQ does not knowingly collect any information from anyone, including children under 13.

## Open source

uniPEQ is free software under the GPL-3.0-or-later license. Its full source code, including the
link server, is public, so anyone can verify what it does:

- App: <https://github.com/potatosalad775/uniPEQ>
- Link server: <https://github.com/potatosalad775/uniPEQ_link>

## Changes to this policy

If this policy changes, the new version will be posted on this page with an updated effective
date. Significant changes will also be noted in the app's release notes.

## Contact

Questions about this policy can be sent through
[GitHub Issues](https://github.com/potatosalad775/uniPEQ/issues).
