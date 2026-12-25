---
title: "MalWhere"
date: 2026-06-01
description: "Automated threat intelligence extraction pipeline. Static and dynamic analysis, IOC normalization, MITRE ATT&CK mapping with confidence scoring, STIX 2.1 export. Validated against Akira, WhiteSnakeStealer, and RoningLoader."
category: "research / tool"
language: "Python + Docker"
status: "active"
icon: "🔬"
tags: ["threat-intelligence", "mitre-attck", "stix", "cape-sandbox", "static-analysis", "dynamic-analysis", "automation", "yara"]
repo: "https://github.com/z0ltrak/MalWhere"
---

Modular pipeline for automated extraction of threat intelligence from malware samples through static and dynamic reverse engineering. Built as a master's thesis at the Universidad Complutense de Madrid (MSc in Cybersecurity, 2025-2026).

The idea: take a malware sample in, get structured IOCs, MITRE ATT&CK technique mappings with confidence scores, and STIX 2.1 bundles out. No manual work between the submission and the finished report, including automatic resubmission of dropped payloads for their own independent analysis.

## Pipeline architecture

```
malware sample
      |
      v
  Static Analysis          Dynamic Analysis
  (pefile, FLOSS,           (CAPE Sandbox,
   DIE, ssdeep,              Wireshark)
   Ghidra headless)
      |                         |
      +------------+------------+
                   v
            Normalizer          -> normalized_iocs.json
            (merge, dedup,
             confidence score)
                   v
            ATT&CK Mapper       -> attck_mapping.json
            (rule-based,         -> navigator_layer.json
             3-tier confidence)
                   v
            Exporter             -> bundle.stix2
            (STIX 2.1, MISP)
```

`run_pipeline.py` runs the whole chain end to end for a given sample. Static analysis, CAPE submission, detonation, resubmission of every dropped file, ATT&CK mapping, and STIX export, all chained automatically.

## Confidence model

Static detection rules use a three-tier system:

| Tier | Criteria | Example |
|------|----------|---------|
| High | Deterministic artifact or coherent multi-import combination | `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread` = T1055 |
| Medium | Suggestive artifact, needs context | `mshta.exe` string = T1218.005 (needs corroboration) |
| Low | Weak signal, combinatorial only | High entropy section alone = possible packing |

The reconciler then cross-references static findings against dynamic (CAPE) findings for the same technique. A technique seen by both sources reaches high confidence. The reconciler also recognizes parent/sub-technique agreement across sources (dynamic `T1547` + static `T1547.001` = match, not just exact ID).

Multi-stage samples get a separate pass: each dropped/extracted component runs through its own independent pipeline, tagged with lineage back to the parent. A dropped payload's capabilities are never folded into the parent binary's confidence scores.

86 of 474 Windows-relevant MITRE ATT&CK techniques covered by static rules, each sourced directly from MITRE's own technique description.

## Validation results

Every automated finding checked against function-level manual Ghidra reverse engineering, not against the pipeline's own output.

| Sample | Precision | Recall | F1 |
|--------|-----------|--------|----|
| Akira (ransomware) | 0.87 | 1.00 | 0.93 |
| WhiteSnakeStealer (.NET infostealer) | 0.97 | 0.70 | 0.81 |
| RoningLoader (parent only) | 0.95 | 0.77 | 0.85 |
| RoningLoader (+ resubmitted drops) | 0.86 | 0.92 | 0.89 |

A 4th family (AsyncRAT) was run as a generality smoke test with no manual ground truth. That exercise surfaced three new extraction bugs across the pipeline, all fixed and verified.

## Families analyzed

| Family | Type | Key techniques |
|--------|------|----------------|
| Akira | Ransomware + EDR-killer | BYOVD, VSS deletion, ChaCha20+RSA, EDR process termination |
| WhiteSnakeStealer | Infostealer | MaaS model, credential theft, keylogging, sandbox evasion |
| RoningLoader | Loader + EDR-killer + RAT | PPL abuse, signed driver abuse, WDAC bypass, Gh0st RAT delivery |

## Environment

Everything runs in Docker. The `core` profile (static analysis + pipeline + ATT&CK Navigator) works out of the box. The `sandbox` profile (CAPE + MISP) requires one-time host setup: libvirt/KVM, building the `cape:kvm` image, and an interactive Windows guest VM install. Dynamic analysis runs in an isolated Docker network with no internet egress.
