<div align="center">

# TC8 Layer 3–7 Automated Testing

**Commercial automated test solution for OA TC8 Automotive Ethernet ECU conformance**

[![Language](https://img.shields.io/badge/C%2B%2B-17-blue.svg)](https://en.cppreference.com/w/cpp/17)
[![Spec](https://img.shields.io/badge/spec-TC8%20v3.0-orange.svg)](https://www.opensig.org/)
[![Docker](https://img.shields.io/badge/docker-ready-blue.svg)](https://www.docker.com/)
[![Contact](https://img.shields.io/badge/contact-trulymust%40gmail.com-brightgreen.svg)](mailto:trulymust@gmail.com)

<br/>

![UpperTester Report — 19/19 passed](html_report.png)

<br/>

**[ [English](#english) | [中文](#中文) ]**

</div>

---

<a id="english"></a>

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

<br/><br/>

---

<a id="中文"></a>

## 产品介绍

这是一套专为车载以太网 ECU 一致性测试构建的 C++ 测试框架，覆盖 **Open Alliance TC8 Automotive Ethernet ECU Test Specification Layer 3–7 v3.0** 全部测试域。框架通过原始套接字在链路层直接注入和观察报文，完全独立于操作系统网络栈，只需修改一行配置即可在仿真 DUT 与真实 ECU 之间无缝切换。

---

## 解决什么问题

TC8 一致性测试是搭载以太网的车载 ECU 进入整车平台的必经环节。目前大多数团队依赖手工测试：

- 工程师手动在 Wireshark 或自制脚本里构造报文
- 单个测试域执行需要数天时间
- 结果难以在不同团队和环境间复现
- 接入新 ECU 几乎意味着重写所有测试脚本

**本方案实现全流程自动化** — 从报文注入到测试结论 — 覆盖 TC8 Layer 3–7 所有测试域。

---

## 协议覆盖范围

| 测试域 | TC8 规范章节 | 用例数 |
|--------|------------|-------|
| ARP | §4.2 地址解析协议 | 41 |
| ICMPv4 | §4.3 互联网控制消息协议 v4 | 14 |
| IPv4 | §4.4 网际协议第 4 版 | 30 |
| IPv4 AutoConf | §4.5 IPv4 链路本地地址动态配置 | 29 |
| UDP | §4.6 用户数据报协议 | 31 |
| DHCPv4 | §4.7 DHCPv4 客户端 | 52 |
| TCP | §4.8 传输控制协议 | 116 |
| SOME/IP Server | §5.1.5 SOME/IP 服务端 | 93 |
| SOME/IP ETS | §5.1.6 ETS 测试用例 | 137 |
| **合计** | | **543** |

543 条有效用例，全部与 TC8 v3.0 规范条款一一对应。

---

## 核心能力

**原始报文注入**
报文按字节构造后通过原始以太网套接字直接注入，完全绕过 tester 侧操作系统网络栈。TC8 中大量用例需要发送格式异常、乱序或边界条件报文，普通 socket API 会拒绝或改写这些报文，本方案从根本上解决这一问题。

**ECU 无关设计**
测试逻辑通过 `DutTarget` 抽象层与后端实现解耦。从仿真 DUT 切换到真实 ECU，只需修改配置文件，无需改动任何测试代码，也无需重新集成。

**内置可观测性**
每次测试运行自动生成：
- `replay.pcap` — Wireshark 可读回放包
- `capture.pcap/pcapng` — 链路层实时抓包（需 tcpdump/dumpcap）
- `result.xml` — JUnit XML，可直接接入 CI 流水线
- `steps.jsonl` / `someip.jsonl` — 结构化执行步骤和报文日志

**可复现执行**
Docker 双容器模式将 tester 和 DUT 部署在独立 IP 上，进行真实链路抓包，结果在任何机器和环境下完全一致。

| Wireshark 实时抓包 | 结构化运行产物 |
|:---:|:---:|
| ![Wireshark 抓包：SOME/IP 与 TCP/UDP 真实报文](wireshark_reply.png) | ![结构化测试输出，含 pcap 路径与测试结论](test_report.png) |

---

## 工作原理

```
┌──────────────────────────────────────────┐
│              测试用例层                   │
│   cases/{arp,tcp,udp,someip,...}/*.cpp   │
└────────────────┬─────────────────────────┘
                 │  DutTarget / EtsClient 接口
┌────────────────▼─────────────────────────┐
│            Harness / Runner               │
│  CaseRegistry · Reporter · TraceCollector│
└────────────────┬─────────────────────────┘
                 │  raw socket / SOME-IP codec
┌────────────────▼─────────────────────────┐
│           网络 / 协议层                   │
│  RawEthernet · IPv4 · TCP · UDP · ARP    │
│  SOME/IP RPC · SOME/IP-SD Codec          │
└────────────────┬─────────────────────────┘
                 │
      ┌──────────▼──────────┐
      │   被测 ECU / 仿真   │
      └─────────────────────┘
```

---

## 部署模式

| 模式 | 说明 |
|------|------|
| `simulated` | 内置 DUT 仿真器，无需 ECU 硬件 |
| `wire_simulated` | tester 与仿真器在独立 IP 上运行（Docker 双容器） |
| `real_ecu` | 直连真实 ECU |

*真实 ECU 上运行 TCP closing 用例 — 6/6 全部通过：*

![TCP closing 用例对接真实 ECU，6/6 pass](tcp-closing.png)

---

## 感兴趣？

如果您正在进行 TC8 认证、ECU 集成验证或以太网一致性自动化测试，欢迎联系我们了解授权、集成方案或安排演示：

<div align="center">

### 📬 [trulymust@gmail.com](mailto:trulymust@gmail.com)

</div>

---

<div align="center">
<sub>Based on Open Alliance TC8 Automotive Ethernet ECU Test Specification Layer 3–7 v3.0</sub>
</div>
