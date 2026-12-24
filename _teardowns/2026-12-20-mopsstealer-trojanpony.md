---
title: "MopsStealer: Triple-Layered Encryption & 3,500+ Trojanized Repos"
date: 2026-12-20
description: "Reversing a Rust-compiled loader with three layers of custom crypto (u32-LE, AES-256-GCM, PRNG XOR), process hollowing, and tracking the TrojanPony campaign across 3,500+ trojanized GitHub repos."
malware_family: "MopsStealer"
malware_type: "infostealer"
platform: "windows"
severity: "High"
tags: ["rust", "process-hollowing", "aes-gcm", "custom-crypto", "supply-chain", "github-abuse", "dll-sideloading", "uac-bypass", "amsi-bypass", "anti-analysis"]
repo: "https://github.com/z0ltrak/mopsstealer-teardown"
---

*Reversing a Rust-compiled loader, three layers of custom crypto, and tracking 3,500+ trojanized GitHub repos.*

---

## How It Started

I was scrolling through GitHub when a repo caught my eye. It was supposedly a game hack tool, nothing unusual in the sea of sketchy repos that plague the platform. But the structure was off. The README had that generic vibe, the commit history looked manufactured, and there was a password-protected archive pointing to a GitHub Pages download site.

The file inside was `RobRun-HK.exe`. A 6.1 MB PE32+ binary with a Rust compiler fingerprint, a PE overlay six times the size of the actual executable code, and imports that read like a process hollowing recipe. Time to dig in.

## Sample Hashes

| Component | SHA-256 | Size |
|-----------|---------|------|
| `RobRun-HK.exe` (stub) | `e48a1031c76f840907f8eb9a5d2f83d29daab854ee23b673bb63f6a05c309216` | 6,437,020 B |
| Payload PE (decrypted) | `4faac2f71572f7c8af7838c1dcd327ecd870cc1d1385adfca3f50d72dc246256` | 727,040 B |

## Kill Chain

```
Trojanized GitHub repo (game mod / AI tool / crack)
   │
   ├─ GitHub Pages lure site -> password-protected ZIP
   │
   └─ RobRun-HK.exe (Rust stub, 6.1 MB)
       │
       ├─ PE overlay (6 MB encrypted payload)
       │   ├─ Layer 1: u32-LE encoding (each byte -> 4 bytes)
       │   ├─ Layer 2: AES-256-GCM (BCrypt API)
       │   └─ Layer 3: PRNG XOR (FNV-1a + PCG stream cipher)
       │
       ├─ EXPL metadata struct (last 0x9C bytes of file)
       │   └─ Keys, nonces, tags, offsets, sizes
       │
       └─ Process hollowing -> decrypted payload
           ├─ .strenc string encryption
           ├─ VM/sandbox detection (CPUID, GPU, drivers)
           ├─ Defender exclusion + AMSI bypass
           ├─ UAC bypass (COM Elevation Moniker)
           ├─ DLL sideloading persistence (GUP.exe + libcurl.dll)
           ├─ Task Scheduler persistence
           ├─ WebSocket C2 (mopsteam.cc, 64x .duckdns.org)
           └─ Modular stealer plugins from C2
```

## First Impressions: The Stub

Running `file` and checking the PE headers immediately told me this was a Rust-compiled x86-64 Windows GUI application. Compile timestamp: November 18, 2026. PDB path: `pe_stub.pdb`.

The import table was the first red flag:

```
CreateProcessW
ReadProcessMemory
VirtualAllocEx
WriteProcessMemory
GetThreadContext
SetThreadContext
ResumeThread
```

Classic RunPE / process hollowing chain. But the real question wasn't *what* it did with the payload. It was *where's the payload and how is it encrypted?*

## Finding the EXPL Structure

The PE sections end at offset `0x39E00`, just 237 KB of a 6.1 MB file. That leaves about 6 MB of overlay data. The last `0x9C` bytes (156 bytes) of the entire file contain a metadata structure starting with the magic `"EXPL"` and a version field set to `4`.

This tiny trailer holds everything: payload sizes, file offsets for two encrypted chunks, a 32-byte AES key, a 32-byte PRNG seed, two nonces, and two authentication tags.

## Layer 1: u32-LE Encoding

Each byte of the actual payload is stored as a 4-byte little-endian u32 in the overlay. Only byte 0 matters; bytes 1-3 are padding.

A 727 KB payload becomes ~2.9 MB of overlay data. Effective trick: entropy analysis on the raw overlay gives misleading results because the padding bytes mask the underlying ciphertext's statistical properties.

```python
decoded = bytearray(len(data) // 4)
for i in range(len(decoded)):
    decoded[i] = data[i * 4]
```

## Layer 2: AES-256-GCM via BCrypt

After u32 decoding, the data hits AES-256-GCM through the Windows BCrypt API. The stub loads `bcrypt.dll` dynamically, with the library name stored as a reversed stack string (`"lld.tpyrcb"`).

I burned time here because I initially used the wrong nonce/tag pair for chunk 2. The EXPL struct has two sets and the stub uses Nonce2/Tag2 for the primary payload path. The RBP-relative addressing had me off by an offset because `rbp = rsi + 0x10`.

AES-GCM decryption succeeded... but the output was still pure noise. Entropy: ~8.0 bits/byte. No PE header. Another layer.

