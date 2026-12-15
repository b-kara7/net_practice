*This project has been created as part of the 42 curriculum by bkara.*

# NetPractice

## Description

**NetPractice** is an introductory networking project in the 42 curriculum that turns abstract TCP/IP theory into a hands-on troubleshooting challenge. Instead of writing C code, you analyze and repair 10 misconfigured network topologies inside a browser-based simulator.

Each level presents a broken network diagram containing hosts, switches, routers, and external internet gateways, with certain interfaces or routes locked. Your goal is to calculate the missing IP addresses, subnet masks, and routing rules so that packets travel bidirectionally between all required targets without dropping or looping.

**What I Learned:** Through this project, I learned how to calculate CIDR subnet boundaries from scratch, assign non-overlapping interface IPs, and trace bidirectional packet flow across multi-router topologies without relying on automated tools.

## Instructions

### Setting Up and Running the Simulator

The training platform runs through a lightweight local web server. To launch it:

1. Download and extract the project archive from your intranet page:
   ```bash
   tar -xvf net_practice.1.9.tgz
   cd net_practice
   ```
2. Run the provided shell script to start the local server and open your browser:
   ```bash
   ./run.sh
   ```
   *(If browser security restrictions prevent the script from opening the page, start a manual server with `python3 -m http.server 49242` and visit `http://localhost:49242`.)*

### Solving and Exporting Levels

1. Stay on the **Training** tab, enter your intranet login (`bkara`), and click **Start!**.
2. Inspect the locked fields on the diagram to deduce the required subnet boundaries, then fill in the editable IP, Mask, and Route boxes.
3. Click **Check again** to simulate packet delivery. If any goal fails (`KO`), read the packet trace in the bottom-right log panel to see whether the forward path or reverse path failed.
4. Once all goals turn green (`OK - Congratulations!!`), click **Get my config** to download the level's configuration file before clicking **Next level**.

### Submission Rules

To pass Moulinette and peer-evaluation, you must export the configuration for all 10 levels and place **all 10 exported configuration files directly at the root of your Git repository**.

## Resources

### Core Networking Terms (One-Sentence Summary)

- **IP Address:** A unique numerical identifier assigned to a specific device interface so packets know where they originate and where they must be delivered.
- **Subnet Mask:** A bitmask (written in dotted-decimal or CIDR `/prefix` notation) that splits an IP address into its shared network portion and its individual host portion.
- **CIDR Notation:** A compact suffix appended to an IP address (such as `/24` or `/30`) to indicate how many leading bits belong to the network prefix.
- **Network Address (Network ID):** The very first IP address of a subnet block, which identifies the entire network segment in routing tables and cannot be assigned to any host.
- **Broadcast Address:** The very last IP address of a subnet block, reserved for sending traffic to all devices on the local network simultaneously and therefore unusable on host interfaces.
- **Default Gateway:** The IP address of the local router interface (`0.0.0.0/0` next hop) that forwards packets whenever a host tries to reach a destination outside its own subnet.
- **Destination:** The target host IP or target network block that routers evaluate to decide which interface or next-hop router should receive the packet next (`Destination => Next Hop`).
- **Next Hop:** The IP address of the neighboring router interface to which a packet is handed off on its way toward a remote destination network.
- **Switch & Router (OSI Layer 2 / Layer 3):** A Switch operates at Layer 2 to connect devices within the same local subnet, whereas a Router operates at Layer 3 to forward packets between different subnets using IP addresses.
- **Static Routing (Routing Table):** A manually configured table of rules on a host or router defining which next-hop interface to use to reach networks that are not directly connected.
- **Private & Public IP:** Private RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) are reserved for internal local networks and cannot be routed directly over the public Internet, which requires public IP addresses.

### How These Concepts Connect Across Levels

1. **Matching Local Links (IP, Subnet Mask, Network & Broadcast):** Any two interfaces connected by a direct cable or a Layer 2 switch must share the exact same **Subnet Mask**, fall within the same **Network ID** range, and use unique host IPs strictly between the **Network** and **Broadcast** boundaries.
2. **Exiting the Local Network (Default Gateway):** Once local interfaces are valid, each host's routing table is set to point to its neighboring router interface as the **Default Gateway** (`0.0.0.0/0 => Router Interface IP`) so traffic can leave the local subnet.
3. **Bridging Multiple Routers & Return Paths (Destination & Next Hop):** In topologies with multiple routers or an external Internet node, static routes map each remote **Destination** network to the **Next Hop** router's ingress IP, and the exact same logic is applied in reverse so reply packets can return to the source.
4. **Public vs. Private Routing Separation:** Whenever a topology routes traffic through the `Internet` node, internal subnets connected to it must use public IP ranges rather than private RFC 1918 blocks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), which are blocked from internet routing.

### CIDR Quick Reference Table (`/8` – `/30`)

| CIDR | Subnet Mask | Block Size (Changing Octet) | Usable Host IPs | Common Use in NetPractice |
| :--- | :--- | :--- | :--- | :--- |
| `/8` | `255.0.0.0` | `256` (2nd octet) | `16,777,214` | Class A / large private blocks |
| `/16` | `255.255.0.0` | `256` (3rd octet) | `65,534` | Class B / standard `192.168.0.0/16` |
| `/24` | `255.255.255.0` | `256` (4th octet) | `254` | Standard LAN subnet |
| `/25` | `255.255.255.128` | `128` (4th octet) | `126` | Half of a `/24` block |
| `/26` | `255.255.255.192` | `64` (4th octet) | `62` | Quarter of a `/24` block |
| `/27` | `255.255.255.224` | `32` (4th octet) | `30` | Small departmental subnet |
| `/28` | `255.255.255.240` | `16` (4th octet) | `14` | Small router-to-host subnet |
| `/29` | `255.255.255.248` | `8` (4th octet) | `6` | Small multi-interface link |
| `/30` | `255.255.255.252` | `4` (4th octet) | `2` | Point-to-point router link |

### Articles, Video Tutorials & Study Material

- [Medium – NetPractice Walkthrough & Guide](https://medium.com/@imyzf/netpractice-2d2b39b6cf0a)
- [NetworkChuck – What is an IP Address? // You SUCK at Subnetting EP 1](https://www.youtube.com/watch?v=5WfiTHiU4x8)
- [NetworkChuck – What is a Subnet Mask?](https://www.youtube.com/watch?v=oZGZRtaGyG8)
- [NetworkChuck – FREE CCNA 200-301 Complete Course (Playlist)](https://www.youtube.com/playlist?list=PLIhvC56v63IJVXv0GJcl9vO5Z6znCVb1P)
- [Thuggonaut – NetPractice: An Intro to IP Addresses and Subnets](https://www.youtube.com/watch?v=HQUw0CfQWAM)

### Use of AI

AI tools were used as a study aid to verify CIDR block calculations, troubleshoot simulator log errors (such as routing loops and non-routable private subnets over the internet), and structure this `README.md`. All level configurations were manually solved, tested, and verified on the training platform.
