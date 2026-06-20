# Covert DNS Exfiltration

> Data being smuggled out of networks hidden inside DNS queries.

---

DNS is almost never blocked. Every network — corporate, government, coffee shop — lets DNS traffic through because without it nothing works. Attackers know this.

The technique: encode data in DNS query subdomains. Instead of looking up `google.com`, malware on an internal machine queries `aGVsbG8gd29ybGQ.attacker.com`. The `aGVsbG8gd29ybGQ` part is base64-encoded data. The attacker controls `attacker.com`'s nameserver, so they receive every query and can decode the exfiltrated data from the subdomain labels.

No outbound TCP. No HTTP. No suspicious ports. Just DNS, which flows freely through almost every firewall.

This is used in real malware (Cobalt Strike has a DNS C2 mode, DNScat2 is a whole tool built around this) and it's surprisingly hard to detect because legitimate CDNs and analytics services also generate high volumes of unusual-looking DNS queries.

**What detection looks like:**

- Subdomains longer than ~40 characters (legitimate domains rarely have these)
- High query frequency to a single second-level domain
- Subdomain labels that look like base64 or hex encoding
- Low TTL responses combined with high query rate
- Domains that have no web presence but receive constant DNS traffic

A detector passively monitors local DNS traffic, scores queries against these signals, and flags or alerts. Runs as a background process, no traffic interception required — just reading what the resolver is doing.

**Why it matters at home:**

If something on your home network is compromised, DNS exfiltration is how it would quietly phone home without triggering any obvious network alerts. Most home users have no visibility into this at all.

**Status:** Buildable on Mac using `scapy` or by parsing resolver logs. Detection heuristics are well-documented in research. No clean consumer-facing tool exists.
