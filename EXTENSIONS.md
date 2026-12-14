# The .q extension register

This document lists the extensions in the `.q` namespace: what operates today, what is open to a licensed
registrar, what the estate opens next, what follows that, and what is withheld.
Every figure on this page is counted from the register in `extensions.py`, so a row added there moves the
totals printed here rather than disagreeing with them.

1,563 extensions across 28 classes.

## Status

| Status | Meaning | Count |
| --- | --- | --- |
| `active` | Operating today | 4 |
| `open` | Open to a licensed registrar, once licensing opens | 55 |
| `soon` | Available soon: the near-term tranche | 129 |
| `planned` | Planned: named now, opened in a later tranche | 1,361 |
| `reserved` | Reserved, not offered | 14 |

## Class

| Class | What it covers | Count |
| --- | --- | --- |
| `naming` | the labels, resolvers and registers that turn a name into a record | 61 |
| `transport` | the routes, relays and sessions the name resolves onto | 51 |
| `storage` | the pointers, shards and archives a record can address | 47 |
| `identity` | the holders, credentials and authorisation records a name can point at | 45 |
| `economic` | the settlement, ledger and exchange services of AevCoin and WaterChain | 58 |
| `security` | the signature, key and trust services that protect a record | 53 |
| `verification` | the timestamps, attestations and provenance chains built on a record | 51 |
| `compute` | the machines, runtimes and jobs a name addresses | 76 |
| `substrate` | the lattice, continuum and field services the position names | 58 |
| `thermics` | the energy, coherence and thermal-envelope quantities the conditions record publishes | 60 |
| `cognition` | the model, resonance and studio services the substrate carries | 62 |
| `instruments` | the test suites, benchmarks and measurement rigs published as records | 45 |
| `clients` | the software and hardware that reads a name | 46 |
| `gateways` | the interfaces between this namespace and the classical domain system | 40 |
| `data` | the datasets, mirrors and feeds published under a name | 51 |
| `research` | the papers, deposits and citation records of the estate | 51 |
| `health` | the clinical, neural and assistive services the estate names | 54 |
| `water` | the water, climate and environmental services of the WaterChain programme | 50 |
| `energy` | the generation, metering and distribution services on the grid layer | 50 |
| `food` | the soil, crop and yield services the substrate records | 50 |
| `governance` | the titles, registers and civic records held under a name | 64 |
| `education` | the courses, credentials and teaching services offered under a name | 50 |
| `media` | the books, streams and broadcasts a name carries | 63 |
| `commerce` | the shops, contracts and supply services settled under a name | 64 |
| `logistics` | the freight, fleet and routing services the mesh coordinates | 57 |
| `telecom` | the radio, orbital and terrestrial links the name resolves through | 55 |
| `tooling` | the libraries, command tools and interfaces that operate a record | 55 |
| `estate` | the surfaces this estate operates for itself | 96 |

## Who registers a name in this namespace

The estate is the registrar for every label in this register, and has been since the specification was first
committed (aevov/qns-specification first commit 2026-01-17, GitHub read recorded on the seniority page). A registrar-licensing programme is a later step. It is stated here as something to come,
and no licensing is open today.

When it opens there is no ceiling on what a licensed registrar may offer. A registrar licensing a
q-prefixed extension is not restricted to a subset of this register, and that includes a label a third
party is already using elsewhere: `.qore` sits in the licensable set below, and under this architecture a
name registered there resolves on the quantum internet rather than only on the classical one. The estate
sets no limit of that kind on another party's register, and asks for the same read of its own.

What the architecture does bind is its own validation. A name in this namespace is checked by the record
layer described in `SPECIFICATION.md`: a label inside the section 2.1 grammar, a record signed by the
holder's key, a signature that reads back against a published anchor, and a route the mesh answers on.
A name that does not pass that read is not rejected as a name; it simply carries no estate endorsement and
no entry in these tables. The estate cannot reach into another party's registry, and does not claim to. It
publishes what its own resolver accepts, and declines to stamp what it has not validated.

## What a validated name protects

A record in this namespace settles over two protocols the estate's specification carries: WaterChain and
AevCoin. Both are named on the register, and both are the reason the validation read matters commercially
as well as technically.

| Label | What the record carries | Status |
| --- | --- | --- |
| `.qaev` | the AevCoin record: the credential its specification settles over a name and a route | Soon |
| `.qchain` | the chain record naming which ledger a value claim is read from | Soon |
| `.qcoin` | the coin service for a holder's balances | Soon |
| `.qlicence` | the licence record for a right granted over a name | Soon |
| `.qroyalty` | the royalty record that shares a registration fee with a named party | Soon |
| `.qwater` | the WaterChain protocol record: the settlement lane for water and utility value | Soon |
| `.qwaterchain` | the WaterChain protocol record: settlement for water and utility value | Planned |

A name validated by the record layer is how a holder states that a WaterChain lane or an AevCoin credential
it publishes was read from the address it claims. A name outside that read can still be advertised by its
holder; it is not the same as a name the architecture has checked, and the distinction is the whole
content of this section.

## The near-term tranche

129 labels whose services the specification describes as built or in flight. This is the set the estate
opens next; the classes after it are named so the namespace is planned rather than improvised.

| Extension | Class | Role |
| --- | --- | --- |
| `.qalias` | naming | an alias record that points one name at another inside the namespace |
| `.qanchorset` | naming | the anchor set a resolver trusts, published as a signed file |
| `.qlookup` | naming | the read-only query endpoint for a record, published for clients that do not cache |
| `.qname` | naming | the registry of record for a name in this namespace |
| `.qptr` | naming | the pointer service that answers a name with a content identifier |
| `.qrecord` | naming | the record layer that stores domain records and their signatures |
| `.qregistrar` | naming | the registrar interface, held by the estate alone until the licensing programme opens |
| `.qrenew` | naming | the renewal service for a name already held |
| `.qresolve` | naming | the resolver that turns a name into its content-identified pointer |
| `.qreverse` | naming | the reverse map from a content identifier back to its name |
| `.qsale` | naming | the registration service that opens a name to a holder |
| `.qsign` | naming | the signing endpoint that stamps a record with a post-quantum signature |
| `.qsub` | naming | the subdomain service that delegates a name below a holder |
| `.qtransfer` | naming | the transfer service that moves a name between holders |
| `.qvalidator` | naming | the node class that checks a record against its signature and its anchor |
| `.qwhois` | naming | the public read of who holds a name, with the fields a holder chose to publish |
| `.qzone` | naming | a signed zone file, held as one record rather than as a set of rows |
| `.qedge` | transport | the edge node class that terminates a client session |
| `.qhop` | transport | the hop record a router signs as a message crosses it |
| `.qhttq` | transport | the datagram transport that carries a request to a name's holder |
| `.qlink` | transport | a link record binding two names into one session |
| `.qmesh` | transport | the mesh itself: the peer set a route is chosen from |
| `.qorigin` | transport | the origin record a name's bytes are read from |
| `.qpath` | transport | the measured path between two names, with its dated reads |
| `.qpeer` | transport | the peer record for one holder in the mesh |
| `.qping` | transport | the round-trip read a client publishes for a route it used |
| `.qpop` | transport | a point of presence in the distribution network the specification describes |
| `.qport` | transport | the port record a service publishes for its listeners |
| `.qprobe` | transport | the probe record that reports whether a route answers at all |
| `.qrelay` | transport | a relay that forwards a session between two holders |
| `.qroute` | transport | the route table a name resolves onto |
| `.qsession` | transport | the session record that keeps a conversation on one route |
| `.qstream` | transport | the streaming transport for a name that carries a continuous payload |
| `.qttl` | transport | the validity record that bounds how long an answer may be cached |
| `.qarchive` | storage | the long-term archive record for bytes that must outlive their holder |
| `.qbackup` | storage | the backup record for a name's bytes at a stated date |
| `.qbucket` | storage | a bucket record grouping objects under one holder |
| `.qbytecache` | storage | the cache record holding recently read bytes near their reader |
| `.qcip` | storage | the content-identified pointer that is a name's resolution target |
| `.qcold` | storage | the cold-storage record for content that is read rarely |
| `.qhash` | storage | the digest record a reader checks stored bytes against |
| `.qhot` | storage | the hot-storage record for content read on demand |
| `.qobject` | storage | an object record for one stored byte string |
| `.qrestore` | storage | the restore record naming how a backup was read back |
| `.qsealedobj` | storage | the sealed record whose bytes cannot change without breaking its digest |
| `.qshard` | storage | a shard of stored content, addressed by its own identifier |
| `.qstore` | storage | the storage service a record points at |
| `.qvault` | storage | the vault holding a holder's sealed bytes |
| `.qagent` | identity | the agent record for software acting on a holder's behalf |
| `.qattest` | identity | the attestation record in which one holder vouches for another |
| `.qauth` | identity | the authorisation record stating what a key may do |
| `.qcred` | identity | the credential record issued to a holder |
| `.qdevice` | identity | the device record for hardware registered to a holder |
| `.qdid` | identity | the decentralised identifier record held beside a name |
| `.qholder` | identity | the holder record naming who is entitled to change a name |
| `.qid` | identity | the identity record for a holder of a name |
| `.qkey` | identity | the key record binding a verification key to a holder |
| `.qorg` | identity | the organisation record for a legal holder |
| `.qproof` | identity | the proof record a holder presents to claim a name |
| `.qwebid` | identity | the web identity record that ties a name to a published profile |
| `.qaev` | economic | the AevCoin record: the credential its specification settles over a name and a route |
| `.qchain` | economic | the chain record naming which ledger a value claim is read from |
| `.qcoin` | economic | the coin service for a holder's balances |
| `.qfee` | economic | the fee record stating what a service charges, as a schedule and not a price |
| `.qlicence` | economic | the licence record for a right granted over a name |
| `.qmeter` | economic | the metering record that turns usage into a billable quantity |
| `.qpay` | economic | the payment record for a transfer between two holders |
| `.qreceipt` | economic | the receipt record for value a holder paid |
| `.qroyalty` | economic | the royalty record that shares a registration fee with a named party |
| `.qsettle` | economic | the settlement record that closes a transfer |
| `.qterm` | economic | the term record stating the length of a registration period |
| `.qvalueescrow` | economic | the escrow record holding value between two parties |
| `.qwater` | economic | the WaterChain protocol record: the settlement lane for water and utility value |
| `.qacl` | security | the acceleration and cryptography layer the naming record depends on |
| `.qadvisory` | security | the advisory record issued to holders of an affected name |
| `.qcrypto` | security | the cryptography service that signs records |
| `.qcve` | security | the vulnerability disclosure record for a published component |
| `.qderive` | security | the derivation record naming how a key follows from a seed |
| `.qkeyset` | security | the key set a signer holds at a date |
| `.qlatsig` | security | the lattice-based signature record the signing rule publishes |
| `.qopen` | security | the opening service that reverses a seal under a stated key |
| `.qpatch` | security | the patch record that closes a disclosed defect |
| `.qpqc` | security | the post-quantum cryptography record naming which suite signed a record |
| `.qrekey` | security | the re-keying record for a name whose signer changed |
| `.qseal` | security | the sealing service that makes a record's bytes unchangeable |
| `.qseed` | security | the seed record from which a key set was derived |
| `.qsig` | security | the signature service for record bytes |
| `.qtrustroot` | security | the trust root a resolver is configured to accept |
| `.qverify` | security | the verification service that reads a signature back |
| `.qbuild` | verification | the build record naming the inputs and the tool versions |
| `.qcheck` | verification | the check record naming what a verifier compared |
| `.qcitation` | verification | the citation record that dates a claim against a source |
| `.qdateanchor` | verification | the anchor record that ties a claim to a dated public object |
| `.qdeposit` | verification | the deposit record for an artifact lodged with a repository |
| `.qdigest` | verification | the digest record for bytes a holder says it holds |
| `.qdoi` | verification | the identifier record for a deposit at a registration agency |
| `.qgrade` | verification | the grade record for a test that passed, failed or refused |
| `.qinclusion` | verification | the inclusion proof that a row sits inside a published root |
| `.qintegrity` | verification | the integrity record that a set of bytes has not moved |
| `.qlineage` | verification | the lineage record of an artifact and the works it derives from |
| `.qmanifest` | verification | the manifest record listing a bundle with one digest per file |
| `.qmerkle` | verification | the merkle record that binds a set of bytes under one root |
| `.qprovenance` | verification | the provenance record of how an artifact was made |
| `.qreproduc` | verification | the reproducibility record that rebuilds an artifact from its inputs |
| `.qroot` | verification | the root record a proof is checked against |
| `.qtstamp` | verification | the timestamp record that dates a signature |
| `.qversion` | verification | the version record that dates a document at a stated revision |
| `.qcoherence` | thermics | the coherence record: the correlation a service sustains, with its read |
| `.qcondition` | thermics | the physical-condition record a service publishes for itself: what it takes in and what it holds |
| `.qcriterion` | thermics | a criterion record: the published test a state must meet to count |
| `.qenergy` | thermics | an energy record: the quantity a service states it consumes |
| `.qenvelope` | thermics | the thermal-envelope record bounding the range a service operates in |
| `.qthreshold` | thermics | the threshold record naming the value a state change crosses |
| `.qapp` | clients | an application record distributed under a name |
| `.qbrowser` | clients | the browser record: the client that resolves a name natively |
| `.qextension` | clients | the browser-extension record that adds resolution to an existing browser |
| `.qlibrary` | clients | a client-library record for a stated language |
| `.qsdk` | clients | a software-development-kit record for a platform |
| `.qterminal` | clients | a terminal client record for name reads from a shell |
| `.qwallet` | clients | a wallet record holding a holder's keys on a device |
| `.qcompat` | gateways | a compatibility record naming which classical behaviour a gateway preserves |
| `.qdnsgw` | gateways | a domain-system gateway record for readers that only speak that protocol |
| `.qedgegateway` | gateways | an edge-gateway record that terminates a classical client session |
| `.qgateway` | gateways | the gateway record between this namespace and the classical domain system |
| `.qhttpgw` | gateways | an http gateway record, published as a compatibility path and not the native one |
| `.qlegacy` | gateways | a legacy-access record for a client that cannot speak the native transport |
| `.qcli` | tooling | a command-line tool record for operating a name |
| `.qconfig` | tooling | a configuration record naming the settings a service runs with |
| `.qtool` | tooling | a general tool record published under a name |

## The register, class by class

### Naming and resolution

61 labels. the labels, resolvers and registers that turn a name into a record

| Extension | Status | Role | Dated read |
| --- | --- | --- | --- |
| `.q` | Operating | the primary label of the naming layer, from which a quantum domain name takes its form |  |
| `.quantum` | Operating | the extended form of the primary label, for a name that states its layer in the suffix |  |
| `.qalias` | Soon | an alias record that points one name at another inside the namespace |  |
| `.qanchorset` | Soon | the anchor set a resolver trusts, published as a signed file |  |
| `.qlookup` | Soon | the read-only query endpoint for a record, published for clients that do not cache |  |
| `.qname` | Soon | the registry of record for a name in this namespace |  |
| `.qptr` | Soon | the pointer service that answers a name with a content identifier |  |
| `.qrecord` | Soon | the record layer that stores domain records and their signatures |  |
| `.qregistrar` | Soon | the registrar interface, held by the estate alone until the licensing programme opens |  |
| `.qrenew` | Soon | the renewal service for a name already held |  |
| `.qresolve` | Soon | the resolver that turns a name into its content-identified pointer |  |
| `.qreverse` | Soon | the reverse map from a content identifier back to its name |  |
| `.qsale` | Soon | the registration service that opens a name to a holder |  |
| `.qsign` | Soon | the signing endpoint that stamps a record with a post-quantum signature |  |
| `.qsub` | Soon | the subdomain service that delegates a name below a holder |  |
| `.qtransfer` | Soon | the transfer service that moves a name between holders |  |
| `.qvalidator` | Soon | the node class that checks a record against its signature and its anchor |  |
| `.qwhois` | Soon | the public read of who holds a name, with the fields a holder chose to publish |  |
| `.qzone` | Soon | a signed zone file, held as one record rather than as a set of rows |  |
| `.qanchor` | Planned | the cross-signed anchor a second verifier publishes against the same name |  |
| `.qboard` | Planned | the arbitration record for a contested name |  |
| `.qbridge` | Planned | the record that maps a name in this namespace onto one in another |  |
| `.qcache` | Planned | the caching layer that holds resolved records inside their validity window |  |
| `.qdeleg` | Planned | the delegation record binding a subdomain to its own signer |  |
| `.qepoch` | Planned | the epoch record that dates a signing key set |  |
| `.qescrow` | Planned | the escrow record held while a transfer is disputed |  |
| `.qfailover` | Planned | the standby record set a name falls back to when its primary does not answer |  |
| `.qfreshness` | Planned | the freshness record a resolver reads before it trusts a cached answer |  |
| `.qgrace` | Planned | the grace-period record held between expiry and reissue |  |
| `.qhold` | Planned | the hold placed on a name while its holder's status is unresolved |  |
| `.qindex` | Planned | the index of every name registered in one class |  |
| `.qledger` | Planned | the append-only ledger of registration events |  |
| `.qmint` | Planned | the issue record for a name that enters the namespace for the first time |  |
| `.qmirror` | Planned | the mirror registration of a name whose bytes are held elsewhere |  |
| `.qnotify` | Planned | the change-notification stream for a name a client watches |  |
| `.qpolicy` | Planned | the namespace policy record: which classes exist and which are withheld |  |
| `.qpubkey` | Planned | the published verification key for a signer |  |
| `.qpublish` | Planned | the publication record that pushes a zone to its serving nodes |  |
| `.qretire` | Planned | the retirement record for a name withdrawn from registration |  |
| `.qrotate` | Planned | the key-rotation record for a name that changed signer |  |
| `.qserial` | Planned | the serial record that orders successive versions of one zone |  |
| `.qshadow` | Planned | the secondary copy of a zone, held by a different holder class |  |
| `.qsigner` | Planned | the signer record naming who may stamp a class of names |  |
| `.qtomb` | Planned | the tombstone record left when a name is withdrawn, so silence is not read as absence |  |
| `.qtrace` | Planned | the resolution trace a client can publish alongside a claim about a route |  |
| `.qtrust` | Planned | the trust record for a signer the estate has listed |  |
| `.qwatch` | Planned | the monitoring record that reports a zone that stopped answering |  |
| `.q0` | Reserved | a single-character label, withheld from registration | single-character class |
| `.q1` | Reserved | a single-character label, withheld from registration | single-character class |
| `.q2` | Reserved | a single-character label, withheld from registration | single-character class |
| `.qdns` | Reserved | held: confusable with the classical domain system this namespace bridges | protocol name collision |
| `.qedu` | Reserved | held: confusable with a classical institutional suffix | classical-suffix confusion |
| `.qhttp` | Reserved | held: confusable with the classical transport this namespace bridges | protocol name collision |
| `.qhttps` | Reserved | held: confusable with the classical secure transport | protocol name collision |
| `.qnet` | Reserved | held: confusable with a classical network suffix | classical-suffix confusion |
| `.qns` | Reserved | held: the naming service's own name, so a registration cannot shadow the resolver | service name collision |
| `.qq` | Reserved | a single-character label, withheld from registration | single-character class |
| `.qregistry` | Reserved | held: the register of record is operated by the naming layer, not registered out | service name collision |
| `.qwww` | Reserved | held: confusable with a hostname convention rather than a service | hostname confusion |
| `.qx` | Reserved | a single-character label, withheld from registration | single-character class |
| `.qzz` | Reserved | a two-character label held against confusion with a country-code label | country-code confusion |

