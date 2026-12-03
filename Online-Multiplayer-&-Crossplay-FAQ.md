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

Yes! Cross-platform **LAN** multiplayer (locally or over a virtual LAN such as Tailscale, ZeroTier, or Hamachi) works across macOS, Linux, and Windows as long as everyone is running **GeneralsX**.

---

## Related Guides

* **[How to Install GeneralsX](How-to-Install-GeneralsX)**
* **[How to Install Ranked & Multiplayer Maps](How-to-Install-Ranked-&-Multiplayer-Maps)**
* **[LAN / Online: Investigating Desyncs](LAN-Online-‐-Investigating-Desyncs)**
