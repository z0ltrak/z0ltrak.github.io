---
title: "Halo2Shell: Unauthenticated RCE Chain, Stage by Stage"
date: 2026-12-28
description: "Root-cause analysis of the Halo2Shell pre-auth-to-SYSTEM exploit chain against HaloPSA (9.8 critical): authorization-by-data-shape bypass, abandoned WebKit rendering engine, and SeImpersonatePrivilege escalation."
malware_family: "Halo2Shell"
malware_type: "exploit-chain"
platform: "windows"
severity: "Critical"
tags: ["rce", "privilege-escalation", "exploit-analysis"]
---

On December 27, 2026, researcher Sean Bales disclosed Halo2Shell, an unauthenticated pre-auth-to-SYSTEM exploit chain against HaloPSA, rated 9.8 critical and demonstrated against version 2.250.112. Halo took every hosted instance offline within hours; self-hosted customers had to patch by hand. No CVE has been assigned at time of writing.

This is not a reproduction of the exploit. A working PoC is already public, and the chain's self-hosted population is still in the process of patching, so adding exploitation detail serves no defensive purpose and only increases risk for whoever hasn't updated yet. What follows instead is a stage-by-stage root-cause analysis: for each stage, the class of bug involved, why that class is dangerous in general, and what architectural decision made it reachable here.

## Stage 1: Authorization bypass dressed as a data-format problem

The entry point was an unauthenticated request to HaloPSA's ticket ingestion API, accepted because it was shaped like a legitimate third-party integration payload (a Slack import). The deeper issue is that the application's trust model treated *data shape* as a proxy for *data trust*. Anything that could be made to look like a known integration format inherited that integration's implicit privilege, including direct database access using the application's own service-level credentials rather than a caller-scoped one.

This is a recognizable anti-pattern: any system that authenticates *integrations* rather than *requests* is vulnerable to exactly this shape of bypass. The authentication boundary and the authorization boundary have been collapsed into one check ("does this look like the format X sends?") instead of two ("is this X?" and separately "what is X allowed to do?"). The injection itself is just the payload that rides along once that boundary collapses; the collapse is the actual root cause.

## Stage 2: A 2011-era rendering engine, still alive, still exploitable

The second stage pivots through HaloPSA's bundled HTML-to-image renderer: CoreHtmlToImage, wrapping wkhtmltoimage 0.12.5, which itself embeds a WebKit build dated to 534.34, a Qt WebKit snapshot from around 2011.

wkhtmltopdf/wkhtmltoimage has not meaningfully maintained its embedded rendering engine in years; the upstream project itself has told users to migrate away. Meanwhile, actively maintained WebKit forks (WebKitGTK, WPE WebKit) have continued shipping security advisories for memory-corruption classes (heap-use-after-free, type confusion, out-of-bounds write in HTML/CSS parsing and rendering layers) every year since, across dozens of individually patched CVEs. A frozen, decade-old WebKit snapshot is frozen with all of those bug classes still live inside it, and with none of the hardening (ASLR improvements, better allocator mitigations, sandboxing) that newer engines have picked up since.

The architectural lesson: a native, memory-unsafe rendering engine bundled as a dependency inside a business application, invoked on content the application doesn't fully control, is a standing remote-code-execution surface. It will keep producing incidents until products stop embedding abandoned rendering engines to generate PDFs and report images. This is the same underlying hazard class that has shown up repeatedly across wkhtmltopdf-dependent tooling for years.

## Stage 3: Turning a service account into SYSTEM

The final stage required the IIS application pool identity to hold `SeImpersonatePrivilege`, combined with permissive local COM activation. This isn't a HaloPSA-specific bug; it's one of the best-documented privilege-escalation primitives on Windows.

Windows allows a process holding SeImpersonatePrivilege to impersonate the access token of any user that authenticates to it. The "Potato" family of techniques (RottenPotato, JuicyPotato, RoguePotato, PrintSpoofer, GodPotato) all abuse the same underlying mechanism in different ways: they trick a SYSTEM-level service into authenticating to a listener the attacker controls, by coercing a DCOM activation request. The original technique forces the DCOM activation service to instantiate an object and authenticate as SYSTEM over NTLM to a port the attacker is listening on; the attacker's process, holding SeImpersonatePrivilege, impersonates the resulting token and spawns a process as SYSTEM.

The reason this keeps working across years of "Potato" variants is structural: SeImpersonatePrivilege is routinely granted to service accounts (IIS app pools, SQL Server, scheduled task runners) because many legitimate server workloads genuinely need to impersonate calling users. Microsoft's mitigations have targeted specific abuse paths one at a time (DCOM activation on loopback, specific CLSIDs, specific RPC coercion paths), and each mitigation has been followed by a new variant abusing a different coercion primitive. Any service account carrying that privilege is a standing privilege-escalation risk the moment code execution is achieved under it, which is exactly why stage 2 was enough to reach stage 3.

## Why the chain matters more than any single stage

None of these three stages is individually novel. Authorization-by-data-shape bypasses, embedded abandoned rendering engines, and SeImpersonatePrivilege-to-SYSTEM escalation are each well-documented, independently known risk patterns. What made Halo2Shell critical was that all three existed in the same product, reachable from the same unauthenticated entry point, in sequence.

This is the pattern worth threat-modeling for in any similar product: an internet-facing ingestion endpoint, backed by a service account with broad database and OS privileges, that hands untrusted data to a native rendering or document-generation component. That shape recurs across ITSM, PSA, and helpdesk software generally.

## ATT&CK mapping

| Stage | Technique | Why |
|---|---|---|
| Unauthenticated entry | T1190: Exploit Public-Facing Application | Trust-boundary collapse on data-shape-based auth |
| Privileged DB write | T1068: Exploitation for Privilege Escalation | Service-level DB credential used for caller-originated query |
| Admin credential creation | T1098 / T1136: Account Manipulation / Create Account | Privileged API application created without admin involvement |
| Renderer code execution | T1203: Exploitation for Client Execution | Memory-corruption class bug in embedded WebKit snapshot |
| App pool to SYSTEM | T1134.001: Token Impersonation/Theft | SeImpersonatePrivilege + DCOM activation coercion |

## Detection guidance

- Unexpected Administrator-scoped API applications in HaloPSA's audit log.
- Administrator password changes with no corresponding help desk/change-management ticket.
- `w3wp.exe` spawning child processes it has no legitimate reason to spawn, especially shells or living-off-the-land binaries. This is the single highest-value detection point in this chain: it marks the pivot from "web request" to "code execution."
- New or modified files in the ticket attachment store with no corresponding user-initiated upload.
- For self-hosted instances, auditing which service accounts hold SeImpersonatePrivilege and whether that privilege is actually required is a durable mitigation that outlives this specific chain, since it closes the stage-3 pivot regardless of what achieves stage-2 code execution next time.

## The actual lesson

Patch HaloPSA. But the durable fix is removing the standing conditions that made the chain possible: collapsing auth-by-shape into real authentication, retiring embedded rendering engines that haven't been maintained in a decade, and auditing which service accounts really need SeImpersonatePrivilege. Those three fixes would have prevented this chain regardless of which specific bug started it, and they'll prevent the next one too.

---

*Credit for discovery and responsible disclosure: Sean Bales. Incident reporting and defensive guidance referenced from Huntress and MSPNightmare. This analysis is built from public reporting plus established, publicly documented background on the WebKit and Windows privilege-escalation bug classes involved.*