### Transport and mesh routing

51 labels. the routes, relays and sessions the name resolves onto

| Extension | Status | Role | Dated read |
| --- | --- | --- | --- |
| `.qweb` | Operating | the web-facing tier of the naming layer, published in the specification |  |
| `.qedge` | Soon | the edge node class that terminates a client session |  |
| `.qhop` | Soon | the hop record a router signs as a message crosses it |  |
| `.qhttq` | Soon | the datagram transport that carries a request to a name's holder |  |
| `.qlink` | Soon | a link record binding two names into one session |  |
| `.qmesh` | Soon | the mesh itself: the peer set a route is chosen from |  |
| `.qorigin` | Soon | the origin record a name's bytes are read from |  |
| `.qpath` | Soon | the measured path between two names, with its dated reads |  |
| `.qpeer` | Soon | the peer record for one holder in the mesh |  |
| `.qping` | Soon | the round-trip read a client publishes for a route it used |  |
| `.qpop` | Soon | a point of presence in the distribution network the specification describes |  |
| `.qport` | Soon | the port record a service publishes for its listeners |  |
| `.qprobe` | Soon | the probe record that reports whether a route answers at all |  |
| `.qrelay` | Soon | a relay that forwards a session between two holders |  |
| `.qroute` | Soon | the route table a name resolves onto |  |
| `.qsession` | Soon | the session record that keeps a conversation on one route |  |
| `.qstream` | Soon | the streaming transport for a name that carries a continuous payload |  |
| `.qttl` | Soon | the validity record that bounds how long an answer may be cached |  |
| `.qack` | Planned | the acknowledgement record for a delivered payload |  |
| `.qbackhaul` | Planned | the backhaul record for a link between two regions |  |
| `.qbandwidth` | Planned | the bandwidth figure a holder states for its link |  |
| `.qburst` | Planned | the burst record for capacity released for a bounded window |  |
| `.qclock` | Planned | the clock record a route uses to order its own events |  |
| `.qcongest` | Planned | the congestion signal a route carries when it is over-subscribed |  |
| `.qdgram` | Planned | the unordered datagram channel of the transport |  |
| `.qdrip` | Planned | the drip-feed record for a payload released in bounded pieces |  |
| `.qentangle` | Planned | the entanglement-distribution record of the quantum internet layer | quantum-internet layer: this namespace names the record, not a claim of hardware operation here |
| `.qforward` | Planned | the forwarding record for a name whose holder moved |  |
| `.qground` | Planned | a ground point of presence in the same network |  |
| `.qhandoff` | Planned | the handoff record between an orbital and a ground point of presence |  |
| `.qidle` | Planned | the idle record that marks a route carrying nothing |  |
| `.qlatency` | Planned | the latency measurement published beside a route |  |
| `.qmerge` | Planned | the merge record that rejoins a payload split across routes |  |
| `.qmultipath` | Planned | the multipath record that sends one payload by two routes |  |
| `.qnack` | Planned | the negative acknowledgement naming what did not arrive |  |
| `.qorbital` | Planned | an orbital point of presence, held in the same record shape as a ground one |  |
| `.qorder` | Planned | the ordering record for a stream that must arrive in sequence |  |
| `.qpredict` | Planned | the prediction record for a route's near-term load |  |
| `.qqkd` | Planned | the key-distribution record for a link that shares a key quantum-mechanically | quantum-internet layer: this namespace names the record, not a claim of hardware operation here |
| `.qquantummem` | Planned | the quantum-memory record that holds a state until it is read |  |
| `.qrepeat` | Planned | the quantum-repeater record between two entangled links | quantum-internet layer: this namespace names the record, not a claim of hardware operation here |
| `.qreserve` | Planned | the capacity reservation record for a route a holder needs at a stated time |  |
| `.qretry` | Planned | the retry policy record a holder publishes |  |
| `.qroutemirror` | Planned | the mirror route that serves a name from a second holder |  |
| `.qsecret` | Planned | the secret-sharing record for a key split across holders |  |
| `.qshed` | Planned | the shed record naming what a route drops when it is over capacity |  |
| `.qswarm` | Planned | the swarm record for a service held by several peers |  |
| `.qsync` | Planned | the synchronisation record between two holders of one name |  |
| `.qteleport` | Planned | the state-transfer record of the quantum internet layer | quantum-internet layer: this namespace names the record, not a claim of hardware operation here |
| `.qtunnel` | Planned | the tunnel record for a route carried inside another |  |
| `.qwindow` | Planned | the window record that bounds how much is in flight |  |

### Storage and content addressing

47 labels. the pointers, shards and archives a record can address

| Extension | Status | Role |
| --- | --- | --- |
| `.qarchive` | Soon | the long-term archive record for bytes that must outlive their holder |
| `.qbackup` | Soon | the backup record for a name's bytes at a stated date |
| `.qbucket` | Soon | a bucket record grouping objects under one holder |
| `.qbytecache` | Soon | the cache record holding recently read bytes near their reader |
| `.qcip` | Soon | the content-identified pointer that is a name's resolution target |
| `.qcold` | Soon | the cold-storage record for content that is read rarely |
| `.qhash` | Soon | the digest record a reader checks stored bytes against |
| `.qhot` | Soon | the hot-storage record for content read on demand |
| `.qobject` | Soon | an object record for one stored byte string |
| `.qrestore` | Soon | the restore record naming how a backup was read back |
| `.qsealedobj` | Soon | the sealed record whose bytes cannot change without breaking its digest |
| `.qshard` | Soon | a shard of stored content, addressed by its own identifier |
| `.qstore` | Soon | the storage service a record points at |
| `.qvault` | Soon | the vault holding a holder's sealed bytes |
| `.qaudio` | Planned | the audio store record for captured sound |
| `.qblob` | Planned | a binary large object record |
| `.qchunk` | Planned | a chunk record naming one bounded piece of a larger object |
| `.qcompress` | Planned | the compression record stating how stored bytes are packed |
| `.qcontentindex` | Planned | the index record over stored content |
| `.qdedup` | Planned | the deduplication record that points two names at identical bytes |
| `.qdedupindex` | Planned | the deduplication index across a class of names |
| `.qdeepvault` | Planned | the deep-vault record for bytes held under a slower retrieval rule |
| `.qencrypt` | Planned | the encryption record stating which key wraps stored bytes |
| `.qfreeze` | Planned | the freeze record that makes a stored object immutable |
| `.qgraph` | Planned | the graph record for relations stored as edges |
| `.qjournal` | Planned | the journal record of writes applied to a store |
| `.qlog` | Planned | the log record of events a service appended |
| `.qmove` | Planned | the move record for bytes relocated between devices |
| `.qparity` | Planned | the parity record that lets a lost shard be reconstructed |
| `.qphoto` | Planned | the image store record for photographs and scans |
| `.qpiece` | Planned | the piece record for a fragment held by a peer |
| `.qplace` | Planned | the placement record naming which peer holds which shard |
| `.qprove` | Planned | the proof-of-storage record that a peer still holds its shard |
| `.qpurge` | Planned | the purge record naming bytes deliberately removed |
| `.qreadcache` | Planned | the read-cache record for a mirror of another holder's bytes |
| `.qrecover` | Planned | the recovery record for content whose holder is gone |
| `.qrepair` | Planned | the repair record for a shard rebuilt from its redundancy |
| `.qreplicate` | Planned | the replication record naming where copies of a payload sit |
| `.qresample` | Planned | the storage audit record that reads a sample back and dates it |
| `.qretain` | Planned | the retention record stating how long bytes are held |
| `.qsnapshot` | Planned | the snapshot record of a store at one instant |
| `.qtable` | Planned | the table record for structured storage addressed by a name |
| `.qtape` | Planned | the sequential-media record for bulk archive |
| `.qtext` | Planned | the text store record for documents |
| `.qthaw` | Planned | the thaw record that returns an archived object to service |
| `.qvector` | Planned | the vector record for embeddings stored beside their model |
| `.qvideo` | Planned | the video store record for captured moving image |

### Identity and credentials

45 labels. the holders, credentials and authorisation records a name can point at

| Extension | Status | Role |
| --- | --- | --- |
| `.qagent` | Soon | the agent record for software acting on a holder's behalf |
| `.qattest` | Soon | the attestation record in which one holder vouches for another |
| `.qauth` | Soon | the authorisation record stating what a key may do |
| `.qcred` | Soon | the credential record issued to a holder |
| `.qdevice` | Soon | the device record for hardware registered to a holder |
| `.qdid` | Soon | the decentralised identifier record held beside a name |
| `.qholder` | Soon | the holder record naming who is entitled to change a name |
| `.qid` | Soon | the identity record for a holder of a name |
| `.qkey` | Soon | the key record binding a verification key to a holder |
| `.qorg` | Soon | the organisation record for a legal holder |
| `.qproof` | Soon | the proof record a holder presents to claim a name |
| `.qwebid` | Soon | the web identity record that ties a name to a published profile |
| `.qaccesspolicy` | Planned | the access policy record a service reads before it answers |
| `.qanon` | Planned | the anonymous-holder record: a name with no published identity, and the reason stated |
| `.qbadge` | Planned | the badge record for a standing a third party attested |
| `.qbehavioural` | Planned | the behavioural-spectrum record a holder published for themselves |
| `.qbiometric` | Planned | the biometric enrolment record, held as a template and never as the sample |
| `.qclear` | Planned | the clearance record for a holder checked against a stated standard |
| `.qconsent` | Planned | the consent record stating what a holder agreed to |
| `.qcustodian` | Planned | the custodian record for a holder of another's keys |
| `.qdeceased` | Planned | the record class for a holder who has died, and who may speak for the name |
| `.qentity` | Planned | the registered-entity record for a company or association |
| `.qestate` | Planned | the estate record naming who inherits a name |
| `.qface` | Planned | the facial template record used only where a holder opted in |
| `.qgroup` | Planned | the group record binding several holders to one name |
| `.qguardian` | Planned | the guardian record for a holder who acts under supervision |
| `.qinvite` | Planned | the invitation record that admits a new holder |
| `.qkeyrecover` | Planned | the recovery record for a holder who lost their key |
| `.qloginsession` | Planned | the identity session record binding a person to a device for a window |
| `.qmandate` | Planned | the mandate record authorising one holder to act for another |
| `.qmfa` | Planned | the multi-factor record for a holder who published a second factor |
| `.qminor` | Planned | the record class for a holder below the age threshold, held under a guardian |
| `.qnotary` | Planned | the notarisation record for a signature witnessed |
| `.qpasskey` | Planned | the passkey record a device presents instead of a password |
| `.qperson` | Planned | the natural-person record where a holder chose to publish one |
| `.qpseud` | Planned | the pseudonymous-holder record, with its stable handle |
| `.qreputation` | Planned | the reputation record computed from a holder's published history |
| `.qrevoke` | Planned | the revocation record for a credential or a key |
| `.qrole` | Planned | the role record naming what a holder does inside a service |
| `.qsignature` | Planned | the signature record for a document a holder signed |
| `.qsovereign` | Planned | the sovereign-holder record for a state institution class |
| `.qthresholdsig` | Planned | the threshold-signature record for a key held by several parties |
| `.qvoice` | Planned | the voiceprint record used only where a holder opted in |
| `.qvouch` | Planned | the vouching chain that shows how a holder was introduced |
| `.qwithdraw` | Planned | the withdrawal record for a consent previously given |

### Economic layer

58 labels. the settlement, ledger and exchange services of AevCoin and WaterChain

| Extension | Status | Role | Dated read |
| --- | --- | --- | --- |
| `.q3` | Operating | the storage-native economic tier named in the specification |  |
| `.qaev` | Soon | the AevCoin record: the credential its specification settles over a name and a route |  |
| `.qchain` | Soon | the chain record naming which ledger a value claim is read from |  |
| `.qcoin` | Soon | the coin service for a holder's balances |  |
| `.qfee` | Soon | the fee record stating what a service charges, as a schedule and not a price |  |
| `.qlicence` | Soon | the licence record for a right granted over a name |  |
| `.qmeter` | Soon | the metering record that turns usage into a billable quantity |  |
| `.qpay` | Soon | the payment record for a transfer between two holders |  |
| `.qreceipt` | Soon | the receipt record for value a holder paid |  |
| `.qroyalty` | Soon | the royalty record that shares a registration fee with a named party | stated as a share of a fee, not as an amount: no price figure is published in this namespace |
| `.qsettle` | Soon | the settlement record that closes a transfer |  |
| `.qterm` | Soon | the term record stating the length of a registration period |  |
| `.qvalueescrow` | Soon | the escrow record holding value between two parties |  |
| `.qwater` | Soon | the WaterChain protocol record: the settlement lane for water and utility value |  |
| `.qacctepoch` | Planned | the accounting epoch record that bounds a set of emissions |  |
| `.qarbitrate` | Planned | the arbitration record that resolves a dispute |  |
| `.qauction` | Planned | the auction record for a name offered to several holders |  |
| `.qaudit` | Planned | the financial audit record of a service's own accounts |  |
| `.qaudittrail` | Planned | the audit trail of a value claim from issue to settlement |  |
| `.qbond` | Planned | the bond record for value posted as a guarantee |  |
| `.qbookledger` | Planned | the ledger record of entries under one accounting rule |  |
| `.qborrow` | Planned | the borrowing record for the counterpart of a lending record |  |
| `.qbudget` | Planned | the budget record that bounds a spending record |  |
| `.qcap` | Planned | the cap record stating the ceiling a service will not exceed |  |
| `.qclaim` | Planned | the claim record opened against an insurance record |  |
| `.qclearing` | Planned | the clearing record that nets a set of transfers |  |
| `.qcrowdfund` | Planned | the crowd-funding record for value gathered from many holders |  |
| `.qcustody` | Planned | the custody record naming who holds another's keys |  |
| `.qdepth` | Planned | the depth record of a market at a read |  |
| `.qdispute` | Planned | the dispute record opened against a settlement |  |
| `.qemission` | Planned | the emission record for value entering circulation |  |
| `.qfloor` | Planned | the floor record stating the minimum a service will accept |  |
| `.qforex` | Planned | the exchange record between two settlement assets, published without a rate |  |
| `.qgrant` | Planned | the grant record for value advanced without a repayment claim |  |
| `.qinsurance` | Planned | the insurance record covering a loss a holder stated |  |
| `.qinvoice` | Planned | the invoice record for work billed to a holder |  |
| `.qlend` | Planned | the lending record for value advanced against a name |  |
| `.qlock` | Planned | the lock record that holds value until a stated condition |  |
| `.qmarket` | Planned | the marketplace record where names and records are offered |  |
| `.qmilestone` | Planned | the milestone record that releases value on a stated event |  |
| `.qorderbook` | Planned | the order book record for a market |  |
| `.qpaystream` | Planned | the payment-stream record for value released continuously |  |
| `.qpool` | Planned | the pool record holding value shared by several holders |  |
| `.qrates` | Planned | the rate record a service publishes for its metering |  |
| `.qrefund` | Planned | the refund record for value returned |  |
| `.qreward` | Planned | the reward record naming what a service paid out |  |
| `.qsha1res` | Planned | the reserve record held against a cryptographic failure |  |
| `.qslash` | Planned | the slashing record that reduces a stake after a stated fault |  |
| `.qspend` | Planned | the spending record against a treasury |  |
| `.qspread` | Planned | the spread record naming the gap a market accepts |  |
| `.qstake` | Planned | the staking record for value locked to secure a service |  |
| `.qswap` | Planned | the swap record for an exchange between two assets |  |
| `.qtariff` | Planned | the tariff record for a class of registrations |  |
| `.qtax` | Planned | the levy record a state institution class holds |  |
| `.qtrade` | Planned | the trade record for one executed exchange |  |
| `.qtreasury` | Planned | the treasury record for value held by an organisation |  |
| `.qvaluereserve` | Planned | the reserve record for value held back |  |
| `.qvest` | Planned | the vesting record for value released over a schedule |  |

