
# Week 03 Tutorial Activities - Computer Networks and the Internet 
## Knowledge Test Week 03

![Test SS](./images/week3-task1-ss1.png)

## Task 2: Viewing the Addresses

This screenshot exhibits the Get-NetIPConfiguration command that indicates the Bluetooth and Wi-Fi Network Connection interfaces. It includes the DNS servers, gateways, and IPv4 , and IPv6 host addresses. 

![IP Address](./images/week3-task2-ss1.png)

This screenshot shows the execution of below commands mentioned for Ethernet. It is addressing the link-local IPv4 and link-local IPv6. Without a routed gateway, it is utilised only on the local link. 

![IP Address](./images/week3-task2-ss2.png)

| Address / Information | Value | Description |
|---|---|---|
| IPv4 Address | `192.168.1.146` | Identifies my computer on the local network. |
| IPv6 Address | `2405:6e00:e58:dd93:d212:6b5c:612b:d6da` | IPv6 address assigned to my Wi-Fi connection. |
| IPv4 Default Gateway | `192.168.1.1` | Address of the router that connects to the Internet. |
| IPv6 Default Gateway | `fe80::8282:feff:fe2f:dd2f` | Router's IPv6 gateway address. |
| DNS Server (IPv4) | `192.168.1.1` | Resolves domain names into IP addresses. |
| DNS Server (IPv6) | `2405:6e00:e58:dd93::1` | DNS server used for IPv6 queries. |
| IPv4 Link-local | `169.254.198.130` | Automatically assigned local address on the Ethernet interface. |
| IPv6 Link-local | `fe80::d305:a4e0:1a60:e34d%9` | Local IPv6 address for the Ethernet interface. |

## Task 3: Ping Local Router 

I used Windows PowerShell to identify my default router and test the connection using the Get-NetRoute and Test-Connection commands.

Get-NetRoute -InterfaceIndex 17

Test-Connection "192.168.1.1"

In this screenshot, the command executes for Wi-Fi that is discovering IPv6 gateway and default router addresses. 

![Router ping](./images/week3-task3-ss1.png)

| Parameter | Value |
|---|---|
| Default Router IP Address | `192.168.1.1` |
| Packet Size | 32 bytes |
| Number of Ping Replies | 4 |
| Minimum Delay | 1 ms |
| Average Delay | 6.75 ms |
| Maximum Delay | 23 ms |

Calculation:

- Minimum: 1 ms
- Average: (2 + 1 + 1 + 23) / 4 = 6.75 ms
- Maximum: 23 ms
  
Discussion:

The ping results show that my computer communicates successfully with the local router. The delay varies due to Wi-Fi signal strength, network interference, background applications, router processing time and network traffic. The delay may increase when multiple devices use the network simultaneously.

![Router ping](./images/week3-task3-ss2.png)

## Task 4: Ping OpenWRT Linux Server 

![Ping WRT](./images/week3-task4-ss1.png)

The addresses are 10.0.0.15 and 192.168.56.2

Commands used are ip addr and ip link

The command used to capture the packets is

tcpdump -i eth0 -n -w week4-task4-ping.pcap 'arp or icmp'

## Task 5: Academic Integrity Policy

In this case, the Student Academic Integrity Policy and Procedure case brief has been uploaded to save the 5 breach levels. The academic integrity breaches are classified into two breach types and 5 distinct levels under CQU University’s policy. 

•	Breach level 1 discovered: Inappropriate academic conduct

•	Breach level 2 discovered: Minor academic misconduct 

•	Breach level 3 discovered: Moderate academic misconduct

•	Breach level 4 discovered: Substantial academic misconduct

•	Breach level 5 discovered: Serious academic misconduct

 In this section, level 1 reveals unintentional lapses or honest errors by students still understanding anticipated standards. It follows that levels 2 to 5 show academic misconduct like contract cheating or file sharing, cheating, collusion, and plagiarism. It is enlarged by prior history, effect, intent, and severity. 


![Academic Integrity Policy](./images/StudentAcademicIntegrityPolicy.pdf)


## Task 7: Finding Addresses of a Website

![Resolve Domain Name](./images/week3-task7-ss1.png)

Selected website: Commonwealth Bank of Australia – https://www.commbank.com.au

I used Windows PowerShell and the Resolve-DnsName command to retrieve DNS information for the website.

Addressing information identified:

Record type	Result

CNAME	www.commbank.com.au.cdn.cloudflare.net

IPv4 Address 1	162.159.141.172

IPv4 Address 2	172.66.1.168

DNS Provider	Cloudflare

TTL	43 seconds

SOA Name Server	dns.cloudflare.com

Explanation:

I used the PowerShell command Resolve-DnsName "www.commbank.com.au" to identify the website's DNS records. The results showed a CNAME record pointing to Cloudflare and two IPv4 addresses. The SOA record also identified the DNS administrator as Cloudflare. These records help explain how the website's domain name is translated into IP addresses. I could not identify the server's MAC address because DNS queries do not normally provide MAC addresses for remote internet servers.

## Task 8: Home Internet Connection

![Home Internet](./images/week3-task8-ss1.png)

![Home Internet](./images/week3-task8-ss2.png)

My home Internet connection is provided by Vodafone. I performed a speed test using Ookla Speedtest. The test showed a download speed of 69.71 Mbps, upload speed of 18.86 Mbps, and ping of 35 ms. The selected test server was Telstra, Chatswood. My local IP address was 192.168.1.146.

- Connection type: Home broadband (exact access technology not identified).
- ISP: Vodafone.
- Download speed: 69.71 Mbps.
- Upload speed: 18.86 Mbps.
- Ping: 35 ms.

Internet performance may vary at different times due to network congestion, the number of connected devices, and ISP traffic. Speed test results show actual available performance, whereas the data rate generally refers to the connection's advertised or maximum capacity.
