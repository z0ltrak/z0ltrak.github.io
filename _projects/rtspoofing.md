---
title: "RTSPoofing"
date: 2026-11-01
description: "RTSP/RTP man-in-the-middle proxy for recording and replaying IP camera streams. ARP spoofing, transparent RTSP relay, RTP frame injection with sequence/timestamp/SSRC continuity."
category: "offensive tool"
language: "Rust + Python"
status: "active"
icon: "📹"
presented_at: "Barcelona Cybersecurity Congress, Nov 2026"
tags: ["rtsp", "rtp", "mitm", "arp-spoofing", "video-surveillance", "iot", "rust", "tokio"]
repo: "https://github.com/z0ltrak/RTSpoofing"
paper: "https://github.com/z0ltrak/RTSpoofing/blob/main/paper/rtspoofing-paper.pdf"
---

RTSP/RTP man-in-the-middle proxy that can silently record and replay IP camera video streams. Built as a proof-of-concept for security research, presented at the Barcelona Cybersecurity Congress in November 2026 under the title "Trust Me, I'm a Camera."

The large majority of IP cameras and NVRs speak RTSP in plaintext, negotiate an RTP media session with no cryptographic integrity, and trust whatever arrives on the negotiated channel. RTSPoofing exploits this by combining ARP-based network positioning with a byte-transparent RTSP relay and RTP-level frame substitution.

## The attack in three phases

**Phase 1: ARP spoofing.** Poison both the camera's and the NVR's ARP caches so traffic flows through the attacker's machine. Standard technique, nothing new here.

**Phase 2: transparent MITM proxy.** An async Rust/Tokio proxy intercepts the RTSP session (DESCRIBE, SETUP, PLAY) and forwards everything to the real camera. The NVR authenticates with the camera as usual; we just relay the credentials untouched. We are not bypassing auth, we are sitting inside a session two already-authenticated parties are having.

While relaying, the proxy's RTPProbe analyzes the first live frames to auto-detect payload type, SSRC, codec (H.264/H.265), and FPS from the 90 kHz RTP clock deltas. Zero manual configuration required.

**Phase 3: frame injection.** On command, the proxy stops forwarding real camera frames and starts injecting pre-recorded ones from a `.rtp` capture file. Every injected frame gets its RTP headers rewritten for continuity with the live stream that preceded it:

```rust
seq  = last_live_seq.wrapping_add(idx + 1);
ts   = last_live_ts.wrapping_add(idx * ts_per_frame);
ssrc = detected_ssrc;
```

Frames are paced on a fixed-interval clock (one tick per `1/fps`), not sent as fast as the network allows. Bursting frames floods the NVR's jitter buffer and causes visible corruption. The proxy also emits synthetic RTCP Sender Reports so the wall-clock metadata stays current.

To the NVR: indistinguishable from the real camera. Same protocol, same parameters, same apparent source.

## Transport support

Both RTSP transport modes, auto-detected per session from the SETUP request:

- **TCP-interleaved** (`RTP/AVP/TCP;interleaved=X-Y`): media is `$`-framed inside the RTSP TCP connection.
- **UDP** (`RTP/AVP;unicast;client_port=X-Y`): the proxy rewrites the SETUP negotiation to redirect datagrams through four proxy-owned sockets per track, preventing the kernel from IP-forwarding them past the proxy.

## Physical trigger

The repo includes an ESP32 button trigger and a CLI controller (`rtspoof-ctl`) for live demos. Wire a button, press it, the stream swaps. Press again, it goes back to live.

## Defenses

- Dedicated VLAN for camera traffic
- Dynamic ARP Inspection (DAI) on managed switches
- RTSP over TLS (RTSPS), which breaks the transparent relay
- ARP/network anomaly monitoring (arpwatch, NDR/XDR)