### Cryptography and signing

53 labels. the signature, key and trust services that protect a record

| Extension | Status | Role |
| --- | --- | --- |
| `.qacl` | Soon | the acceleration and cryptography layer the naming record depends on |
| `.qadvisory` | Soon | the advisory record issued to holders of an affected name |
| `.qcrypto` | Soon | the cryptography service that signs records |
| `.qcve` | Soon | the vulnerability disclosure record for a published component |
| `.qderive` | Soon | the derivation record naming how a key follows from a seed |
| `.qkeyset` | Soon | the key set a signer holds at a date |
| `.qlatsig` | Soon | the lattice-based signature record the signing rule publishes |
| `.qopen` | Soon | the opening service that reverses a seal under a stated key |
| `.qpatch` | Soon | the patch record that closes a disclosed defect |
| `.qpqc` | Soon | the post-quantum cryptography record naming which suite signed a record |
| `.qrekey` | Soon | the re-keying record for a name whose signer changed |
| `.qseal` | Soon | the sealing service that makes a record's bytes unchangeable |
| `.qseed` | Soon | the seed record from which a key set was derived |
| `.qsig` | Soon | the signature service for record bytes |
| `.qtrustroot` | Soon | the trust root a resolver is configured to accept |
| `.qverify` | Soon | the verification service that reads a signature back |
| `.qallow` | Planned | the allowlist record for an address a service accepts |
| `.qblind` | Planned | the blind-signature record for a token issued without reading its content |
| `.qblock` | Planned | the blocklist record for an address a service refuses |
| `.qbreach` | Planned | the breach-notification record owed to affected holders |
| `.qcert` | Planned | the certificate record binding a key to a holder across a period |
| `.qciphersuite` | Planned | the cipher-suite record a service will negotiate |
| `.qcommit` | Planned | the commitment record that binds a value without revealing it |
| `.qdowngrade` | Planned | the downgrade-guard record that refuses a weaker suite |
| `.qexpiry` | Planned | the expiry record that dates the end of a key's validity |
| `.qfuzz` | Planned | the fuzzing record for a parser that reads a record |
| `.qgroupsig` | Planned | the group-signature record for a signer set that publishes one key |
| `.qhardened` | Planned | the hardened derivation record for a key path |
| `.qhardening` | Planned | the hardening record stating which defaults a service changed |
| `.qhoneypot` | Planned | the honeypot record that reports attempts against a bait name |
| `.qincident` | Planned | the incident record for an event a service reported |
| `.qkeybackup` | Planned | the key-backup record for a signer's sealed material |
| `.qkeylock` | Planned | the key-lock record that suspends a signer |
| `.qmeasurement` | Planned | the platform-measurement record a verifier reads |
| `.qmlec` | Planned | the error-correction record that protects encoded bits |
| `.qmss` | Planned | the multi-party signature record for a key no single holder controls |
| `.qnonce` | Planned | the nonce record that keeps two signatures of one payload distinct |
| `.qpen` | Planned | the penetration-test record published for a service |
| `.qpin` | Planned | the pinning record that names which key a client must accept |
| `.qpostmortem` | Planned | the post-incident record naming what was changed and when |
| `.qrate` | Planned | the rate-limit record a service applies to a caller |
| `.qremote` | Planned | the remote-attestation record for code a peer ran |
| `.qreveal` | Planned | the reveal record that opens a commitment |
| `.qrng` | Planned | the randomness-record for the entropy a key was drawn from |
| `.qsandbox` | Planned | the sandbox record isolating a service from the rest of a host |
| `.qsecaudit` | Planned | the security audit record of a component, with its date and route |
| `.qsecureel` | Planned | the secure-element record for a key held in hardware |
| `.qshamir` | Planned | the secret-sharing record that splits a key into parts |
| `.qsidechannel` | Planned | the side-channel test record published against a signer |
| `.qsigwatch` | Planned | the watch record that alerts on a signature it does not recognise |
| `.qtamper` | Planned | the tamper-report record from hardware that noticed a breach |
| `.qtee` | Planned | the trusted-execution record for a service that ran isolated |
| `.qzk` | Planned | the zero-knowledge proof record for a claim stated without its witness |

### Verification and provenance

51 labels. the timestamps, attestations and provenance chains built on a record

| Extension | Status | Role |
| --- | --- | --- |
| `.qbuild` | Soon | the build record naming the inputs and the tool versions |
| `.qcheck` | Soon | the check record naming what a verifier compared |
| `.qcitation` | Soon | the citation record that dates a claim against a source |
| `.qdateanchor` | Soon | the anchor record that ties a claim to a dated public object |
| `.qdeposit` | Soon | the deposit record for an artifact lodged with a repository |
| `.qdigest` | Soon | the digest record for bytes a holder says it holds |
| `.qdoi` | Soon | the identifier record for a deposit at a registration agency |
| `.qgrade` | Soon | the grade record for a test that passed, failed or refused |
| `.qinclusion` | Soon | the inclusion proof that a row sits inside a published root |
| `.qintegrity` | Soon | the integrity record that a set of bytes has not moved |
| `.qlineage` | Soon | the lineage record of an artifact and the works it derives from |
| `.qmanifest` | Soon | the manifest record listing a bundle with one digest per file |
| `.qmerkle` | Soon | the merkle record that binds a set of bytes under one root |
| `.qprovenance` | Soon | the provenance record of how an artifact was made |
| `.qreproduc` | Soon | the reproducibility record that rebuilds an artifact from its inputs |
| `.qroot` | Soon | the root record a proof is checked against |
| `.qtstamp` | Soon | the timestamp record that dates a signature |
| `.qversion` | Soon | the version record that dates a document at a stated revision |
| `.qassign` | Planned | the assignment record for a right transferred to another holder |
| `.qauditlog` | Planned | the audit log of reads taken against a record |
| `.qbaseline` | Planned | the baseline record a later measurement is compared with |
| `.qcalendar` | Planned | the calendar record a dated claim is checked against |
| `.qchainproof` | Planned | the chain-of-custody proof for evidence moved between holders |
| `.qcite` | Planned | the short citation record that resolves to a dated source |
| `.qclaimattest` | Planned | the attestation record for a claim a named party made |
| `.qclosedbundle` | Planned | the seal record for a bundle closed against further edits |
| `.qcorrect` | Planned | the correction record for a claim restated without withdrawal |
| `.qcourt` | Planned | the court-record class held under a state institution |
| `.qcrossstudy` | Planned | the replication record of a result obtained elsewhere |
| `.qdisclaim` | Planned | the disclaimer record stating what a claim does not assert |
| `.qdoc` | Planned | the general record class for a document held as evidence |
| `.qendorse` | Planned | the endorsement record in which a party states support for a claim |
| `.qevidence` | Planned | the evidence record a claim is built from, with its read route |
| `.qfixture` | Planned | the fixture record holding the input a test was run on |
| `.qinvent` | Planned | the inventorship record naming who made a contribution |
| `.qlicenceid` | Planned | the licence identifier record for a right a party granted |
| `.qnotarise` | Planned | the notarisation record for a document presented in person |
| `.qpriorart` | Planned | the prior-art record that dates a third party's work against the estate's |
| `.qpriority` | Planned | the priority record that states which date a claim rests on |
| `.qproofreceipt` | Planned | the receipt record a verifier returns for a checked proof |
| `.qratchet` | Planned | the ratchet record that orders successive versions of one document |
| `.qref` | Planned | the reference record for a work cited but not deposited |
| `.qrefute` | Planned | the refutation record naming evidence against a claim |
| `.qreserveid` | Planned | the reservation record holding an identifier for a future use |
| `.qretract` | Planned | the retraction record for a claim withdrawn by its author |
| `.qreview` | Planned | the review record of a work read by a named reviewer |
| `.qstatecapture` | Planned | the snapshot record of a state a claim was made about |
| `.qtestrun` | Planned | the test-run record, committed with its console output |
| `.qtimestamp` | Planned | the counter-timestamp record that bounds a stated date |
| `.qversionlock` | Planned | the version-lock record that names which revision a document reads |
| `.qwitness` | Planned | the witness record naming who saw an event |

### Compute and execution

76 labels. the machines, runtimes and jobs a name addresses

| Extension | Status | Role |
| --- | --- | --- |
| `.qaccel` | Planned | an accelerator record for dedicated compute hardware |
| `.qapi` | Planned | an interface-description record for a service |
| `.qartifact` | Planned | an artifact record produced by a build and dated at it |
| `.qasic` | Planned | an application-specific circuit record |
| `.qautoscale` | Planned | an autoscaling record stating the rule that changed the count |
| `.qbatch` | Planned | a batch record for work run in one bounded window |
| `.qboot` | Planned | a boot record naming what a device started from |
| `.qbootstrap` | Planned | a bootstrap record for a service started from nothing |
| `.qbus` | Planned | a message-bus record that carries events between services |
| `.qcanary` | Planned | a canary record that routes a share of traffic to a new build |
| `.qcheckpoint` | Planned | a checkpoint record of a running job's state |
| `.qcluster` | Planned | a cluster record: a set of machines held under one name |
| `.qcomputecharge` | Planned | a fault record naming a compute unit that failed |
| `.qcomputemeter` | Planned | a metering record that turns compute use into a quantity |
| `.qcontainer` | Planned | a container record addressed by name |
| `.qcontainerimage` | Planned | an image record a container is started from |
| `.qcpu` | Planned | a central processor offered for compute work |
| `.qcron` | Planned | a schedule record for work repeated on a stated interval |
| `.qdaemon` | Planned | a daemon record for a long-running service |
| `.qdeadline` | Planned | a deadline record a job is expected to meet |
| `.qdeploy` | Planned | a deployment record naming what was put into service and when |
| `.qdriver` | Planned | a device-driver record for hardware attached to a node |
| `.qdump` | Planned | a memory-dump record taken after a failure |
| `.qemulate` | Planned | an emulation record that reproduces another instruction set |
| `.qevent` | Planned | an event record emitted by a service when its state changed |
| `.qfirmware` | Planned | a firmware record for the code a device boots into |
| `.qfit` | Planned | a fit record naming the parameters a run settled on |
| `.qforecast` | Planned | a forecast record published from a fit, with its input dates |
| `.qfpga` | Planned | a reconfigurable-logic device record |
| `.qfunction` | Planned | a function record invoked by name |
| `.qgpu` | Planned | a graphics processor offered for compute work |
| `.qgraphexec` | Planned | an execution-graph record naming what ran before what |
| `.qimageregistry` | Planned | a registry record listing container images and their digests |
| `.qinference` | Planned | an inference record for one read of a model |
| `.qinit` | Planned | an init record naming what starts when a node comes up |
| `.qisolate` | Planned | an isolated-execution record for untrusted code |
| `.qjob` | Planned | a submitted job record, with its owner and its state |
| `.qkernel` | Planned | an operating-system kernel record |
| `.qmachinepool` | Planned | a pool record of machines offered to several services |
| `.qmap` | Planned | a map record: one function applied across a set |
| `.qmutex` | Planned | a mutual-exclusion record held while one process works |
| `.qnode` | Planned | a node record for one machine in a cluster |
| `.qnpu` | Planned | a neural processing unit record |
| `.qpipeline` | Planned | a pipeline record of ordered stages one payload passes through |
| `.qprocess` | Planned | a process record read from a running host |
| `.qprofile` | Planned | a profile record of where a run spent its time |
| `.qpubsub` | Planned | a publish/subscribe record for a stream of events |
| `.qqueue` | Planned | the queue record that orders submissions |
| `.qquota` | Planned | a quota record bounding one holder's use over a period |
| `.qreduce` | Planned | a reduce record that combines a set into one value |
| `.qreplay` | Planned | a replay record that re-runs a recorded request |
| `.qrequesttrace` | Planned | an execution-trace record for one request's path |
| `.qreslimit` | Planned | a resource-limit record a service will not exceed |
| `.qresume` | Planned | a resume record that continues from a checkpoint |
| `.qretrain` | Planned | a retraining record run after a drift reading |
| `.qrollback` | Planned | a rollback record naming the deployment returned to |
| `.qrpc` | Planned | a remote-call record for one request across a boundary |
| `.qruntime` | Planned | the runtime record naming which interpreter executes a payload |
| `.qscale` | Planned | a scaling record stating how many workers a service ran |
| `.qsched` | Planned | the scheduler record that decides which task runs next |
| `.qsemaphore` | Planned | a semaphore record that bounds concurrent workers |
| `.qserver` | Planned | a server record for a process that answers requests |
| `.qshell` | Planned | a shell record for interactive access to a host |
| `.qsim` | Planned | a simulator record that runs a model of a system |
| `.qstack` | Planned | a stack record naming the layers one service is built from |
| `.qsubmitorder` | Planned | a submission-order record naming which job was taken first |
| `.qtask` | Planned | a task record: one unit of work inside a job |
| `.qthread` | Planned | a thread record for one concurrent path inside a process |
| `.qtimer` | Planned | a timer record that fires once at a stated date |
| `.qtrain` | Planned | a training record naming the inputs a model was built from |
| `.qusagerecord` | Planned | a usage record read from a service's own counters |
| `.qvm` | Planned | the machine record: a virtual machine addressed by name |
| `.qwarm` | Planned | a warm-standby record for capacity held ready |
| `.qworker` | Planned | a worker record that takes tasks from a queue |
| `.qworkflow` | Planned | a workflow record that chains several jobs |
| `.qworkshard` | Planned | a compute-shard record splitting work across workers |

### Lattice substrate and physics

58 labels. the lattice, continuum and field services the position names

| Extension | Status | Role |
| --- | --- | --- |
| `.qadvection` | Planned | an advection record for a quantity carried by a flow |
| `.qanyon` | Planned | an anyon record for an excitation whose exchange path is ordered |
| `.qband` | Planned | a band record for a continuous range of levels |
| `.qboltzmann` | Planned | a lattice-Boltzmann record: the update rule over a stencil |
| `.qboundary` | Planned | a boundary-condition record bounding a region |
| `.qbraid` | Planned | a braiding record for the order in which excitations were exchanged |
| `.qchirality` | Planned | a chirality record naming which handedness a state carries |
| `.qcoarse` | Planned | a coarse-graining record that replaces fine sites with larger ones |
| `.qcollide` | Planned | a collision record for the exchange rule at a site |
| `.qcontinuum` | Planned | a continuum record for quantities defined at every point of a region |
| `.qcoupling` | Planned | a coupling record between two fields |
| `.qcurvature` | Planned | a curvature record read from a metric |
| `.qd1q3` | Planned | the one-dimensional three-velocity lattice stencil |
| `.qd2q5` | Planned | the two-dimensional five-velocity lattice stencil |
| `.qd2q9` | Planned | the two-dimensional nine-velocity lattice stencil |
| `.qd3q19` | Planned | the three-dimensional nineteen-velocity lattice stencil |
| `.qd3q27` | Planned | the three-dimensional twenty-seven-velocity lattice stencil |
| `.qdiffuse` | Planned | a diffusion record for a quantity spreading over a region |
| `.qdimension` | Planned | a dimension record stating how many axes a lattice carries |
| `.qeigen` | Planned | an eigenstate record for a state a measurement leaves fixed |
| `.qensemble` | Planned | an ensemble record for a set of states weighted by probability |
| `.qfield` | Planned | a field record holding a value at every site of a region |
| `.qflow` | Planned | a flow record of velocity over a region at a date |
| `.qfluct` | Planned | a fluctuation record around a mean value |
| `.qfluid` | Planned | a fluid record: the material a flow solve advances |
| `.qfluidmesh` | Planned | a mesh record over which a fluid solve runs |
| `.qfusion` | Planned | a fusion record for two excitations combined into one |
| `.qgap` | Planned | a gap record: the energy between two levels |
| `.qgauge` | Planned | a gauge record for a field's local transform freedom |
| `.qinitial` | Planned | an initial-condition record a solve was started from |
| `.qinstanton` | Planned | an instanton record for a field configuration of finite action |
| `.qlattice` | Planned | the lattice record: the set of sites a computation is laid over |
| `.qlatticebond` | Planned | a bond record linking two lattice sites |
| `.qlbm` | Planned | the lattice-Boltzmann record class this estate names quantum lattice-Boltzmann |
| `.qmagnon` | Planned | a magnon record: one quantum of a spin wave |
| `.qmetric` | Planned | a metric record that gives distance on a region |
| `.qmode` | Planned | a mode record: one independent oscillation of a field |
| `.qobservable` | Planned | an observable record naming what a measurement reads |
| `.qphonon` | Planned | a phonon record: one quantum of a lattice vibration |
| `.qpressure` | Planned | a pressure record read from a solve |
| `.qrelax` | Planned | a relaxation record for a quantity approaching equilibrium |
| `.qsite` | Planned | a site record for one node of the lattice |
| `.qsolve` | Planned | a solver record naming the method, its inputs and its result |
| `.qspectrum` | Planned | a spectrum record of the levels a system can occupy |
| `.qspin` | Planned | a spin record for the angular-momentum value of a site |
| `.qstability` | Planned | a stability record naming the condition a solve holds under |
| `.qstate` | Planned | a state record: the complete description of a system at a date |
| `.qstencil` | Planned | a stencil record naming the velocity set a lattice carries |
| `.qstep` | Planned | a timestep record bounding how far one advance moves |
| `.qsymmetry` | Planned | a symmetry record naming the transform that leaves a state fixed |
| `.qtcontract` | Planned | a contraction record that reduces a tensor network to a value |
| `.qtensor` | Planned | a tensor record holding the coefficients of a state |
| `.qtensornet` | Planned | a tensor-network record that factors a state across sites |
| `.qtopology` | Planned | a topological record for a property unchanged by continuous deformation |
| `.qvacuum` | Planned | a vacuum record for the lowest state of a field |
| `.qviscosity` | Planned | a viscosity record naming the resistance a fluid was solved with |
| `.qyangmills` | Planned | a Yang-Mills record: the class the estate published as a conjecture with its dated chain |
| `.qzeropoint` | Planned | a zero-point record for the energy a state cannot shed |

