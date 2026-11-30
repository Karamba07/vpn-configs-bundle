<div align="center">

# Zero-cost VPN subscriptions, verified proxies — Config

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://Karamba07.github.io/vpn-configs-bundle/)

[![status](https://img.shields.io/badge/Status-Maintained-2ea44f?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-5%2B-14b8a6?style=social&labelColor=0d1117)]() [![language](https://img.shields.io/badge/Language-Python-2dd4bf?style=social&labelColor=0d1117)]()

</div>

---

A deliberately minimal bundle of VPN subscriptions and proxy configurations that have actually been tested, covering VLESS, VMess, Trojan, Shadowsocks, Xray, sing-box, Mihomo, and Hysteria2. No filler, no abandoned endpoints — every entry earns its place or gets dropped. Use these as a starting point for your own routing, not as a permanent security blanket.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

Multi-protocol coverage: VLESS, VMess, Trojan, Shadowsocks, Xray, sing-box, Mihomo, and Hysteria2 in one bundle.
- Tested before publication: every entry is validated through a real core, not assumed working.
- Freshness enforced: entries carry verification timestamps and expire within 24 hours.
- Transparent status: catalog snapshots include counts, checksums, and last-refresh metadata.
- Reproducible checks: validation tooling ships alongside the catalog so results can be re-derived.
- Client-agnostic: works with any client that speaks the listed protocols; no lock-in.
- Zero-cost access: openly available subscriptions with no account, tier, or paywall.
- Plain-text exports: subscriptions are readable and diffable, ready for automation.
- Opinionated curation: broken or stale routes are dropped rather than padded into the count.
- Self-hostable catalog: snapshot data is reusable under a permissive data license with attribution.

## Keybinds

`Ctrl+Shift+C` — copy the active configuration block to the clipboard.
- `Ctrl+Shift+V` — paste and validate a configuration from the clipboard.
- `Ctrl+F` — filter the catalog by protocol or tag.
- `Ctrl+R` — re-run verification on the selected entry.
- `Ctrl+E` — export the selected entry in the client's native format.
- `Ctrl+D` — toggle the detail pane for the highlighted row.
- `Ctrl+B` — open the bundle builder for the current selection.
- `Tab` / `Shift+Tab` — move focus between catalog, detail, and status panes.
- `Enter` — import the selected entry into the local client profile.
- `Esc` — close the active pane or dismiss the current dialog.

Bindings are deliberately minimal and follow terminal conventions. Rebind them in `keys.conf`; every action above has a named command, so nothing is tied to a specific terminal emulator or shell. Mouse users lose nothing — each binding maps to a visible control — but the keyboard path is the faster one, and it is the one maintained first.

## FAQ

**Is the bundle actually no-cost?** Yes — the catalog is openly accessible. Every listed subscription is available without payment or an account. That said, accessible does not mean unconditional: entries are published only after live verification, and they rotate out when they expire.

**What protocols are covered?** VLESS, VMess, Trojan, Shadowsocks, Xray, sing-box, Mihomo, and Hysteria2. Compatibility depends entirely on your client and its version — a protocol the catalog supports may still be unsupported by an outdated client.

**How often is the catalog refreshed?** Entries are re-tested and rotated continuously; the published timestamps reflect actual test times, not refresh times. Compare your client's clock against an entry's expiry before troubleshooting a dead connection.

**Do these subscriptions guarantee privacy?** No. A passing connectivity test says nothing about anonymity, safety, or future availability. Treat every entry as untrusted infrastructure. Do not route sensitive traffic through any public proxy you did not verify yourself.

**Why did a working configuration stop working?** Expiry, upstream rotation, or protocol/client mismatch. Check the verification timestamp first, then update your client, then look at the protocol family. Entries that fail re-testing are removed rather than left in place.

**Can I reuse the catalog data?** Yes — reuse is welcome with attribution to the project. Only configuration data is redistributable under those terms; administrative tooling and internal service data remain out of scope for this repository.

**How do I report a broken entry or a client bug?** Use the issue tracker with the protocol, client name and version, and the verification timestamp. Reports that name a specific entry and time get fixed; vague "it doesn't work" reports do not.

**Is there an Android client?** Yes — the project ships and maintains its own Android application. It is the recommended way to import and test the catalog without hand-editing configuration files.

**Does contributing unlock anything?** No. Contributions support infrastructure upkeep and client development; they do not gate features, priority, or access.

**Is outdated content a problem?** Only if you ignore it. Stale entries are pruned, not archived — if something is listed, it passed a recent test; if it disappeared, it did not survive the next one.

## License

All source code in VPN Configs Bundle is released under the MIT License — use it, modify it, ship it. Catalog data is offered under CC BY 4.0: reuse and redistribution are welcome, with credit to the project. No warranty, no support guarantees; the configurations are provided as-is, and you are responsible for how you deploy them.