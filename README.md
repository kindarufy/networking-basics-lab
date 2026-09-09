**English** | [Русский](README.ru.md)

# Networking Basics Lab

An educational computer networking lab completed as part of the cybersecurity track at **School 21**.

The repository contains the results, network artifacts, and brief explanations. Official assignments, internal school materials, and assessment instructions are not published.

## Skills demonstrated

- converting IPv4 addresses between decimal and binary;
- basic VLSM subnet planning for different network segments;
- understanding broadcast and multicast addressing at the data link layer;
- analyzing ARP traffic and broadcast Ethernet frames;
- working with `.pcap` captures;
- basic router configuration in GNS3;
- saving and analyzing network device startup-config files.

## Project structure

```text
networking-basics-lab/
├── README.md
├── docs/
│   ├── ip-addressing.md
│   ├── arp-and-broadcast.md
│   └── multicast.md
├── pcaps/
│   ├── arp.pcap
│   └── multicast.pcap
├── captures/
│   └── router-link.pcap
├── configs/
│   ├── single-router-startup-config.cfg
│   ├── R1-startup-config.cfg
│   └── R2-startup-config.cfg
└── topology/
    └── gns3/
        ├── single-router.gns3
        └── two-router-link.gns3
```

## Key results

### IP addressing

`docs/ip-addressing.md` describes a subnet calculation example within a `/22` range, selecting masks for user, server, and infrastructure segments. Network and broadcast addresses are accounted for in each segment.

### ARP and broadcast

`docs/arp-and-broadcast.md` records the ARP frame analysis: the broadcast MAC address `ff:ff:ff:ff:ff:ff` delivers a request to all hosts on the local segment.

![Networking Basics Lab — ARP broadcast in Wireshark](docs/assets/networking-arp-broadcast.png)

### Multicast

`docs/multicast.md` explains the example multicast MAC address `01:00:5e:01:01:01` and how it differs from unicast and broadcast transmission.

![Networking Basics Lab — multicast traffic in Wireshark](docs/assets/networking-multicast-frame.png)

### GNS3

The project includes GNS3 topologies and router configurations. Emulator runtime files, logs, lock files, ROM/IOS images, and generated `.ghost` artifacts are deliberately excluded.

![Networking Basics Lab — two-router topology in GNS3](docs/assets/networking-gns3-two-router-topology.png)

## Opening the network artifacts

### PCAP files

Open the captures in Wireshark:

```bash
wireshark pcaps/arp.pcap
wireshark pcaps/multicast.pcap
wireshark captures/router-link.pcap
```

### Router configurations

Files in `configs/` can be read as plain text:

```bash
cat configs/R1-startup-config.cfg
cat configs/R2-startup-config.cfg
```

### GNS3 topologies

Files in `topology/gns3/` can be imported into GNS3. Network device images are not included; running a topology requires a compatible device template configured locally.

## Relevance to cybersecurity

Networking fundamentals are essential for traffic analysis, incident investigation, network vulnerability analysis, infrastructure segmentation, and secure service configuration. This project demonstrates a practical foundation in IP addressing, ARP, broadcast/multicast, packet capture, and network device configuration.

## Project status

The project is complete. Official School 21 assignments and internal educational materials are not published in this repository.