### Thermic conditions

60 labels. the energy, coherence and thermal-envelope quantities the conditions record publishes

| Extension | Status | Role |
| --- | --- | --- |
| `.qcoherence` | Soon | the coherence record: the correlation a service sustains, with its read |
| `.qcondition` | Soon | the physical-condition record a service publishes for itself: what it takes in and what it holds |
| `.qcriterion` | Soon | a criterion record: the published test a state must meet to count |
| `.qenergy` | Soon | an energy record: the quantity a service states it consumes |
| `.qenvelope` | Soon | the thermal-envelope record bounding the range a service operates in |
| `.qthreshold` | Soon | the threshold record naming the value a state change crosses |
| `.qactivation` | Planned | an activation record: the energy a change must be given to start |
| `.qbandlimit` | Planned | a band-limit record naming the range a condition is stated over |
| `.qcalibrate` | Planned | a calibration record naming what an instrument was checked against |
| `.qcatalyse` | Planned | a catalysis record for a change lowered in cost by a third body |
| `.qconduct` | Planned | a conductivity record for heat moving through a material |
| `.qcoupled` | Planned | a coupled-system record for two bodies sharing energy |
| `.qcritical` | Planned | a critical-point record for the condition a phase distinction ends at |
| `.qcyclic` | Planned | a cyclic-process record that returns its working body to its start |
| `.qdecay` | Planned | a decay record for a quantity approaching zero |
| `.qdecohere` | Planned | a decoherence record for coherence lost to an environment |
| `.qderivation` | Planned | the derivation record showing how a published condition follows from its inputs |
| `.qdissipate` | Planned | a dissipation record for energy leaving a system as heat |
| `.qdrift` | Planned | a drift record for a value that moved since its last reading |
| `.qefficiency` | Planned | an efficiency record comparing output to input |
| `.qenergybudget` | Planned | an energy-budget record of what a service is allowed over a period |
| `.qenergyinput` | Planned | an input record naming what a service is fed |
| `.qentropy` | Planned | an entropy record read from a state |
| `.qequilib` | Planned | an equilibrium record for a state with no net change |
| `.qfeedback` | Planned | a feedback record that returns an output to an input |
| `.qflux` | Planned | a flux record for quantity crossing a boundary per unit time |
| `.qfreeenergy` | Planned | a free-energy record: the energy available to do work |
| `.qgibbs` | Planned | a Gibbs-energy record for a system at stated pressure and temperature |
| `.qgradient` | Planned | a gradient record: the difference a process is driven by |
| `.qgrowth` | Planned | a growth record for a quantity increasing over a window |
| `.qheadroom` | Planned | a headroom record naming the capacity a service has not used |
| `.qheatcapacity` | Planned | a heat-capacity record for a body holding heat |
| `.qhysteresis` | Planned | a hysteresis record for a value that depends on the direction taken |
| `.qintegratewindow` | Planned | a window record bounding the period a quantity was integrated over |
| `.qload` | Planned | a load record naming the demand placed on a service |
| `.qmargin` | Planned | a margin record: how far a reading sits from its threshold |
| `.qmetastable` | Planned | a metastable record for a state held past its equilibrium |
| `.qminimum` | Planned | a floor record naming the minimum a reading was seen at |
| `.qnoise` | Planned | a noise record for the variation a reading carries |
| `.qnucleate` | Planned | a nucleation record for the point a new phase begins |
| `.qpeak` | Planned | a peak record for the highest reading in a window |
| `.qphase` | Planned | a phase record naming which state of matter a body is in |
| `.qphaselock` | Planned | a phase-lock record: the condition a system holds its oscillation at |
| `.qradiate` | Planned | a radiation record for energy leaving a surface |
| `.qreading` | Planned | a measurement record of one quantity read at one date |
| `.qrecuperate` | Planned | a recovery record for energy taken from an output and returned |
| `.qreference` | Planned | a reference record for the standard a reading is compared to |
| `.qregulate` | Planned | a regulation record naming how a value is held |
| `.qresonant` | Planned | a resonant-condition record for a drive matched to a mode |
| `.qsample` | Planned | a sample record naming how many readings a figure was drawn from |
| `.qsignal` | Planned | a signal record: the difference a system reads as information |
| `.qsteadystate` | Planned | a steady-state record for a condition held over a window |
| `.qstorageloop` | Planned | a storage-loop record for energy held and released |
| `.qtemperature` | Planned | a temperature record at the point a service runs |
| `.qthermal` | Planned | a thermal record naming the heat behaviour of a component |
| `.qthermalisolate` | Planned | a thermal-isolation record for a body held from its environment |
| `.qtolerance` | Planned | a tolerance record stating the drift a condition permits |
| `.qtransition` | Planned | a transition record for a state that changed phase |
| `.quncertainty` | Planned | an uncertainty record stating the bound on a reading |
| `.qwork` | Planned | a work record: energy delivered to a changed state |

### Sentience and cognition

62 labels. the model, resonance and studio services the substrate carries

| Extension | Status | Role |
| --- | --- | --- |
| `.qablate` | Planned | an ablation record for a component removed to read what it carried |
| `.qabstain` | Planned | an abstain record for a service that declined to answer |
| `.qaction` | Planned | an action record for a step a service took in its environment |
| `.qaffect` | Planned | an affect record for the value a state carries |
| `.qalign` | Planned | an alignment record naming the standard a service was checked against |
| `.qanalogize` | Planned | an analogy record between two representations |
| `.qanticipate` | Planned | an anticipation record for a state predicted ahead of its arrival |
| `.qappraise` | Planned | an appraisal record naming how a state was evaluated |
| `.qarousal` | Planned | an arousal record for the readiness level a service holds |
| `.qattend` | Planned | an attention record naming what a service selected |
| `.qbehaviourpolicy` | Planned | a policy record mapping a state to an action |
| `.qbrain` | Planned | a brain-model record: the substrate a cognitive service runs on |
| `.qconcept` | Planned | a concept record held by a model |
| `.qconfidence` | Planned | a confidence record stating how sure a reading was |
| `.qconscious` | Planned | a consciousness record: the class the estate's laws address, held as a stated condition set |
| `.qconsolidate` | Planned | a consolidation record for state moved into long-term retention |
| `.qcsr` | Planned | the Cultural Structural Resonance record published for a holder |
| `.qcuriosity` | Planned | a curiosity record: the signal that seeks an unread state |
| `.qdrive` | Planned | a drive record naming what a service is set to seek |
| `.qembed` | Planned | an embedding record mapping a token into a space |
| `.qenergyperthought` | Planned | an energy-per-operation record read from a running substrate |
| `.qexplain` | Planned | an explanation record naming the inputs a decision followed from |
| `.qfinetune` | Planned | a fine-tuning record for a model adjusted on a stated set |
| `.qgoal` | Planned | a goal record a service works toward |
| `.qgrounding` | Planned | a grounding record tying an output to a read of the world |
| `.qguardrail` | Planned | a guardrail record naming what a service refuses to do |
| `.qhallucinat` | Planned | a hallucination record for an output with no supporting state |
| `.qimitate` | Planned | an imitation record for behaviour copied from a demonstration |
| `.qintend` | Planned | an intention record naming what a service was about to do |
| `.qlatent` | Planned | a latent record for a state inside a model's space |
| `.qlearn` | Planned | a learning record naming what changed in a model and when |
| `.qmembound` | Planned | a memory-bound record naming the limit a service's retention carries |
| `.qmemory` | Planned | a memory record for state a service retains between requests |
| `.qmetacog` | Planned | a metacognitive record: a service's read of its own state |
| `.qmodel` | Planned | a model record: the weights and the rule a service runs |
| `.qmood` | Planned | a mood record: the persistent setting a service responds under |
| `.qnarrate` | Planned | a narration record: a service's own account of what it did |
| `.qneural` | Planned | a neural record for a connection set |
| `.qperturb` | Planned | a perturbation record for a state changed to read what follows |
| `.qpriming` | Planned | a priming record for a state set before a measurement |
| `.qreason` | Planned | a reasoning record: a chain of steps to a conclusion |
| `.qrecall` | Planned | a recall record for a memory read back |
| `.qrepresent` | Planned | a representation record naming how a state is carried |
| `.qresonance` | Planned | the resonance record: the coupling a substrate holds between states |
| `.qresponse` | Planned | a response record: what a service returned |
| `.qrewardsignal` | Planned | a reward record naming the signal a service was given |
| `.qsapience` | Planned | the sapience record for a service that reasons about its own states |
| `.qsapient` | Planned | a sapient-class record for a service that meets the published criteria |
| `.qselfmodel` | Planned | a self-model record a service holds about itself |
| `.qsemantic` | Planned | a semantic record: what a token stands for |
| `.qsentience` | Planned | the sentience-condition record a service states for itself, at its thresholds |
| `.qsenton` | Planned | a Senton record: the counted unit of resonance the studio reports |
| `.qstatecopy` | Planned | a state-copy record for a snapshot a service was forked from |
| `.qstimulus` | Planned | a stimulus record: what was presented to a service |
| `.qstudio` | Planned | the lattice studio record where a lattice is built and read |
| `.qsurprise` | Planned | a surprise record for a reading that disagreed with its prediction |
| `.qsynapse` | Planned | a synapse record between two units |
| `.qteach` | Planned | a teaching record where one service sets another's state |
| `.qtheoryofmind` | Planned | a theory-of-mind record: a model of what another holder knows |
| `.qtimescale` | Planned | a timescale record naming the window a cognitive process runs over |
| `.qubm` | Planned | the universal brain model record the estate's repository settles |
| `.qunnameable` | Planned | the unnameable-fragment record the studio's own instrument counts |

### Evaluation instruments

45 labels. the test suites, benchmarks and measurement rigs published as records

| Extension | Status | Role |
| --- | --- | --- |
| `.qabtest` | Planned | an A/B record comparing two builds on the same input |
| `.qassert` | Planned | an assertion record naming the claim a test checks |
| `.qbaselinerecord` | Planned | a baseline record a later instrument run is graded against |
| `.qbench` | Planned | a benchmark record: a suite run against a service with its scores |
| `.qblindtest` | Planned | a blind-test record where the grader does not see the source |
| `.qcalibration` | Planned | a calibration record for an instrument checked against a standard |
| `.qcell` | Planned | a single test-cell record within a suite |
| `.qconformance` | Planned | a conformance record naming which clauses a build satisfies |
| `.qcontrol` | Planned | a control record: the run that holds one variable fixed |
| `.qcoverage` | Planned | a coverage record naming how much of a target a suite reached |
| `.qdashboard` | Planned | a dashboard record: a published view of a set of metrics |
| `.qdiff` | Planned | a difference record between two reads of the same quantity |
| `.qeval` | Planned | an evaluation record bundling a suite, its inputs and its scores |
| `.qfail` | Planned | a failure record naming what a check refused |
| `.qindicator` | Planned | a metric record naming a quantity an instrument emits |
| `.qinstrument` | Planned | a general instrument record naming what was read and how |
| `.qinstrumentid` | Planned | an instrument identifier record binding a rig to its readings |
| `.qinterlab` | Planned | an inter-laboratory record: the same measurement taken at two sites |
| `.qlimitofdetection` | Planned | a detection-limit record naming what an instrument cannot see |
| `.qmutant` | Planned | a mutation record for a deliberately broken input used to grade a check |
| `.qneuronbench` | Planned | the neural-benchmark record the estate delineates from its own resonance set |
| `.qnoisefloor` | Planned | a noise-floor record: the smallest reading an instrument can resolve |
| `.qparametersweep` | Planned | a parameter-grid record: one suite run across a set of inputs |
| `.qpass` | Planned | a pass record for a check that held |
| `.qpermitdrift` | Planned | a tolerance record naming the drift an instrument permits |
| `.qrebalance` | Planned | a rebalance record for a suite re-weighted after a drift |
| `.qregress` | Planned | a regression record for a result that moved since its baseline |
| `.qrepeatability` | Planned | a repeatability record: the spread across runs of one test |
| `.qreport` | Planned | a report record generated from a run and dated at it |
| `.qresonancebench` | Planned | a resonance benchmark record for a substrate's coupling |
| `.qrig` | Planned | a measurement-rig record: the apparatus a reading was taken on |
| `.qroundrobin` | Planned | a round-robin record for several graders reading one artifact |
| `.qrunlog` | Planned | a run-log record carrying the console output a claim was read from |
| `.qrunprofile` | Planned | a profile record naming the settings a run was executed with |
| `.qscore` | Planned | a score record returned by an instrument |
| `.qskip` | Planned | a skip record naming a check that did not run, with its reason |
| `.qstandard` | Planned | a standard record: the published specification an instrument conforms to |
| `.qsuite` | Planned | a test-suite record naming which checks a run applied |
| `.qsweep` | Planned | a sweep record for the set of runs an instrument applies to one target |
| `.qtestprobe` | Planned | an instrument-probe record that reports whether a system answers |
| `.qthermobench` | Planned | a thermic benchmark record: the conditions a service was measured under |
| `.qthresholdtest` | Planned | a threshold test record naming the bar a run was judged against |
| `.qtimeout` | Planned | a timeout record naming a check that did not finish |
| `.qtypebench` | Planned | a type-safety benchmark record run against a lattice's value types |
| `.quncertaintybudget` | Planned | an uncertainty-budget record summing a measurement's error terms |

### Browsers and devices

46 labels. the software and hardware that reads a name

| Extension | Status | Role |
| --- | --- | --- |
| `.qapp` | Soon | an application record distributed under a name |
| `.qbrowser` | Soon | the browser record: the client that resolves a name natively |
| `.qextension` | Soon | the browser-extension record that adds resolution to an existing browser |
| `.qlibrary` | Soon | a client-library record for a stated language |
| `.qsdk` | Soon | a software-development-kit record for a platform |
| `.qterminal` | Soon | a terminal client record for name reads from a shell |
| `.qwallet` | Soon | a wallet record holding a holder's keys on a device |
| `.qaccessibility` | Planned | an accessibility record stating what a client supports |
| `.qactuator` | Planned | an actuator record: hardware that changes the world on a command |
| `.qantenna` | Planned | an antenna record for a radio link |
| `.qap` | Planned | an access-point record for a wireless link |
| `.qar` | Planned | an augmented-view record for a name read in a space |
| `.qatm` | Planned | an unattended-transaction device record |
| `.qattestationclient` | Planned | a client-attestation record a device presents with its request |
| `.qbattery` | Planned | a battery record for a device's stored charge |
| `.qcamera` | Planned | a camera record that captures under a name |
| `.qcar` | Planned | a vehicle client record for a name read on board |
| `.qclientconfig` | Planned | a client-configuration record a device reads at start |
| `.qdesktop` | Planned | a desktop client record |
| `.qdisplay` | Planned | a display record for rendered image |
| `.qdriverclient` | Planned | a device-driver client record for hardware access |
| `.qedgedevice` | Planned | an edge-device record that caches a name near its reader |
| `.qembeddevice` | Planned | an embedded-device record for a name held in firmware |
| `.qfallback` | Planned | a fallback record naming what a client tries after a failure |
| `.qgatewaydevice` | Planned | a gateway-device record bridging a local network to the mesh |
| `.qinput` | Planned | an input record naming how a holder addresses a client |
| `.qiot` | Planned | an internet-of-things device record |
| `.qkiosk` | Planned | a kiosk record: a locked-down client in a public place |
| `.qlanguage` | Planned | a language record for the locale a client presents in |
| `.qlocalcache` | Planned | a local-cache record for a client's held answers |
| `.qmic` | Planned | a microphone record for captured audio |
| `.qmobile` | Planned | a mobile client record |
| `.qmodem` | Planned | a modem record for a link to a wider network |
| `.qoffline` | Planned | an offline record: what a client may read without a route |
| `.qpowersupply` | Planned | a power-supply record for a device's input |
| `.qprint` | Planned | a print-device record that renders a name's document |
| `.qrouterdevice` | Planned | a router record for hardware that forwards a route |
| `.qscan` | Planned | a scanner record that reads a name from a code |
| `.qsensor` | Planned | a sensor record: hardware that emits readings under a name |
| `.qspeaker` | Planned | a speaker record for rendered audio |
| `.qswitch` | Planned | a switch record for a local forwarding device |
| `.qtheme` | Planned | a presentation record naming how a client renders a name |
| `.qtv` | Planned | a television client record for a name's media |
| `.qupdater` | Planned | an updater record naming the source a client checks for new builds |
| `.qvr` | Planned | an immersive-display record |
| `.qwatchdevice` | Planned | a wearable record |

