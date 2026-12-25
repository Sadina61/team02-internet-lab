# Internet and Intranet Laboratory - Team 02

## Team Members

| Name | Roll Number |
|---|---|
| Prabesh Dhakal | 079BCT057 |
| Sadina Upreti | 079BCT074 |
| Vaibhav Jhunjhunuwala | 079BCT095 |

## Lab Environment

- Institution: IOE, Pulchowk Campus
- Operating System: Ubuntu Server 26.04.1 LTS
- Hypervisor: Oracle VirtualBox 7.2.6
- Primary Domain: team02.bct.lab
- Secondary Domain: team02b.bct.lab

## Virtual Machine Configuration

| Configuration | VM1 | VM2 |
|---|---|---|
| Hostname | ns1.team02.bct.lab | ns2.team02.bct.lab |
| RAM | 2 GB | 1 GB |
| CPU | 2 vCPU | 1 vCPU |
| Virtual Disk | 30 GB | 30 GB |
| Adapter 1 | NAT | NAT |
| Adapter 2 | Host-only | Host-only |

## IP Address Assignment

| Device/Service | IPv4 | IPv6 |
|---|---|---|
| Host Laptop | 192.168.56.1 | 2001:db8:56::1 |
| VM1 - DNS | 192.168.56.10 | 2001:db8:56::10 |
| VM1 - Web | 192.168.56.20 | 2001:db8:56::20 |
| VM1 - Mail | 192.168.56.30 | 2001:db8:56::30 |
| VM2 | 192.168.56.11 | 2001:db8:56::11 |

## Domain Names

| Domain Name | IPv4 Address |
|---|---|
| ns1.team02.bct.lab | 192.168.56.10 |
| ns2.team02.bct.lab | 192.168.56.11 |
| www.team02.bct.lab | 192.168.56.20 |
| web.team02.bct.lab | 192.168.56.20 |
| intranet.team02.bct.lab | 192.168.56.20 |
| mail.team02.bct.lab | 192.168.56.30 |
| mail.team02b.bct.lab | 192.168.56.11 |

## Repository Structure

| Directory | Description |
|---|---|
| lab1-dns | DNS Server Configuration |
| lab2-web | Web Server Configuration |
| lab3-docker | Docker and Container Deployment |
| lab4-mail | Mail Server Configuration |
| lab5-cms | Content Management System |
| lab6-proxy | Proxy Server Configuration |
| lab7-pt | Cisco Packet Tracer |
| lab8-design | Network Design |

## Lab 0 Verification

- [x] Ubuntu Server installed on both VMs
- [x] NAT and host-only networking configured
- [x] Static IPv4 and IPv6 addresses assigned
- [x] Internet connectivity verified
- [x] Inter-VM connectivity verified
- [x] SSH access configured
- [x] Docker and Docker Compose installed
- [x] UFW firewall configured
- [x] Local hostname resolution configured
- [x] Private Git repository created
- [x] Required laptop software installed
- [x] VirtualBox snapshots created
- [x] Final submission evidence collected
