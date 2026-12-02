# RFC 0005: Public relay directory

| | |
|---|---|
| **Status** | Proposed, open for comment for at least 14 days (until at least 2026-12-15). Nothing here is implemented. |
| **Date** | 2026-12-01 |
| **Discussion** | [#128](https://github.com/ix-infrastructure/Peer2Peer/issues/128) (epic: a global relay network) |
| **Applies to** | [protocol.md](../protocol.md) v3 draft 3, protocol 3.1: a new §5.9 "Public relay directory", an amendment to §5.8 ("there is no built-in or public relay"), and new fields in `/.well-known/p2p-relay.json`; [docs/security/threat-model.md](../security/threat-model.md); the README's "No data collection, no telemetry" |
| **Wire impact** | None on the peer wire: envelopes, identity documents, caps and relay frames are unchanged. New signed-object types used only between operators, directories, monitors and clients (R§13.1). New, optional, non-critical fields in the relay's well-known document, which every released client already ignores |
| **Prerequisite** | Relay capacity: [#138](https://github.com/ix-infrastructure/Peer2Peer/issues/138) (a global inbound-buffer budget) MUST be fixed before any directory lists a relay (R§15, Phase 0) |

Words in capitals (MUST, SHOULD, MAY) are used as in RFC 2119. Section signs (§) without a file name point into [protocol.md](../protocol.md); "R§" points into this RFC.

## 1. Summary

Today every group brings its own relay. That is safe, but finding a relay is the biggest step between installing Peer2Peer and using it. This RFC lets anyone publish a relay that anyone can use, lets clients pick good relays automatically, and makes the network's health visible to everyone, without weakening any privacy promise.

It adds four pieces:

| Piece | Who runs it | What it does | Trusted for |
|---|---|---|---|
| **Relay descriptor** | each relay operator | a signed statement about one relay: URL, operator key, region, contact, policy, limits, features, version, totals opt-in. Bound to the relay's TLS host through its `.well-known` document | nothing on its own; it is a claim the client checks |
| **Directory** | Ix runs the default; anyone can run one | accepts descriptors, keeps them in an append-only, witnessed log, and serves the whole list as one file | ordering and availability only. It can't forge a descriptor, and it can't drop, rewrite or show different lists to different people without leaving evidence |
| **Monitors** | Ix runs the default set; anyone can run one | probe each listed relay from several regions and publish signed measurements: reachability, TLS, latency, conformance, uptime, network (ASN) | a second opinion, combined across several monitors. Never over the client's own probe |
| **Published totals** | each operator, opt-in | daily totals per relay (devices, envelopes, bytes), rounded to coarse buckets | nothing: they are self-reported and informational only |

Three rules hold throughout:

1. **No client telemetry, ever.** Clients send nothing about their use to anyone, opt-in or not. A client talks to a directory only when its user runs a command that needs one, and then fetches the same whole file as everyone else (R§9.1).
2. **The client's own probe wins.** A directory or monitor can make a relay *less* likely to be picked. Nothing a directory or monitor says can make a client use a relay that the client's own probe found broken, or one that is not who it claims to be (R§7.3).
3. **Nothing switches relays by itself.** The client suggests; the user decides. Adding or replacing a relay is always a person's command, as `p2p relays add` is today (R§9.6).

The directory is never in the message path. Messages, statuses and caps still go only through the relays the user lists, exactly as today.

## 2. Motivation

- **Getting started.** `p2p setup` asks for a relay URL. Most people don't have one. Invite codes carry the inviter's relays, but someone who joins with a code then depends on one relay chosen by someone else (P4 warns about this). A directory lets a newcomer pick two good relays in one step.
- **Volunteers need to be found.** People are willing to run relays for others (docs/future/public-relay.md has the recipe). Without a directory, only their friends can find them.
- **Health should be visible.** Today nobody can tell whether a relay is up, fast or up to date without trying it. A public map with independent measurements helps users choose and helps operators fix problems.
- **Usage should be knowable without watching users.** The project wants a rough sense of how big the network is. Decision 1 rules out client telemetry. Relays already see their own load, so relays may publish coarse daily totals instead (R§8).

### 2.1 Constraints (decided on #128, 2026-12-01)

- **D1. Clients never report usage.** No telemetry, not even opt-in.
- **D2. Relays may publish their own totals, never per user.** Daily totals, rounded to coarse buckets: devices connected, envelopes relayed, bytes relayed. Opt-in per operator. Never who talks to whom, and never live flows.
- **D3. Ix runs the default directory and its monitors. The community runs the relays.** Anyone can run their own directory, and a client can use several.

And from the existing design:

- **Relays are dumb mailboxes** (§5.1). Listing a relay changes nothing about what it may see or do.
- **Relays never carry web traffic** (RFC 0001 §8.1, R-X1 to R-X5). Nothing here adds an outbound connection to a relay process (R§12.6).
- **Hostile relays.** The open-network assumption stays: any relay, listed or not, may be malicious. The directory reduces the odds of picking a bad one; it never makes one safe.

## 3. Goals and non-goals

### 3.1 Goals

- **G1.** A relay's listing can't be forged: only whoever controls both the relay's TLS host and its operator key can list it, change its listing or withdraw it.
- **G2.** A directory can't silently drop, rewrite or equivocate: every change is in a public, append-only log that witnesses cosign, and the list a client gets is provably the one in the log.
- **G3.** Clients pick 2 relays by default (3 on request) that are reachable and fast *for them*, run by different operators on different networks, and old and stable enough to be worth trusting.
- **G4.** One party that floods the directory with relays gains a bounded, small share of users, at a real cost in time and infrastructure (R§10).
- **G5.** Nothing about any user leaves their client because of the directory, beyond the IP address of one whole-file fetch on an explicit command.
- **G6.** Older clients and older relays keep working with no change.

### 3.2 Non-goals

- **No vetting of operators.** The directory can't know who runs a relay or whether they are honest. It lists, measures and logs. Choosing to trust a relay with metadata remains the user's decision, made easier, not made for them.
- **No content-based moderation.** Relays see only ciphertext, so neither relays nor directories can moderate content. Abuse handling stays at the relay (rate limits, proof of work, blocks) and at the client (holds, blocks).
- **No load balancing or capacity guarantees.** Selection spreads users across relays, but no one guarantees a relay's capacity.
- **No change to what relays see.** Metadata privacy is RFC 0001's job (sealed sender, padding, two-hop, Tor). This RFC must not undo it, and doesn't depend on it.
- **No built-in relay.** The client still ships with no relay URL. It ships with a directory's key and monitors' keys, which the user can change or remove.

## 4. Keys and roles

| Key | Held by | Signs | Identified as |
|---|---|---|---|
| **Operator key** (`opk`, Ed25519) | a relay operator, on a machine they choose (R§5.4) | relay descriptors, totals, operator-key rotations | `opid` = `"op:"` + the first 16 characters of `b32(H(opk))`, shown as `op:xxxx-xxxx-xxxx-xxxx` |
| **Directory log key** (Ed25519, C2SP `signed-note`) | a directory | the log's checkpoints | the log's origin line, for example `directory.example.org/p2p-relays/v1` |
| **Witness keys** | independent witnesses (C2SP `tlog-witness`) | cosignatures on a directory's checkpoints | each witness's name and key |
| **Monitor key** (Ed25519) | a monitor | measurement reports | `monid` = `"mon:"` + the first 16 characters of `b32(H(mk))` |

- One operator key SHOULD be used for all of one operator's relays. It is what groups them (R§10.2). It is not a Peer2Peer identity key, and MUST NOT be one: an operator's personal identity, friends and circles stay separate from the relays they run.
- All signed objects here follow §1 (compact JWS, `alg: "EdDSA"`, mandatory `typ`, a `kid`, verified over the received bytes) and protocol 3.1's forward-compatibility rules: unknown fields are ignored, and a field listed in `crit` that the receiver doesn't understand makes it refuse the object. An issuer MUST list in `crit` any new field that restricts what the object allows.

## 5. The relay descriptor

### 5.1 The object

`typ: "p2p-relay-desc+jws"`, `kid: "op"`, signed by `opk`. At most **4 KiB**.

```
{ "v": 1,
  "relay": "wss://relay.example.org/v3",
  "opk": "<b64u Ed25519 public key>",
  "seq": <int ≥ 1>,
  "state": "listed" | "withdrawn",
  "region": { "continent": "AF"|"AN"|"AS"|"EU"|"NA"|"OC"|"SA", "country": "<ISO 3166-1 alpha-2>"? },
  "contact": "mailto:abuse@example.org" | "https://example.org/relay-contact",
  "policy": "open" | "members",
  "policyText": "<at most 280 characters>"?,
  "limits": { "maxConnections": <int>, "retentionSec": <int>, "mailboxEnvelopes": <int>, "mailboxBytes": <int>, "sendsPerMinute": <int>, "pow": <0..24> },
  "features": [ "<feature>", … ],
  "protocolMinor": <int>,
  "software": { "name": "<at most 40 chars>", "version": "<at most 40 chars>" },
  "totals": true | false,
  "iat": <s>, "exp": <s, ≤ iat + 30 days> }
```

- **`relay`** is a canonical relay URL (§5.1). A listed relay MUST use port 443. Its host MUST be a DNS name (not an IP literal, not `.onion`; RFC 0001's onion addresses can be added later as a separate field) that resolves only to public unicast addresses (the P4 ranges). A directory lists **at most one relay per host name**.
- **`region`** is self-declared and coarse on purpose: a continent, and optionally a country. Nothing finer (no city, no data centre). It is shown on the map and offered as a filter. It is never used for a security decision; monitors check that it is plausible (R§7.1).
- **`contact`** is how people report abuse. It is shown as untrusted text and never fetched. It is public and goes into a log that is hard to erase (R§6.3), so operators SHOULD use a role address, not a personal one.
- **`policy`** says whether strangers may use the relay. Only `open` relays are ever picked automatically (R§9.2); `members` relays may be listed so their health shows on the map.
- **`limits`, `features`, `protocolMinor` and `software`** repeat what the relay's well-known document and `hello` say, so the map and the selection step can filter without contacting every relay. They are claims: the client's probe reads the real values (R§9.3), and monitors flag a mismatch.
- **`totals`** says whether this relay publishes daily totals (R§8). It is a promise, not a permission: a relay with `totals: false` publishes none.
- **`state: "withdrawn"`** takes the relay off the list at once (R§5.3).
- **`seq`** increases with every new descriptor for this relay under this operator key. A directory accepts only a higher `seq` than the one it holds.

### 5.2 Binding to the relay's host

A descriptor is only a claim until the relay's own host confirms it. The relay's well-known document gains one optional field:

```
"operator": { "contact": "mailto:abuse@example.org", "key": "<b64u opk>" }
```

(`operator.contact` already exists; `operator.key` is new.)

A descriptor `D` is **bound** when all of these hold, checked by whoever relies on it (the directory on submission, each monitor on every probe, each client before it picks the relay):

1. `D` verifies under `D.opk`.
2. `GET https://<host of D.relay>/.well-known/p2p-relay.json` over HTTPS on port 443, with normal WebPKI validation, no redirects, a 10 s total deadline and a 64 KiB body cap, returns a document whose `relay` equals `D.relay` and whose `operator.key` equals `D.opk`.
3. A WebSocket connection to `D.relay` receives a `hello` whose `relay` equals `D.relay` (§5.2 step 2, review H5).
4. The host resolves only to public unicast addresses, checked once and dialled at the checked address (P4's resolve-time check). Directories and monitors apply the same rule, so a descriptor can't turn them into probes of their own networks (R§12.5).

Why this is enough: only whoever controls the TLS certificate for the host can serve that well-known document, and only whoever holds `opk` can sign the descriptor. Someone who copies another operator's descriptor gains nothing, because the host still names the real key. Someone who controls neither can't list it at all.

**One key per host.** The well-known document names exactly one operator key. Changing it (a lost key, a new operator, a domain that lapsed and was registered again) unbinds every descriptor under the old key at the next check. The new key starts with no history: a relay's age and uptime count per `(host, opk)` pair (R§10.1), unless the old key signed a rotation (R§5.4).

### 5.3 Renewal, expiry and withdrawal

- A descriptor lives at most **30 days** (`exp − iat ≤ 30 days`). A directory refuses a longer one, and one with `iat` more than 10 minutes in the future.
- The reference tool renews **daily** (R§5.4), well before expiry. An operator MUST renew at least every 23 days, so a descriptor never lapses while the relay is healthy.
- An expired descriptor drops off the served list. It stays in the log.
- A relay that is off the list for more than **7 days** in a row (expired, withdrawn or delisted) loses its accumulated age: when it returns, its age counts from zero again. This stops an attacker from keeping a pool of dormant, aged relays to switch on later.
- **Withdrawal:** the operator signs the next `seq` with `state: "withdrawn"`. The directory logs it and removes the relay from the next list. A client that already uses the relay is told by `p2p relays check` (R§9.6); nothing is removed automatically.
- **Changes** (new limits, a new software version, a new contact) are a new descriptor with a higher `seq`. The reference relay re-publishes when its well-known document changes.

### 5.4 Holding, rotating and losing the operator key

- **The tool:** `p2p-relay publish` (in `@peer2peer/relay`) creates the operator key on first use, signs a descriptor from the relay's own configuration and well-known document, solves the proof of work for a first submission, submits to the configured directories, and prints what to put in the relay's configuration (`OPERATOR_KEY`) so the well-known document names the key. `p2p-relay publish --renew` is meant for a daily cron or timer. `p2p-relay publish --withdraw` withdraws.
- **Where the key lives:** in a `0600` file owned by the operator's account, not readable by the relay process's user. The relay process needs only the public key. An operator MAY keep the key offline and renew by hand, at least every 23 days.
- **Rotation:** `typ: "p2p-relay-oprotate+jws"`, two JWS in one object, `{old, new}`, each signing `{"from":"<old opk>","to":"<new opk>","iat":<s>}` (the same shape as §2.8). Logged like a descriptor. A rotation carries the old key's age and history to the new key. Without one, a new key starts from zero.
- **Loss:** the operator puts a new key in the well-known document and publishes under it. The relay keeps working for its users, who list it by URL, not by key. It is not picked automatically again until it has re-earned the minimum age (R§9.2).
- **Theft:** whoever steals `opk` can sign descriptors, but they bind only on hosts whose well-known document names that key. The thief can withdraw the operator's relays, or change their claimed limits, until the operator replaces the key in the well-known documents. They can't move a listing to another host, and they can't change what the relay itself does.

## 6. The directory

### 6.1 The directory's own descriptor

`GET https://<directory host>/.well-known/p2p-directory.json`:

```
{ "v": 1,
  "origin": "directory.example.org/p2p-relays/v1",
  "logKey": "<signed-note verifier key>",
  "witnesses": [ { "name": "…", "key": "<signed-note verifier key>" } ],
  "submit": "https://directory.example.org/v1/descriptors",
  "list": "https://directory.example.org/v1/list.json",
  "tiles": "https://directory.example.org/tlog/",
  "pow": <bits for a first submission>,
  "monitors": [ { "monid": "…", "key": "…", "region": "EU" } ],
  "policy": "https://directory.example.org/policy" }
```

- A client pins `origin` and `logKey` for each directory it uses. The default directory's values ship with the client and are user-editable. A changed `logKey` is a new directory: the client refuses lists signed under it until the user accepts it (a typed-only command, as for every change that widens what the client trusts).
- **`monitors` is a recommendation only.** Clients use their own pinned monitor set (R§7.3), never the directory's. This stops a directory from vouching for its own relays through monitors it chose.

### 6.2 Submission

`POST <submit>` with `{"desc":"<p2p-relay-desc+jws>","pow":"<b64u nonce>"?}` or `{"rotate":"<p2p-relay-oprotate+jws>"}`.

- **Proof of work** is required for the **first** descriptor of a `(host, opk)` pair: `H("p2p/v3/dir-pow|" || utf8(jwsHash(desc)) || nonce)` has at least `pow` leading zero bits. The reference default is **28 bits**, a few minutes on one laptop core. Renewals need none. Proof of work is a speed bump, not the defence: the real cost of a listed relay is its age requirement and infrastructure (R§10.3).
- **Rate limits** (reference defaults, published in the directory's policy): at most 2 new hosts per operator key per day; at most 16 listed relays per operator key; at most 4 new hosts per day whose addresses fall in one IPv4 /24 or IPv6 /48; at most 10 submissions per submitting IP per hour; at most 1 renewal per relay per hour.
- **Checks before logging:** the descriptor's shape, signature, `seq` and lifetime (R§5.1, R§5.3); the binding (R§5.2), done by the directory itself, from the directory's own network, with the P4 address check; for `policy: "open"`, that the relay's `hello` advertises `pow` ≥ 16 (R§12.6).
- **Answers:** `202` with `{"leaf":"<b64u hash>","promise":"<signed note: include within 1 hour>"}`; `400` (malformed), `403` (policy, with a reason and a link), `409` (a stale `seq`, or a host listed under another key), `422` (binding failed, with which step), `429` (rate limit).
- The directory receives nothing but the descriptor and the proof of work.

### 6.3 The log

The log reuses RFC 0004's registrar log (its R§6.4.1): a Merkle tree in the C2SP `tlog-tiles` format, checkpoints in the C2SP `signed-note` format under the directory's log key, and cosignatures from independent witnesses (C2SP `tlog-witness`). A witness cosigns only a checkpoint consistent with every earlier one it saw from that log, so a directory can't show different people different histories. A client accepts a checkpoint only with the log key's signature and at least `k` witness cosignatures from its own witness list (`k = 1` at launch, configurable; see R§16 Q3). Accepted submissions appear in a checkpoint within **1 hour**.

**Leaves** are small canonical JSON objects. The full signed objects they name are served next to the log, at `GET /v1/objects/<b64u hash>`, so personal data in them can be erased later without breaking the tree:

| Leaf `t` | Fields | Added when |
|---|---|---|
| `desc` | `h` (jwsHash of the descriptor), `relay`, `opk`, `seq`, `state`, `exp` | a descriptor is accepted |
| `rotate` | `h`, `from`, `to` | an operator-key rotation is accepted |
| `delist` | `relay`, `reason` (`binding`, `conflict`, `abuse`, `legal`, `policy`), `ref` (an `https` URL of the public decision) | the directory removes a relay for a reason other than expiry or withdrawal |
| `relist` | `relay`, `ref` | the directory reverses a `delist` |
| `snapshot` | `listHash` (b64u SHA-256 of the list file's bytes), `size` (the tree size the list was computed at), `iat` | the directory publishes a new list (R§6.4) |
| `redact` | `h`, `ref` | an object's body is erased on a lawful request; its leaf stays |

**Replay rules.** Anyone can compute the current state from the leaves alone:

- A relay host's current descriptor is the `desc` leaf with the highest `seq` under the opk its latest accepted `desc` names, unless a later leaf withdrew or delisted it.
- `delist` with reason `binding` is cleared by a later accepted `desc` (which passed the binding check again). Every other reason is cleared only by a `relist`.
- A relay is **on the list** at time `t` when its current descriptor has `state: "listed"`, `exp > t`, and it is not delisted.
- `conflict`: two descriptors with the same `(relay, opk, seq)` and different bytes are proof of operator misbehaviour. Either can be submitted as evidence; the directory delists the relay until a higher `seq` arrives.

Every `delist` carries a public `ref`. A directory that removes relays quietly would have to do it in the log, with a reason anyone can read.

### 6.4 The served list, and why a client can believe it

The directory publishes **one file** for everyone, `list.json`, at least every 6 hours:

```
{ "v": 1, "origin": "<log origin>", "size": <tree size>, "iat": <s>,
  "relays": [ { "desc": "<p2p-relay-desc+jws>" }, … ],
  "reports": [ { "jws": "<p2p-relay-report+jws>", "body": { … } }, … ],
  "delisted": [ { "relay": "…", "reason": "…", "ref": "…" }, … ] }
```

and next to it `list.proof`: the latest checkpoint with its cosignatures, the `snapshot` leaf for this file, and the leaf's inclusion proof.

- **What the client checks** (all MUST):
  1. the checkpoint's signature under the pinned log key, and at least `k` cosignatures from its witness list;
  2. if it holds an earlier checkpoint of this log, a consistency proof to the new one, from the tiles, so the log only grew;
  3. the `snapshot` leaf's inclusion proof against the checkpoint;
  4. `SHA-256(list.json bytes) == listHash`;
  5. the snapshot is at most **48 hours** old for an automatic pick (a client MAY show an older list, marked stale, for browsing);
  6. each descriptor in the list verifies under its own `opk`, and is unexpired. A descriptor that fails is dropped, and the whole list is treated as suspect (shown in `p2p relays directory`).
- **What the client does not check:** that `relays` equals the replay of the log at `size`. That needs the whole log. **Log monitors** do it: anyone can fetch the tiles, replay them, and compare with every logged `snapshot`. The default monitors (R§7) do this as part of their job, and publish a signed alarm on a mismatch. Because every snapshot is in the witnessed log, a directory that serves a doctored list to one person must still log it, where every auditor sees it. It can't serve an unlogged one.
- **Caps:** `list.json` is at most **8 MiB** (about 5,000 relays), `list.proof` at most 64 KiB; a client reads at most 64 tiles for one consistency proof. Anything over is a failed fetch.
- **Mirrors:** both files are static and self-verifying, so where they come from doesn't matter. Anyone MAY mirror them, and a client MAY be configured with mirror URLs per directory. A client MAY also load them from local files (`--directory-file`), for people who can't reach any directory (R§12.4).

### 6.5 What a directory can and can't do

| A directory can | A directory can't |
|---|---|
| refuse submissions (censor), slowly or entirely | list a relay whose host doesn't name the operator key |
| delist a relay, in the log, with a public reason | change a descriptor, or invent one |
| be unavailable | delist or rewrite without a logged, public trace |
| choose its own rate limits, proof of work and policy | show different people different lists, unless its witnesses collude (`k` of them) |
| see the IP address of whoever fetches the list | learn which relays a client picks, or anything about its user |
| recommend monitors | make clients trust its monitors (clients pin their own) |

A directory has no say over what a listed relay does. Its decisions are about what it lists.

### 6.6 Several directories

A client may use several directories (`relays.directories` in config; the default is one, Ix's). It fetches each one's list and checks each as in R§6.4. Then:

- **Union of listings.** A relay is a candidate if any configured directory lists it. One directory can't hide a relay from a user who also uses another. This is the defence against a censoring directory.
- **Per directory delists.** A `delist` removes the relay from *that* directory's listing only. A relay delisted by one and listed by another stays a candidate, and the client shows both facts.
- **The same relay in two lists:** each descriptor is checked on its own; the client uses the valid one with the higher `seq` for the same `opk`. Two different operator keys for one host can't both be bound (the host names one key); the client's own binding check (R§9.3) decides.
- **Monitor data** comes from whichever list carries a report signed by one of the client's pinned monitors; reports are signed, so the source doesn't matter. The client uses the newest report per monitor.
- **Eligibility, diversity and caps** (R§9.2, R§9.4) apply to the union, so adding a directory full of one party's relays doesn't let that party past the per-operator and per-network caps.

A user who adds a directory adds a party that can propose relays to them. That is a typed-only command, like adding a relay.

## 7. Monitors

### 7.1 What a monitor measures

Every listed relay, from each monitor, every 5 minutes (with jitter):

| Check | How | Recorded |
|---|---|---|
| **Reachability** | resolve once (P4 check), TCP connect on 443 | up or down, connect time |
| **TLS** | the WebPKI chain for the host; certificate not expiring within 14 days | `ok`, `expiring`, `invalid` |
| **Binding** | R§5.2 steps 2–4 | `ok` or the failing step |
| **Latency** | time from connect to the relay's `hello` frame, median of the round | milliseconds |
| **Declared vs real** | well-known `limits`, `features`, `protocolMinor`, `software`, `access` and `capacity` against the descriptor | the fields that differ |
| **Conformance** (open relays) | a short, versioned set of protocol checks (below) | `pass` or the first failing check |
| **Network** | the ASN and the IPv4 /24 or IPv6 /48 that each resolved address falls in, from the monitor's routing data | ASN, prefix |
| **Region plausibility** | the speed-of-light bound: an RTT below what the distance from the monitor to the declared continent allows | `ok` or `implausible` |

**Conformance** uses the monitor's own throwaway identity, one per monitor per relay, renewed monthly. It authenticates (§5.2), publishes its own identity document, sends one small envelope to its own second device under its own cap, receives it and acks it, and checks `caught-up` (§5.4). It also checks that the relay refuses a cap-less non-`contact` send, refuses a malformed frame, and answers nothing it shouldn't (no unknown frame turns into an outbound connection). That is about 4 KB of traffic per relay per round, from mailboxes nobody else uses. The checks are the seed of the relay conformance kit (roadmap: Relays on any hardware). Members-only relays get only reachability, TLS, binding and latency, since a monitor isn't a member.

Monitors MUST NOT do anything else to a relay: no load, no flood tests, nothing in another user's mailbox, and nothing more often than once a minute per relay.

### 7.2 Reports

A monitor publishes a report every hour. The body is a JSON object, and a small JWS signs its hash, so a report for thousands of relays stays within §1's 16 KiB JWS cap:

- JWS: `typ: "p2p-relay-report+jws"`, `kid: "mon"`, `{"mon":"<monid>","mk":"<b64u key>","from":<s>,"to":<s>,"bodyHash":"<b64u SHA-256 of the body bytes>","iat":<s>}`.
- Body:
  ```
  { "v": 1, "mon": "<monid>", "region": "EU", "from": <s>, "to": <s>,
    "relays": [ { "relay": "wss://…", "opk": "…", "firstSeen": <s>,
                  "up24h": 0.999, "up30d": 0.995, "rttMs": 41,
                  "tls": "ok", "binding": "ok", "conf": "pass",
                  "asn": 64500, "prefix": "203.0.113.0/24",
                  "accepting": true, "region": "ok", "mismatch": [ ] } ],
    "logAudit": { "origin": "…", "size": <n>, "ok": true } }
  ```
- `firstSeen` is when this monitor first saw this `(relay, opk)` pair listed and passing, reset by a gap of more than 7 days (R§5.3) and carried across a logged rotation.
- A monitor serves its own reports at a stable URL and keeps 90 days of them, so anyone can check that a directory carried them faithfully. Directories include each recommended monitor's newest report in their list.
- `logAudit` records the monitor's replay of each directory log it audits (R§6.4). A monitor that finds a mismatch publishes `ok: false` with the conflicting snapshot leaf.

### 7.3 How clients use monitor data

- **Pinned monitors.** A client uses reports only from monitors in its own list (`relays.monitors`). The default list ships with the client: Ix's monitors, in at least three regions on at least two continents, plus any independent monitors the maintainers add (R§16 Q4). The user can add and remove monitors (typed-only).
- **Combining.** For each relay, the client takes the **median** across its pinned monitors that reported in the last 6 hours: median uptime, median `firstSeen`, the majority answer for ASN and prefix, and `pass` only if a majority report `pass`. With fewer than 3 such monitors, the relay is not eligible for an automatic pick. One lying monitor out of three can't move a median.
- **What monitor data can do:** filter a relay out (too young, too often down, failing conformance) and rank candidates before probing. That is all.
- **What it can't do:** make a client pick a relay that failed the client's own probe, or pick a relay the client couldn't bind (R§9.3). Latency from a monitor is a hint about the relay's network, never the client's latency: the client measures its own.
- **Disagreement with the client's probe.** If the client can reach a relay that monitors call down, the client's probe wins *for this client*, but the relay is still not eligible for an automatic pick (monitors' uptime is what shows a relay is stable over time, and a client's one probe can't). If monitors call a relay healthy and the client can't reach it, the client doesn't pick it. For relays already in use, the client's own experience (`p2p relays check`) is what it reports to the user.

## 8. Published totals

**Opt-in per operator** (D2): a relay publishes totals only when its operator sets `TOTALS=1`, and says so in its descriptor (`totals: true`).

**What is counted** for each UTC day:

| Total | Meaning |
|---|---|
| `devices` | distinct device ids that authenticated at least once that day |
| `envelopes` | envelopes accepted (`sent`) that day |
| `bytesMB` | envelope bytes accepted that day, in MB (10⁶ bytes) |

Nothing else: no peak connections, no per-hour figures, no per-kind counts, no first-contact counts, no geography. The relay derives them from state it already keeps (device bindings' last-seen times and its existing counters), so publishing them adds no per-user record.

**Buckets.** Each total is published as the lower bound of its bucket, from the 1–2–5 series: `0` (meaning 0–9), `10`, `20`, `50`, `100`, `200`, `500`, `1000`, `2000`, `5000`, and so on. `devices: 200` means 200–499.

**Why buckets:**
- **Small relays.** A relay with four users that published exact daily counts would show, day by day, when one of them was active. Below 10, every total reads `0`, which says only "small".
- **Differencing.** Exact totals from many relays and many days can be subtracted from each other to isolate one person's activity, especially combined with outside knowledge ("my colleague was travelling on Tuesday"). Coarse buckets make each step invisible unless it crosses a boundary, and crossing one says little about who.
- **No live flows.** Daily granularity, published only after the day ends, means a total never tells anyone what is happening now.
- **Honesty about precision.** Self-reported figures can't be checked, so precise numbers would suggest an accuracy that isn't there.

**The object.** `typ: "p2p-relay-totals+jws"`, `kid: "op"`, signed by the operator key:

```
{ "v": 1, "relay": "wss://relay.example.org/v3", "opk": "…", "day": "2026-11-30",
  "devices": 200, "envelopes": 50000, "bytesMB": 100, "iat": <s> }
```

- **Where:** the relay serves the last 35 days at `GET https://<host>/.well-known/p2p-relay-totals.json` (an array of these JWS), each day's appearing between 01:00 and 03:00 UTC the next day. The relay pushes nothing: directories and monitors fetch the file once a day. The relay process still makes no outbound connections.
- **Checks:** the JWS verifies under the relay's bound `opk`, the values are bucket lower bounds, and `day` is a past UTC date. Anything else is ignored.
- **Informational only.** Totals can be inflated or invented. They are never used for selection, eligibility, ranking or reputation. The map labels them "self-reported".

## 9. Client relay selection

### 9.1 When the client contacts a directory

Only on a command a person runs:

- `p2p setup`, when the user chooses "pick relays for me" (R§9.5);
- `p2p relays add --auto`;
- `p2p relays directory` (browse the list) and `p2p relays check` (compare the user's relays with monitors' view).

Never in the background, never on a schedule, never from an agent's session (`relays add` is already person-only; `relays add --auto` is too). Each fetch:

- downloads the **whole** `list.json` and `list.proof` from each configured directory or mirror, never a per-relay or filtered query;
- sends no cookies, no authentication, no query string, no `Referer`, a fixed `User-Agent: p2p-directory/1` without the client version, and `Accept-Encoding: gzip` only;
- uses conditional requests (`If-None-Match`) so a repeat fetch is cheap;
- goes through Tor when the user's transport is Tor (RFC 0001 §7), with its own circuit;
- is cached locally for 24 hours.

So a directory learns that an IP address fetched the list at that time. It learns nothing about which relays the client chose, its identity, its friends, or how often it uses Peer2Peer. The client never contacts monitors.

### 9.2 Eligibility

A relay is eligible for an automatic pick only when all of these hold:

1. **Listed and bound:** on at least one verified list (R§6.4), with an unexpired descriptor, `state: "listed"`, `policy: "open"`, and `capacity.accepting` not `false` in its well-known document (R§13.2).
2. **Compatible:** `protocolMinor` and `features` cover what this client needs.
3. **Old enough:** the median `firstSeen` across the client's monitors is at least **30 days** ago, and the operator key's first relay was first seen at least **30 days** ago.
4. **Up enough:** median `up30d` ≥ **0.98** and median `up24h` ≥ **0.95**.
5. **Conformant:** a majority of the client's monitors report `conf: "pass"`, `tls: "ok"` and `binding: "ok"`.
6. **Not excluded:** not in the user's `relays.exclude` (hosts or operator ids), not already one of the user's relays, and not in the same operator group or ASN as one of them (R§9.4).
7. **Enough monitors:** at least 3 of the client's pinned monitors reported on it in the last 6 hours.

The thresholds are client defaults, the same for every client so that no one stands out, and are open for discussion (R§16 Q2).

### 9.3 The client's own probe

From the eligible relays the client draws up to **24 probe targets** (36 with the second round below) by the same sampling as R§9.4 (so probing doesn't favour any one network), and probes each, at most 4 at a time, within a 20 s total deadline:

1. resolve the host once, refuse it if any address isn't public unicast (P4; there is no opt-in for directory relays), and dial the checked address;
2. TLS with WebPKI validation;
3. fetch the well-known document and check the binding (R§5.2): `relay` and `operator.key` match the descriptor;
4. open the WebSocket, check `hello.relay`, and read `hello.pow` and `hello.limits`; close without authenticating;
5. record the latency: the median time-to-`hello` over 3 connections.

If fewer than 2 probed relays fall in the near set (R§9.4), the client MAY run one second round of up to 12 more targets, drawn the same way but only from the declared continents of the fastest relays it found. That is how a user far from most relays still finds near ones, without the client having to say, or guess, where it is.

A probe never authenticates, so the relay sees an IP address that connected and left, not a userId. A relay that fails any step is out for this pick, whatever any directory or monitor says.

### 9.4 Picking

The client picks **2 relays by default** (`--count 3` for three, never past the 5 an identity document lists), in this order:

1. **Near set.** Keep the probed relays whose latency is at most `max(1.5 × best, best + 50 ms)`. If that set can't satisfy the diversity rules below, widen to `best + 100 ms`, then `best + 200 ms`. A `--region <continent>` filter, if given, applies first.
2. **Operator groups.** Relays are in one **operator group** when they share an operator key, a registrable domain (Public Suffix List), or a normalised `contact` (the same rule as RFC 0001 §6.5). A key rotation joins the old and new keys' groups.
3. **Hierarchical sampling.** For each pick:
   - choose an **ASN** at random, each ASN weighted by `min(number of operator groups in it, 4)`;
   - within it, choose an **operator group** uniformly;
   - within that, choose a **relay** uniformly.
4. **Diversity.** No two picks (and no pick and an existing relay of the user) share an operator group, an ASN, or an IPv4 /24 or IPv6 /48 (from the client's own resolution as well as the monitors'). A pick that breaks this is drawn again.
5. **Fewer is better than worse.** If diversity can't be met, the client picks fewer relays and says why ("only 1 independent relay near you; add another yourself or with `--count`"). It never fills a slot with a second relay from the same operator group or network.

**Why random, and not simply the fastest:** if the fastest relay always won, an attacker could place relays in the same data centres as the people it wants to watch, and win every pick there. Random choice within a near set, sampled by network first, bounds what flooding buys (R§10).

**Why ASN first:** a flood of relays inside one network counts as one choice, so one party has to spread across many networks (many providers, many contracts, many payment trails) to gain share. The weight cap of 4 keeps a large honest hosting network from counting as much as several small ones, without letting it dominate.

**Why 2 by default:** every relay a user lists sees that user's incoming metadata, since senders deliver to all of a recipient's relays (§5.8). Two independent relays already survive one going down; a third adds availability and a third operator who sees the same metadata. The user chooses (R§16 Q1).

### 9.5 Showing and overriding the choice

Before anything is published, the client shows each pick and why:

```
Picked 2 relays for you (from the public directory, 412 listed):
  relay.example.org     op:k7f2-qx9a-3m4n-5p6q  EU/DE  41 ms  up 99.8% (30 d)  listed 214 d  open, pow 16
  relay.example.net     op:m3x9-2b7c-8d4e-1f0a  EU/NL  48 ms  up 99.5% (30 d)  listed 96 d   open, pow 18
Different operators and networks. Each one can see who messages you and when, not what.
Use these? [Y/n/list]
```

- `list` shows every probed candidate and the reason each other one wasn't picked.
- The user can accept, pick others from the list by number, exclude an operator, or give their own URL. `--json` returns the same, with `reasons`, for scripts and front ends.
- In `p2p setup` the directory is one of the choices, next to "I have a relay URL" and "I have an invite code". It is offered first only when the user has neither.
- Accepting runs the ordinary `p2p relays add` path: the next identity-document version, fresh friend caps, re-signed circle joins.
- Nothing is chosen without the user seeing it, except with `--yes` in a script the person runs.

### 9.6 After the pick

- **Nothing changes by itself.** A client never adds, removes or replaces a relay on the word of a directory or monitor, whether the relay was withdrawn, delisted or reported down. Otherwise whoever controls a directory or monitor could move users onto relays of their choosing.
- `p2p relays check` (a person's command) probes the user's relays itself and, if asked (`--directory`), compares with the latest list: "relay.example.org: unreachable from here for 3 days; delisted by directory.example.org on 2026-12-20 (reason: binding; see <ref>). Replace it with `p2p relays add --auto` and `p2p relays remove`."
- `p2p doctor` keeps reporting the user's relays from the client's own connections, as today. It doesn't contact a directory.

## 10. Sybil resistance

The main threat is one party running many relays so that many users pick them, and so learning those users' metadata: who messages them, when, how much, from which IP addresses (threat-model.md, "What each party can see"). It can't read content or forge anything.

### 10.1 What a listed relay costs

| Cost | Why it is real |
|---|---|
| A host name with a valid certificate | one per relay; a directory lists one relay per host |
| A server on a public address that passes conformance from several regions | real infrastructure, kept running |
| **30 days** of listed, passing operation before any automatic pick, for the relay and for the operator key | time can't be bought in bulk; an attack has to start early and stay up |
| ≥ 98% uptime over 30 days, measured independently by the client's own monitors | a flood of flaky relays never becomes eligible |
| Proof of work for each first submission (28 bits) | small; slows scripted submission |
| Rate limits per key and per network (R§6.2) | spreads a flood over days and keys |
| Losing all accumulated age after 7 days off the list (R§5.3) | no stockpiles of dormant aged relays |

### 10.2 What bounds the share it gets

- **ASN-first sampling with a weight cap** (R§9.4): relays inside one network add at most 4 shares, however many there are. To gain share, a party must be present in many networks.
- **Operator groups:** one key, one registrable domain, or one contact is one group. A party has to use separate keys, domains and contacts for every group, each aged 30 days.
- **One pick per group and per network** for each user: a party can be at most one of a user's relays unless it controls several groups in several networks.
- **Per-key cap:** at most 16 relays per operator key at the directory.
- **The client's own probe:** relays must work, for this client, now.

A rough illustration. Suppose a user's near set covers 40 networks with honest operators, and an attacker adds relays in 10 more networks, each with its own key, domain and contact, each aged and healthy. Each pick lands on the attacker with probability about 10/50 = 20%. With 2 picks drawn without replacement, the chance that the attacker holds at least one of the user's relays is about 36%, and holds both about 4%. That is not negligible, and we say so: one relay of a user's two sees the same incoming metadata as both, because senders deliver to every listed relay. What the attacker can't do cheaply is reach *most* users, or hold *all* of a user's relays.

### 10.3 What the directory can do, and what it can't

- **Can:** enforce rate limits and proof of work; refuse hosts in a network that is filling up; spot undeclared families by shared addresses, certificates, software fingerprints or timing, and delist them, in the log, with a public reason; publish its heuristics in its policy.
- **Can't:** know who is behind a relay; stop a patient party with many providers, domains and keys; check self-reported totals or descriptors beyond the binding.
- **Doesn't:** weight selection by reputation beyond the eligibility thresholds. A reputation that grows without bound would concentrate users on the oldest operators, who then become the most valuable targets. Age gates entry; it doesn't buy share (R§16 Q6).

### 10.4 The real answer to a well-run Sybil

A patient attacker who runs good relays for months is, to the network, a good relay operator who happens to look at metadata. No directory can tell. The remedies are the ones that reduce what *any* relay learns: RFC 0001's sealed sender (a relay no longer sees who sends to a mailbox), padding, two-hop forwarding (no one relay sees both ends) and Tor transport (relays don't see the client's IP). This RFC is designed to work with all of them, and the map shows which relays support them once they ship.

## 11. The network map

A public page at `ix-infra.com/p2p/network`, built only from public, signed data: the default directory's list, its pinned monitors' reports, and relays' published totals. Anyone can build the same page from the same files.

**It may show:**

- each listed relay: host, operator id, declared region, policy, software and protocol minor, features, pow, how long it has been listed;
- each relay's health from each monitor: up or down now, uptime over 24 hours and 30 days, latency from each monitor region, TLS and conformance results, its network (ASN);
- per relay, its published totals for past days, as buckets, labelled "self-reported";
- network-wide: the number of listed relays, operators, networks, countries and continents; and the sums of published buckets' lower bounds, labelled "at least, self-reported, from N of M relays";
- the directory's log: its size, its latest checkpoint and witnesses, and every `delist` with its reason and reference.

**It must not show:**

- anything about a user or a device: no userIds, device ids, IP addresses of clients, or counts for one user;
- anything about pairs: who talks to whom, or how much;
- anything live or finer than a day about traffic: no current connection counts, no per-hour or per-minute charts, no "messages right now";
- a geography of users: regions are where relays *say* they are, never where users are;
- which relays any user uses.

**The page itself** loads no third-party scripts, sets no cookies, runs no analytics, and is served as static files built from the list. Its server keeps no access logs with IP addresses.

## 12. Security and privacy analysis

Assumptions: relays, directories and monitors may be hostile, alone or together; peers may be hostile, as everywhere in the protocol; the user's device and client are trusted; WebPKI is trusted for what it asserts and can fail.

### 12.1 Adversaries

| Adversary | Can | Can't | Mitigation |
|---|---|---|---|
| **Malicious directory** | refuse or slow submissions; delist relays (logged, with a reason); be unavailable; see which IPs fetch its list; list relays of its own party | forge or alter a descriptor; list a relay without its host's consent; delist or reorder without a public trace; show one user a different list without `k` witnesses colluding; make clients trust its monitors; move a user off their relays | operator signatures and host binding (R§5); witnessed log and logged snapshots (R§6.3, R§6.4); union across directories (R§6.6); pinned monitors (R§7.3); no automatic switching (R§9.6) |
| **Malicious monitor** | report false uptime, latency, ASN or conformance; collude with a relay to vouch for it | move a median on its own; make a client pick a relay its own probe rejects; see anything about users (clients never contact monitors) | median of ≥ 3 pinned monitors (R§7.3); the client's own probe (R§9.3); monitors' reports kept 90 days and signed, so a lying monitor is on record |
| **Malicious relay, listed** | everything a relay can do today (threat-model.md): see metadata, drop, delay, refuse service; lie in its descriptor and totals; behave well for monitors and badly for users | read content; forge envelopes; claim another host; be picked while failing a client's probe; be picked twice for one user | the protocol's guarantees, unchanged; probes; diversity rules (R§9.4); `p2p relays check` |
| **Sybil operator** | run many relays across networks; age them; capture a share of new users (R§10.2) | capture most users cheaply; capture all of one user's relays except with low probability; skip the 30-day age | R§10 |
| **Thief of an operator key** | withdraw or alter the claims about that operator's relays until the key is replaced | move a listing to another host; change what the relay does; touch users' data | host binding: replacing the key in the well-known document unbinds everything signed under the old one (R§5.4) |
| **Domain takeover of a listed relay** | serve a new relay at the same URL, with a new operator key, to the users who already list it | inherit the old relay's age or eligibility; be picked by new users for 30 days | age per `(host, opk)` (R§5.2); monitors report the key change; users already on it are no worse off than with an unlisted relay whose domain lapsed today |
| **Network attacker** (on-path, or a state) | block the directory, mirrors or relays; see that an IP fetched a directory list | alter the list (signed, logged); forge a binding without a valid certificate | mirrors, files, Tor (R§12.4); probes skip blocked relays |
| **Attacker against the directory's network** (SSRF) | submit a descriptor whose host resolves to a private address | make the directory or a monitor connect inside its own network | the P4 resolve-time check on every fetch by directories, monitors and clients (R§5.2) |

### 12.2 Metadata: what each party learns

| Party | Learns | When |
|---|---|---|
| **A directory** | an IP address fetched the whole list, at that time | on `setup` with auto-pick, `relays add --auto`, `relays directory`, `relays check --directory`; at most once a day per client thanks to the cache |
| **A mirror** | the same | the same |
| **A monitor** | nothing about users | never contacted by clients |
| **Probed relays** | an IP address connected, received `hello` and left, without authenticating | up to 24 relays (36 with a second round), once per pick |
| **The relays picked** | what any relay learns today (§7), and no more | from then on |
| **Map visitors** | public data only | — |
| **Ix** | as operator of the default directory: the IPs that fetched its list. As operator of the monitors: nothing about users | — |

Decision 1 holds: clients report nothing. The fetch reveals an IP address that uses Peer2Peer, which is roughly what an npm or installer download already reveals. The directory's reference server keeps **no access logs with IP addresses**; it keeps daily request counters only, and its policy says so. Even so, whoever runs a directory *could* log, so the client minimises what a log could hold: one whole-file fetch, on explicit commands only.

**Totals** reveal at most a bucketed daily count per relay (R§8). A relay too small to hide anyone reads `0`.

**Listing** reveals nothing about any user: the directory doesn't know who uses which relay, and the list is the same for everyone.

### 12.3 Fingerprinting through directory fetches

- **The whole list, always.** A client never asks a directory about one relay, one region or one operator. Filtering (`--region`, exclusions) happens on the client. Otherwise the query itself would say where a user is, or which relays they are considering.
- **The same bytes for everyone.** No per-client parameters, no client version in the `User-Agent`, no cookies, no authentication. Conditional requests use the ETag everyone gets.
- **Monitors are never contacted.** Their reports come inside the list.
- **Probes don't authenticate.** A probed relay learns an IP, not an identity, and the sample of 24 is drawn at random, so the set of relays probed doesn't single out a client across picks.
- **No background fetches.** A daily or weekly refresh would turn the directory into a heartbeat of every installed client, which is telemetry by another name. That's why there is none.

### 12.4 Censorship

- **A directory that censors relays:** visible if it uses `delist` (public reason); invisible if it refuses submissions, which is why anyone can run another directory and clients can combine several (R§6.6).
- **A network that blocks the directory:** clients can use mirrors (the files verify themselves), Tor, or a list file passed along by hand (`--directory-file`). A client that can't reach any directory falls back to today's flow: the user enters a relay URL or redeems an invite.
- **A network that blocks some relays:** the client's own probe skips them, so it picks from what it can reach.
- **A directory that is offline:** it has no effect on messaging. Users keep their relays. Only new automatic picks wait.

### 12.5 Denial of service against the directory

- **Serving:** the list is a static file, cacheable by any CDN or mirror. Clients fetch it only on explicit commands, cache it for a day and use conditional requests.
- **Submissions:** proof of work for first submissions, rate limits per key, network and IP (R§6.2), a 4 KiB cap per descriptor, at most one renewal per relay per hour, at most 5,000 listed relays.
- **Verification work:** the directory verifies the signature (cheap) before any binding fetch (expensive), and makes binding fetches with total deadlines, size caps, no redirects, the P4 address check, and a global concurrency cap.
- **Log growth:** at most about 24 leaves per relay per day; with daily renewal, a few thousand leaves a day for a large network. Tiles keep it cheap to serve.
- **If the directory is down,** nothing in the message path is affected (R§12.4).

### 12.6 Open relays, abuse, legal exposure, and no web traffic

- **Open relays get strangers.** Listing a relay invites traffic from people the operator doesn't know. The protocol's defences don't change: capabilities, per-sender, per-pair and per-IP limits, source-first eviction, and holds for first contact. A directory MUST NOT list an open relay whose `hello` advertises `pow` below 16 (16 is the public-relay recipe's setting; docs/future/public-relay.md), and operators raise it under spam.
- **Relay capacity.** A listed relay must survive what listing brings. Phase 0 (R§15) requires the inbound-buffer budget (#138) before any listing; a directory MAY refuse relay software versions without it, by the software version in the binding check.
- **Abuse the relay can't see.** Relays carry only ciphertext. Abuse reports reach the operator's `contact`; what the operator can do is what docs/future/public-relay.md describes (raise pow, tighten limits, block ranges). Neither the directory nor the operator can act on content.
- **Legal exposure for operators.** A listed operator publishes a host name, a contact and a country. They hold encrypted envelopes for up to 7 days, public identity documents, device bindings and counters, and the reference relay logs no IPs or user ids at `info`. They may receive legal requests for metadata; they can hand over only what they keep, which is why the reference relay keeps so little. The directory's policy page SHOULD link operator guidance on abuse reports and legal requests, by country where possible. The append-only log is designed so a contact address can be erased on request (`redact`, R§6.3) while the log's integrity stays checkable.
- **Relays never carry web traffic.** RFC 0001 §8.1 (R-X1 to R-X5) is unchanged: a relay never opens a connection on a client's behalf, never proxies, never fetches. This RFC adds no outbound connection to the relay process: totals are fetched *from* the relay (R§8), and `p2p-relay publish` is an operator's command, run separately. A descriptor has no field for any exit, proxy or fetch feature, and conformance checks that the relay turns no frame into an outbound connection (R§7.1). This is what keeps running a listed relay cheap, safe and boring.

### 12.7 What we are honest about

- **Picking relays from a directory is trusting strangers with metadata.** Today a user chooses a relay run by someone they know. A directory pick is a relay run by someone they don't. Diversity, age and probes make a bad pick less likely and less harmful; they don't make it impossible. The pick screen says so in one line (R§9.5), and running your own relay, or a friend's, stays first class.
- **Ix's role grows.** Today Ix runs no servers in the Peer2Peer path. After this RFC, Ix runs the default directory and monitors. They stay out of the message path, are checkable (logs, witnesses, signed reports), and are replaceable (other directories, other monitors), but users who use the defaults do contact an Ix server on those commands. The README's "No data collection" section changes to say exactly that (R§13.2).
- **The first list is trust on first use.** A client with no earlier checkpoint can't check consistency with the past. Witness cosignatures from independent witnesses are what protect that first fetch.

## 13. Wire format and compatibility

### 13.1 New objects

| Object | `typ` | `kid` | Signed by | Used between | Cap |
|---|---|---|---|---|---|
| Relay descriptor | `p2p-relay-desc+jws` | `op` | operator key | operators → directories → clients, monitors | 4 KiB |
| Operator-key rotation | `p2p-relay-oprotate+jws` (two JWS, `{old, new}`) | `op` | old and new operator keys | operators → directories | 4 KiB each |
| Daily totals | `p2p-relay-totals+jws` | `op` | operator key | relays → directories, monitors, the map | 1 KiB |
| Monitor report | `p2p-relay-report+jws` (with its JSON body) | `mon` | monitor key | monitors → directories → clients | JWS 2 KiB; body 4 MiB |
| Log leaves, checkpoints, cosignatures | C2SP `tlog-tiles`, `signed-note`, `tlog-witness` | — | directory log key, witnesses | directories → clients, auditors | as R§6.4 |
| Directory descriptor, list, proof | JSON at fixed URLs (R§6.1, R§6.4) | — | covered by the log | directories → clients | 64 KiB, 8 MiB, 64 KiB |

None of these ever travels in an envelope, a relay frame or an identity document. Peers never see them.

### 13.2 What changes in existing documents

- **protocol.md:**
  - a new **§5.9 "Public relay directory"**: R§5 (descriptor and binding), R§6.3–R§6.4 (log and list verification), R§7.2 (report format), R§8 (totals format and buckets), and R§9 (client fetch rules, eligibility, probe, selection, no automatic switching), as normative text for clients that implement automatic picks. A client that doesn't implement them stays conforming;
  - **§5.8 amended:** "There is no built-in or public relay" becomes "No relay is built in. A client MAY offer relays from a public relay directory (§5.9), chosen by the user";
  - the **well-known document** (§ "Forward compatibility", "Relays") gains `operator.key` (R§5.2), `totals` (`true` when the relay serves R§8's file) and `capacity: {"accepting": true|false}` (an operator's way to stop new automatic picks without withdrawing). All optional; clients that don't know them ignore them, as they already ignore unknown fields there.
- **docs/security/threat-model.md:** "Who we defend against" gains rows for a directory and a monitor; "What each party can see" gains the directory's view (R§12.2); "Ix Infrastructure sees nothing" becomes the honest version of R§12.7.
- **README.md, "No data collection, no telemetry":** adds the directory to the list of places a client connects to ("the directories you configure, only when you run `p2p setup` with auto-pick, `p2p relays add --auto`, `p2p relays directory` or `p2p relays check --directory`: one download of the whole list"), and says Ix runs the default directory and monitors, outside the message path.
- **docs/run-a-relay.md:** a "List your relay" section (operator key, `OPERATOR_KEY`, `p2p-relay publish`, renewals, totals opt-in, what listing means); **docs/future/public-relay.md** moves out of `future/` when Phase 2 ships.
- **docs/compatibility.md:** the new well-known fields under "Relays".

### 13.3 Compatibility and rollout

Nothing here changes what peers send each other, so the two-step rollout that `dinfo` needed (docs/compatibility.md) isn't needed:

- **Older clients** never fetch a directory, never read the new well-known fields, and interoperate with listed relays exactly as with any relay. A user picked by a newer client is reached by older friends as before: their relays are ordinary relays in an ordinary identity document.
- **Older relays** keep working for their users. They can't be listed until they run software that serves `operator.key` (and, for Phase 0, has the #138 budget). The directory refuses them with `422` (binding failed, step 2).
- **New clients with older relays:** `p2p relays check` and the probe read the well-known document as today and treat a missing `operator.key` as "not listable", nothing more.
- **Every new object is new**, so no existing receiver can misread it. Within each, 3.1's rules apply: unknown fields ignored, `crit` honoured, restricting additions listed in `crit`.
- **Gating:** automatic picks are off in a client until its release ships the default directory key and monitor keys (Phase 3), and they are never the only way to get a relay.

### 13.4 Test vectors

In `packages/core/src/**/testdata`, landed with the spec PR:

- `relay-desc.json`: valid and invalid descriptors (bad signature, `exp` too far, wrong URL form, IP host, port ≠ 443, `crit` with an unknown field, a stale `seq`);
- `relay-binding.json`: well-known documents and `hello` frames that bind or don't (wrong key, wrong `relay`, a redirect);
- `relay-totals.json`: the bucket function on edge values (0, 9, 10, 19, 20, 49, 50, 99, 100, …) and totals objects;
- `relay-dir-replay.json`: leaf sequences and the expected list (withdrawal, `binding` delist cleared by a new `desc`, `abuse` delist cleared only by `relist`, a conflict, a rotation, a gap over 7 days resetting age);
- `relay-select.json`: candidate sets, probe results and a seeded random source, with the expected picks and refusals (same operator group by contact, same ASN, same /24, a near set widened, fewer picks than asked).

## 14. Alternatives considered

- **No directory at all (the status quo).** The safest for metadata: users pick relays they know. But it keeps the biggest step in getting started, and leaves volunteers' relays unfindable. This RFC keeps it fully available: the directory is one choice in `p2p setup`, never the only one.
- **A DHT or gossip-only discovery.** Relays announce themselves to each other, and clients learn the network from their own relays. No central party, but: DHTs are famously Sybil-prone (an attacker places nodes next to the keys it wants), gossip gives each client a different, unverifiable view, and both need relays to talk to each other, which adds outbound connections to every relay and a new attack surface. Clients asking "which relays exist?" of their own relays would also tell those relays they are shopping. A signed, logged, mirrored file gives the decentralisation that matters (anyone can run a directory, and lists combine) with a view everyone can check.
- **DNS-based lists** (TXT or SRV records under a project domain). Simple and cacheable, but DNS records are small, unsigned without DNSSEC, easy to equivocate per resolver, and carry no history. Clients' resolvers would also see each lookup. A static file has none of these limits, and DNS stays available as a way to *find* a mirror.
- **A Tor-like consensus** (a fixed set of directory authorities that vote hourly on a signed consensus, with bandwidth weights). Strong and well studied, but it needs a small, stable group of independent authorities who run servers in lockstep, which a young project doesn't have, and it is built for a network where every client uses every relay as a path. Here each user picks 2 mailboxes and keeps them. A witnessed log gives the property we need most (no split views) with one operator plus independent witnesses, and leaves room for a consensus of several directories later.
- **Ranking by reputation or self-reported capacity** (as Tor weights by bandwidth). Self-reported numbers can be inflated; measured ones favour big operators. Both concentrate users. Eligibility thresholds plus random choice spread them.
- **The fastest relay wins.** Best latency, and easiest for an attacker to game by co-locating with its targets (R§9.4).
- **Directories that sign each descriptor** (a CA model). The directory would vouch for relays it can't vet, and could re-sign a changed descriptor silently. Here operators sign, hosts confirm, and the directory only orders.
- **Clients send health reports back** ("relay X failed for me"). Better data, but it is telemetry, which D1 rules out.
- **Relays push totals to the directory.** Simpler to collect, but it gives the relay process an outbound connection and a reason to hold credentials. Pulling a static file keeps relays inbound-only.

## 15. Phases

Each phase lands its own spec text first (GOVERNANCE.md, step 4).

| Phase | What | Needs |
|---|---|---|
| **0. Capacity prerequisites** | **#138** (a global inbound-buffer budget) fixed and released: no directory lists a relay before it. Strongly recommended before Phase 3: #139 (cheaper unseen certificates, so a listed relay survives a reconnect storm), #140 (group commit), #141 (native Ed25519 for large envelopes; duty-cycled expiry). Published capacity numbers (docs/relay-capacity.md, #137) re-measured on the release that ships #138, and a recommended minimum size for a listed relay | relay releases |
| **1. Spec and operator side** | Accept this RFC; spec PR (R§13.2) with test vectors (R§13.4). Relay: `OPERATOR_KEY`, `operator.key`, `capacity`, the totals endpoint (opt-in, `TOTALS=1`). `p2p-relay publish` (create key, sign, submit, renew, withdraw, rotate) | nothing new for clients |
| **2. Directory, monitors, map** | The reference directory (open source: submission, log in `tlog-tiles`, list and proof, policy page). Ix runs the default directory with at least one independent witness, and monitors in at least three regions. The network map (R§11). Relays can be listed and seen; **no client picks automatically yet** | Phase 0 and 1 |
| **3. Automatic picks, opt-in** | After at least 30 days of monitor history: `p2p relays add --auto`, `p2p relays directory`, `p2p relays check`; the default directory and monitor keys ship in the client; the README and threat-model changes. Automatic picks are enabled only while the network can meet the diversity rules (R§16 Q7) | Phase 2 + 30 days |
| **4. In `p2p setup`** | "Pick relays for me" as a setup choice, offered first to users with no relay and no invite (R§9.5). `p2p join` with no identity and no default relays offers it too, instead of depending on the code's relay alone | Phase 3 proven in use |
| **5. More directories and monitors** | Several directories in clients by default, mirrors, `--directory-file`, Tor fetches, independent monitors in the default list, `k = 2` witnesses. The map shows RFC 0001 features per relay as they ship | community operators |

## 16. Open questions

For maintainers:

1. **How many relays by default?** This RFC proposes **2**, with 3 on request: every extra relay is another operator who sees the user's incoming metadata, and two independent ones already survive an outage (R§9.4). The epic says 2–3. Should it be 3 for availability?
2. **Eligibility thresholds.** 30 days of age for the relay and for the operator key, 98% uptime over 30 days and 95% over 24 hours, 3 monitors (R§9.2). Too strict for a young network, or too loose against a patient attacker? Should the operator key's age need more (90 days) than the relay's?
3. **Witnesses at launch.** As for RFC 0004's registrar: `k = 1` is weak against a directory colluding with its one witness. Is `k = 2`, from operators independent of Ix and of each other, required before Phase 3 enables automatic picks?
4. **Independent monitors.** D3 says Ix runs the monitors. Should the client's default monitor list require at least one monitor run by someone other than Ix before Phase 3, so the median isn't one party's word?
5. **Members-only relays in the directory.** Listing them shows their health on the map but never makes them automatic picks. Is that useful, or should the directory list only open relays?
6. **Operator identity.** Should descriptors carry optional proofs (a `dns` or `web` handle under RFC 0004) shown on the map? And should reputation (age, history) ever weight selection, beyond the eligibility gate? This RFC says no (R§10.3).
7. **Bootstrapping.** With few operators, the diversity rules can't be met. This RFC proposes that automatic picks are enabled only when the eligible set has at least **8 operator groups in at least 5 networks**; until then, `--auto` says so and the user picks by hand from `p2p relays directory`. Is that the right bar? Should Ix run any relays itself during bootstrap, under the same caps as everyone else, or does D3 rule that out?
8. **Delisting policy.** What may the default directory delist for, beyond binding failures and conflicts: known-vulnerable software versions, failing conformance for a week, credible reports of a Sybil family? Who decides, how is it appealed, and where is that written down?
9. **Totals buckets.** The 1–2–5 series with a floor of 10 (R§8). Is a floor of 10 enough, or should small relays' totals start at 50?
10. **Fetches from the user's own relays.** Should a relay MAY serve a mirror of the default directory's list, so that clients that already have relays don't contact the directory at all? It costs operators a cron job that downloads the list, which is an outbound connection, even if not from the relay process.

## 17. References

- protocol.md §1 (signed objects), §5.1 (canonical relay URL), §5.2 (`hello`, review H5), §5.4 (limits), §5.5 (proof of work), §5.8 (multiple relays), §7 (what relays see), "Forward compatibility (protocol 3.1)", P4 (the public-unicast address check).
- docs/compatibility.md ("Relays"); docs/security/threat-model.md; docs/run-a-relay.md ("Discovery", "Choosing limits"); docs/future/public-relay.md; docs/roadmap.md ("Relays", "Metadata privacy"); docs/relay-capacity.md and #137–#141; GOVERNANCE.md (RFC process).
- RFC 0001: metadata privacy and optional Tor transport (§6.5 same-operator rules, §7 Tor, §8.1 relays never act as exits).
- RFC 0004: handles (R§6.4.1 the witnessed log; R§6.4.3 log verification by clients).
- C2SP `tlog-tiles`, `signed-note`, `tlog-checkpoint`, `tlog-witness`; RFC 6962 / RFC 9162 (Certificate Transparency).
- RFC 8615 (well-known URIs); ISO 3166-1 (country codes); the Public Suffix List.
- Tor's directory protocol (dir-spec) and path selection (path-spec: families, `/16` rules, guards); Tor Metrics (aggregated, privacy-preserving relay statistics).