### Gateways and bridges

40 labels. the interfaces between this namespace and the classical domain system

| Extension | Status | Role |
| --- | --- | --- |
| `.qcompat` | Soon | a compatibility record naming which classical behaviour a gateway preserves |
| `.qdnsgw` | Soon | a domain-system gateway record for readers that only speak that protocol |
| `.qedgegateway` | Soon | an edge-gateway record that terminates a classical client session |
| `.qgateway` | Soon | the gateway record between this namespace and the classical domain system |
| `.qhttpgw` | Soon | an http gateway record, published as a compatibility path and not the native one |
| `.qlegacy` | Soon | a legacy-access record for a client that cannot speak the native transport |
| `.qacme` | Planned | a certificate-issuance record a gateway answers with |
| `.qbank` | Planned | a banking interface record held under a name |
| `.qcard` | Planned | a card-network interface record |
| `.qdnssec` | Planned | a signed-zone record for the classical side of a gateway |
| `.qegress` | Planned | an egress record naming what a gateway lets leave |
| `.qexchange` | Planned | an exchange record where two networks meet |
| `.qexport` | Planned | an export record that publishes a name's rows as a classical zone |
| `.qfax` | Planned | a facsimile gateway record |
| `.qfiat` | Planned | a fiat-interface record naming where outside money enters a service |
| `.qim` | Planned | a messaging gateway record for a chat network |
| `.qimport` | Planned | an import record that brings a classical zone's rows into a name |
| `.qingress` | Planned | an ingress record naming what a gateway admits |
| `.qmirrorout` | Planned | an outbound mirror record: a name published into a classical zone |
| `.qnat` | Planned | an address-translation record for a host behind a local network |
| `.qpeering` | Planned | a peering record between two operators' meshes |
| `.qproxy` | Planned | a proxy record: a service that reads on another's behalf |
| `.qradio` | Planned | a radio gateway record between a mesh route and a radio link |
| `.qrdap` | Planned | a registration-data record a gateway answers for a classical name |
| `.qreverseproxy` | Planned | a reverse-proxy record that serves a name from a holder's host |
| `.qroaming` | Planned | a roaming record: a holder read through a network it does not belong to |
| `.qsatellite` | Planned | a satellite gateway record for a link through orbit |
| `.qsettlementgw` | Planned | a settlement gateway record between a mesh account and an outside ledger |
| `.qsink` | Planned | a sink record where a gateway deposits what it cannot route |
| `.qsms` | Planned | a short-message gateway record |
| `.qsmtpgw` | Planned | a mail gateway record for a name that receives classical mail |
| `.qsource` | Planned | a source record naming where a gateway read its rows |
| `.qterrestrial` | Planned | a terrestrial gateway record for a ground link |
| `.qtls` | Planned | a transport-security record for a gateway's classical side |
| `.qtransit` | Planned | a transit record for a route carried across a third network |
| `.qtranslate` | Planned | a translation record between two record formats |
| `.qtranslationlog` | Planned | a translation log of every mapping a gateway made and when |
| `.qvoip` | Planned | a voice-over-link gateway record |
| `.qwhoisgw` | Planned | a whois gateway record answering for a name in a classical query |
| `.qzonetransfer` | Planned | a zone-transfer record moving a classical zone's rows into a name |

### Data and mirrors

51 labels. the datasets, mirrors and feeds published under a name

| Extension | Status | Role |
| --- | --- | --- |
| `.qanonymise` | Planned | an anonymisation record naming the method applied to a dataset |
| `.qarchivecold` | Planned | a cold-archive record for a dataset read rarely |
| `.qarrow` | Planned | a columnar-memory record for a dataset read in place |
| `.qattribution` | Planned | an attribution record naming who is credited for a work |
| `.qbatchdata` | Planned | a batch-data record delivered in bounded pieces |
| `.qchangelog` | Planned | a change record naming what moved between two releases |
| `.qchecksum` | Planned | a checksum record published beside a download |
| `.qclean` | Planned | a cleaning record naming what was corrected in a dataset |
| `.qconsentdata` | Planned | a consent record for data about a person |
| `.qcorpus` | Planned | a corpus record of documents held for reading |
| `.qcsv` | Planned | a table-in-text record for a dataset published as rows |
| `.qdatamirror` | Planned | a mirror record holding another holder's bytes at a second route |
| `.qdataorigin` | Planned | a data-lineage record naming where a field was derived from |
| `.qdataset` | Planned | a dataset record: a published collection with its manifest |
| `.qdataterms` | Planned | a licence record stating the terms a dataset carries |
| `.qdedupdata` | Planned | a deduplication record for repeated rows in a dataset |
| `.qdem` | Planned | an elevation record: terrain height over a region |
| `.qdocstore` | Planned | a document-store record for nested records |
| `.qerasure` | Planned | an erasure record naming what was removed and on what basis |
| `.qexportdata` | Planned | an export record: a dataset packaged for a holder |
| `.qfeed` | Planned | a feed record that publishes successive items |
| `.qgraphdata` | Planned | a graph record of nodes and edges |
| `.qimagery` | Planned | an imagery record for captured pictures of a place |
| `.qimportqueue` | Planned | an import queue record for data arriving in bulk |
| `.qindexdata` | Planned | an index record over a published dataset |
| `.qjoin` | Planned | a join record combining two datasets on a stated key |
| `.qjson` | Planned | a structured-record file record |
| `.qkeyvalue` | Planned | a key-value record for simple stored lookups |
| `.qmetadata` | Planned | a metadata record describing another record |
| `.qont` | Planned | an ontology record naming the classes a dataset asserts |
| `.qparquet` | Planned | a columnar-record file record |
| `.qpostgres` | Planned | a server-database record held under a name |
| `.qprotobuf` | Planned | a binary-schema record for messages between services |
| `.qprovenancedata` | Planned | a provenance record for how a dataset was built |
| `.qraster` | Planned | a raster-data record for gridded values |
| `.qrdf` | Planned | a triple record for statements published as relations |
| `.qrelease` | Planned | a release record: a dated bundle of files |
| `.qreplicationset` | Planned | a replication record naming which mirrors carry a dataset |
| `.qretention` | Planned | a retention record stating how long a dataset is held |
| `.qschema` | Planned | a schema record naming the fields a dataset carries |
| `.qsnapshotset` | Planned | a snapshot-set record: one dataset at several dated reads |
| `.qsqlite` | Planned | an embedded-database record held as one file |
| `.qstreaming` | Planned | a streaming-data record for a continuously updated set |
| `.qtaxon` | Planned | a taxonomy record: a hierarchy a dataset is sorted into |
| `.qtiles` | Planned | a tile record for imagery served in bounded pieces |
| `.qtimeseries` | Planned | a time-series record of readings ordered by date |
| `.qtransform` | Planned | a transform record naming how one dataset became another |
| `.qvalidation` | Planned | a validation record: the checks a dataset passed at a date |
| `.qvectorfile` | Planned | a vector-data record for geometry with attributes |
| `.qversiondata` | Planned | a version record naming which revision of a dataset is being read |
| `.qvocab` | Planned | a vocabulary record of the terms a dataset uses |

### Research and publication

51 labels. the papers, deposits and citation records of the estate

| Extension | Status | Role |
| --- | --- | --- |
| `.qaccept` | Planned | an acceptance record: a submission taken at a date |
| `.qaffil` | Planned | an affiliation record naming the institution an author published under |
| `.qanalysisplan` | Planned | an analysis-plan record stated before data was examined |
| `.qappendix` | Planned | an appendix record holding what a paper's body does not carry |
| `.qarxiv` | Planned | the record of a numbering at the physics preprint archive |
| `.qbiblio` | Planned | a bibliography record: the set of works a paper rests on |
| `.qcitegraph` | Planned | a citation-graph record of which work cites which |
| `.qcodeavail` | Planned | a code-availability record naming where a paper's software sits |
| `.qcollaboration` | Planned | a collaboration record naming the parties to joint work |
| `.qcomment` | Planned | a comment record written against a published work |
| `.qconference` | Planned | a conference record for a meeting a work was presented at |
| `.qcontainercite` | Planned | a container-record that reproduces a published environment |
| `.qcorrectionnote` | Planned | a correction notice record against a published work |
| `.qdatasetcite` | Planned | a citable dataset record: a dataset with its own identifier |
| `.qdatasub` | Planned | a data-availability record naming where a paper's data sits |
| `.qdepositrecord` | Planned | a deposit record for a work lodged with an archive |
| `.qeditor` | Planned | an editorial-decision record for a submitted work |
| `.qembargo` | Planned | an embargo record stating when a work becomes readable |
| `.qenvironment` | Planned | an environment-record: the software stack a result ran on |
| `.qethics` | Planned | an ethics-approval record for work involving people |
| `.qexperimentalprotocol` | Planned | an experimental protocol record: the procedure a result was obtained by |
| `.qfieldnote` | Planned | a field-note record taken at a site on a date |
| `.qfigtable` | Planned | a table record: figures published as rows under a claim |
| `.qfigures` | Planned | a figure record: an image published as evidence for a claim |
| `.qfundref` | Planned | a funder-identifier record naming who paid for a work |
| `.qgrantrecord` | Planned | a research-funding record held under a name |
| `.qlab` | Planned | a laboratory record: the place and apparatus a result came from |
| `.qmaterialet` | Planned | a materials-and-methods record sufficient to repeat a result |
| `.qnegative` | Planned | a negative-result record: an experiment that did not show what was expected |
| `.qnote` | Planned | a research note record, dated and short |
| `.qopenaccess` | Planned | an access record stating the terms a work may be read under |
| `.qorcid` | Planned | an author-identifier record binding a person to their works |
| `.qpaper` | Planned | a paper record: a written work held under a name with its date |
| `.qpeerrev` | Planned | a peer-review record naming what a reviewer said and when |
| `.qpreprint` | Planned | a preprint record for a work circulated before review |
| `.qprereg` | Planned | a pre-registration record: hypotheses stated before data was collected |
| `.qproceedings` | Planned | a proceedings record: the set of works published by a meeting |
| `.qproject` | Planned | a project record: a bounded piece of work with its dates |
| `.qregistration` | Planned | a trial-registration record made before an intervention began |
| `.qreject` | Planned | a rejection record naming a submission not taken |
| `.qreplicationplan` | Planned | a replication-plan record for re-running a stated result |
| `.qresearchgroup` | Planned | a research-group record naming who works on a question |
| `.qresource` | Planned | a research-resource record: reagent, cell line or instrument used |
| `.qsampleplan` | Planned | a sampling-plan record: how observations were drawn |
| `.qseminar` | Planned | a seminar record: a talk given on a work, with its date |
| `.qsoftwarecite` | Planned | a software-record for code published as a citable work |
| `.qspecimen` | Planned | a specimen record for a physical sample held under a name |
| `.qsubmit` | Planned | a submission record: a work offered to a venue at a date |
| `.qsupp` | Planned | a supplementary-materials record bundled with a paper |
| `.qworkshop` | Planned | a workshop record for a smaller meeting under a conference |
| `.qzenodo` | Planned | the record of a deposit at the archive the estate lodges with |

### Health and neurology

54 labels. the clinical, neural and assistive services the estate names

| Extension | Status | Role |
| --- | --- | --- |
| `.qadmit` | Planned | an admission record for a person taken into care |
| `.qadverse` | Planned | an adverse-event record reported against a treatment |
| `.qallergy` | Planned | an allergy record for a reaction a person has |
| `.qambulance` | Planned | an ambulance record for transport to care |
| `.qassist` | Planned | an assistive-service record for technology a person uses |
| `.qblood` | Planned | a blood-product record for a unit held and issued |
| `.qbreakglass` | Planned | an emergency-access record taken when normal authorisation was bypassed |
| `.qclinic` | Planned | a clinic record: a place where care is given, held under a name |
| `.qcoding` | Planned | a clinical-coding record: the classification a finding was entered under |
| `.qconsenthealth` | Planned | a consent record for the use of a person's health data |
| `.qdeident` | Planned | a de-identification record naming the method applied before release |
| `.qdeviceimplant` | Planned | an implant record for a device placed in a person |
| `.qdiagnosis` | Planned | a diagnosis record named against a stated classification |
| `.qdischarge` | Planned | a discharge record for a person released from care |
| `.qdispense` | Planned | a dispensing record from a pharmacy |
| `.qdonor` | Planned | a donor record stating what a person agreed to give |
| `.qdose` | Planned | a dose record: quantity given at one time |
| `.qeeg` | Planned | an electroencephalogram record: the reading the estate's misclassification note addresses |
| `.qehr` | Planned | an electronic-health-record service addressed by name |
| `.qemergency` | Planned | an emergency record for care sought outside a schedule |
| `.qepisode` | Planned | an episode-of-care record bounded by two dates |
| `.qfhir` | Planned | a health-interchange record naming the format a service speaks |
| `.qfoodborne` | Planned | a foodborne-hazard record naming where a contaminant was found |
| `.qgenomic` | Planned | a genomic record for sequenced data, held as a template and its route |
| `.qhearingaid` | Planned | a hearing device record held under a name |
| `.qimaging` | Planned | an imaging record for a scan taken of a person |
| `.qimmunise` | Planned | an immunisation record for a dose of vaccine given |
| `.qlabresult` | Planned | a laboratory-result record returned against an order |
| `.qmedication` | Planned | a medication record for a substance administered |
| `.qmental` | Planned | a mental-health record held under the same access rule as any other |
| `.qmicrobiome` | Planned | a microbiome record for a sampled community of organisms |
| `.qmobilityaid` | Planned | a mobility device record held under a name |
| `.qneuralrec` | Planned | a neural record for a measurement of brain or nerve activity |
| `.qnursing` | Planned | a nursing record of observations taken on a schedule |
| `.qobservation` | Planned | a clinical-observation record: one measurement on one person |
| `.qorgan` | Planned | an organ-allocation record held under a name |
| `.qoutbreak` | Planned | an outbreak record naming where and when cases exceeded expectation |
| `.qpatient` | Planned | a patient record class, published as a record shape and not as data |
| `.qpharmacovigilance` | Planned | a drug-safety record collected after a product was issued |
| `.qprescribe` | Planned | a prescription record issued by a practitioner |
| `.qprocedure` | Planned | a procedure record for an intervention performed |
| `.qproductrecall` | Planned | a recall record for a product withdrawn from use |
| `.qpublichealth` | Planned | a public-health record for a measure taken across a population |
| `.qrecordaccess` | Planned | an access-record: who read a health record and when |
| `.qreferral` | Planned | a referral record from one practitioner to another |
| `.qrehab` | Planned | a rehabilitation record for planned recovery work |
| `.qsurveillance` | Planned | a disease-surveillance record of cases counted over a period |
| `.qtelehealth` | Planned | a remote-care record for a session held over a route |
| `.qtransplant` | Planned | a transplant record for an organ placed |
| `.qtriage` | Planned | a triage record naming the urgency assigned |
| `.qtrial` | Planned | a clinical-trial record with its registration and its dates |
| `.qvariant` | Planned | a variant record for a difference read in a sequence |
| `.qveterinary` | Planned | an animal-health record held under a name |
| `.qvisualaid` | Planned | a vision device record held under a name |

### Water and environment

50 labels. the water, climate and environmental services of the WaterChain programme

