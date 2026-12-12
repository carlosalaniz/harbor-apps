# HideMyTraffic

Sends the traffic you choose through a VPN (Proton VPN or Mullvad, over WireGuard), or through the VPN and then
Tor. Tor is always the second hop: it never runs without the VPN under it.

Three ways in:

- **Router**: an OpenAI-compatible base URL per upstream, for example
  `https://harbor.local:38xxx/r/openrouter/v1` for OpenRouter. Your client's API key passes through untouched.
- **HTTP proxy**: `http://harbor.local:18xxx` with a username and password, for browsers, `curl -x` and tools.
- **Browser extension** (Chrome, Brave, Edge, Firefox): sends private windows only through the proxy, and shows a
  red **Unprotected** banner when private windows are not covered.

## First run

1. Open HideMyTraffic and choose its password.
2. **VPN**: download a WireGuard file and paste it in.
   - Proton VPN: account.protonvpn.com → Downloads → WireGuard configuration.
   - Mullvad: mullvad.net → Account → WireGuard configuration.
   Then press **Use this VPN**. One VPN is active at a time.
3. **Rules**: the first matching host rule picks the path: *VPN + Tor*, *VPN only*, *Block*, or *Direct* (only while
   the kill switch is off). Everything else uses the default, *VPN + Tor*. `.onion` addresses always use Tor.

## Kill switch

On by default. The app loads a firewall in its own network namespace before anything else starts. Only these may
leave:

- the tunnel;
- the encrypted WireGuard packets to your VPN server;
- replies to the people who connect to the app.

If the VPN drops, requests fail; they never go out in the clear. Turn it off in Harbor → this app → *Settings*. The
app restarts with the new setting.

The one query that does not use the tunnel is the lookup of the VPN server's name, and only when the WireGuard file
gives a name instead of an address.

## The proxy and the extension

The proxy speaks HTTP (with CONNECT for https). Use the app's plain `http://` port:

- Harbor's secure LAN port (38xxx) does not carry proxy traffic.
- The plain port is only reachable from other machines when Harbor's LAN access is on and *HTTPS only* is off.
- Harbor's one-password login gate in front of this app also blocks proxy traffic. The app has its own password.

The console's **Proxy & browser** page has the address, the username, the password and the extension downloads.

- **Chrome**: unzip the download, open `chrome://extensions`, turn on Developer mode, then *Load unpacked*. In the
  extension's *Details*, turn on *Allow in Incognito*.
- **Firefox**: until the add-on is signed, load the .xpi from `about:debugging` → *Load Temporary Add-on*. Then turn on
  *Run in Private Windows* in the add-on's settings.

In the extension's options, paste the address and the credentials.

When the extension is off for private windows, a red banner shows in normal windows and the badge reads OFF. The
browser does not let a disabled extension draw inside private windows. Once the extension is set up, private pages
fail rather than go direct while HideMyTraffic is unreachable.

The extension does not stop WebRTC from revealing local addresses; turn WebRTC off in the browser if that matters to
you.

## Permissions

- `net-admin`: the app's firewall, routes and WireGuard interface, inside its own network namespace.
- `tun`: wireguard-go, on hosts without the kernel WireGuard module.

It does not change your Harbor's network or its own VPN (Settings → VPN).
