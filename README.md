# Network Information Gathering, Monitoring & Troubleshooting (NirSoft Tools)

Hands-on cybersecurity practical work using **six NirSoft utilities on Windows 11** to discover local devices, inspect active TCP/UDP ports, capture live traffic, monitor DNS queries, review adapter statistics, and test host connectivity.

---

## Practicals Overview

| # | Tool | Focus Area | Key Observations | Screenshot |
|---|---|---|---|---|
| **01** | **Wireless Network Watcher** | Local Network Discovery | Identified active devices on the personal Wi-Fi network (router + Intel laptop, detection count: 2) | ![Wireless Network Watcher](01_networkwatcher.png) |
| **02** | **CurrPorts** | Active Ports & Processes | Mapped 160 total ports / 6 remote connections — HTTPS (`443`), PostgreSQL listening (`5432`), mDNS (`UDP 5353`), Chrome, OneDrive, Google Drive | ![CurrPorts](02_currports.png) |
| **03** | **NetworkTrafficView** | Live Packet Monitoring | Captured IPv4 & IPv6 flows across HTTPS (`TCP 443`), DNS (`UDP 53`), and HTTP (`TCP 80`) with packet/size stats | ![NetworkTrafficView](03_networktrafficview.png) |
| **04** | **DNSQuerySniffer** | DNS Query & Response Logging | Captured `A` (IPv4), `AAAA` (IPv6), `CNAME`, and `HTTPS` records with ~16 ms lookup durations (`nslookup google.com`) | ![DNSQuerySniffer](04_dnsquerysniffer.png) |
| **05** | **AdapterWatch** | Network Interface Diagnostics | Inspected 7 adapters (active Realtek 8852BE-VT Wi-Fi 6 NIC at ~144 Mbps, VMware `VMnet1`/`VMnet8`, Bluetooth, GbE) | ![AdapterWatch](05_adapterwatch.png) |
| **06** | **PingInfoView** | Connectivity & Latency Testing | Tested `1.1.1.1` (5.98 ms, TTL 59), `8.8.8.8` (5.87 ms, TTL 120), `google.com` (28.49 ms, TTL 117), plus `Bad Host Name` handling | ![PingInfoView](06_pinginfoview.png) |

---

## Tools & Environment

* **OS:** Windows 11
* **Source:** [NirSoft Official Website](https://www.nirsoft.net/)
* **Utilities Used:** Wireless Network Watcher, CurrPorts, NetworkTrafficView, DNSQuerySniffer, AdapterWatch, PingInfoView
* **Supporting Commands:** `nslookup google.com`, `ipconfig /all`

---

## Repository Structure

```text
├── README.md
├── Task_perform.md
├── 01_networkwatcher.png
├── 02_currports.png
├── 03_networktrafficview.png
├── 04_dnsquerysniffer.png
├── 05_adapterwatch.png
└── 06_pinginfoview.png