| Extension | Status | Role |
| --- | --- | --- |
| `.qaccount` | Planned | a utility-account record held under a name |
| `.qalertwater` | Planned | an alert record issued when a reading crossed its stated bar |
| `.qaquifer` | Planned | an aquifer record for the ground a supply is drawn from |
| `.qbasin` | Planned | a river-basin record for the land that drains to one outlet |
| `.qborehole` | Planned | a borehole record for a drilled survey point |
| `.qconcession` | Planned | a concession record granting an operator a service area |
| `.qconduit` | Planned | a pipeline record for a conduit carrying water or slurry |
| `.qdam` | Planned | a dam record for a structure that holds water |
| `.qdesalinate` | Planned | a desalination record for a plant that removes salt |
| `.qdrainage` | Planned | a drainage record for water removed from land |
| `.qdrought` | Planned | a drought record for a period below a stated supply |
| `.qenvironmentalflow` | Planned | an environmental-flow record: volume left in a channel |
| `.qfiltration` | Planned | a filtration record for a stage of treatment |
| `.qflood` | Planned | a flood record for water outside its channel |
| `.qflowwater` | Planned | a flow record read at a point of a network |
| `.qirrigation` | Planned | an irrigation record for water applied to land |
| `.qlake` | Planned | a lake record for a measured body of standing water |
| `.qleak` | Planned | a leak record naming where a network loses volume |
| `.qlevel` | Planned | a level record for the height of water at a point |
| `.qmonitoringwater` | Planned | a monitoring record taken continuously at a point |
| `.qnetwork` | Planned | a distribution-network record for pipes under one operator |
| `.qph` | Planned | a pH record for a water sample |
| `.qpressurewater` | Planned | a pressure record read at a point of a network |
| `.qpump` | Planned | a pump record for a station that moves water |
| `.qquality` | Planned | a water-quality record: the measurements taken at a point |
| `.qrainfall` | Planned | a rainfall record read at a gauge |
| `.qrainharvest` | Planned | a rain-harvest record for water captured from a surface |
| `.qrating` | Planned | a utility-rating record billed against a usage reading |
| `.qreclaim` | Planned | a reclamation record for water recovered from use |
| `.qreservoir` | Planned | a reservoir record for stored surface water |
| `.qrestoration` | Planned | a restoration record for a waterbody returned toward a state |
| `.qreturnflow` | Planned | a return-flow record for water sent back to a source |
| `.qriver` | Planned | a river record for a measured channel |
| `.qsalinity` | Planned | a salinity record for dissolved content in a sample |
| `.qsewer` | Planned | a sewer record for a channel carrying used water |
| `.qsourcewater` | Planned | a water-source record: where supply is drawn |
| `.qstoragewater` | Planned | a storage record for water held against demand |
| `.qstormwater` | Planned | a storm-water record for runoff managed separately |
| `.qsupplyzone` | Planned | a supply-zone record: an area metered as one unit |
| `.qtreatment` | Planned | a treatment record for a works and its process |
| `.qturbidity` | Planned | a turbidity record for suspended solids in a sample |
| `.qusage` | Planned | a usage record for volume taken by one holder |
| `.qwaterchain` | Planned | the WaterChain protocol record: settlement for water and utility value |
| `.qwaterfootprint` | Planned | a water-footprint record for volume used to make a product |
| `.qwatergauge` | Planned | a gauge record for the instrument that measured a level |
| `.qwaterlicence` | Planned | an abstraction record stating what may be taken and how much |
| `.qwaterright` | Planned | a water-right record held under a name |
| `.qweir` | Planned | a weir record for a low crossing that sets a level |
| `.qwell` | Planned | a well record for a borehole and its yield |
| `.qwetland` | Planned | a wetland record for an area held under a water rule |

### Energy and grid

50 labels. the generation, metering and distribution services on the grid layer

| Extension | Status | Role |
| --- | --- | --- |
| `.qbalancing` | Planned | a balancing record naming what a operator did to hold frequency |
| `.qbehindmeter` | Planned | a behind-the-meter record for generation on a consumer's site |
| `.qbioenergy` | Planned | a bioenergy record for generation from organic matter |
| `.qcapacityreserve` | Planned | a reserve record for capacity held against a shortfall |
| `.qcarbonintensity` | Planned | a carbon-intensity record for a grid at a date |
| `.qcertsolarenergy` | Planned | a renewable-attribute record certifying how generation was counted |
| `.qcharger` | Planned | a charger record for a socket offered under a name |
| `.qconnection` | Planned | a connection record for plant joined to a network |
| `.qcontract` | Planned | a supply-contract record between a consumer and an operator |
| `.qcurtail` | Planned | a curtailment record for generation not taken |
| `.qdemand` | Planned | a demand record for the power a consumer asks for |
| `.qdispatch` | Planned | a dispatch record naming what generation was instructed to produce |
| `.qdistribution` | Planned | a distribution record for a network serving consumers |
| `.qefficientmeasure` | Planned | an efficiency-measurement record for a building or process |
| `.qenergytariff` | Planned | an energy-tariff record for what a unit of supply is charged at |
| `.qevcharge` | Planned | a charging record for a vehicle drawing power |
| `.qfeeder` | Planned | a feeder record for a circuit leaving a substation |
| `.qflicker` | Planned | a flicker record for a quality-of-supply measurement |
| `.qfrequency` | Planned | a frequency record read from a network |
| `.qfusionpower` | Planned | a fusion-energy record for a device that fuses nuclei |
| `.qgenerator` | Planned | a generator record for plant that produces power |
| `.qgeothermal` | Planned | a geothermal record for heat drawn from the ground |
| `.qgrid` | Planned | a grid record for an electrical network under one operator |
| `.qharmonic` | Planned | a harmonic record for a distortion measured on a supply |
| `.qheatrecovery` | Planned | a heat-recovery record for energy taken from a process |
| `.qhydro` | Planned | a hydro record for generation from moving water |
| `.qhydrogengrid` | Planned | a hydrogen record for gas produced, stored or delivered |
| `.qinterconnect` | Planned | an interconnection record between two networks |
| `.qislanding` | Planned | an islanding record for a source that kept feeding a separated network |
| `.qline` | Planned | a line record for one conductor route |
| `.qloadprofile` | Planned | a load-profile record of demand over a period |
| `.qmeterdata` | Planned | a metered-data record released to a stated holder |
| `.qmetergrid` | Planned | a meter record for a point where energy is measured |
| `.qmicrogrid` | Planned | a microgrid record for a network that can separate from a larger one |
| `.qnetworkcode` | Planned | a network-code record stating the rules an operator follows |
| `.qnuclear` | Planned | a nuclear record for a reactor or its fuel cycle |
| `.qoutage` | Planned | an outage record naming a loss of supply and its window |
| `.qplant` | Planned | a power-plant record held under a name |
| `.qreinforce` | Planned | a reinforcement record for work that raised a network's capacity |
| `.qsettlementperiod` | Planned | a settlement-period record for one accounting window |
| `.qsmartmeter` | Planned | a smart-meter record reporting readings on a schedule |
| `.qsolar` | Planned | a solar record for an installation and its output |
| `.qstoragebattery` | Planned | a battery-storage record for energy held chemically |
| `.qsubstation` | Planned | a substation record where voltage is changed |
| `.qsupply` | Planned | a supply record for the power offered into a network |
| `.qsupplyrestore` | Planned | a restoration record naming when a supply returned |
| `.qtraderoute` | Planned | a trading record for energy bought or sold at a date |
| `.qtransmission` | Planned | a transmission record for a high-voltage line |
| `.qvoltage` | Planned | a voltage record read at a point |
| `.qwind` | Planned | a wind record for an installation and its output |

### Agriculture and food

50 labels. the soil, crop and yield services the substrate records

| Extension | Status | Role |
| --- | --- | --- |
| `.qagronote` | Planned | an agronomy note record: advice given to a holder |
| `.qanimalfeed` | Planned | an animal-feed record for what was given |
| `.qanimalid` | Planned | an animal-identification record for one creature |
| `.qaquaculture` | Planned | an aquaculture record for farmed water stock |
| `.qbatchfood` | Planned | a batch record for product made together and recalled together |
| `.qbiocontrol` | Planned | a biological-control record for a pest managed by an organism |
| `.qbycatch` | Planned | a bycatch record for what was taken besides the target |
| `.qcatch` | Planned | a catch record for what was taken from a fishery |
| `.qcertorganic` | Planned | an organic-certification record held under a name |
| `.qcoldchain` | Planned | a cold-chain record of temperatures held along a route |
| `.qcompost` | Planned | a compost record for organic material returned to soil |
| `.qcooperative` | Planned | a cooperative record for producers trading together |
| `.qcovercrop` | Planned | a cover-crop record for what was grown to hold soil |
| `.qcrop` | Planned | a crop record for what was planted and harvested |
| `.qfairtrade` | Planned | a fair-trade certification record for a producer group |
| `.qfarm` | Planned | a farm record: a holding and its land |
| `.qfishery` | Planned | a fishery record for a stock and its quota |
| `.qfoodwaste` | Planned | a waste record for product not sold or eaten |
| `.qgeographical` | Planned | a geographical-indication record naming where a product must come from |
| `.qgrading` | Planned | a grading record for quality assessed against a standard |
| `.qgrafting` | Planned | a grafting record for plant material joined to a rootstock |
| `.qgreenhouse` | Planned | a greenhouse record for protected cultivation |
| `.qharvest` | Planned | a harvest record: what was gathered, where and when |
| `.qherd` | Planned | a herd record for a group of animals managed together |
| `.qinspection` | Planned | an inspection record for a site checked on a date |
| `.qirrigationschedule` | Planned | an irrigation-schedule record for water applied on dates |
| `.qlabel` | Planned | a labelling record for what a product states on its package |
| `.qlivestock` | Planned | a livestock record for animals held on a holding |
| `.qlot` | Planned | a lot record for a quantity identified at packing |
| `.qmarketplace` | Planned | a market record where producers offer product |
| `.qnutrientrunoff` | Planned | a runoff record for nutrient leaving land |
| `.qnutrition` | Planned | a nutrition record for what a product contains |
| `.qpackaging` | Planned | a packaging record for how a product was presented |
| `.qparcel` | Planned | a field record for one parcel worked as a unit |
| `.qpest` | Planned | a pest record for pressure observed on a crop |
| `.qpesticideuse` | Planned | a pesticide-application record naming what was applied and when |
| `.qplaceorigin` | Planned | a place-of-origin record for a product |
| `.qprocessing` | Planned | a processing record for what was done to raw material |
| `.qrecallfood` | Planned | a food-recall record naming what was withdrawn and why |
| `.qregenerative` | Planned | a regenerative-practice record for land worked to rebuild soil |
| `.qrotation` | Planned | a rotation record for the order crops were grown in |
| `.qseedlot` | Planned | a seed-lot record for a batch sown |
| `.qshelflife` | Planned | a shelf-life record stating how long a product holds |
| `.qsoil` | Planned | a soil record for measurements taken at a site |
| `.qstoragefood` | Planned | a storage record for product held before sale |
| `.qtraceability` | Planned | a traceability record from a holding to a product |
| `.qvarietal` | Planned | a variety record for a cultivar grown |
| `.qveterinaryuse` | Planned | a veterinary-medicine record for what was administered |
| `.qweatherstation` | Planned | a weather-station record read by a holding |
| `.qyield` | Planned | a yield record for output per area |

### Governance and public record

64 labels. the titles, registers and civic records held under a name

| Extension | Status | Role | Dated read |
| --- | --- | --- | --- |
| `.qappeal` | Planned | an appeal record against a decision |  |
| `.qassembly` | Planned | an assembly record for a deliberative body |  |
| `.qauditpublic` | Planned | a public-audit record of a body's accounts |  |
| `.qaward` | Planned | an award record naming who was given a contract |  |
| `.qballot` | Planned | a ballot record: one cast vote, held so it can be counted and not traced |  |
| `.qbeneficial` | Planned | a beneficial-ownership record for who ultimately holds a body |  |
| `.qbid` | Planned | a bid record offered against a tender |  |
| `.qbudgetpublic` | Planned | a budget record for what a body plans to spend |  |
| `.qbylaw` | Planned | a bylaw record for rules made locally |  |
| `.qcand` | Planned | a candidacy record for a person standing |  |
| `.qcanvass` | Planned | a canvass record of results confirmed at a place |  |
| `.qcharter` | Planned | a charter record constituting a body |  |
| `.qcivic` | Planned | a civic-record: a service a public body offers under a name |  |
| `.qcompany` | Planned | a company record for a registered body |  |
| `.qconflict` | Planned | a conflict-of-interest record declared by a holder |  |
| `.qconstitution` | Planned | a constitution record for an organisation or polity |  |
| `.qcopyright` | Planned | a copyright record naming who holds a work |  |
| `.qcount` | Planned | a count record: the tally produced from ballots |  |
| `.qcourtrecord` | Planned | a court record for a proceeding |  |
| `.qdeed` | Planned | a deed record conveying an interest |  |
| `.qdelegacy` | Planned | a delegation record naming what authority was passed on |  |
| `.qdesignright` | Planned | a design record for a registered appearance |  |
| `.qdirective` | Planned | a directive record issued to an operator |  |
| `.qdirector` | Planned | a directorship record naming who controls a company |  |
| `.qdisclosure` | Planned | a disclosure record of what a body released |  |
| `.qelection` | Planned | an election record with its dates and its result |  |
| `.qfreedom` | Planned | an information-request record made to a public body |  |
| `.qgazette` | Planned | a gazette record: the official notice publication |  |
| `.qgov` | Planned | held for a state institution class, as the pricing record publishes | holder class |
| `.qhansard` | Planned | a debate-record: what was said, dated |  |
| `.qhearing` | Planned | a hearing record for a matter heard |  |
| `.qidentitypublic` | Planned | held for the state institution that issues it, not offered to an applicant | holder class |
| `.qinaugural` | Planned | an inauguration record dating when a holder took office |  |
| `.qjudgment` | Planned | a judgment record naming what was decided |  |
| `.qlicencepublic` | Planned | a public-licence record issued by an authority |  |
| `.qlobby` | Planned | a lobbying record naming who approached whom |  |
| `.qmotion` | Planned | a motion record brought before a body |  |
| `.qnotice` | Planned | a public-notice record |  |
| `.qombuds` | Planned | an ombudsman record for a complaint upheld |  |
| `.qparcelregister` | Planned | a parcel record identifying a plot of land |  |
| `.qparliament` | Planned | held for a legislative body | holder class |
| `.qpatent` | Planned | a patent record for a granted invention |  |
| `.qpermit` | Planned | a permit record granting an activity |  |
| `.qpetition` | Planned | a petition record signed by holders |  |
| `.qpolice` | Planned | held for a policing body | holder class |
| `.qprocurement` | Planned | a procurement record for what a body bought |  |
| `.qpublicmandate` | Planned | a mandate record naming what a body was authorised to do |  |
| `.qquorum` | Planned | a quorum record stating the minimum a decision needs |  |
| `.qrecallpublic` | Planned | a recall record for removing a holder before their term ends |  |
| `.qrecount` | Planned | a recount record run after a challenge |  |
| `.qredistrict` | Planned | a boundary-record for how an area was divided |  |
| `.qreferendum` | Planned | a referendum record for a direct question put to holders |  |
| `.qregister` | Planned | a public-register record: a list a body is obliged to keep |  |
| `.qregistrationvote` | Planned | a voter-registration record held under a name |  |
| `.qregulation` | Planned | a regulation record made under a statute |  |
| `.qstateofemergency` | Planned | an emergency-power record with its stated end date |  |
| `.qstatistic` | Planned | an official-statistic record published on a schedule |  |
| `.qstatute` | Planned | a statute record: a law as published |  |
| `.qtaxrecord` | Planned | a tax record for what was assessed and paid |  |
| `.qtender` | Planned | a tender record inviting bids |  |
| `.qtitle` | Planned | a title record for land, a vessel or an aircraft |  |
| `.qtrademark` | Planned | a trademark record for a registered mark |  |
| `.qtreaty` | Planned | a treaty record between parties |  |
| `.qvote` | Planned | a vote record naming how a member counted |  |

### Education and training

50 labels. the courses, credentials and teaching services offered under a name

