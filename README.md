# 🌐 Mutual Route Redistribution — OSPF ↔ EIGRP Through a Boundary Router

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![OSPF](https://img.shields.io/badge/Protocol-OSPF-teal?style=for-the-badge)
![EIGRP](https://img.shields.io/badge/Protocol-EIGRP-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNP-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Focus-Mutual%20Redistribution-purple?style=for-the-badge)

> A hands-on Cisco Packet Tracer lab bridging two independent routing domains — **OSPF Area 0** and **EIGRP AS 1** — through a single dual-protocol boundary router, with full mutual redistribution verified in both directions using real routing table evidence.

---

## 📖 Overview

Real enterprise networks rarely run a single routing protocol end-to-end — mergers, acquisitions, and legacy infrastructure almost always mean two protocols need to coexist and share routes. This lab builds exactly that scenario: one router speaks OSPF on one side and EIGRP on the other, redistributing routes between the two domains in both directions, and every routing table in the topology is used as evidence to show precisely how each protocol represents routes it learned from the other.

**Goals of this lab:**
- Build a two-domain topology (OSPF Area 0 + EIGRP AS 1) joined by a dual-protocol boundary router
- Configure mutual redistribution in both directions
- Confirm EIGRP's mandatory seed-metric requirement for redistribution
- Verify exactly how each protocol represents externally redistributed routes in its routing table
- Confirm the boundary router itself sees clean, native routes from both sides

---

## 🗺️ Network Topology

![Network topology](images/topology.png)

```
   L1: 10.1.1.1/32           L1: 20.1.1.1/32           L1: 30.1.1.1/32

[PC0-2] 192.168.1.x ─┐                                                    ┌─ 192.168.3.x [PC6-8]
                     ├─[Switch0]──[  R1  ]══1.1.1.0/24══[  R2  ]══2.1.1.0/24══[  R3  ]──[Switch2]─┤
                     ┘   Gi0/0      2911    S0/0/0        2911    g0/1/fg0/1   2911    Gi0/0      ┘
                     192.168.1.1/24                          │
                                                          Gi0/0 192.168.2.1/24

     ◄──────── OSPF AREA 0 ────────►│◄────────────── EIGRP AS 1 ──────────────►
                                    R2 = dual-protocol boundary router,
                                    mutually redistributes between both domains
```

| Device | Role                                                                    |
|--------|-------------------------------------------------------------------------|
| R1     | OSPF-only router — Area 0, LAN1 (192.168.1.0/24)                       |
| R2     | **Boundary router** — runs both OSPF and EIGRP, mutually redistributes  |
| R3     | EIGRP-only router — AS 1, LAN3 (192.168.3.0/24)                        |

---

## 🧾 IP Addressing Table

| Device | Interface   | IP Address    | Protocol      | Purpose               |
|--------|-------------|-----------------|-----------------|---------------------------|
| R1     | Gi0/0       | 192.168.1.1     | OSPF Area 0     | LAN1                        |
| R1     | S0/0/0      | 1.1.1.1         | OSPF Area 0     | To R2                       |
| R1     | Loopback1   | 10.1.1.1        | OSPF Area 0     | Router ID                   |
| R2     | S0/0/0      | 1.1.1.2         | OSPF Area 0     | To R1                       |
| R2     | Gi0/1       | 2.1.1.1         | EIGRP AS 1      | To R3                       |
| R2     | Gi0/0       | 192.168.2.1     | OSPF Area 0     | LAN2                        |
| R2     | Loopback1   | 20.1.1.1        | OSPF Area 0     | Router ID                   |
| R3     | fg0/1       | 2.1.1.2         | EIGRP AS 1      | To R2                       |
| R3     | Gi0/0       | 192.168.3.1     | EIGRP AS 1      | LAN3                        |
| R3     | Loopback1   | 30.1.1.1        | EIGRP AS 1      | Router ID                   |

---

## ⚙️ Key CLI Configuration

### 🔹 R1 — OSPF only
```
R1(config)#router ospf 1
R1(config-router)#network 1.1.1.0 0.0.0.255 area 0
R1(config-router)#network 192.168.1.0 0.0.0.255 area 0
R1(config-router)#network 10.1.1.1 0.0.0.0 area 0
```

### 🔹 R2 — Both protocols + mutual redistribution (the core of this lab)
```
R2(config)#router ospf 1
R2(config-router)#network 20.1.1.1 0.0.0.0 area 0
R2(config-router)#network 192.168.2.0 0.0.0.255 area 0
R2(config-router)#network 1.1.1.0 0.0.0.255 area 0
```
```
R2(config)#router ospf 1
R2(config-router)#redistribute eigrp 1 subnets
```
```
R2(config)#router eigrp 1
R2(config-router)#redistribute ospf 1 metric 1 1 1 1 1
```
> ⚠️ **This last line is the critical part of the lab.** EIGRP does **not** redistribute routes without an explicitly configured seed metric — five values, in order: **bandwidth (kbps)**, **delay (10-microsecond units)**, **reliability (0–255)**, **load (0–255)**, **MTU (bytes)**. Here, all five were set to `1`. OSPF, by contrast, needs no such metric — it silently defaults to External Type 2 (E2) with a cost of `20` if none is specified.

### 🔹 R3 — EIGRP only
```
R3(config)#router eigrp 1
R3(config-router)#network 30.1.1.1 0.0.0.0
R3(config-router)#network 192.168.3.0
R3(config-router)#network 2.1.1.0
```

---

## 🔍 Verification & Evidence

### 1️⃣ R1's view (OSPF side) — every EIGRP route arrives as `O E2`
```
R1#show ip route
O E2  2.1.1.0/24     [110/20] via 1.1.1.2, Serial0/0/0
O     20.1.1.1/32    [110/65] via 1.1.1.2, Serial0/0/0
O E2  30.1.1.1/32     [110/20] via 1.1.1.2, Serial0/0/0
O     192.168.2.0/24 [110/65] via 1.1.1.2, Serial0/0/0
O E2  192.168.3.0/24  [110/20] via 1.1.1.2, Serial0/0/0
```
> **Confirmed:** every route that actually originates on the EIGRP side (`2.1.1.0/24`, `30.1.1.1/32`, `192.168.3.0/24`) shows up as **`O E2`** with an identical fixed cost of **`20`**. Meanwhile, routes native to the OSPF domain itself (`20.1.1.1/32`, `192.168.2.0/24` — both on R2) show as plain `O` with normal accumulated intra-area cost. This confirms OSPF's default redistribution metric type (E2) applies automatically, with zero extra configuration needed on the OSPF side.

### 2️⃣ R3's view (EIGRP side) — every OSPF route arrives as `D EX`
```
R3#show ip route
D EX  1.1.1.0/24      [170/2560000512] via 2.1.1.1, GigabitEthernet0/1
D EX  10.1.1.1/32     [170/2560000512] via 2.1.1.1, GigabitEthernet0/1
D EX  20.1.1.1/32     [170/2560000512] via 2.1.1.1, GigabitEthernet0/1
D EX  192.168.1.0/24  [170/2560000512] via 2.1.1.1, GigabitEthernet0/1
D EX  192.168.2.0/24  [170/2560000512] via 2.1.1.1, GigabitEthernet0/1
```
> **Confirmed:** every route originating from the OSPF domain arrives on R3 as **`D EX`** (EIGRP External) with Administrative Distance **`170`** and an identical fixed composite metric of **`2560000512`** — directly computed from the seed metric (`1 1 1 1 1`) configured on R2. Every single redistributed route carries the exact same value, proving the seed metric — not the route's actual characteristics — determines the metric for every redistributed EIGRP route.

### 3️⃣ R2's view (the boundary router itself) — clean, native routes on both sides
```
R2#show ip route
O     10.1.1.1/32     [110/65] via 1.1.1.1, Serial0/0/0
D     30.1.1.1/32     [90/130816] via 2.1.1.2, GigabitEthernet0/1
O     192.168.1.0/24  [110/65] via 1.1.1.1, Serial0/0/0
D     192.168.3.0/24  [90/28416] via 2.1.1.2, GigabitEthernet0/1
```
> **Confirmed:** R2 sees `10.1.1.1/32` and `192.168.1.0/24` as plain **`O`** (native OSPF, learned directly from R1) and `30.1.1.1/32` / `192.168.3.0/24` as plain **`D`** (native **internal** EIGRP, Administrative Distance `90`, learned directly from R3) — not `D EX`. Redistribution artifacts (`O E2` / `D EX`) only ever appear on routers **beyond** the boundary router; the boundary router itself always sees the original, unmodified route from whichever protocol it was actually learned through.

---

## 📊 Administrative Distance & Metric Comparison

| Route Source (as seen from the *other* domain) | Code   | Administrative Distance | Metric Behavior                          |
|--------------------------------------------------|--------|----------------------------|----------------------------------------------|
| OSPF Intra-area                                    | `O`    | 110                          | Accumulates with hop cost                     |
| OSPF External Type 2 (from EIGRP redistribution)   | `O E2` | 110                          | **Fixed** at seed value (default 20)          |
| EIGRP Internal                                      | `D`    | 90                           | Computed from real bandwidth/delay             |
| EIGRP External (from OSPF redistribution)          | `D EX` | 170                          | **Fixed** — computed once from the manually configured seed metric |

> Both protocols share the same underlying philosophy at the redistribution boundary: **redistributed routes get a fixed, seed-derived metric**, not a metric that reflects real path characteristics on the other side — this is exactly why redistribution can create suboptimal routing if not carefully planned in a real network.

---

## 🎯 Key Learnings

- **OSPF redistributes with a sensible default** (External Type 2, cost 20) if no metric is specified — no extra configuration required.
- **EIGRP does not** — attempting `redistribute ospf 1` without a metric silently fails to inject routes; the seed metric (`bandwidth delay reliability load mtu`) is **mandatory**.
- The exact seed metric values chosen become the **fixed metric for every single redistributed route**, regardless of how different those routes' real characteristics might be — this is visible directly in the identical `2560000512` value across every `D EX` entry on R3.
- **Redistribution artifacts only appear beyond the boundary router.** The router actually performing the redistribution always sees native routes from both protocols — it's every other router in each domain that sees the "translated" version.
- Administrative Distance changes at the boundary: EIGRP External routes carry AD `170` (much higher than EIGRP Internal's `90`), and OSPF doesn't distinguish AD between internal/external at all (`110` either way) — distinguishing them requires reading the route type code, not just the AD.
- This lab is a direct, hands-on model of a common real-world scenario: merging two networks that grew up on different routing protocols, and the metric-translation quirks that come with it.

---

## ✅ Outcomes

- Built and fully documented a working mutual OSPF ↔ EIGRP redistribution topology
- Verified EIGRP's mandatory seed-metric requirement with direct evidence of its effect
- Confirmed the fixed-metric behavior of both `O E2` and `D EX` redistributed routes
- Verified the boundary router's clean, native-route view versus the translated view seen by routers beyond it
- Closed a significant CCNP ENCOR/ENARSI preparation gap around mutual redistribution with a fully hands-on, evidence-backed lab

---

## 🛠️ Tools Used

- Cisco Packet Tracer
- Cisco IOS (OSPF, EIGRP, Route Redistribution)
- `show ip route`, `redistribute eigrp`, `redistribute ospf`

---

## 📸 Screenshots

**R1 IP route**

![R1 IP route](images/01-r1-ip-route.png)

**IP route**

![IP route](images/02-ip-route.png)

**IP route**

![IP route](images/03-ip-route.png)

---

## 👤 Author

**Maaz Khan**
CCNA Certified | Network & NOC Engineer — pursuing CCNP Enterprise (ENCOR/ENARSI)
📍 Lower Dir, KPK, Pakistan
🔗 [LinkedIn](https://www.linkedin.com/in/maazkhanms) · [GitHub](https://github.com/maazkhanms)

---

⭐ If you found this lab useful, consider starring the repo — more RIP, OSPF, EIGRP, BGP, IPv6, and routing-fundamentals labs coming in this series!
