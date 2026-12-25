# Packet Sniffer and Traffic Analyzer

A Python networking project that decodes Ethernet frames one header at a time. During a live capture, it prints MAC addresses, follows IPv4 packets into their TCP, UDP, or ICMP headers, and keeps a running count of each protocol. When the capture ends, it writes a traffic report and offers three ways to visualize the protocol mix.

## Sample traffic report

This offline example feeds 40 synthetic Ethernet frames through the sniffer. The percentage chart is the program’s own output (menu option 2). The two ARP frames appear under **Other**.

![Protocol distribution of 40 synthetic frames: TCP 60%, UDP 25%, ICMP 10%, Other 5%.](examples/protocol-distribution.png)

```text
Total Packets Captured: 40
TCP Packets: 24, UDP Packets: 10, ICMP Packets: 4, Other: 2
```

The 38 IPv4 packets ranged from **28 to 64 bytes** and averaged **47.58 bytes**. The busiest source, `192.0.2.10`, sent 19. The port summary counted 24 TCP packets involving port 80 and 10 UDP packets involving port 53, including traffic in both directions.

[View the full sample report](examples/report.txt)

## Decode one packet

A ping request makes a useful first example. The IPv4 header tells you **where** the packet is going, while the ICMP header tells you **what** it is asking for. You can see both by passing a synthetic frame to the same decoder functions used during live capture.

From the repository root, install the dependencies:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install matplotlib numpy
```

Run this example in the same shell. It works offline and needs no capture privileges.

```sh
python - <<'PY'
from sniffer import ethernet_head, ipv4_packet, icmp_packet

frame = bytes.fromhex(
    "020000000002 020000000001 0800 "                 # Ethernet
    "4500001c0001000040018ea9 c0000201 c6336402 "     # IPv4
    "0800f7fd00010001"                                # ICMP echo request
)
_, _, _, ip_data = ethernet_head(frame)
_, _, ttl, _, source, target, payload, *_ = ipv4_packet(ip_data)
icmp_type, code, _, _ = icmp_packet(payload)

print(f"{source} -> {target} | TTL {ttl} | ICMP type {icmp_type}, code {code}")
PY
```

Expected output:

```text
192.0.2.1 -> 198.51.100.2 | TTL 64 | ICMP type 8, code 0
```

## Run a live capture on Linux

[sniffer.py](sniffer.py) uses a Linux `AF_PACKET` raw socket. From the repository root, run it with a Python interpreter that has the dependencies above and permission to open a raw socket. For example, on a local Linux machine where you administer the network capture:

```sh
sudo .venv/bin/python sniffer.py
```

1. Enter **1** to begin. The terminal prints a breakdown for each received frame.
2. After at least one IPv4 packet appears, press **Ctrl+C**. The program writes `report.txt` in the current directory, replacing any earlier report. Its length summary requires at least one IPv4 packet.
3. Choose **0** for a pie chart, **1** for a doughnut chart, or **2** for a pie chart with percentages. An interactive Matplotlib backend displays the chart.

## Reading the report

| Report field | What it counts |
| --- | --- |
| Protocol totals | All captured frames, grouped as TCP, UDP, ICMP, or Other. Other includes non-IPv4 frames and unhandled IPv4 protocols. |
| Source activity | IPv4 packets grouped by source address, busiest sources first. |
| Packet lengths | Minimum, maximum, and mean of the IPv4 total-length field, in bytes. Ethernet header bytes are excluded. |
| Port usage | Both source and destination port appearances in TCP and UDP packets. |
| HTTP and DNS | Packets with TCP port 80 or UDP port 53 at either endpoint. Requests and responses can both contribute to these counts. |

For the single synthetic frame above, the reporting code records **one ICMP packet** and an **IPv4 length of 28 bytes**: 20 bytes of IPv4 header and 8 bytes of ICMP.

**Implementation notes.** The live UDP display currently reads the checksum field into its `Length` column. The IPv4 fragmentation masks and duplicate-fragment tracking also affect the reported fragmentation count. Use the IPv4 total-length summary for the size statistics described above.