| Extension | Status | Role |
| --- | --- | --- |
| `.qaccreditation` | Planned | an accreditation record for a programme recognised by a body |
| `.qadaptive` | Planned | an adaptive-teaching record naming how material changed for a learner |
| `.qalumniverify` | Planned | an alumni-verification record for a stated period of study |
| `.qappealgrade` | Planned | a grade-appeal record against an assessment |
| `.qapprentice` | Planned | an apprenticeship record combining work and study |
| `.qassess` | Planned | an assessment record for work marked |
| `.qassessmentbank` | Planned | an assessment-bank record of questions held for use |
| `.qattendclass` | Planned | an attendance record for a learner at a session |
| `.qawardgrade` | Planned | a grade record: what a learner was awarded |
| `.qcampus` | Planned | a campus record for a site an institution occupies |
| `.qclassroom` | Planned | a classroom record for a room and its schedule |
| `.qcollege` | Planned | a college record for a body of further or higher education |
| `.qcourse` | Planned | a course record: a set of teaching with its outcomes |
| `.qcoursebadge` | Planned | a digital-badge record for a demonstrated capability |
| `.qcredentialverif` | Planned | a credential-verification record: the read that a stated award is real |
| `.qcurriculum` | Planned | a curriculum record naming what is taught and in what order |
| `.qdegree` | Planned | a degree record conferred by an institution |
| `.qdepartment` | Planned | a department record within an institution |
| `.qdiploma` | Planned | a diploma record for a completed programme |
| `.qenrol` | Planned | an enrolment record binding a learner to a course |
| `.qexam` | Planned | an examination record sat on a date |
| `.qfeeeducation` | Planned | an education-fee record stating what a programme charges as a schedule |
| `.qgraduation` | Planned | a graduation record dating a conferral |
| `.qinspectionreport` | Planned | an inspection report record for an institution |
| `.qlanguagecourse` | Planned | a language-course record for teaching a tongue |
| `.qlesson` | Planned | a lesson record for one session of teaching |
| `.qlibraryinstitution` | Planned | a library record for a collection open to readers |
| `.qlms` | Planned | a learning-management record for a platform serving courses |
| `.qloan` | Planned | a student-loan record for advanced study |
| `.qmarkingscheme` | Planned | a marking-scheme record published with an assessment |
| `.qmentor` | Planned | a mentor record pairing a learner with a guide |
| `.qmicrocredential` | Planned | a micro-credential record for a small assessed unit |
| `.qmoderation` | Planned | a moderation record for grades adjusted across markers |
| `.qmodule` | Planned | a module record: one assessed unit of a course |
| `.qopeneducational` | Planned | an open-educational-resource record published for reuse |
| `.qpracticum` | Planned | a practicum record for supervised practical work |
| `.qprerequisite` | Planned | a prerequisite record naming what must be held first |
| `.qreadinglist` | Planned | a reading-list record published for a course |
| `.qsafeguarding` | Planned | a safeguarding record for the duty owed to a learner |
| `.qscholarship` | Planned | a scholarship record for funding awarded to a learner |
| `.qschool` | Planned | a school record for an institution and its pupils |
| `.qsupervisorrecord` | Planned | a supervision record naming who guided a thesis |
| `.qsyllabus` | Planned | a syllabus record published to learners |
| `.qteacher` | Planned | a teaching-record for an accredited practitioner |
| `.qtextbook` | Planned | a textbook record for a work adopted for teaching |
| `.qthesis` | Planned | a thesis record for a submitted research work |
| `.qtimetable` | Planned | a timetable record for when classes run |
| `.qtrainingcourse` | Planned | a training record for skills taught outside a degree |
| `.qtranscript` | Planned | a transcript record of a learner's grades |
| `.quniversity` | Planned | a university record for a degree-awarding body |

### Media and publishing

63 labels. the books, streams and broadcasts a name carries

| Extension | Status | Role |
| --- | --- | --- |
| `.qalbum` | Planned | an album record for a set of tracks |
| `.qalbumart` | Planned | an artwork record for a cover or plate |
| `.qanimation` | Planned | an animation record |
| `.qartist` | Planned | an artist record for a performer |
| `.qaudiobook` | Planned | an audiobook record for a work read aloud |
| `.qauthor` | Planned | an authorship record naming who wrote a work |
| `.qbook` | Planned | a book record: a long work published under a name |
| `.qbroadcast` | Planned | a broadcast record for a scheduled transmission |
| `.qbroadcastlog` | Planned | a transmission log of what ran and when |
| `.qbyline` | Planned | a byline record naming the credited author of a piece |
| `.qcaption` | Planned | a caption record for timed text with speaker identification |
| `.qchapter` | Planned | a chapter record inside a book |
| `.qcollective` | Planned | a collecting-society record that gathers royalties for holders |
| `.qcomic` | Planned | a sequential-art record for a comic or graphic work |
| `.qcorrection` | Planned | a correction record published against a story |
| `.qcorrespondent` | Planned | a correspondent record for a reporter posted at a place |
| `.qdocumentary` | Planned | a documentary record |
| `.qedition` | Planned | an edition record for a version of a work |
| `.qeditorial` | Planned | an editorial record stating a publication's own position |
| `.qembargonews` | Planned | an embargo record stating when copy may run |
| `.qfilm` | Planned | a film record for a motion picture |
| `.qillustrator` | Planned | an illustration record naming who drew a work |
| `.qimprint` | Planned | an imprint record for a publisher's named line |
| `.qisbn` | Planned | a book-identifier record held beside a title |
| `.qissn` | Planned | a serial-identifier record held beside a publication |
| `.qletter` | Planned | a letter record published in reply |
| `.qlicensing` | Planned | a licensing record for a right granted over a work |
| `.qlivingbook` | Planned | the living-book record the estate's resonance work publishes |
| `.qlyrics` | Planned | a lyrics record for words set to music |
| `.qmagazine` | Planned | a magazine record for a periodical |
| `.qmediaarchive` | Planned | a media-archive record for holdings past their original service |
| `.qmusic` | Planned | a music record for a composition |
| `.qnewspaper` | Planned | a newspaper record for a daily or weekly |
| `.qnewsroom` | Planned | a newsroom record for an editorial operation |
| `.qpage` | Planned | a page record for one leaf of a work |
| `.qphotoessay` | Planned | a photo-essay record: images argued in order |
| `.qpodcast` | Planned | a podcast record for an episodic audio series |
| `.qpress` | Planned | a press record for a body that publishes news |
| `.qprintrecord` | Planned | a print record for an impression of an edition |
| `.qpublisher` | Planned | a publisher record for the body that issued a work |
| `.qradiostation` | Planned | a radio-service record under a name |
| `.qrecordlabel` | Planned | a record-label record for the body that issued a recording |
| `.qreleasewindow` | Planned | a release-window record for when a work may be shown |
| `.qretraction` | Planned | a retraction record published against a story |
| `.qreviewmedia` | Planned | a review record for a work assessed publicly |
| `.qrights` | Planned | a rights record naming who may licence a work |
| `.qroyaltymedia` | Planned | a royalty record for a share owed to a creator, stated as a share |
| `.qscoremusic` | Planned | a musical-score record for written parts |
| `.qseason` | Planned | a season record grouping episodes |
| `.qserialwork` | Planned | a serial record for a work issued in parts |
| `.qseriesepisode` | Planned | an episode record inside a series |
| `.qshortfilm` | Planned | a short-film record |
| `.qsignlanguage` | Planned | a sign-language record for an interpreted version |
| `.qstreammedia` | Planned | a streaming-media record for continuous delivery |
| `.qsubtitles` | Planned | a subtitle record for timed text |
| `.qsyn` | Planned | a synchronisation-licence record for music set to image |
| `.qsyndicate` | Planned | a syndication record for work licensed to many publishers |
| `.qterritory` | Planned | a territory record bounding where a right applies |
| `.qtrack` | Planned | a track record for one recording |
| `.qtrailor` | Planned | a trailer record promoting a work |
| `.qtranslator` | Planned | a translation record naming who rendered a work |
| `.qtvchannel` | Planned | a television-channel record |
| `.qwireservice` | Planned | a wire record for a service supplying copy to publishers |

### Commerce and trade

64 labels. the shops, contracts and supply services settled under a name

| Extension | Status | Role |
| --- | --- | --- |
| `.qacquirer` | Planned | an acquiring record for the party that takes payment for a merchant |
| `.qaffiliate` | Planned | an affiliate record for a party paid for introducing a buyer |
| `.qbarcode` | Planned | a barcode record for the machine-readable product identifier |
| `.qbarter` | Planned | a barter record for value exchanged without money |
| `.qbuyerorder` | Planned | an order record placed by a buyer |
| `.qcart` | Planned | a cart record holding what a buyer intends to take |
| `.qcatalog` | Planned | a catalogue record of what a seller offers |
| `.qchargeback` | Planned | a chargeback record reversing a settled payment |
| `.qcheckout` | Planned | a checkout record for the step that commits an order |
| `.qcommercialinvoice` | Planned | a commercial-invoice record that travels with goods |
| `.qcommission` | Planned | a commission record for a share taken on a sale, stated as a share |
| `.qconsignment` | Planned | a consignment record for goods offered on another's account |
| `.qconsumcoop` | Planned | a consumer-cooperative record for a jointly owned trading body |
| `.qcontractrecord` | Planned | a contract record between two holders, held as one signed document |
| `.qcontractsignature` | Planned | a signature record for a contract executed under a name |
| `.qcurrency` | Planned | a currency record naming the unit a price is stated in |
| `.qcustoms` | Planned | a customs record filed for goods crossing a border |
| `.qdeadstock` | Planned | a dead-stock record for goods that have not sold |
| `.qdelivery` | Planned | a delivery record for goods received |
| `.qdiscount` | Planned | a discount record for a reduction applied at checkout |
| `.qdropship` | Planned | a drop-shipping record where the seller never holds the goods |
| `.qfranchise` | Planned | a franchise record licensing a trading model |
| `.qfraud` | Planned | a fraud record naming a transaction a party disputes |
| `.qfreight` | Planned | a freight record for goods carried for hire |
| `.qfulfil` | Planned | a fulfilment record for what was dispatched against an order |
| `.qgift` | Planned | a gift record for value transferred without a purchase |
| `.qgoodsauction` | Planned | an auction record for an item offered to bidders |
| `.qgtin` | Planned | a trade-item-number record held beside a product |
| `.qguarantee` | Planned | a guarantee record for a promise made by a third party |
| `.qharbour` | Planned | a port record for where cargo lands |
| `.qincoterm` | Planned | a delivery-terms record naming where responsibility passes |
| `.qlayaway` | Planned | a layaway record for goods held while a buyer pays in instalments |
| `.qmarkdown` | Planned | a markdown record for a price reduction taken to clear stock |
| `.qmerchant` | Planned | a merchant record for a seller accepted into settlement |
| `.qorigincommerce` | Planned | a certificate-of-origin record for where goods were made |
| `.qplanogram` | Planned | a planogram record for how a shelf is laid out |
| `.qpos` | Planned | a point-of-sale record for a terminal that takes payment |
| `.qprice` | Planned | a price record for an offered item, published as the seller's own figure |
| `.qprivacy` | Planned | a privacy record stating what a seller does with a buyer's data |
| `.qproduct` | Planned | a product record for one item offered |
| `.qproforma` | Planned | a pro-forma record issued before goods move |
| `.qpurchaseorder` | Planned | a purchase-order record committing a buyer to a supply |
| `.qrecurring` | Planned | a recurring-charge record for payment on a schedule |
| `.qrefundpolicy` | Planned | a refund-policy record stating the return rule |
| `.qreorder` | Planned | a reorder record naming when supply is replenished |
| `.qretail` | Planned | a retail record for trade to a consumer |
| `.qreturn` | Planned | a return record for goods sent back |
| `.qroyaltysale` | Planned | a royalty record owed on a sale, stated as a share of the price |
| `.qsaleright` | Planned | a distribution record for a right to sell in an area |
| `.qshelf` | Planned | a shelf record for where an item is placed for sale |
| `.qshipment` | Planned | a shipment record for goods moving |
| `.qshop` | Planned | a shop record for a seller offering goods |
| `.qsku` | Planned | a stock-keeping-unit record identifying one variant |
| `.qstock` | Planned | a stock record of quantity held for sale |
| `.qstorecommerce` | Planned | a store record for a trading presence under a name |
| `.qsubscription` | Planned | a subscription record for repeated payment over a term |
| `.qtariffcommerce` | Planned | a tariff record for duty charged on an imported good |
| `.qterminalid` | Planned | a terminal-identifier record for one point of sale |
| `.qterms` | Planned | a terms-record stating the conditions a sale is made on |
| `.qtrialoffer` | Planned | a trial record for access before payment begins |
| `.qvendor` | Planned | a vendor record for a supplier to a marketplace |
| `.qvoucher` | Planned | a voucher record for value redeemable against a purchase |
| `.qwarranty` | Planned | a warranty record stating what a seller undertakes |
| `.qwholesale` | Planned | a wholesale record for trade between businesses |

### Logistics and movement

57 labels. the freight, fleet and routing services the mesh coordinates

| Extension | Status | Role |
| --- | --- | --- |
| `.qaircargo` | Planned | an air-cargo record for goods flown |
| `.qbackhaulrecord` | Planned | a backhaul record for a load taken on the return leg |
| `.qberth` | Planned | a berth record where a vessel lies |
| `.qbilllading` | Planned | a bill-of-lading record for goods shipped |
| `.qcargo` | Planned | a cargo record for goods being carried |
| `.qcoldchainlog` | Planned | a cold-chain log of temperatures held along a route |
| `.qcollectionpoint` | Planned | a collection-point record for handover at a shop |
| `.qcontainerlogistics` | Planned | a container record for a standard box in transit |
| `.qcourier` | Planned | a courier record for a party that carries small consignments |
| `.qcrate` | Planned | a crate record for a rigid package |
| `.qcrossdock` | Planned | a cross-dock record where goods transfer without storage |
| `.qcustomsclear` | Planned | a clearance record for goods released by an authority |
| `.qdemurrage` | Planned | a demurrage record for charge accruing past free time, stated as a schedule |
| `.qdepot` | Planned | a depot record for a place goods are held |
| `.qdispatchrecord` | Planned | a dispatch record naming when a vehicle left |
| `.qdrivinghours` | Planned | a driving-hours record for how long a driver was at the wheel |
| `.qdrone` | Planned | a drone record for an unmanned aircraft carrying goods |
| `.qdwell` | Planned | a dwell record for how long a unit sat at a point |
| `.qempty` | Planned | an empty-run record for a vehicle carrying nothing |
| `.qeta` | Planned | an arrival-estimate record published for a consignment |
| `.qfailed` | Planned | a failed-delivery record naming what was attempted |
| `.qfleet` | Planned | a fleet record for vehicles operated together |
| `.qfreightmode` | Planned | a mode record naming how goods move: road, rail, sea or air |
| `.qfuel` | Planned | a fuel record for consumption read from a vehicle |
| `.qgate` | Planned | a gate record where a container enters or leaves a terminal |
| `.qgeofence` | Planned | a geofence record bounding where a vehicle is expected |
| `.qlabelshipping` | Planned | a shipping-label record identifying a consignment |
| `.qlastmile` | Planned | a last-mile record for the final leg to a recipient |
| `.qloadconsolidate` | Planned | a consolidation record for several loads joined |
| `.qlocker` | Planned | a locker record where a parcel is held for collection |
| `.qlogisticsroute` | Planned | a route record for a planned path of delivery |
| `.qmaintenance` | Planned | a maintenance record for work done on a vehicle |
| `.qmanifestlogistics` | Planned | a manifest record of what a vehicle carries |
| `.qpallet` | Planned | a pallet record for a unitised load |
| `.qparcelrecord` | Planned | a parcel record for one package moving |
| `.qpermitload` | Planned | a load-permit record for an oversize movement |
| `.qportrecord` | Planned | a port record for a terminal where cargo transfers |
| `.qproofdelivery` | Planned | a proof-of-delivery record signed at handover |
| `.qrail` | Planned | a rail record for a wagon or train movement |
| `.qrecycl` | Planned | a recycling record for material recovered |
| `.qreturnlogistics` | Planned | a returns-logistics record for goods going back |
| `.qreverselogistics` | Planned | a reverse-logistics record for recovery of used goods |
| `.qroutepoint` | Planned | a checkpoint record at a point on a route |
| `.qrouting` | Planned | a routing record naming how a load was assigned to a vehicle |
| `.qshippingline` | Planned | a shipping-line record for a vessel operator |
| `.qslot` | Planned | a slot record for a booked arrival window |
| `.qsplit` | Planned | a split record for one load divided across vehicles |
| `.qtelematics` | Planned | a telematics record of readings taken from a vehicle |
| `.qtracking` | Planned | a tracking record for where a consignment was read |
| `.qtruck` | Planned | a truck record for a goods vehicle |
| `.qvehicle` | Planned | a vehicle record held under a name |
| `.qvehicledriver` | Planned | a driver record for who was at the wheel |
| `.qvehicleinspection` | Planned | an inspection record for a roadworthiness check |
| `.qvessel` | Planned | a vessel record for one ship |
| `.qwarehouse` | Planned | a warehouse record for stored space |
| `.qwaybill` | Planned | a waybill record for the contract of carriage |
| `.qyard` | Planned | a yard record where trailers are staged |

### Telecom and space

55 labels. the radio, orbital and terrestrial links the name resolves through

