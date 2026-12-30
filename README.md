# The Both-Pans Protocol (`v1.0`)

**An open, non-commercial blind-control framework and zero-cloud optical instrument for seeing past binary certainty and messenger contamination.**

* **Conceived & Designed by:** Richard Fox
* **Co-Engineered with:** Google Gemini
* **Flagship Essay (Medium):** `[Insert Medium Article URL Here]`
* **Live Browser Sandbox (ClearMeld):** `[Insert Live Sandbox URL Here]`
* **Licenses:** MIT License (Software Code) · Creative Commons Attribution 4.0 / CC-BY 4.0 (Protocol Specification)

---

## Why This Exists

When human beings debate high-stakes political, institutional, or ethical flashpoints, good intentions collapse under heat. Internally, we rarely experience ourselves as looking through an interpretive lens; we experience **naive realism**—the feeling that we are looking directly at plain, unmediated reality. Layer **messenger contamination** on top of that (judging an event primarily by whether we admire or despise the figure, party, or company attached to it), and our brains stop acting like investigators and start acting like trial lawyers defending a brief.

Most "walk a mile in their moccasins" conversations fail in practice because **whoever speaks first anchors the room**. While Person A explains their conclusion, Person B is already rehearsing a cross-examination.

**The Both-Pans Protocol** borrows two practical guardrails from the scientific method—**blind controls** (stripping tribal labels off the vials) and **falsifiability/prediction**—and changes the conversational sequence through simultaneous blind commitment and a motive-prediction check *before* anyone debates conclusions.

---

## Three Ways to Run the Protocol

### Tier 1: The Zero-Tech Kitchen-Table Edition (Index Cards & Pens)

No screens, servers, or electricity required. Works one-on-one or around a 3-to-8 person roundtable:

1. **Frame the Flashpoint Neutrally (30 seconds):** Agree on one plain sentence naming the dispute. *(Optional blind-control step: replace polarizing proper names of politicians, parties, or companies with `[Actor A]` and `[Actor B]`.)*
2. **Silent Blind Commit (3 minutes):** Without talking, each participant writes brief answers in four boxes on an index card (printable 2-up sheets are built into Tab 4 of `both-pans-protocol-offline.html`):
   * **Box 1 — My Core Read:** Where I land on this and why.
   * **Box 2 — My Concession & Falsifier:** One kernel of truth the opposing view gets right, plus one concrete piece of evidence that would actually make me reconsider my stance.
   * **Box 3 — My Moccasin Guess:** What I predict *the other person* is genuinely most worried about underneath this issue.
   * **Box 4 — My Real Stake:** What deeper principle, value, or risk *I* am actually trying to protect.
3. **Check the Prediction Gap First:** Swap cards silently (or lay them out around the table). **Protocol Rule:** Nobody is allowed to argue Box 1 first. Compare **Box 3 against Box 4** first—how accurately did each person predict what the other actually cares about?

---

### Tier 2: The Skeptic-Grade Offline Edition (`both-pans-protocol-offline.html`)

Built specifically for security engineers, privacy advocates, and rational skeptics who refuse to feed personal disagreements into cloud servers or opaque app-store binaries.

#### Verifiable Security & Privacy Guarantees
* **Single Dependency-Free File:** Ships as one self-contained `.html` file (~48 KB) with zero external scripts, CDNs, web fonts, trackers, or WebAssembly blobs. Every line is readable in a plain text editor.
* **Browser-Enforced Outbound Network Lock:** Locked via a strict Content-Security-Policy meta header:
  ```html
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; connect-src 'none'; form-action 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; media-src blob:;" />
  ```
  Outbound `fetch()`, `XMLHttpRequest`, `WebSocket`, `EventSource`, and form submissions are blocked directly by the browser engine (and testable live in Tab 4).
* **Volatile RAM Only:** Zero cookies, zero `localStorage`, and zero `IndexedDB` writes. Closing or refreshing the browser tab immediately wipes all entries from memory.
* **Airplane-Mode Optical QR Sync:** Includes a pure-JavaScript ISO/IEC 18004 QR encoder. Participants can load the file, switch their phones or tablets into **Airplane Mode** (Wi-Fi, cellular, and Bluetooth off), complete their blind four-box commit locally, and scan each participant's QR card across open air onto a host screen—keeping Box 1 locked until Box 3 vs. Box 4 prediction gaps are checked.

#### Checksum Verification (`SHA-256`)

Before opening `both-pans-protocol-offline.html` and switching into Airplane Mode, verify file integrity from your terminal:

**macOS / Linux:**
```bash
shasum -a 256 both-pans-protocol-offline.html
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\both-pans-protocol-offline.html -Algorithm SHA256
```

**Expected `v1.0` SHA-256 Digest:**
```text
2cdd8cd9b240be32e736f3ee68cb451ae399d20beb3bf42cf0503ac67af6be19
```
*(Note: If you re-save or alter line endings via Git `autocrlf`, recompute and update the digest above to match the exact byte stream distributed in your release.)*

#### Offline QR Payload Wire Format (`BPP1`)
For developers building interoperable offline readers, optical QR cards encode a simple pipe-delimited UTF-8 record (with literal `|` inside fields sanitized to `/`):
```text
BPP1|<NeutralTopic>|<ParticipantName>|<Box1_CoreRead>|<Box2_ConcessionFalsifier>|<Box3_MoccasinGuess>|<Box4_RealStake>
```

---

### Tier 3: The 30-Second Browser Sandbox (`ClearMeld`)

For quick solo calibration on breaking news—featuring automated **Blind-Actor Stripping ("Flip the Jersey")**, **Both-Pans + Simultaneous Truths** mapping, **Live 6-Digit Roundtable Rooms**, and a **60-Second Moccasin Mirror** (Ideological Turing Test).

* **Launch Sandbox:** `[Insert Live Sandbox URL Here]`

---

## Quick Publishing Checklist

1. Upload `both-pans-protocol-offline.html` and this `README.md` to a public GitHub repository (or GitHub Gist) and enable **GitHub Pages** if you want readers to open the offline `.html` file in one click before toggling Airplane Mode.
2. Paste your published **Medium URL** and **GitHub / Sandbox URLs** into the bracketed slots at the top of this `README.md`, inside the Medium essay footer links, and in the final post of your X launch thread.

---

## Attribution & License

* **Protocol Specification & Conceptual Framework:** © 2026 Richard Fox. Licensed under [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/). You are free to share, adapt, teach, and build upon The Both-Pans Protocol with attribution to Richard Fox.
* **Reference Software (`both-pans-protocol-offline.html` & `ClearMeld`):** Licensed under the MIT License. Provided as-is, free of charge, with zero commercial tracking or warranty.