## Layer 3: Custom PRNG XOR Cipher

The layer that took the most work. A custom stream cipher built from two well-known primitives:

1. **FNV-1a** hash (`0xCBF29CE484222325`) processes the 32-byte PRNG seed to initialize state
2. A **PCG-like PRNG** (multiplier `0x5851F42D4C957F2D`) generates the keystream

Each byte is XORed with the top byte of an intermediate value from bit-shifting and mixing. The state update feeds the loop counter back, making the sequence position-dependent.

Implementing this in Python required tracking 64-bit unsigned arithmetic carefully. Python's arbitrary-precision integers don't overflow the way x86 registers do, so every intermediate needs `& 0xFFFFFFFFFFFFFFFF`.

After PRNG decryption, chunk 2 starts with `"BNDL"` (Bundle), and inside that, finally, a valid PE with the `"MZ"` header.

## The payload

PE32+ x86-64 binary, 727 KB, 10 sections, including `.strenc` for encrypted strings. The import table is completely empty. Every API call is resolved dynamically at runtime.

### .strenc String Decryption

```
key_byte = ((index * 13) + 205) & 0xFF
shift = (index % 7) + 1
plaintext[i] = ROR8(ciphertext[i], shift) XOR key_byte
```

205 decrypt call sites cracked. The decrypted strings painted the complete picture:

- **C2**: `mopsteam.cc` (primary), 64 DuckDNS domains as fallbacks
- **Persistence**: `C:\ProgramData\Windows\Microsoft\RuntimeBroker.exe`
- **Anti-analysis**: CPUID hypervisor bit, GPU name checks (VBox/VMware/QEMU/Parallels/Xen), driver enumeration
- **AMSI bypass**: loads `amsi.dll`, targets `AmsiOpenSession`
- **Anti-kill**: `RtlSetProcessIsCritical`. Killing the process causes a BSOD
- **UAC bypass**: COM Elevation Moniker with CLSID `{3E5FC7F9-9A51-4367-9063-A120244FBEC7}`
- **Campaign ID**: `8894987090`

### Steal Targets

| Category | Targets |
|----------|---------|
| Browsers | Credentials, cookies, autofill |
| Crypto wallets | 59 desktop wallets + 85 browser extensions |
| Gaming | Steam, Epic, Rockstar |
| Developer | GitHub, GitLab, NPM tokens |
| AI tools | `.claude`, `.codex`, `.gemini` folders |
| VPN | Configs and credentials |

## Campaign scale

One sample is a data point. Socket (December 7, 2026) and AIR Security (November 26, 2026) published the full picture:

- **3,560+** malicious repositories across **350+** GitHub accounts
- **220** lure families: game mods, cracked software, AI tools, crypto bots
- ~95% deployed in a **22-hour window** on November 24-25
- One script created **162 forks in a single minute**
- Accounts batch-registered June-September, left dormant ~2 months, then activated simultaneously
- **20 legitimate repos hijacked** using a stolen developer token (including 3,300-star repos)
- **414** malicious Claude Code skills on ClawHub
- **1.7 million** downloads of trojanized skills on skills.sh

## IOCs

**Network**:
- `mopsteam.cc`, `mopsikimilie.cc`, `moooooooooooops.cv` (C2 domains)
- `145.63.134.94`, `192.162.199.167` (C2 IPs)
- 64x `*.duckdns.org` (fallback names)
- TCP/406, TCP/408 (WebSocket C2 ports)

**Filesystem**:
- `C:\ProgramData\Windows\Microsoft\RuntimeBroker.exe`
- `C:\ProgramData\Windows\Microsoft\libcurl.dll` / `GUP.exe`

**Markers**:
- `EXPL` magic at `file_size - 0x9C`
- Mutex: `Global\RuntimeBrokerAds`
- Campaign ID: `8894987090`
- Scheduled tasks: `BootTrigger`, `ScheduledDef`, `Updates compatibility database`

## C2 Timeline

| Date | Domain / IP | Event |
|------|-------------|-------|
| Jul-Aug 2026 | `145.63.134.94` | Direct IP C2 |
| Nov 8, 2026 | `mopsikimilie.cc` | First named domain |
| Nov 13, 2026 | `mopsteam.cc` | C2 rotation |
| Nov 18, 2026 | | This sample compiled |
| Nov 24-25, 2026 | `moooooooooooops.cv` | Mass repo deployment (3,500+) |
| Dec 8, 2026 | | GitHub removes 112 repos, 150+ accounts |

## Notes

Triple-layered encryption sounds impressive, but each layer individually is well-understood. The strength is in the combination. An analyst has to correctly reverse all three before seeing the payload, and getting one nonce wrong means the whole chain fails silently.

The hardest part was not any single technique. It was the error-stacking. When your AES output looks wrong, you don't immediately know if it's the wrong key, wrong nonce, wrong chunk, wrong ciphertext range, or a missing layer. I burned a lot of time chasing the wrong nonce/tag pair for chunk 2 before realizing the binary's addressing was offset by `0x10`.

The inclusion of `.claude`, `.codex`, and `.gemini` in the steal list says something about where things are going. As AI coding assistants become standard developer tools, their local configs become high-value targets: API keys, conversation history, project context.

---

*All analysis conducted on isolated lab samples for educational and defensive research purposes.*