| Extension | Status | Role |
| --- | --- | --- |
| `.qavailability` | Planned | an availability record for the share of a window a service answered |
| `.qbandwidthrec` | Planned | a bandwidth record read from a link at a date |
| `.qbluetooth` | Planned | a personal-area record for a short link between devices |
| `.qbroadband` | Planned | a broadband record for an always-on link |
| `.qca` | Planned | a certification-authority record that issues keys for a service |
| `.qcallconference` | Planned | a conference record for several parties on one call |
| `.qcellsite` | Planned | a cell-site record for one coverage point |
| `.qcopper` | Planned | a copper record for a metal-pair link |
| `.qdownlink` | Planned | a downlink record from orbit to ground |
| `.qe164` | Planned | a numbering-record for an international number form |
| `.qemergencycall` | Planned | an emergency-call record with its location read |
| `.qescalation` | Planned | an escalation record for a fault raised to a higher tier |
| `.qfibre` | Planned | a fibre record for a glass link |
| `.qfrequencyband` | Planned | a band record for spectrum assigned to a service |
| `.qgeo` | Planned | a geostationary record for a satellite held over one point |
| `.qgnss` | Planned | a satellite-positioning record read by a device |
| `.qgroundstation` | Planned | a ground-station record for an earth terminal |
| `.qimsi` | Planned | a subscriber-identifier record read from a network |
| `.qincidentrecord` | Planned | a telecom-incident record for an outage and its window |
| `.qjitter` | Planned | a jitter record for the variation in a link's delay |
| `.qlatencyrec` | Planned | a latency record read from a link at a date |
| `.qleo` | Planned | a low-orbit record for a constellation at that altitude |
| `.qlinepair` | Planned | a line record for a pair carrying a service |
| `.qlocation` | Planned | a location record naming where a device was read |
| `.qlora` | Planned | a low-power wide-area record for a long-range sensor link |
| `.qlorawan` | Planned | a low-power network record for the protocol a sensor speaks |
| `.qloss` | Planned | a loss record for what a link did not deliver |
| `.qmaintenancewindow` | Planned | a maintenance-window record for planned work |
| `.qmsisdn` | Planned | a telephone-number record held under a name |
| `.qmultimode` | Planned | a multimode record for a device that joins several networks |
| `.qnetservice` | Planned | a network-service record for an operator |
| `.qnfc` | Planned | a near-field record for a tap between devices |
| `.qntp` | Planned | a time-protocol record a device reads to set its clock |
| `.qnumberregistry` | Planned | a numbering-registry record for who holds a range |
| `.qpbx` | Planned | a switchboard record for an internal telephone system |
| `.qpeeringrecord` | Planned | a peering record for traffic exchanged directly |
| `.qresolverpublic` | Planned | a public-resolution record for a name offered to classical clients |
| `.qroamingrecord` | Planned | a roaming record read when a holder is away from their network |
| `.qsatcom` | Planned | a satellite-communications record for a link through orbit |
| `.qsignalcoverage` | Planned | a coverage record naming where a service reaches |
| `.qsimcard` | Planned | a sim record for the credential a device uses on a network |
| `.qsip` | Planned | a signalling record for a voice session setup |
| `.qsla` | Planned | a service-level record stating what an operator undertakes |
| `.qsmallcell` | Planned | a small-cell record for dense local coverage |
| `.qspectrumlicense` | Planned | a spectrum-licence record held by an operator |
| `.qsubscriber` | Planned | a subscriber record for a holder of a line |
| `.qtelecominterconnect` | Planned | an interconnect record between two operators |
| `.qtelephonexchange` | Planned | an exchange record for a switching office |
| `.qticket` | Planned | a fault-ticket record opened against a service |
| `.qtime` | Planned | a time record from a source a network synchronises to |
| `.qtower` | Planned | a tower record for a transmitting mast |
| `.qtransitrecord` | Planned | a transit record for traffic carried across a third network |
| `.quplink` | Planned | an uplink record from ground to orbit |
| `.qvoicemail` | Planned | a voicemail record for a message left |
| `.qzigbee` | Planned | a short-range mesh record for device networking |

### Developer tooling

55 labels. the libraries, command tools and interfaces that operate a record

| Extension | Status | Role |
| --- | --- | --- |
| `.qcli` | Soon | a command-line tool record for operating a name |
| `.qconfig` | Soon | a configuration record naming the settings a service runs with |
| `.qtool` | Soon | a general tool record published under a name |
| `.qalert` | Planned | an alert record raised when a reading crossed its bar |
| `.qapidoc` | Planned | an api-documentation record for a service's interface |
| `.qbackupctl` | Planned | a backup-control record that schedules a copy and verifies it |
| `.qbuildmanifest` | Planned | a build-manifest record of what a package contains |
| `.qchaostest` | Planned | a chaos-test record that removes a component during a run |
| `.qclientgen` | Planned | a client-generator record for a service's calls |
| `.qcliplugin` | Planned | a plugin record extending a command tool |
| `.qcodegen` | Planned | a code-generator record that writes source from a schema |
| `.qcompiler` | Planned | a compiler record that turns source into a runnable form |
| `.qcontracttest` | Planned | a contract-test record that checks two services agree on an interface |
| `.qdebugger` | Planned | a debugger record that steps through a run |
| `.qdepend` | Planned | a dependency record naming what a package requires |
| `.qdocgen` | Planned | a documentation-generator record that builds a manual from source |
| `.qexample` | Planned | an example record showing a call and its result |
| `.qfixturegen` | Planned | a fixture-generator record that produces test inputs |
| `.qformatter` | Planned | a formatter record that restates source in a published style |
| `.qincidenttool` | Planned | an incident-tool record that tracks a report to its closure |
| `.qinterpreter` | Planned | an interpreter record that runs source directly |
| `.qkeytool` | Planned | a key-tool record for creating and reading a key set |
| `.qlabtool` | Planned | a lab record: an experimental environment published with its inputs |
| `.qlinter` | Planned | a linter record that refuses a source form |
| `.qloadtest` | Planned | a load-test record that drives a service at a stated rate |
| `.qlockfile` | Planned | a lock-file record naming exact dependency versions |
| `.qlogging` | Planned | a logging record naming where a service writes its events |
| `.qmigrate` | Planned | a migration record that changes stored rows to a new schema |
| `.qmock` | Planned | a mock record that stands in for a service during a test |
| `.qmockserver` | Planned | a mock-server record that answers as a service in a test |
| `.qmonitor` | Planned | a monitoring record that watches a service and reports |
| `.qnotebooktool` | Planned | a notebook record that interleaves text and executed code |
| `.qorm` | Planned | an object-mapping record between rows and objects |
| `.qpackage` | Planned | a package record for distributable software |
| `.qpackageregistry` | Planned | a package-registry record listing versions and their digests |
| `.qplayground` | Planned | a playground record: an interactive environment run in a browser |
| `.qprofiler` | Planned | a profiler record that measures where a run spent time |
| `.qreprobuild` | Planned | a reproducible-build record that a rebuild gives the same digest |
| `.qrestorectl` | Planned | a restore-control record that reads a copy back |
| `.qrunbook` | Planned | a runbook record: the procedure followed when a service fails |
| `.qsbom` | Planned | a software-bill-of-materials record listing every component in a build |
| `.qscaffold` | Planned | a scaffold record for a project layout |
| `.qsdkgen` | Planned | a generator record that writes a client library from an interface description |
| `.qsecretstore` | Planned | a secret-store record for material that is not published |
| `.qseeddb` | Planned | a seed-database record that loads a starting set of rows |
| `.qseedtool` | Planned | a seed-tool record that reproduces a run's randomness |
| `.qsigningtool` | Planned | a signing-tool record that stamps a build |
| `.qsmoke` | Planned | a smoke-test record that checks a build starts and answers |
| `.qsoak` | Planned | a soak-test record that runs a service for a long window |
| `.qtemplate` | Planned | a template record for a new record's starting shape |
| `.qtestrunner` | Planned | a test-runner record that executes a suite |
| `.qtracer` | Planned | a tracer record that records the path of a request |
| `.qtutorial` | Planned | a tutorial record that walks a reader through a first use |
| `.qvaulttool` | Planned | a vault-tool record that reads a sealed value |
| `.qvuln` | Planned | a vulnerability record for a dependency version |

### Estate services

96 labels. the surfaces this estate operates for itself

| Extension | Status | Role | Dated read |
| --- | --- | --- | --- |
| `.qagain` | Licensable | an again label held open for a licensed registrar |  |
| `.qart` | Licensable | an art label held open for a licensed registrar |  |
| `.qchat` | Licensable | a chat label held open for a licensed registrar |  |
| `.qcity` | Licensable | a city label held open for a licensed registrar |  |
| `.qclosed` | Licensable | a closed label held open for a licensed registrar |  |
| `.qclub` | Licensable | a club label held open for a licensed registrar |  |
| `.qcraft` | Licensable | a craft label held open for a licensed registrar |  |
| `.qdate` | Licensable | a date label held open for a licensed registrar |  |
| `.qdesign` | Licensable | a design label held open for a licensed registrar |  |
| `.qfirst` | Licensable | a first label held open for a licensed registrar |  |
| `.qflat` | Licensable | a flat label held open for a licensed registrar |  |
| `.qforest` | Licensable | a forest label held open for a licensed registrar |  |
| `.qgame` | Licensable | a game label held open for a licensed registrar |  |
| `.qgarden` | Licensable | a garden label held open for a licensed registrar |  |
| `.qhere` | Licensable | a here label held open for a licensed registrar |  |
| `.qhome` | Licensable | a home label held open for a licensed registrar |  |
| `.qhouse` | Licensable | a house label held open for a licensed registrar |  |
| `.qhow` | Licensable | a how label held open for a licensed registrar |  |
| `.qisland` | Licensable | an island label held open for a licensed registrar |  |
| `.qland` | Licensable | a land label held open for a licensed registrar |  |
| `.qlang` | Licensable | a language label held open for a licensed registrar |  |
| `.qlast` | Licensable | a last label held open for a licensed registrar |  |
| `.qmail` | Licensable | a mail label held open for a licensed registrar |  |
| `.qmountain` | Licensable | a mountain label held open for a licensed registrar |  |
| `.qnew` | Licensable | a new label held open for a licensed registrar |  |
| `.qnews` | Licensable | a news label held open for a licensed registrar |  |
| `.qnext` | Licensable | a next label held open for a licensed registrar |  |
| `.qno` | Licensable | a no label held open for a licensed registrar |  |
| `.qnumber` | Licensable | a number label held open for a licensed registrar |  |
| `.qold` | Licensable | an old label held open for a licensed registrar |  |
| `.qore` | Licensable | the label QoreChain offers on its own name service, held here as a licensable quantum-internet name | third-party use dated in this register: developer fest window 4 November to 2 December 2026, read 2026-12-14; the name-service project page states .qore names resolve to addresses the way ENS does on Ethereum, read 2026-12-14. This namespace does not operate it and does not endorse it; a licensed registrar may offer it, and then it resolves on the quantum internet rather than only on the classical one. |
| `.qpaid` | Licensable | a paid label held open for a licensed registrar |  |
| `.qpark` | Licensable | a park label held open for a licensed registrar |  |
| `.qpart` | Licensable | a part label held open for a licensed registrar |  |
| `.qplay` | Licensable | a play label held open for a licensed registrar |  |
| `.qplot` | Licensable | a plot label held open for a licensed registrar |  |
| `.qqore` | Licensable | the label with its own initial doubled, held open so a holder is not forced onto one spelling |  |
| `.qregion` | Licensable | a region label held open for a licensed registrar |  |
| `.qroad` | Licensable | a road label held open for a licensed registrar |  |
| `.qsong` | Licensable | a song label held open for a licensed registrar |  |
| `.qsport` | Licensable | a sport label held open for a licensed registrar |  |
| `.qstreet` | Licensable | a street label held open for a licensed registrar |  |
| `.qsum` | Licensable | a sum label held open for a licensed registrar |  |
| `.qthere` | Licensable | a there label held open for a licensed registrar |  |
| `.qtown` | Licensable | a town label held open for a licensed registrar |  |
| `.qvillage` | Licensable | a village label held open for a licensed registrar |  |
| `.qweb3` | Licensable | a third-generation web label held open for a licensed registrar |  |
| `.qwhat` | Licensable | a what label held open for a licensed registrar |  |
| `.qwhen` | Licensable | a when label held open for a licensed registrar |  |
| `.qwhere` | Licensable | a where label held open for a licensed registrar |  |
| `.qwho` | Licensable | a who label held open for a licensed registrar |  |
| `.qwhole` | Licensable | a whole label held open for a licensed registrar |  |
| `.qwhy` | Licensable | a why label held open for a licensed registrar |  |
| `.qword` | Licensable | a word label held open for a licensed registrar |  |
| `.qyes` | Licensable | a yes label held open for a licensed registrar |  |
| `.qabuse` | Planned | an abuse-report record: a complaint about a name and its handling |  |
| `.qaevov` | Planned | the estate record: the holder this namespace is operated for |  |
| `.qauf` | Planned | the AUF record: the papers library the estate lodges |  |
| `.qblog` | Planned | a journal record for the estate's own writing |  |
| `.qbrand` | Planned | a brand record: the marks and the names the estate holds |  |
| `.qbrax` | Planned | the brax record: the machine class the estate's showcase publishes |  |
| `.qcareers` | Planned | a careers record for roles the estate is offering |  |
| `.qcharity` | Planned | a charity record for a body registered for public benefit |  |
| `.qconsortium` | Planned | a consortium record for the body the estate's invitation addresses |  |
| `.qcontact` | Planned | a contact record for the estate, holding only what a holder chose to publish |  |
| `.qcorrespondence` | Planned | a mail record for correspondence held under a name |  |
| `.qcr8os` | Planned | the cr8OS record: the operating system the substrate runs on |  |
| `.qcubbit` | Planned | the storage-network record the estate holds bytes with | third-party service named as a holder of bytes, not as an endorser of any claim in this namespace |
| `.qdocs` | Planned | a documentation record for the estate's published pages |  |
| `.qdonate` | Planned | a donation record for value given to the estate without a return claim |  |
| `.qendowment` | Planned | an endowment record for value held to fund work over years |  |
| `.qestatebulletin` | Planned | a news record for what the estate published and when |  |
| `.qeventcalendar` | Planned | a calendar record of the estate's dated events |  |
| `.qevents` | Planned | an events record for what is scheduled |  |
| `.qforum` | Planned | a forum record for discussion held under a name |  |
| `.qlegal` | Planned | a legal-record class for the estate's own documents |  |
| `.qlogo` | Planned | a logo record for the mark as published |  |
| `.qmanual` | Planned | a manual record: the reference a practitioner reads |  |
| `.qmember` | Planned | a membership record for a party admitted to a body |  |
| `.qmemberballot` | Planned | a ballot record for a decision taken by members |  |
| `.qmessage` | Planned | a chat record for a conversation held under a name |  |
| `.qpartnership` | Planned | a partnership record naming the parties to joint work |  |
| `.qpatron` | Planned | a patron record for a holder who supports the estate over a term |  |
| `.qpressoffice` | Planned | a press record for the material a journalist is given |  |
| `.qreleasehistory` | Planned | a change-log record of what the estate shipped |  |
| `.qroadmap` | Planned | a roadmap record naming what the estate plans to open and in what order |  |
| `.qsentiencecloud` | Planned | the sentience-cloud record the estate's platform pages name |  |
| `.qsponsor` | Planned | a sponsorship record for value given to support work |  |
| `.qstatus` | Planned | a status record for what a service is running and at which revision |  |
| `.qstudioestate` | Planned | the studio record for the estate's own lattice studio |  |
| `.qteam` | Planned | a team record naming who works on the estate |  |
| `.qtradestore` | Planned | a trade-mark store record for what the estate registered |  |
| `.qtransparent` | Planned | a transparency record: what the estate disclosed and when |  |
| `.qtrustpublic` | Planned | a trust record for property held for beneficiaries |  |
| `.qvolunteer` | Planned | a volunteer record for work given without payment |  |
| `.qwikirecord` | Planned | a wiki record the estate keeps for its own terms |  |

## Rows that carry a dated read of a third party

Only rows whose note names an outside use are listed here, with the read their note rests on.

| Extension | Class | Dated read on the row |
| --- | --- | --- |
| `.q0` | naming | single-character class |
| `.q1` | naming | single-character class |
| `.q2` | naming | single-character class |
| `.qdns` | naming | protocol name collision |
| `.qedu` | naming | classical-suffix confusion |
| `.qhttp` | naming | protocol name collision |
| `.qhttps` | naming | protocol name collision |
| `.qnet` | naming | classical-suffix confusion |
| `.qns` | naming | service name collision |
| `.qq` | naming | single-character class |
| `.qregistry` | naming | service name collision |
| `.qwww` | naming | hostname confusion |
| `.qx` | naming | single-character class |
| `.qzz` | naming | country-code confusion |
| `.qentangle` | transport | quantum-internet layer: this namespace names the record, not a claim of hardware operation here |
| `.qqkd` | transport | quantum-internet layer: this namespace names the record, not a claim of hardware operation here |
| `.qrepeat` | transport | quantum-internet layer: this namespace names the record, not a claim of hardware operation here |
| `.qteleport` | transport | quantum-internet layer: this namespace names the record, not a claim of hardware operation here |
| `.qroyalty` | economic | stated as a share of a fee, not as an amount: no price figure is published in this namespace |
| `.qgov` | governance | holder class |
| `.qidentitypublic` | governance | holder class |
| `.qparliament` | governance | holder class |
| `.qpolice` | governance | holder class |
| `.qore` | estate | third-party use dated in this register: developer fest window 4 November to 2 December 2026, read 2026-12-14; the name-service project page states .qore names resolve to addresses the way ENS does on Ethereum, read 2026-12-14. This namespace does not operate it and does not endorse it; a licensed registrar may offer it, and then it resolves on the quantum internet rather than only on the classical one. |
| `.qcubbit` | estate | third-party service named as a holder of bytes, not as an endorser of any claim in this namespace |

## Label rule

A label is 1 to 63 characters of `a-z`, `0-9` and `-`, with no leading, trailing or consecutive hyphen, and
is case-normalised on read, per `SPECIFICATION.md` section 2.1. `lint()` in `extensions.py` refuses a row
outside that grammar, so this register cannot publish a label its own resolver would reject. The longest
label listed here is 21 characters.

One dated read behind the register as a whole: root-zone read 2026-12-14: no q-prefixed label below carries a delegation.
