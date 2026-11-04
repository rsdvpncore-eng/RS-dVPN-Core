# RS dVPN Core

> Next-gen decentralized privacy desktop client.

- **Website:** https://rs-dvpn-core.com
- **Releases:** https://github.com/rsdvpncore-eng/RS-dVPN-Core/releases

---

RS dVPN Core is an independent, non-custodial desktop privacy client that provides access to decentralized VPN infrastructure through TequilAPI and free Tor connectivity via Snowflake.

The application supports two VPN providers:
- **Mysterium dVPN** — decentralized VPN infrastructure with node discovery and management.
- **Tor Snowflake** — free Tor connectivity using Snowflake bridges, powered by sing-box.

No RS dVPN Core account or custodial wallet is required.

## Key Features

- **Non-Custodial & Registration-Free:** No account creation, email, or custodial wallet required.
- **Dual VPN Providers:** Switch between Mysterium dVPN and Tor Snowflake directly from the VPN screen.
- **Free Tor Snowflake:** Built-in Tor connectivity powered by sing-box, with bundled Tor and Lyrebird binaries.
- **Tor Exit Country Selection:** Choose a preferred Tor exit country or use Automatic selection.
- **TequilAPI Native Support:** Native integration with decentralized node discovery and management protocols, including bundled Mysterium helpers.
- **Smart Node Selection:** Mysterium auto-connect prioritizes nodes on the selected continent, using nodes in your own country as a fallback.
- **Advanced IP Filtering:** Filter available nodes by IP type, including Hosting, Education, Organization, Government, Residential, Cellular, Business, CDN, and Search Engine Spider.
- **Built-in Speed Test:** In-app latency, download, and upload measurements optimized for VPN routes, including Tor-aware testing.
- **Enhanced Connection Control:** Improved connection state tracking, automatic cleanup, safer disconnection handling, and real-time public IP / wallet status tracking.
- **Subscription-Aware Interface:** Dynamic access management across Wallet, VPN, Subscription, and Diagnostic logs.
- **Automatic Proxy Recovery:** System proxy settings are restored automatically on the next launch if the application crashes while Tor is active.
- **Cross-Platform:** Native desktop interface for Windows, macOS (Intel and Apple Silicon), and Linux x64.

## VPN Providers

### Mysterium dVPN

- Decentralized VPN connectivity through TequilAPI.
- Node discovery and management.
- Automatic node selection with continent preference.
- Advanced IP type filtering.
- Built-in speed testing and connection diagnostics.

### Tor Snowflake

- Free Tor connectivity using Snowflake bridges.
- Powered by sing-box with bundled Tor and Lyrebird binaries.
- Available on Windows, macOS (Intel and Apple Silicon), and Linux x64.
- Configurable preferred Tor exit country.
- Automatic or manually preferred exit country selection.
- Tor-aware speed testing.

**Platform-specific networking:**
- **Windows:** Tor runs through a local proxy at `127.0.0.1:2080`, configured as the current user's system proxy.
- **macOS:** Tor uses a SOCKS5 proxy configured on the active network service.
- **Linux:** Tor connectivity uses a TUN interface.

Provider switching is disabled while a VPN connection is active.

## Downloads

Download the latest version from the official website **[rs-dvpn-core.com](https://rs-dvpn-core.com)** or directly from **[GitHub Releases](https://github.com/rsdvpncore-eng/RS-dVPN-Core/releases)**.

- **Windows:** `.exe` installer (administrator privileges required).
- **macOS:** `.pkg` installer (ad-hoc signed, not notarized).
- **Linux:** `.AppImage` (x64, requires administrator privileges).

See individual release notes for installation instructions and platform-specific requirements.

## Platform Requirements & Limitations

### Windows
- Administrator privileges are required.
- Tor/Snowflake operates through the Windows system proxy (`127.0.0.1:2080`).
- Applications that ignore system proxy settings are not routed through Tor.

### macOS
- Builds currently use ad-hoc signing and are not notarized.
- The first Tor connection in each application session requires administrator approval.
- A privileged runner remains active for the application session, so subsequent connection toggles do not require repeated approval.
- Do not run the application using `sudo`.
- Tor/Snowflake uses the system SOCKS5 proxy. Applications that ignore system proxy settings are not routed through Tor.

### Linux
- Currently supports x64 systems.
- AppImage must be started with administrator privileges.
- On WSL2, you may need:

  ```bash
  APPIMAGE_EXTRACT_AND_RUN=1
  ```

- Ensure the application has access to a writable cache directory.

### Tor Snowflake
- Tor exit country selection is a preference, not a guarantee. Tor may select another country when necessary.
- Speed test results depend on the Tor circuit and Snowflake bridge.
- Tor speeds are typically significantly lower than Mysterium speeds.
- On Windows and macOS, applications that ignore system proxy settings will not use Tor.

### Subscriptions
- Subscription purchases are completed through the external landing page.

## Security & Connection Management

- All VPN providers are disconnected before the application exits.
- System proxy settings are restored automatically on the next launch if the application previously crashed while Tor was active.
- Mysterium disconnection waits for daemon confirmation to avoid reporting a disconnected state prematurely.
- macOS uses a session-based privileged runner for Tor networking operations.

## Technology Stack

- **Runtime:** .NET 10
- **UI Framework:** Avalonia 12
- **Decentralized VPN:** Mysterium Network / TequilAPI
- **Tor Transport:** Tor + Snowflake
- **Proxy & Networking:** sing-box
- **Platforms:** Windows, macOS, Linux

## Status

### Released

- [x] **v0.0.3** — Tor Snowflake integration, dual-provider VPN interface, Tor exit country selection, advanced IP filtering, Tor-aware Speed Test, improved connection lifecycle and updated runtime (.NET 10 / Avalonia 12).
- [x] **v0.0.2** — AppImage fixes, built-in Speed Test, live IP/wallet tracking, and UX improvements.
- [x] **v0.0.1** — Core TequilAPI integration, node discovery, and wallet management.
- [x] **v0.0.1b** — Initial public beta release with TequilAPI integration.

### Planned

- [ ] Auto-reconnect background daemon.
- [ ] Kill-switch.
- [ ] Multi-hop node routing support.

---

**RS dVPN Core** — Decentralized privacy, without unnecessary barriers.

Website: https://rs-dvpn-core.com

GitHub: https://github.com/rsdvpncore-eng/RS-dVPN-Core
