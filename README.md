# Security Research

Vulnerability research write-ups. Every entry here corresponds to a fixed, publicly
tracked issue — no theoretical findings.

**Adel Bouachraoui** — [hydrasecurity.fr](https://hydrascurity.fr) · [LinkedIn](https://linkedin.com/in/adel-bouachraoui) · [YesWeHack](https://yeswehack.com/hunters/BaguettePwnM)

---

## Published

| Write-up | Target | Class | ID |
|---|---|---|---|
| [When a security patch guards the wrong branch](./libsoup-CVE-2026-12478.md) | GNOME libsoup | Out-of-bounds read (CWE-125) | CVE-2026-12478 |

## Pending disclosure

Write-ups covering my Google VRP reports — memory safety in protobuf/upb, and CI/CD
supply-chain and agent-trust issues in Google tooling — are held until disclosure is
cleared through the program. Nine reports submitted since April 2026, two awarded.

---

## Also credited

- **CVE-2026-28962** — Apple WebKit. Malicious web content leading to sensitive-information
  disclosure. Fixed in Safari 26.5, macOS, iOS/iPadOS and visionOS.
  ([Apple advisory](https://support.apple.com/en-us/122716))

## Approach

Source-driven auditing over blind fuzzing. Two things I look for in particular:

1. **Incomplete fixes.** A patch is written under time pressure by someone who has already
   decided what the bug is. That framing is where the second bug lives.
2. **Guards placed inside conditionals.** A bounds check is only as good as the set of paths
   that reach it. Protocol parsers with distinct handling per direction, per opcode or per
   frame type are structurally prone to this.

Nothing is a finding until an exploit oracle fires. Severity is reported honestly, including
when preconditions make a bug hard to reach.
