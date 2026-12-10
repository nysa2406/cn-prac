# Experiment 2: Basic Networking Commands in Linux

## Aim
To study and practise basic networking commands in a Linux environment.

---

## 1. PING

**Purpose:** Tests the reachability of a host and measures the round-trip time.

**Syntax:**
```bash
ping <hostname or IP>
```

**Example:**
```bash
ping google.com
```

**To send only 4 packets in Ubuntu:**
```bash
ping -c 4 google.com
```

**Important points:**
- Checks network connectivity.
- Displays response time.
- Shows packets sent, received and lost.

---

## 2. TRACEROUTE

**Purpose:** Traces the route that packets take to reach a network host.

**Syntax:**
```bash
traceroute <hostname or IP>
```

**Example:**
```bash
traceroute google.com
```

**Important points:**
- Displays the route taken by packets.
- Helps identify where network delays or failures may occur.

---

## 3. NSLOOKUP

**Purpose:** Queries Internet domain name servers to find IP addresses associated with a domain name.

**Syntax:**
```bash
nslookup <domain>
```

**Example:**
```bash
nslookup google.com
```

**Important points:**
- Performs DNS lookup.
- Finds the IP address associated with a domain name.

---

## 4. NETSTAT

**Purpose:** Displays network connections, routing tables, interface statistics and other network information.

**Command:**
```bash
netstat
```

**To view all listening ports:**
```bash
netstat -tuln
```

**Important points:**
- Displays network connections.
- Shows listening ports.
- Helps inspect network activity.

---

## 5. ARP

**Purpose:** Displays and modifies the IP-to-Physical address translation tables used by the Address Resolution Protocol (ARP).

**To display the ARP table:**
```bash
arp -a
```

**To delete an ARP entry:**
```bash
arp -d <hostname>
```

**Important points:**
- ARP maps IP addresses to physical (MAC) addresses.
- Displays entries in the ARP table.

---

## 6. RARP

**Full form:** Reverse Address Resolution Protocol.

**Purpose:** Used to request an IP address from a gateway server based on the MAC address. It is often replaced by DHCP.

**Command:**
```bash
rarp -a
```

**Important point:**
- RARP performs the reverse operation of ARP.

---

## 7. IP

**Purpose:** A powerful tool for managing network interfaces, routing tables and tunnels.

**To show IP addresses:**
```bash
ip addr show
```

**To display the routing table:**
```bash
ip route show
```

**Important points:**
- Displays network interface information.
- Shows assigned IP addresses.
- Displays routing information.

---

## 8. IFCONFIG

**Purpose:** Configures network interfaces. This command is deprecated and replaced by the `ip` command in most Linux distributions.

**To display all network interfaces:**
```bash
ifconfig
```

**To bring an interface up:**
```bash
ifconfig <interface> up
```

**Example:**
```bash
ifconfig eth0 up
```

---

## 9. DIG

**Purpose:** A DNS lookup utility that provides more detailed information than `nslookup`.

**Syntax:**
```bash
dig <domain>
```

**Example:**
```bash
dig google.com
```

**Important point:**
- Provides detailed DNS information about a domain.

---

## 10. ROUTE

**Purpose:** Displays and manipulates the IP routing table.

**To display the routing table:**
```bash
route -n
```

**To add a default gateway:**
```bash
sudo route add default gw <gateway IP>
```

**Important points:**
- Displays routing table entries.
- Can be used to add a default gateway.

---

## Practical Examples for Revision

| No. | Task | Command |
|---|---|---|
| 1 | Check connectivity | `ping 8.8.8.8` |
| 2 | Trace route | `traceroute google.com` |
| 3 | DNS lookup | `nslookup example.com` |
| 4 | View network connections | `netstat -tuln` |
| 5 | Display ARP table | `arp -a` |
| 6 | Display RARP information | `rarp -a` |
| 7 | View interface configuration | `ip addr show` |
| 8 | Bring interface up | `sudo ifconfig eth0 up` |
| 9 | Perform DNS lookup | `dig example.com` |
| 10 | View routing table | `route -n` |

---

## Conclusion

Studied the basic networking commands in Linux and understood how they are used to check network connectivity, inspect network configurations, perform DNS lookups and manage routing information.
