# 🔐 password-strength-analyzer

```
$ whoami
> a tool that judges your password harder than your ex ever did
```

[![Status](https://img.shields.io/badge/status-operational-10b981?style=flat-square)](.)
[![Made with](https://img.shields.io/badge/stack-HTML%2FCSS%2FJS-7c3aed?style=flat-square)](.)
[![Client--side](https://img.shields.io/badge/data-never%20leaves%20your%20browser-06b6d4?style=flat-square)](.)
[![License](https://img.shields.io/badge/license-MIT-8391ab?style=flat-square)](LICENSE)

> A zero-backend, zero-dependency password strength analyzer built for a real-world security audit — not just a red/green bar that lies to you.

---

## `> overview`

Most "password strength" widgets are decorative. This one isn't.

`password-strength-analyzer` runs a live audit against **length, character complexity, common-password blacklists, repeat-character entropy loss, and session-level reuse** — the same categories of weakness attackers actually exploit during credential-stuffing and brute-force attempts. Everything happens client-side. Nothing is transmitted, logged, or stored outside the browser tab.

Built as part of a hands-on cybersecurity task — designed to double as a small, legible reference for basic password security and cryptography concepts.

---

## `> features`

```diff
+ Real-time strength meter (5-segment, weighted scoring — not a naive length check)
+ Full complexity breakdown: uppercase / lowercase / digits / symbols
+ Common-password blacklist check (dictionary of known-weak passwords)
+ Repeat-character detection (aaa, 111, etc. — entropy killers)
+ Auto-generated stronger alternative, built from your input, one-click copy
+ Session "vault" — flags reused passwords within the same session
+ 100% client-side — no fetch calls, no localStorage, no tracking
```

---

## `> demo`

```
┌─────────────────────────────────────────┐
│  password: ●●●●●●●●●●●●                  │
│  strength: ████████░░  Strong            │
│                                           │
│  ✓ 12+ characters      ✓ Uppercase       │
│  ✓ Lowercase           ✓ Number          │
│  ✕ Symbol              ✓ Not common      │
│  ✓ No long repeats     ✓ Not reused      │
│                                           │
│  ◆ suggested: kR7!vNqz#2Lm9xTb           │
└─────────────────────────────────────────┘
```

*(open `index.html` in a browser to see it live — dark terminal UI, gradient accents)*

---

## `> quickstart`

```bash
git clone https://github.com/<your-username>/password-strength-analyzer.git
cd password-strength-analyzer
open index.html   # or just double-click it. that's the whole install.
```

No `npm install`. No `pip install`. No server. No API keys.
This is a single HTML file — clone it, open it, done.

---

## `> tech stack`

| layer      | tool                         |
|------------|-------------------------------|
| structure  | HTML5                         |
| styling    | CSS3 (custom properties, gradients, zero frameworks) |
| logic      | vanilla JavaScript (ES6)      |
| fonts      | JetBrains Mono / Inter        |
| backend    | none — and that's the point   |

---

## `> how scoring works`

```js
score += length >= 8 ? 1 : 0
score += length >= 12 ? 1 : 0
score += length >= 16 ? 1 : 0
score += hasUpper + hasLower + hasDigit ? 1 each : 0
score += hasSymbol ? 1.5 : 0
score -= isCommonPassword ? 4 : 0
score -= hasRepeatedChars ? 1.5 : 0
score -= isReusedThisSession ? 3 : 0
```

Common/blacklisted or reused passwords are penalized hard enough that length and symbols alone can't compensate — mirroring how real-world credential attacks actually work (dictionary + reuse, not brute-force alone).

---

## `> roadmap`

```
[ ] optional backend (Node + SQLite) for persistent reuse history
[ ] zxcvbn-style entropy estimation
[ ] breach-database check (HaveIBeenPwned k-anonymity API)
[ ] passphrase mode (Diceware-style generation)
```

---

## `> disclaimer`

This tool evaluates password *structure*, not account security as a whole. Always pair strong, unique passwords with MFA where available. Nothing typed here is ever sent anywhere — check the source, it's one file.

---

## `> author`

**Alaen Joshva S.**
B.Sc. Computer Science · Offensive Security & VAPT
[LinkedIn](https://www.linkedin.com/in/alaen-joshva-2a0908337/) · [GitHub](https://github.com/alaen-aaron)

```
$ echo "built while chasing CPTS, one module at a time"
```

---

## `> license`

MIT — do whatever you want with it, just don't sell it back to me.
