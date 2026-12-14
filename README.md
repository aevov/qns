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

The labels this namespace operates today:

| TLD | What it names | Status |
| --- | --- | --- |
| `.q` | the primary label of the naming layer, from which a quantum domain name takes its form | Operating |
| `.quantum` | the extended form of the primary label, for a name that states its layer in the suffix | Operating |
| `.qweb` | the web-facing tier of the naming layer, published in the specification | Operating |
| `.q3` | the storage-native economic tier named in the specification | Operating |

### The extension register

The namespace carries 1,563 extensions across 28 classes. The full register, with the role each label names
and the dated read behind any row that states an outside use, is in [EXTENSIONS.md](EXTENSIONS.md). The rows
below are the ones a first-time reader should see; the register is the complete list, and every figure here
is counted from it.

| Status | Meaning | Count |
| --- | --- | --- |
| `active` | Operating today | 4 |
| `open` | Open to a licensed registrar, once licensing opens | 55 |
| `soon` | Available soon: the near-term tranche | 129 |
| `planned` | Planned: named now, opened in a later tranche | 1,361 |
| `reserved` | Reserved, not offered | 14 |

| Extension | Class | Status | Role |
| --- | --- | --- | --- |
| `.q` | naming | Operating | the primary label of the naming layer, from which a quantum domain name takes its form |
| `.quantum` | naming | Operating | the extended form of the primary label, for a name that states its layer in the suffix |
| `.qname` | naming | Soon | the registry of record for a name in this namespace |
| `.qrecord` | naming | Soon | the record layer that stores domain records and their signatures |
| `.qregistrar` | naming | Soon | the registrar interface, held by the estate alone until the licensing programme opens |
| `.qresolve` | naming | Soon | the resolver that turns a name into its content-identified pointer |
| `.qwhois` | naming | Soon | the public read of who holds a name, with the fields a holder chose to publish |
| `.qweb` | transport | Operating | the web-facing tier of the naming layer, published in the specification |
| `.qhttq` | transport | Soon | the datagram transport that carries a request to a name's holder |
| `.qmesh` | transport | Soon | the mesh itself: the peer set a route is chosen from |
| `.qpop` | transport | Soon | a point of presence in the distribution network the specification describes |
| `.qroute` | transport | Soon | the route table a name resolves onto |
| `.qteleport` | transport | Planned | the state-transfer record of the quantum internet layer |
| `.qarchive` | storage | Soon | the long-term archive record for bytes that must outlive their holder |
| `.qcip` | storage | Soon | the content-identified pointer that is a name's resolution target |
| `.qstore` | storage | Soon | the storage service a record points at |
| `.qcred` | identity | Soon | the credential record issued to a holder |
| `.qdid` | identity | Soon | the decentralised identifier record held beside a name |
| `.qid` | identity | Soon | the identity record for a holder of a name |
| `.q3` | economic | Operating | the storage-native economic tier named in the specification |
| `.qaev` | economic | Soon | the AevCoin record: the credential its specification settles over a name and a route |
| `.qroyalty` | economic | Soon | the royalty record that shares a registration fee with a named party |
| `.qwater` | economic | Soon | the WaterChain protocol record: the settlement lane for water and utility value |
| `.qcrypto` | security | Soon | the cryptography service that signs records |
| `.qlatsig` | security | Soon | the lattice-based signature record the signing rule publishes |
| `.qpqc` | security | Soon | the post-quantum cryptography record naming which suite signed a record |
| `.qcitation` | verification | Soon | the citation record that dates a claim against a source |
| `.qprovenance` | verification | Soon | the provenance record of how an artifact was made |
| `.qpriorart` | verification | Planned | the prior-art record that dates a third party's work against the estate's |
| `.qinference` | compute | Planned | an inference record for one read of a model |
| `.qvm` | compute | Planned | the machine record: a virtual machine addressed by name |
| `.qlattice` | substrate | Planned | the lattice record: the set of sites a computation is laid over |
| `.qlbm` | substrate | Planned | the lattice-Boltzmann record class this estate names quantum lattice-Boltzmann |
| `.qcoherence` | thermics | Soon | the coherence record: the correlation a service sustains, with its read |
| `.qcondition` | thermics | Soon | the physical-condition record a service publishes for itself: what it takes in and what it holds |
| `.qenergy` | thermics | Soon | an energy record: the quantity a service states it consumes |
| `.qthreshold` | thermics | Soon | the threshold record naming the value a state change crosses |
| `.qmodel` | cognition | Planned | a model record: the weights and the rule a service runs |
| `.qresonance` | cognition | Planned | the resonance record: the coupling a substrate holds between states |
| `.qsentience` | cognition | Planned | the sentience-condition record a service states for itself, at its thresholds |
| `.qstudio` | cognition | Planned | the lattice studio record where a lattice is built and read |
| `.qbench` | instruments | Planned | a benchmark record: a suite run against a service with its scores |
| `.qbrowser` | clients | Soon | the browser record: the client that resolves a name natively |
| `.qwallet` | clients | Soon | a wallet record holding a holder's keys on a device |
| `.qgateway` | gateways | Soon | the gateway record between this namespace and the classical domain system |
| `.qdataset` | data | Planned | a dataset record: a published collection with its manifest |
| `.qpaper` | research | Planned | a paper record: a written work held under a name with its date |
| `.qclinic` | health | Planned | a clinic record: a place where care is given, held under a name |
| `.qwaterchain` | water | Planned | the WaterChain protocol record: settlement for water and utility value |
| `.qgrid` | energy | Planned | a grid record for an electrical network under one operator |
| `.qfarm` | food | Planned | a farm record: a holding and its land |
| `.qgov` | governance | Planned | held for a state institution class, as the pricing record publishes |
| `.qschool` | education | Planned | a school record for an institution and its pupils |
| `.qbook` | media | Planned | a book record: a long work published under a name |
| `.qshop` | commerce | Planned | a shop record for a seller offering goods |
| `.qfleet` | logistics | Planned | a fleet record for vehicles operated together |
| `.qcli` | tooling | Soon | a command-line tool record for operating a name |
| `.qore` | estate | Licensable | the label QoreChain offers on its own name service, held here as a licensable quantum-internet name |
| `.qaevov` | estate | Planned | the estate record: the holder this namespace is operated for |

The estate is the registrar for these labels today. Licensing to other registrars is a later step, and when
it opens there is no ceiling on what a licensed registrar may offer, including `.qore`: under this
architecture a name registered there resolves on the quantum internet, not only on the classical one. A
name validated by the record layer is also how a holder states that a WaterChain lane or an AevCoin
credential it publishes was read from the address it claims.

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
