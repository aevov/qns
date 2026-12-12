# QNS: Quantum Name Service

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**The Naming Infrastructure for Web 5**

*By Babatope Jesse Afolabi | cr8OS Foundation*

---

## What is QNS?

QNS (Quantum Name Service) is a next-generation domain resolution system for Web 5 (The Quantum Web). It replaces traditional DNS with a distributed, cryptographically-secured, quantum-ready naming architecture.

```
Traditional DNS: domain.com → 192.168.1.1 (centralized, slow, insecure)
QNS:             domain.q   → CIP@orbital  (decentralized, instant, quantum-secure)
```

---

## The Problem with DNS

| Issue | Impact |
|-------|--------|
| Centralized control | ICANN, registrars, single points of failure |
| Slow propagation | 24-48 hour update delays |
| No content integrity | IP address says nothing about content |
| Pre-quantum crypto | Vulnerable to quantum attacks |
| Annual fees | Rent your own identity |

---

## QNS Solution

| Feature | Benefit |
|---------|---------|
| **Decentralized** | 200+ orbital resolvers, no ICANN |
| **Instant** | Seconds, not hours |
| **Content-addressed** | CIP guarantees integrity |
| **Quantum-secure** | ACL 3.0 post-quantum cryptography |
| **No fees** | Own your domain cryptographically |

---

## Protocol Stack

```
┌─────────────────────────────────────────┐
│         APPLICATION LAYER               │
│        (.q domains, browsers)           │
├─────────────────────────────────────────┤
│         RESOLUTION LAYER                │
│         QNS Protocol                    │
├─────────────────────────────────────────┤
│           DATA LAYER                    │
│         QDR Format                      │
├─────────────────────────────────────────┤
│        ADDRESSING LAYER                 │
│         CIP (Content-ID)                │
├─────────────────────────────────────────┤
│        TRANSPORT LAYER                  │
│      Quantum Edge Transport             │
├─────────────────────────────────────────┤
│         NETWORK LAYER                   │
│       Orbital Mesh Network              │
└─────────────────────────────────────────┘
```

---

## Specifications

| Document | Description |
|----------|-------------|
| [QDP Specification](specs/QDP-SPECIFICATION.md) | Complete framework architecture |
| [QDP Proposal](specs/QDP-PROPOSAL.md) | Initial proposal and vision |
| [QDP Framework PDF](docs/QDP-Framework-v0.1.pdf) | Formatted specification document |

---

## Quick Example

```javascript
// Register a quantum domain
const domain = await QNS.register('mysite.q', {
  owner: wallet.publicKey,
  records: { root: siteId }
});

// Resolve a domain
const cip = await QNS.resolve('mysite.q');
// → QmXxxx... (content hash)

// Transfer ownership
await QNS.transfer('mysite.q', newOwner.publicKey);
```

---

## Supported TLDs

| TLD | Purpose | Status |
|-----|---------|--------|
| `.q` | Primary quantum domain | Active |
| `.quantum` | Extended format | Active |
| `.qweb` | Web-focused | Active |
| `.q3` | Storage-native | Active |

---

## Repository Structure

```
qns/
├── README.md              ← This file
├── LICENSE                ← CC BY 4.0
├── specs/
│   ├── QDP-SPECIFICATION.md
│   └── QDP-PROPOSAL.md
└── docs/
    └── QDP-Framework-v0.1.pdf
```

---

## Roadmap

| Phase | Status |
|-------|--------|
| QDP Framework Design | ✅ Complete |
| QNS Protocol v1.0 | ✅ Implemented |
| 200+ Orbital Network | ✅ Deployed |
| Browser Extensions | ✅ Available |
| IETF Internet-Draft | 🔄 In Progress |
| Browser Native Support | 📋 Planned |

---

## Related Projects

- **[Quantum Mirror Theory](https://github.com/aevov/quantum-mirror-theory)** — Theoretical foundation
- **[Neuroresonance Theory](https://github.com/aevov/neuroresonance-theory)** — Wave 4 AI
- **cr8OS** — Quantum operating system
- **Luci Browser** — Native `.q` domain support

---

## Position Layer

The naming claim in this repository is recorded as prior art under DOI 10.5281/zenodo.18407686, in the table of
[aevov/ResonancePhysics](https://github.com/aevov/ResonancePhysics), and the position that a naming infrastructure is a representation of cognitive
states is published as seven papers in [aevov/philosophy-of-intelligence](https://github.com/aevov/philosophy-of-intelligence), whose attribution record names
Ifá cosmology as the root. The same papers are rendered as pages on
[spaces/wpwakanda/philosophy-of-intelligence](https://huggingface.co/spaces/wpwakanda/philosophy-of-intelligence), and [aevov/physics-of-intelligence](https://github.com/aevov/physics-of-intelligence) states the
conditions. The specification surface is [aevov/qns-specification](https://github.com/aevov/qns-specification); this repository states the service
and its resolution rules.

## Published pages

The naming layer this repository states is rendered as pages at
[spaces/wpwakanda/qns](https://huggingface.co/spaces/wpwakanda/qns), served from
https://wpwakanda-qns.static.hf.space: an index of the naming layer with its endpoint status, a records page
for the QDR signing rule, and a seniority page with the dated anchors. The specification surface is
[spaces/wpwakanda/quantum-web](https://huggingface.co/spaces/wpwakanda/quantum-web) and the physical layer is
[spaces/wpwakanda/quantum-internet](https://huggingface.co/spaces/wpwakanda/quantum-internet); the estate
index is [spaces/wpwakanda/aevov-site](https://huggingface.co/spaces/wpwakanda/aevov-site).

The pages restate the specification documents in
[aevov/qns-specification](https://github.com/aevov/qns-specification) and
[aevov/quantum-web-standards](https://github.com/aevov/quantum-web-standards) together with this repository's
resolution rules, and add no claim. The derivation order the estate records is the position in
[aevov/philosophy-of-intelligence](https://github.com/aevov/philosophy-of-intelligence), whose attribution
record names Ifá cosmology as the root, then the condition set in
[aevov/physics-of-intelligence](https://github.com/aevov/physics-of-intelligence) that formalises it, then the
records these pages render.

The governance record those positions produce is published as a Space at
[spaces/wpwakanda/laws-of-sentience](https://huggingface.co/spaces/wpwakanda/laws-of-sentience): six sentences
on machine sentience and sapience, each quoted from one of three PDFs pinned by SHA-256, with the differences
between those copies listed rather than reconciled and resonance defined in the etymological sense the copy
carrying the definition supplies. The derivation runs from that position to the governance record, so the
resolution rules this repository states supply it no premise and it supplies none to them.

## License

Creative Commons Attribution 4.0 International

---

## Links

- **Website:** [cr8os.com](https://cr8os.com)
- **QuantumCloud:** [quantumcloud.one](https://quantumcloud.one)

---

*The Quantum Web awaits.*

**Welcome to QNS.**
