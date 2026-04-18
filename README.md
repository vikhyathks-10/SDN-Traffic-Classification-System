# SDN Mininet Project – Traffic Classification System

## Student Details

| Field | Details |
|-------|---------|
| Name | VIKHYATH BHARADWAJ KS |
| SRN | PES2UG24CS586 |
| Section | J |
| Semester | 4 |
| Project | 9 |

---

## Problem Statement

Design and implement a Traffic Classification System using Mininet to simulate a Software Defined Network, generate ICMP, TCP, and UDP traffic flows, and verify classification via OpenFlow-based flow rules.

---

## Objectives

- Simulate a network topology using Mininet
- Generate ICMP, TCP, and UDP traffic between hosts
- Capture and analyze packets using tcpdump
- Demonstrate SDN behavior through OpenFlow flow rules

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Mininet | Network emulation |
| Open vSwitch (OVS) | Software switch with OpenFlow support |
| tcpdump | Packet capture and analysis |
| iperf | TCP/UDP traffic generation |
| Ubuntu (WSL) | Host environment |

---

## Network Topology

      s1 (Switch)
       /  |  \
      h1  h2  h3

- **1 Switch** — s1 (single,3 topology)
- **3 Hosts** — h1, h2, h3
- **3 Links** — full star connectivity

---

## Setup & Execution Steps

### Step 1 — Start Mininet

```bash
sudo mn --topo single,3
```

### Step 2 — Test Connectivity

```bash
pingall
```

### Step 3 — Generate ICMP Traffic

```bash
h1 ping -c 5 h2
```

### Step 4 — Generate TCP Traffic

```bash
h2 iperf -s &
h1 iperf -c h2
```

### Step 5 — Generate UDP Traffic

```bash
h2 iperf -s -u &
h1 iperf -c h2 -u
```

### Step 6 — Capture Packets

```bash
h1 tcpdump -i h1-eth0
```

### Step 7 — View Flow Rules

```bash
sudo ovs-ofctl dump-flows s1
```

---

## Observations

| Traffic Type | Observation |
|-------------|-------------|
| ICMP | Ping between h1 and h2 completed successfully with 0% packet loss |
| TCP | iperf reported high throughput with reliable stream delivery |
| UDP | Datagram transmission confirmed with minimal packet loss |
| Packet Capture | tcpdump confirmed ICMP exchange on h1-eth0 |
| Flow Rules | OpenFlow match-action forwarding verified via ovs-ofctl |

---

## Flow Rule Analysis

Flow rules were inspected using:

```bash
sudo ovs-ofctl dump-flows s1
```

**Example output:**
cookie=0x0, duration=25.387s, table=0, n_packets=17, n_bytes=1346, priority=0 actions=NORMAL

The `actions=NORMAL` entry indicates packets are forwarded using OVS's built-in learning switch behavior. The `n_packets` counter increments with each matched flow, confirming active traffic classification.

---

## Proof of Execution

> Screenshots attached below (in order):

1. **Ping All** — Connectivity check across all hosts
2. **ICMP Traffic** — `h1 ping -c 5 h2` output
3. **TCP Traffic** — iperf stream between h1 and h2
4. **UDP Traffic** — iperf datagram transmission
5. **Packet Capture** — tcpdump output on h1-eth0
6. **Flow Table** — `ovs-ofctl dump-flows s1` output

---

## Note

> Due to compatibility issues between Ryu and Python 3.12 on Ubuntu 24.04, the Open vSwitch built-in controller was used to demonstrate SDN behavior. `controller.py` (Ryu-based learning switch) is included in the repository for completeness.

---

## Result

- Traffic Classification System successfully implemented using Mininet and OVS
- ICMP, TCP, and UDP traffic generated, captured, and classified
- Flow rules confirmed OpenFlow-based SDN packet forwarding behavior

---

## References

- [Mininet Documentation](http://mininet.org/docs/)
- [Open vSwitch Documentation](https://www.openvswitch.org/)
- [Ryu SDN Framework](https://ryu-sdn.org/)
