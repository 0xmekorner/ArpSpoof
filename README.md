
---

## Interview Q&A: ARP Spoofing & SYN Flood

### **ARP Spoofing Questions**

| # | Question | Answer |
|---|----------|--------|
| 1 | **What library did you use?** | Scapy - it provides raw socket access for crafting custom Ethernet/ARP frames at Layer 2. |
| 2 | **How does ARP spoofing work at Layer 2?** | It exploits the fact that switches forward unknown MAC addresses to all ports (flooding). By sending forged ARP replies claiming "I am gateway" and "I am victim," we poison both devices' ARP caches, making them send traffic through our machine. |
| 3 | **What's the hardest part of implementing this?** | Getting the hardware source MAC (`hwsrc`) correct in every reply packet - if it doesn't match your actual interface MAC, the spoof fails immediately. Also ensuring packets arrive faster than cache timeouts (1-2 second intervals). |

### **SYN Flood Questions**

| # | Question | Answer |
|---|----------|--------|
| 4 | **What library did you use?** | Scapy - specifically `sendp()` for raw packet injection and `IP/TCP` layers to craft SYN flags without OS interference. |
| 5 | **How does a SYN flood exhaust connections?** | The victim sends SYN packets but never completes the handshake (no ACK). This fills the half-open connection queue, blocking legitimate traffic - it's a resource exhaustion attack at Layer 4. |

---

