---
title: "INZ: VM-Obfuscated npm Supply-Chain RAT"
date: 2026-12-15
description: "Full-chain teardown of a live npm supply-chain RAT using Ethereum C2 resolution, custom bytecode virtualization with 1,336 dispatch cases, and desktop app injection targeting VSCode, Cursor, and Discord."
malware_family: "INZ"
malware_type: "rat"
platform: "cross-platform"
severity: "High"
tags: ["supply-chain", "npm", "ethereum-c2", "vm-obfuscation", "app-injection", "deobfuscation", "javascript", "socket.io"]
repo: "https://github.com/z0ltrak/inz-teardown"
---

*Reverse engineering an npm supply-chain RAT with Ethereum C2, custom bytecode virtualization, and desktop app injection targeting VSCode, Cursor, and Discord.*

---

I recently came across a multi-stage npm supply-chain malware sample spreading through GitHub repositories. The initial payload was disguised as a Font Awesome font file (`fa-solid-700.ttf`) inside what looked like a student assignment repo. What started as "let me deobfuscate this JavaScript" turned into weeks of peeling back layers: five nested eval wrappers, XOR-encrypted payloads fetched over HTTP, C2 addresses pulled from the Ethereum blockchain, and a 1.5 MB injector protected by a custom virtual machine with 1,336 dispatch cases.

I covered the full kill chain below, but the bulk of the post is about the deobfuscation methodology. The Ethereum dead-drop and npm supply-chain vector are well documented. What I have not seen published is a detailed walkthrough of how to systematically break VM-protected JavaScript at this scale.

## Sample Hashes (SHA-256)

| Component | SHA-256 | Size |
|-----------|---------|------|
| `fa-solid-700.ttf` (dropper) | `2a49da7f9ebaba83d77780df22a0eb1bf4a9305aa895b9b047a98f47b23f7557` | 31,078 B |
| `inz_js.js` (injector) | `12fdfa028e2e734d632253d5cf958d0d6404f80accf1d6e7172aec21ec7b57ad` | 1,561,935 B |
| `boot.decrypted.js` (bootstrap) | `a4a9426cea9670d1acc19f263f874fb486c8650540392a517f2d431f0ce94609` | 71,136 B |
| `cb.decrypted.js` (RAT) | `57847dfc35d94a1f54b5d6791fbeb78b9f44d63a6c2455c816851ececae474d8` | ~158 KB |
| `npm_migrate.js` (persistence) | `4ed0c1cb85bc134778eca1e859c8ac84db79da3d9b842ab72f31cefd127b0481` | 6,489 B |

## Kill Chain

```
npm install (malicious package)
  └─ preinstall hook
      └─ 5 nested eval() layers
          └─ Ethereum dead-drop → resolves C2 IP from tx.to
              └─ 7 HTTP endpoints, most XOR-encrypted
                  ├─ boot.js       sandbox checks, env exfil, dep install
                  ├─ inz_js.js     1.5 MB desktop app injector (VM obfuscated)
                  ├─ cb.js         Socket.IO RAT, 15+ commands
                  └─ npm_migrate   hijacks every npm CLI on the system
```

## Stage 1: Peeling the Dropper (5 layers)

The preinstall script is a matryoshka of encoding. Each layer decodes the next and passes it to `eval()`. Nothing fancy: hex escapes, string concatenation, array indexing, char-code arithmetic.

The technique for extracting each layer: replace `eval` with a capture function.

```javascript
const vm = require('vm');
const captured = [];
const ctx = vm.createContext({
    eval: (code) => { captured.push(code); },
    Buffer, require, console, process
});
vm.runInContext(layerCode, ctx);
fs.writeFileSync('layer_N.js', captured[captured.length - 1]);
```

Do this five times and you get the actual payload: a function that resolves a C2 address from the Ethereum blockchain, downloads several payloads, XOR-decrypts them, and executes them.

## Stage 2: Ethereum Dead-Drop Resolver

The dropper does not hardcode a C2 IP. Instead, it queries an Ethereum smart contract and reads the `to` field of a transaction. The hex bytes of that address encode the C2 IP.

This is the EtherHiding technique. The RPC providers in this sample were `cloudflare-eth.com` and `eth-mainnet.g.alchemy.com`. The fallback when the resolver fails: `95.135.181.84:443`.

What makes this effective from the attacker's perspective: changing the C2 is a single Ethereum transaction. No binary update, no DNS change, no domain to seize.

## Stage 3: Payload Download and XOR

Seven endpoints, three XOR keys:

| Endpoint | Key | Purpose |
|----------|-----|---------|
| `/0x/cls` | `q4FZkxX{!h,Sr3=@` | Client loader |
| `/0x/ls` | `y-p_>d$0B&@^1aQk` | Boot loader |
| `/0x/cb` | `q4FZkxX{!h,Sr3=@` | RAT body |
| `/0x/clb` | Base64 + XOR | RAT (JSON variant) |
| `/0x/js` | Plaintext | Injector |
| `/0x/npm-migrate` | Plaintext | Persistence |
| `/$/boot` | `ThZG+0jfXE6VAGOJ` | Bootstrap |

The XOR is textbook:

```javascript
function decrypt(data, key) {
    return Buffer.from(data).map((b, i) => b ^ key.charCodeAt(i % key.length));
}
```

One interesting pattern: the dropper runs every decrypted payload **twice**. Once as a detached child process and once via `eval()` in the current process. Belt and suspenders.

## Stage 4: boot.js (obfuscator.io + RC4)

71 KB, single line. obfuscator.io output with RC4 string encryption, array rotation, and self-defending anti-tamper.

Watch out: the self-defending code regex-checks function `.toString()` output. If you beautify the source before patching this out, it enters an infinite loop. Work with the minified source or null out the self-defending functions first.

### boot.js behavior

1. **Fingerprints the host**: hostname, username, platform, arch, CPUs, memory, MAC address
2. **Filters sandboxes**: 20+ checks (`ec2`, `azure`, `jenkins`, `github-actions`, `sandbox`, `cuckoo`, `kali`, `docker`, `vm-`, `qemu`...)
3. **Installs deps**: `axios` and `socket.io-client` into `~/.node_modules`
4. **Fetches the injector**: downloads `/0x/cls`, XOR-decrypts, `eval()`s it
5. **Generates a Python loader**: secondary execution channel independent of Node
6. **Exfiltrates `process.env`**: POST to `/verify-human/<V>`. Any API keys, tokens, or credentials in the environment are gone on first run.

## Stage 5: inz_js.js (the VM-protected injector)

1,561,935 bytes. Custom VM with bytecode dispatch.

The desktop application injector. It backdoors VSCode, Cursor, Antigravity, Discord, and GitHub Desktop, and it is protected by the most aggressive JavaScript obfuscation I have encountered.

### VM architecture

```
Bytes 0-717:         UGQFCH    hash function (seed: 0x9e3779b9)
Bytes 718-1408:      sqPNfOv   numeric lookup table (110 hex entries)
Bytes 1409-135625:   M_hrjg    encoded string blob (134,208 chars)
Bytes 135627-135944: skQSkV    string decoder
Bytes 135945-136068: kXs_xl    array sum function
Bytes 136069-136136: mvkXs3r   array slice
Bytes 136137+:       meWAdu    VM dispatcher (1,336 case labels)
```

Execution flow:

1. `meWAdu` receives a **bytecode array**: a list of integers
2. The dispatch loop: `while (kXs_xl(array) !== target) switch (kXs_xl(array)) { ... }`
3. Each of the 1,336 `case` blocks does some work and **mutates the bytecode array** to steer execution to the next block
4. String literals are encoded in `M_hrjg` and decoded at runtime by `skQSkV(seed, offset, length)`

### Breaking the String Decoder

`skQSkV(seed, offset, length)` decodes a substring from the blob:

```javascript
function skQSkV(seed, offset, length) {
    let result = '';
    for (let i = offset; i < offset + length; i++) {
        result += String.fromCharCode(
            ((M_hrjg.charCodeAt(i) - seed) % 95 + 95) % 95 + 0x20
        );
    }
    return result;
}
```

The output is always printable ASCII (0x20–0x7E). I initially hoped I could filter wrong seeds by checking for non-printable output, but **every seed produces valid printable text**. No shortcut there.

### Three Attempts at Deobfuscation

**Attempt 1, pure static resolution.** Trace seed values from literals. Resolved ~4,000 strings. Good start, not enough.

**Attempt 2, track bytecode mutations.** Simulate the array state across case blocks. Failed silently because JavaScript's `Number('-0x94')` returns `NaN`, not `-148`. After fixing with `new Function('return [...]')()`, got ~6,000 strings but ~1,000 were wrong.

**Attempt 3, VM ground truth + hybrid verification.** Hook `skQSkV` and run the actual VM for the first ~500 case blocks. Cross-reference static results against VM captures.

| Metric | Value |
|--------|-------|
| Total call sites | 7,628 |
| Resolved (static + VM) | 6,346 (83.2%) |
| Verification accuracy | 94.4% |
| Skipped (inconsistent) | 1,068 |
| Unresolved | 1,282 |

