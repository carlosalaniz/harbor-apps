# HideMyTraffic

Sign in to **Mullvad** and **Proton VPN** and run both side by side. Tor can go on top of either one. Tor never
runs without a VPN under it.

- **Rules** pick the path per site: Mullvad, Proton VPN, either one plus Tor, or Block.
  `.onion` sites always use Tor.
- **Failover**: if one VPN drops, or cannot reach a site, that site moves to the other VPN at once.
- **Kill switch** (on by default): nothing leaves except through a VPN.

Three ways in:

- **Router**: an OpenAI-compatible base URL per service, for example `https://harbor.local:38xxx/r/openrouter`
  for OpenRouter. Your client's API key passes through untouched.
- **HTTP proxy**: `http://harbor.local:18xxx` with a username and password, for browsers, `curl -x` and tools.
- **Browser extension** (Chrome, Brave, Edge, Firefox): sends private windows only through the proxy, and shows a
  red **Unprotected** banner when private windows are not covered.

## First run

1. Open HideMyTraffic and choose its password.
2. **VPNs**: sign in, then pick a server.
   - **Mullvad**: your 16-digit account number. This Harbor becomes one of the account's 5 devices; signing out
     removes it again.
   - **Proton VPN**: your email or username, password and, if you use one, the code from your authenticator
     app. Proton may ask you to prove you are human; its check opens in a new window. Free plans work, with
     Proton's free servers.
   - Either one: *I have a WireGuard file instead* takes a file downloaded from the provider.
3. **Rules**: choose a path per site, and one for everything else.

## About the Proton sign-in

Proton has no public API for VPN apps. HideMyTraffic signs in the way Proton's own apps do:

- The password is checked with SRP, and only a proof leaves the app; the password is not stored.
- HideMyTraffic names itself honestly to Proton as a third-party app.
- It registers a key for this Harbor; Proton's servers then accept the matching WireGuard key.

Proton can change its API at any time. If the sign-in stops working, use a WireGuard file from
account.protonvpn.com → Downloads.

## Kill switch

The app loads a firewall in its own network namespace before anything else starts. Only these may leave:

- the tunnels;
- the encrypted WireGuard packets to your VPN servers;
- replies to the people who connect to the app;
- HTTPS to Mullvad's and Proton's own APIs, only while you sign in or load the server list.

If every VPN drops, requests fail; they never go out in the clear. Turn the kill switch off in Harbor → this app →
*Settings*. The app restarts with the new setting.

## The proxy and the extension

The proxy speaks HTTP (with CONNECT for https). Use the app's plain `http://` port:

- Harbor's secure LAN port (38xxx) does not carry proxy traffic.
- The plain port is only reachable from other machines when Harbor's LAN access is on and *HTTPS only* is off.
- Harbor's one-password login gate in front of this app also blocks proxy traffic. The app has its own password.

*Connect apps* in the console has the address, the username, the password and the extension downloads.

- **Chrome**: unzip, open `chrome://extensions`, turn on Developer mode, then *Load unpacked*. In *Details*, turn on
  *Allow in Incognito*.
- **Firefox**: until the add-on is signed, load the .xpi from `about:debugging` → *Load Temporary Add-on*. Then turn
  on *Run in Private Windows*.

The extension does not stop WebRTC from revealing local addresses; turn WebRTC off in the browser if that matters to
you.

## Permissions

- `net-admin`: the app's firewall, routes and WireGuard interfaces, inside its own network namespace.
- `tun`: wireguard-go, on hosts without the kernel WireGuard module.

It does not change your Harbor's network or Harbor's own VPN (Settings → VPN).
