# HanglePassword

**An experimental password input that accepts native-language IME input (Korean Hangul, etc.) while keeping the field visually masked — plus an honest look at what that does and does not buy you in security.**

> **Status: prototype / research.** This is not a drop-in security control. Read [Threat Model](#threat-model) and [Known Issues](#known-issues) before using any of this in a real product.

---

## Why this exists

Most password fields block IMEs. Windows' WPF `PasswordBox` and browsers' `<input type="password">` generally force ASCII input, so a Korean user who wants to type `우리집고양이` has to type `dnflwlqrhdiddl` instead, or give up and memorize an ASCII string.

Standards don't actually require this restriction. **NIST SP 800-63B recommends that verifiers accept all printing ASCII and Unicode characters** in memorized secrets, and that Unicode input be **normalized** before hashing. The restriction comes from implementations, and partly from real risks that are covered below.

This project explores one question: *can a password field accept IME input and still behave like a password field?*

---

## What's in the repo

| Path | What it is |
|---|---|
| `HanglePassword/UniversalSecurePasswordBox.xaml(.cs)` | WPF `UserControl` (`SimpleHangulPassword`). A transparent `TextBox` receives input (IME enabled); a `TextBlock` shows `＊` masks; a fake caret and fake selection block are drawn on a `Canvas` and kept in sync. |
| `HanglePassword/UniversalPasswordBackend.cs` | Demo SHA-256 helper. **Not suitable for password storage** — see Known Issues. |
| `HanglePassword/Hangle Password.html` | Web demo: `<input type="text">` masked with `-webkit-text-security: disc`, clipboard events blocked, value hashed client-side with Web Crypto. |
| `HanglePassword/MainWindow.xaml(.cs)` | WPF demo window. Shows the entered password in a `MessageBox` for testing only. |

Target: .NET 10 (`net10.0-windows`), WPF.

---

## How it works (WPF)

1. `RealInputBox` is a normal `TextBox` with transparent foreground, caret, and selection, so the IME works as usual.
2. On every `TextChanged`, `MaskDisplay` is set to one `＊` per character.
3. On `TextChanged` / `SelectionChanged` / focus changes, the fake caret and fake selection are positioned at `index × width("＊")`.
4. Copy / cut / paste are cancelled via `DataObject` handlers and `PreviewKeyDown`; the context menu is removed.

This gives a field that *looks* like a password box while still accepting composed Hangul.

---

## About entropy (read this before quoting the numbers)

Entropy `E = L × log2(R)` only applies when **every character is chosen uniformly at random** from a set of size `R`.

| Case | Calculation | Bits |
|---|---|---|
| 8 random lowercase letters | 8 × log2(26) | ≈ 37.6 |
| 12 random printable ASCII | 12 × log2(94) | ≈ 78.7 |
| 6 random Hangul syllables (all 11,172) | 6 × log2(11172) | ≈ 80.7 |
| 6 random Hangul syllables (2,350 common, KS X 1001) | 6 × log2(2350) | ≈ 67.2 |
| 8 random Hangul syllables (all 11,172) | 8 × log2(11172) | ≈ 107.6 |

Two caveats:

- **Humans don't pick random syllables.** A password like `사랑해요` or `우리집강아지` comes from a dictionary, and attackers already use Korean wordlists and Hangul-to-QWERTY converted lists (`dkssud`, etc.). A human-chosen Hangul password is not meaningfully stronger than a human-chosen English one.
- The real benefit is **memorability**: a *randomly generated* string of Hangul syllables is easier for a Korean speaker to remember than an equally strong random ASCII string. That is the claim this project can honestly make.

---

## Threat model

| Threat | Addressed? | Notes |
|---|---|---|
| Shoulder surfing of the field | ✅ Mostly | Characters are masked. The IME composition window (see below) may still show text. |
| Copy / paste out of the field | ✅ Yes | `DataObject` handlers + key handling (WPF); `copy`/`cut`/`paste` events (web). |
| **IME candidate window shows plaintext** | ❌ No | Chinese / Japanese IMEs display candidate lists in plaintext. Korean inline composition is less exposed but untested. |
| **IME learning / user dictionary** | ❌ No | Many IMEs learn typed words and may suggest the password later. |
| **Cloud-based IME prediction** | ❌ No | Some IMEs (mobile keyboards, some desktop CJK IMEs) send input to a server. This is the main legitimate reason OSes block IMEs in password fields. |
| UI Automation readers (Inspect.exe, etc.) | ⚠️ Unverified | The `UserControl`'s automation peer is overridden, but the inner `TextBox` peer (with `ValuePattern`) may still be reachable through the child tree. Needs testing. |
| Memory dumps / same-process code | ❌ No | The password lives in .NET `string`s and JS strings, which are immutable and cannot be reliably wiped. |
| Keyloggers / malware on the host | ❌ No | Out of scope for any UI control. |
| Network interception | ➖ Out of scope | That is TLS's job. Client-side hashing does not help (see below). |

---

## Known issues

### Security

- **Client-side SHA-256 (web demo) adds no protection.** The hash becomes the credential the server accepts, so stealing the hash is as good as stealing the password (pass-the-hash). It is also unsalted and fast. The server must do the real hashing.
- **`UniversalPasswordBackend` uses a hardcoded static salt and a single SHA-256 pass.** For password storage use a per-user random salt with **Argon2id** or **PBKDF2** (`Rfc2898DeriveBytes.Pbkdf2`, high iteration count).
- **No "memory safety".** `Array.Clear` only zeroes a byte array; the original `string` and the salted `string` remain in memory. `pwdInput.value = ""` does not remove the value from the JS heap.
- **Web: `type="text"` breaks password-field semantics.** Screen readers may read characters aloud, password managers won't recognize the field, and `-webkit-text-security` is non-standard (where unsupported, the password is shown in plain text).

### Correctness

- **No Unicode normalization.** Hangul can be encoded as precomposed (NFC, `가`) or decomposed (NFD, `ᄀ`+`ᅡ`). The same password typed on different systems can produce different bytes and fail to log in. Passwords must be normalized (NFKC per NIST SP 800-63B) before hashing.
- **Mask count uses UTF-16 code units.** `Text.Length` counts surrogate pairs as 2, so emoji and CJK Extension B characters show two masks and misalign the caret. Should count text elements (`StringInfo`).
- **Mouse clicks land on the wrong index.** The hidden `TextBox` lays out real glyph widths (Hangul falls back from Consolas to another font), while the visible masks use the width of `＊`. Clicking a mask can put the caret elsewhere.
- **No horizontal scroll sync.** When input exceeds the control width, the hidden `TextBox` scrolls but the mask and caret layer do not.
- **Character width is measured once.** DPI changes (moving between monitors) are not handled.

### Usability

- **Lock-out risk.** Environments without a Korean IME — foreign PCs, BIOS / BitLocker pre-boot screens, some kiosks and TV apps — cannot type a Hangul password at all.

### Repository

- Names are inconsistent (`HanglePassword`, `SimpleHangulPassword`, `UniversalSecurePasswordBox`, `SecurityControls` namespace).
- The control and the demo app live in the same project.
- No tests.

---

## Roadmap

- [ ] NFKC normalization before any hashing
- [ ] Replace demo hashing with PBKDF2 / Argon2id example, server side
- [ ] Remove client-side hashing from the web demo (or document it as demo-only)
- [ ] Count masks by text element (`StringInfo`)
- [ ] Map mouse hit-testing to mask positions; sync horizontal scrolling
- [ ] Re-measure on DPI change
- [ ] Split into a class library + demo app; unify naming
- [ ] Verification with evidence (screenshots / recordings):
  - [ ] Inspect.exe / UI Automation: can the value be read?
  - [ ] Screen reader (Narrator, NVDA) behavior
  - [ ] Korean composition (`ㄱ → 가 → 각`) rendering inside the masked field
  - [ ] Chinese / Japanese IME candidate window and learning behavior
- [ ] Unit tests for normalization and mask/caret mapping

---

## Usage (current prototype)

**WPF**

```xml
<local:SimpleHangulPassword x:Name="MyPasswordBox" />
```

```csharp
string pwd = MyPasswordBox.GetPasswordAndClear();
// Normalize, send over TLS, hash on the server with Argon2id/PBKDF2.
```

**Web**

Open `HanglePassword/Hangle Password.html` in a browser. Treat it as a UX demo only.

---

## References

- NIST SP 800-63B, *Digital Identity Guidelines: Authentication and Lifecycle Management* — memorized secret requirements, Unicode acceptance and normalization
- Unicode Standard Annex #15, *Unicode Normalization Forms*
- OWASP *Password Storage Cheat Sheet*

---

**License:** MIT
