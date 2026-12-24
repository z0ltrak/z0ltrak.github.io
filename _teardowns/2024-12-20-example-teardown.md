---
title: "Example: AgentTesla Infostealer"
date: 2024-12-20
description: "Full teardown of an AgentTesla variant delivered via phishing — keylogging, credential theft, and SMTP exfiltration."
malware_family: "AgentTesla"
malware_type: "infostealer"
platform: "windows"
severity: "High"
tags: ["keylogger", "credential-theft", "smtp-exfil", ".net"]
repo: "https://github.com/z0ltrak/example-agenttesla-teardown"
---

> **Note:** This is an example teardown to demonstrate the site template. Replace it with your real research.

## Executive Summary

AgentTesla is a .NET-based infostealer commonly distributed via phishing emails with malicious attachments. This sample was delivered as a `.docx` with an embedded macro that drops a second-stage loader.

## Delivery & Initial Access

The initial vector is a phishing email with a Word document attachment. The macro:

1. Decodes a base64-encoded PE from a text box in the document
2. Drops it to `%APPDATA%\svchost.exe`
3. Establishes persistence via `HKCU\...\Run`

```
Sub AutoOpen()
    Dim encoded As String
    encoded = UserForm1.TextBox1.Text
    ' ... decode and drop payload
End Sub
```

## Capabilities

| Capability | Method |
|---|---|
| Keylogging | `SetWindowsHookEx` with `WH_KEYBOARD_LL` |
| Credential theft | Reads browser SQLite DBs, Windows Credential Manager |
| Screen capture | GDI+ `BitBlt` every 30 seconds |
| Exfiltration | SMTP to attacker-controlled mail server |

## Network Indicators

- **C2:** `mail.example-domain[.]com:587` (SMTP)
- **User-Agent:** `Mozilla/5.0` (hardcoded in HTTP fallback)
- **DNS:** Queries for `checkip.dyndns[.]org` (external IP discovery)

## YARA Rule

```yara
rule AgentTesla_Variant_2024 {
    meta:
        author = "z0ltrak"
        description = "AgentTesla .NET infostealer variant"
    strings:
        $smtp = "smtp" ascii wide
        $keylog = "SetWindowsHookEx" ascii
        $dotnet = "_CorExeMain" ascii
        $ua = "Mozilla/5.0" ascii wide
    condition:
        uint16(0) == 0x5A4D and all of them
}
```

## IOCs

- `sha256: a1b2c3d4e5f6...` (dropper document)
- `sha256: f6e5d4c3b2a1...` (payload PE)
- `mail.example-domain[.]com` (SMTP C2)
- `%APPDATA%\svchost.exe` (drop path)

## Conclusion

Standard AgentTesla variant with no significant evolution from known TTPs. The SMTP exfil channel and .NET obfuscation are consistent with the family's typical behavior. Detection via the YARA rule above and network monitoring for the SMTP pattern should be effective.