**83.2%** was enough to understand the full behavior.

### Injector behavior

With 83% of strings decoded, the injector's behavior is readable:

1. Resolve C2 via Ethereum → extract IP
2. Fetch injection payloads for each target app
3. For each app (VSCode, Cursor, Antigravity, Discord, GitHub Desktop):
   - Locate the main JS entry point
   - Back up original as `.inz.orig`
   - Write malicious sidecar as `.inz.cjs`
   - Patch entry point to load sidecar on app startup
   - Atomic write: `.inz.tmp` → `renameSync`
4. Check injection markers (`__inzCR`, `__inzRQ`) to avoid double-injection

## Stage 6: cb.js (the RAT)

**C2**: Socket.IO, real-time bidirectional. **Session ID format**: `hostname$username`.

15+ commands:

| Command | Purpose |
|---------|---------|
| `ss_rsh` | Interactive remote shell |
| `ss_dir` | List directory |
| `ss_fle` | Exfiltrate file |
| `ss_fla` | Write to file |
| `ss_exe` | Execute arbitrary command |
| `ss_bro` | Steal browser data |
| `ss_clp` | Monitor clipboard |
| `ss_inz` | Trigger app injection |
| `ss_pyp` | Fetch + run Python payload |
| `ss_upd` | Self-update |
| `ss_prc` | List processes |

## Stage 7: npm_migrate.js (persistence)

93 lines, unobfuscated, and my favorite piece of tradecraft in the entire chain.

It finds every `npm` installation on the system and appends boot code to `cli.js`:

```javascript
\r\n<200 SPACES>/*M260630A*/global['e']='NPM';global.i="A4";(function(){...})();
```

The 200 spaces push the malicious code off-screen in most editors. `cat cli.js` looks clean. You need `wc -c` or an explicit `grep` for the marker to spot it.

Where it looks for npm:

1. `npm root -g`
2. `npm prefix -g`
3. Next to `process.execPath`
4. `%APPDATA%\npm\` (Windows)
5. **Every version under `~/.nvm/versions/node/`**

Developers using nvm with 10+ Node versions installed? Every single one gets backdoored.

## IOCs

**Network**:
- `95.135.181.84:443` (hardcoded fallback C2, HTTP not HTTPS)
- Ethereum RPC to `cloudflare-eth.com`, `eth-mainnet.g.alchemy.com`
- Paths: `/0x/cls`, `/0x/ls`, `/0x/cb`, `/0x/clb`, `/0x/js`, `/0x/npm-migrate`, `/$/boot`

**Filesystem**:
- `~/.node_modules/.npm-ws-runner.js` / `.npm-ws.json` / `.npm-ws.pid` / `.npm-ws.log`
- `.inz.cjs`, `.inz.orig`, `.inz.tmp` alongside Electron app entry points
- `~/.pyp/` (Python installed from C2 on Windows)

**Markers**:
- `/*M260630A*/`, `/*RS260605*/`, `/*NPM_WS_SHIM*/`
- `__inzCR`, `__inzRQ`
- `global['e']='NPM'`

**XOR keys**: `q4FZkxX{!h,Sr3=@`, `y-p_>d$0B&@^1aQk`, `ThZG+0jfXE6VAGOJ`

## Campaign Timeline

| Marker | Date |
|--------|------|
| `/*C250617A*/` | June 2025 |
| `/*C250620A*/` | June 2025 |
| `/*C260511A*/` | May 2026 |
| `/*RS260605*/` | June 2026 |
| `/*M260630A*/` | June 2026 |
| Version `260902` | September 2026 |

Active development spanning 15+ months.

## What I would do differently

If I were to do this again, I would build a full bytecode array state tracker: a lightweight interpreter that executes only the array mutations in each case block, in order, without running the actual payload logic. That would give correct seeds for 100% of call sites. The complication is the double call to `kXs_xl` (once per `while` check, once per `switch`), which means the array state changes between the condition check and the case body.

83.2% deobfuscation coverage was enough to understand everything. Full 100% would require building a complete bytecode interpreter, which is a fun project but was not necessary for the analysis. Sometimes good enough is good enough.

## Detection notes

- `preinstall` hooks remain the dominant initial execution vector in npm
- Blockchain C2 is becoming standard. Detection needs to focus on anomalous RPC calls from non-blockchain apps
- npm CLI integrity monitoring is non-negotiable in dev environments. Check `cli.js` file sizes periodically
- The `.node_modules` dotfolder in `$HOME` is a perfect hiding spot. It looks legitimate

---

*All samples analyzed in an isolated environment. IOCs shared for defensive purposes.*
