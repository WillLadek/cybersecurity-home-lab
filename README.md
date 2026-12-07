# Cybersecurity Home Lab

I built this lab on a Proxmox mini PC to practice network segmentation, intrusion detection, and Linux administration. I started it in February 2026 and use it to troubleshoot real issues on my own network.

## Architecture

```mermaid
flowchart TD
    Home[Home network] --> Firewall[pfSense firewall VM]
    Firewall --> Lab[Separate lab subnet]
    Lab --> Linux[Ubuntu VM]
    Home -. DNS queries .-> DNS[Pi-hole container]
```

Proxmox hosts the firewall VM, Linux workloads, and Pi-hole container. The diagram shows logical paths. Tailscale provides remote access to the lab.

| Component | How I use it |
| --- | --- |
| Proxmox | Host VMs and containers on one mini PC |
| pfSense and Suricata | Route the separate lab subnet and monitor traffic for intrusion alerts |
| Ubuntu, Docker and Portainer | Run and manage containerized services |
| Pi-hole | Filter DNS queries and inspect which clients are querying it |
| Tailscale | Access lab services remotely |

## Troubleshooting case study

**Symptom.** Pi-hole showed queries from only my laptop. Other devices on the home network were still using their previous resolver settings.

**What I checked.** I compared the DNS server shown by `nslookup` on the client with the resolver I expected it to use. I also checked the Pi-hole query log for requests from other devices.

**Fix and verification.** I configured the router to advertise Pi-hole as the primary DNS server. After clients renewed their DHCP leases, I checked the resolver again with `nslookup` and confirmed that queries from additional devices appeared in Pi-hole.

**Takeaway.** Changing a router setting is only one part of the fix. Checking the resolver on the client and observing the same traffic in Pi-hole confirmed the new setting took effect. The router also advertises a secondary public resolver, so queries that take that path can bypass Pi-hole filtering.
