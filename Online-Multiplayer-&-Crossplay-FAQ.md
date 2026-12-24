# Online Multiplayer & Crossplay FAQ

## Why can't I see players or lobbies from the official Windows GeneralsOnline client?

**GeneralsX connects to its own dedicated GeneralsX Online server (`online.generalsx.org`), which is separate from the official Windows GeneralsOnline (`playgenerals.online`) servers.**

Even though GeneralsX uses the same in-game NGMP / GeneralsOnline interface and Discord login flow, the two backends do not share player lists, custom match lobbies, communicator contacts, or matchmaking queues. Seeing only yourself (or other GeneralsX players) in the lobby is expected behavior when no other GeneralsX players are currently in that room.

---

## Why are the servers separate?

GeneralsX supports cross-platform online multiplayer across **macOS (Apple Silicon / ARM64)**, **Linux (x86_64)**, and **Windows (x64)**.

To keep lockstep RTS simulations bit-identical across ARM64 and x86_64 without immediate `SyncCrash` desyncs, GeneralsX implements strict cross-platform deterministic math (following TheSuperHackers' determinism work: `WWMath` wrappers, `ScopedFPUGuard`, `-ffp-contract=off` / `/fp:precise`, and NaN/Inf-safe divisions).

Because the official Windows GeneralsOnline client does not yet ship this cross-platform deterministic math, mixing official GeneralsOnline clients with macOS/Linux GeneralsX clients in the same match would cause desyncs.

> **Future Outlook:** Once official GeneralsOnline adopts TheSuperHackers' deterministic math, we plan to reach out to their team to run compatibility tests and explore bringing everyone together.

---

## How do I play online with friends on Windows right now?

Your Windows friends just need a separate **GeneralsX (`win64`)** installation. It can be placed in its own folder without overwriting or breaking their existing GeneralsOnline setup.

1. Download the latest **Windows (`win64`)** release of GeneralsX or GeneralsX Zero Hour from [generalsx.org](https://generalsx.org/#downloads) or [GitHub Releases](https://github.com/fbraz3/GeneralsX/releases/latest).
2. Follow the setup steps in [How to Install GeneralsX](How-to-Install-GeneralsX) using your retail game files.
3. Launch **GeneralsX** on all machines (macOS, Linux, Windows) and log in to **Online** — you will see each other in the same lobby and can play together cross-platform.

---

## Can we also play over LAN?

Yes! Cross-platform **LAN** multiplayer (locally or over a virtual LAN such as WireGuard, Tailscale, ZeroTier, or Hamachi) works across macOS, Linux, and Windows as long as everyone is running **GeneralsX**.

### LAN Lobby Discovery over WireGuard, Tailscale & Layer 3 Tunnels

The classic LAN lobby discovers players and hosted games using **UDP broadcasts**. Layer 3 tunnels such as **WireGuard** and **Tailscale** carry **unicast traffic only** — they do not forward broadcast packets (in WireGuard, a broadcast destination matches at most one peer's `AllowedIPs` or is dropped). Because of this protocol limitation, players on a Layer 3 VPN tunnel will not see each other automatically in the LAN lobby, even when the tunnel IP is selected.

To work around this, list the other players' tunnel IPv4 addresses as **discovery peers** so GeneralsX also sends LAN lobby packets directly by unicast:

| `Options.ini` key | Environment override | Default | Description |
|---|---|---|---|
| `LANDiscoveryPeers = <ip> <ip> ...` | `GENERALSX_LAN_PEERS="<ip> <ip> ..."` | empty | Up to **16 IPv4 addresses** separated by spaces, commas, or semicolons. Re-read every time the LAN lobby or Direct Connect menu opens. Host names, ports, and CIDR suffixes are not accepted. |

Example:

```bash
GENERALSX_LAN_PEERS="10.8.0.2 10.8.0.3" ./GeneralsXZH -win
```

Important notes:

* **Select the tunnel IP as LAN IP:** Every player must still select their VPN/tunnel address in the game's Options menu (as with Direct Connect), because that is the address advertised to other players. On macOS, single-address `/32` `utun*` tunnels (Tailscale / WireGuard app) are listed after physical adapters so they do not override your regular LAN IP automatically.
* **Both sides for lobby chat:** A hosted game appears in the lobby and can be joined as soon as one side lists the other. However, lobby chat only reaches addresses on the sender's own list, so both players should list each other for two-way lobby chat.
* **Do not list same-LAN peers:** Only list players who are **not** on the same physical local network. A peer that already receives normal UDP broadcasts will get every lobby packet twice and see duplicate lobby chat lines.
* **WireGuard & firewall rules:** Ensure each peer's `AllowedIPs` covers the tunnel IP/subnet of the other peers, and allow **UDP port 8086** (lobby) plus the game ports through the tunnel and local firewall, just like Direct Connect.
* **Alternative:** **Direct Connect (by IP)** is already unicast and works without `LANDiscoveryPeers`. For zero-config cross-platform play over the internet, use **Online** mode.

---

## Related Guides

* **[How to Install GeneralsX](How-to-Install-GeneralsX)**
* **[How to Install Ranked & Multiplayer Maps](How-to-Install-Ranked-&-Multiplayer-Maps)**
* **[LAN / Online: Investigating Desyncs](LAN-Online-‐-Investigating-Desyncs)**
