<div align="center">

# TC8 Layer 3–7 自动化测试

**面向 OA TC8 车载以太网 ECU 一致性认证的商业测试方案**

[![Language](https://img.shields.io/badge/C%2B%2B-17-blue.svg)](https://en.cppreference.com/w/cpp/17)
[![Spec](https://img.shields.io/badge/spec-TC8%20v3.0-orange.svg)](https://www.opensig.org/)
[![Docker](https://img.shields.io/badge/docker-ready-blue.svg)](https://www.docker.com/)
[![Contact](https://img.shields.io/badge/联系方式-trulymust%40gmail.com-brightgreen.svg)](mailto:trulymust@gmail.com)

<br/>

[English](README.md)

<br/>

![UpperTester Report — 19/19 全部通过](html_report.png)

</div>

---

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

如果您正在进行 TC8 认证、ECU 集成验证或以太网一致性自动化测试，欢迎联系了解授权方案、集成支持或安排演示：

<div align="center">

### 📬 [trulymust@gmail.com](mailto:trulymust@gmail.com)

</div>

---

<div align="center">
<sub>基于 Open Alliance TC8 Automotive Ethernet ECU Test Specification Layer 3–7 v3.0</sub>
</div>
