<div align="center">

# TC8 Layer 3–7 Automated Testing

**Commercial automated test solution for OA TC8 Automotive Ethernet ECU conformance**

[![Language](https://img.shields.io/badge/C%2B%2B-17-blue.svg)](https://en.cppreference.com/w/cpp/17)
[![Spec](https://img.shields.io/badge/spec-TC8%20v3.0-orange.svg)](https://www.opensig.org/)
[![Docker](https://img.shields.io/badge/docker-ready-blue.svg)](https://www.docker.com/)
[![Contact](https://img.shields.io/badge/contact-trulymust%40gmail.com-brightgreen.svg)](mailto:trulymust@gmail.com)

<br/>

[中文版](README.zh-CN.md)

<br/>

![UpperTester Report — 19/19 passed](html_report.png)

</div>

---

## What Is This?

A purpose-built C++ test harness that automates ECU conformance testing against the **Open Alliance TC8 Automotive Ethernet ECU Test Specification Layer 3–7 v3.0**. It uses raw socket injection to drive and observe the DUT directly on the wire — independent of the OS network stack — and supports seamless switching between a simulated DUT and a real ECU with a single config change.

---

## The Problem We Solve

TC8 conformance testing is mandatory for automotive ECUs targeting Ethernet-enabled platforms. Today most teams do this manually:

- Engineers hand-craft packets in Wireshark or bespoke scripts
- Test execution takes days per domain
- Results are not reproducible across teams or environments
- Connecting a new ECU means re-writing test scripts from scratch

**This solution automates the entire process** — from packet injection to verdict — across all TC8 Layer 3–7 domains.

---

## Protocol Coverage

| Domain | TC8 Spec Section | Cases |
|--------|-----------------|-------|
| ARP | §4.2 Address Resolution Protocol | 41 |
| ICMPv4 | §4.3 Internet Control Message Protocol v4 | 14 |
| IPv4 | §4.4 Internet Protocol Version 4 | 30 |
| IPv4 AutoConf | §4.5 Dynamic IPv4 Link-Local Address | 29 |
| UDP | §4.6 User Datagram Protocol | 31 |
| DHCPv4 | §4.7 DHCPv4 Client | 52 |
| TCP | §4.8 Transmission Control Protocol | 116 |
| SOME/IP Server | §5.1.5 SOME/IP Server | 93 |
| SOME/IP ETS | §5.1.6 ETS Test Cases | 137 |
| **Total** | | **543** |

543 active test cases, all mapped 1-to-1 against the TC8 v3.0 specification.

---

## Key Capabilities

**Raw packet injection**
Packets are constructed byte-by-byte and injected via raw Ethernet sockets, bypassing the tester's OS network stack entirely. This is essential for TC8 cases involving malformed, out-of-order, or boundary-condition packets that a normal socket API would reject or rewrite.

**ECU-agnostic design**
Test logic is decoupled from the backend via a `DutTarget` abstraction layer. Switching from a simulated DUT to a real ECU requires only a config file change — no code modifications, no re-integration work.

**Built-in observability**
Every test run automatically produces:
- `replay.pcap` — Wireshark-readable packet trace
- `capture.pcap/pcapng` — live raw wire capture (when tcpdump/dumpcap is available)
- `result.xml` — JUnit XML for CI pipeline integration
- `steps.jsonl` / `someip.jsonl` — structured step and message logs

**Reproducible execution**
Docker-based two-container mode runs tester and DUT on separate IPs with real wire-path packet capture. Results are identical across machines and environments.

| Wireshark live capture | Structured run output |
|:---:|:---:|
| ![Wireshark capture showing SOME/IP and TCP/UDP traffic](wireshark_reply.png) | ![Structured test output with pcap paths and verdicts](test_report.png) |

---

## How It Works

```
┌──────────────────────────────────────────┐
│              Test Case Layer              │
│   cases/{arp,tcp,udp,someip,...}/*.cpp   │
└────────────────┬─────────────────────────┘
                 │  DutTarget / EtsClient
┌────────────────▼─────────────────────────┐
│            Harness / Runner               │
│   CaseRegistry · Reporter · TraceCollector│
└────────────────┬─────────────────────────┘
                 │  raw sockets / SOME-IP codec
┌────────────────▼─────────────────────────┐
│          Network / Protocol Layer         │
│  RawEthernet · IPv4 · TCP · UDP · ARP    │
│  SOME/IP RPC · SOME/IP-SD Codec          │
└────────────────┬─────────────────────────┘
                 │
      ┌──────────▼──────────┐
      │    ECU under test   │
      └─────────────────────┘
```

---

## Deployment Modes

| Mode | Description |
|------|-------------|
| `simulated` | Built-in DUT simulator — no ECU hardware required |
| `wire_simulated` | Tester and simulator on separate IPs (Docker two-container) |
| `real_ecu` | Connect directly to a real ECU |

*Running TCP closing cases against a real ECU — 6/6 pass:*

![TCP closing cases running against real ECU, 6/6 passed](tcp-closing.png)

---

## Interested?

If you are working on TC8 certification, ECU bring-up, or automated Ethernet conformance testing and want to learn more about licensing, integration, or a demo:

<div align="center">

### 📬 [trulymust@gmail.com](mailto:trulymust@gmail.com)

</div>

---

<div align="center">
<sub>Based on Open Alliance TC8 Automotive Ethernet ECU Test Specification Layer 3–7 v3.0</sub>
</div>
