# Concord Event Examples

**Non-normative.** One example per event kind in the frozen registry (CORD-02, Appendix B). The CORD documents are the source of truth; if an example here disagrees with a CORD, the CORD wins.

Conventions used throughout:

- `<angle brackets>` are placeholders. Keys, ids, and hashes are lowercase hex (x-only pubkeys and ids are 32 bytes / 64 hex chars) unless noted.
- `nip44_encrypt(key, {...})` stands for the NIP-44 ciphertext of the serialized inner event — shown structurally so the nesting is readable.
- Rumors (the innermost events) are **unsigned** and carry no `sig`; the seal carries the author's real signature (CORD-01).
- `["ms", "<0..999>"]` is the sub-second remainder; true event time is `created_at * 1000 + ms` (CORD-02 §4).
- Examples are illustrative, not verifiable test vectors: ids, signatures, and derived addresses are placeholders, not real derivations.

## Contents

| Kind | Function | Example |
|---|---|---|
| 1059 | Gift wrap (durable envelope) | [§1.1](#11-kind-1059--the-wrap-encrypted-seal) |
| 20013 | Encrypted seal | [§1.1](#11-kind-1059--the-wrap-encrypted-seal) |
| 20014 | Plaintext seal (Control Plane) | [§1.2](#12-kind-20014--the-plaintext-seal) |
| 21059 | Ephemeral gift wrap | [§1.3](#13-kind-21059--the-ephemeral-wrap) |
| 9 | Message | [§2.1](#21-kind-9--message) |
| 1111 | Threaded reply | [§2.2](#22-kind-1111--threaded-reply) |
| 7 | Reaction | [§2.3](#23-kind-7--reaction) |
| 5 | Delete | [§2.4](#24-kind-5--delete) |
| 3302 | Edit | [§2.5](#25-kind-3302--edit) |
| 3310 | WebXDC peer signal | [§2.6](#26-kind-3310--webxdc-peer-signal) |
| 23311 | Typing indicator (ephemeral) | [§2.7](#27-kind-23311--typing-indicator) |
| 23313 | Voice presence (ephemeral) | [§2.8](#28-kind-23313--voice-presence) |
| 3306 | Join / Leave | [§3.1](#31-kind-3306--join--leave) |
| 3309 | Kick | [§3.2](#32-kind-3309--kick) |
| 3312 | Guestbook snapshot | [§3.3](#33-kind-3312--guestbook-snapshot) |
| 3308 | Control edition (per `vsk`) | [§4](#4-control-plane--kind-3308-editions) |
| 3303 | Rekey blobs | [§5](#5-rekeys--kind-3303) |
| 33301 | Public invite bundle | [§6.1](#61-kind-33301--public-invite-bundle) |
| 13302 | Community List | [§6.2](#62-kind-13302--community-list) |
| 13303 | Invite List | [§6.3](#63-kind-13303--invite-list) |
| 3313 | Direct invite (standard NIP-59 wrap) | [§7](#7-kind-3313--direct-invite) |

Retired kinds (`3300, 3301, 3304, 3305, 3307, 3311, 23308`) have no examples: their numbers are burned, never reused (CORD-02, Appendix B).

## 1. The envelope

Every durable plane event is the same three-layer shape (CORD-01): a kind `1059` **wrap** signed by the plane's derived stream key, containing a **seal** signed by the author's real key, containing the unsigned **rumor** that carries the functional kind. Sections 2–5 show only rumors; each rides inside this envelope at its plane's address.

### 1.1 Kind 1059 — the wrap, encrypted seal

Chat, Guestbook, and rekey planes use the **encrypted seal** (kind `20013`): the rumor is NIP-44-encrypted *again* inside the already-encrypted wrap, so it can never be lifted out as a standalone public event (CORD-02 §5).

Because the wrap reverses NIP-59 (fixed author, ephemeral `p`), delivery depends on relays **not** enforcing NIP-59's optional `p`-tag guard ("relays SHOULD only serve kind 1059 events intended for the marked recipient"): members subscribe by the stream author, and nobody is the random `p`. Communities must choose relays accordingly.

```jsonc
{
  "id": "<wrap id>",
  "kind": 1059,
  "pubkey": "<plane's stream pubkey>",            // e.g. channel_pk, guestbook_pk (CORD-02 §4)
  "content": nip44_encrypt(conv_key, {            // conv_key = NIP-44 self-ECDH of the stream key
    "id": "<seal id>",
    "kind": 20013,                                // encrypted seal
    "pubkey": "<author's real pubkey>",
    "content": nip44_encrypt(conv_key, {
      "id": "<rumor id>",
      "kind": 9,                                  // the functional kind (any §2–§5 rumor)
      "pubkey": "<author's real pubkey>",
      "content": "Hey chat!",
      "tags": [
        ["channel", "<channel_id>"],
        ["epoch", "0"],
        ["ms", "417"]
      ],
      "created_at": 1686840217
    }),
    "tags": [],
    "created_at": 1686840217,
    "sig": "<author's real signature>"
  }),
  "tags": [
    ["p", "<random ephemeral pubkey>"]            // ephemeral "p", fixed author — NIP-59 reversed (CORD-01).
                                                  // Keep this key's secret if you want to NIP-09-delete the wrap later (CORD-01).
  ],
  "created_at": 1686840217,
  "sig": "<stream key signature>"
}
```

### 1.2 Kind 20014 — the plaintext seal

The Control Plane **only** (CORD-02 §5). Same wrap, but the seal's `content` holds the rumor's serialized JSON string rather than ciphertext (byte-verbatim, CORD-01), so a compaction can re-wrap the signed edition into a new epoch with the signature intact (CORD-06). See §4 for the full Control edition example inside this seal.

```jsonc
{
  "kind": 1059,
  "pubkey": "<control_pk>",
  "content": nip44_encrypt(conv_key, {
    "id": "<seal id>",
    "kind": 20014,                                // plaintext seal
    "pubkey": "<actor's real pubkey>",
    "content": json_stringify({ /* the kind 3308 rumor, §4 */ }),  // the rumor's serialized JSON string, not a ciphertext
    "tags": [],
    "created_at": 1686840217,
    "sig": "<actor's real signature>"
  }),
  "tags": [ ["p", "<random ephemeral pubkey>"] ],
  "created_at": 1686840217,
  "sig": "<control stream signature>"
}
```

### 1.3 Kind 21059 — the ephemeral wrap

Identical structure to `1059`, but relays MUST NOT store it: broadcast to live subscribers and gone. Used only for the typing indicator (§2.7).

```jsonc
{
  "kind": 21059,
  "pubkey": "<channel_pk>",
  "content": nip44_encrypt(conv_key, { /* kind 20013 seal around a kind 23311 or 23313 rumor, §2.7–2.8 */ }),
  "tags": [ ["p", "<random ephemeral pubkey>"] ],
  "created_at": 1686840217,
  "sig": "<channel stream signature>"
}
```

## 2. Chat Plane rumors

All Chat rumors ride an encrypted seal (§1.1) at the Channel's address, and MUST commit `["channel", <channel_id>]` and `["epoch", <n>]` inside the author-signed rumor; a receiver checks both against the key that opened the wrap and drops a mismatch (CORD-03 §3).

### 2.1 Kind 9 — Message

NIP-C7 shape: the `content` is the message text. (Not NIP-29, whose messages require an `h` tag and whose kind 9 definition has since been dropped; the registry assigns kind 9 to NIP-C7.)

```jsonc
{
  "id": "<rumor id>",
  "kind": 9,
  "pubkey": "<author>",
  "content": "Hey chat!",
  "tags": [
    ["channel", "<channel_id>"],
    ["epoch", "0"],
    ["ms", "417"]
  ],
  "created_at": 1686840217
}
```

An **inline quote** embeds another message in the timeline with a `q` tag (NIP-C7), citing the quoted message's *rumor* id (never the outer wrap's, which differs per re-wrap). It stays a kind 9 and renders as an ordinary timeline row that happens to carry a quoted card:

```jsonc
{
  "kind": 9,
  "pubkey": "<author>",
  "content": "Welcome!",
  "tags": [
    ["channel", "<channel_id>"],
    ["epoch", "0"],
    ["ms", "902"],
    ["q", "<quoted message rumor id>", "", "<quoted author>"]
  ],
  "created_at": 1686840304
}
```

### 2.2 Kind 1111 — Threaded reply

A **threaded reply** is a distinct action from an inline quote: it lives in a thread hanging off its root, not as a top-level timeline row. It is a NIP-22 comment (kind `1111`), not a kind 9 — reusing `q` for this would conflate "quote this inline" with "reply in a thread". Uppercase `K`/`E`/`P` pin the immutable *thread root*; lowercase `k`/`e`/`p` pin the *immediate parent*. All ids are *rumor* ids (never the outer wrap's). When the parent is itself a reply, its uppercase root tags are inherited verbatim, so the root stays stable at any nesting depth:

```jsonc
{
  "kind": 1111,
  "pubkey": "<author>",
  "content": "Replying in the thread!",
  "tags": [
    ["channel", "<channel_id>"],
    ["epoch", "0"],
    ["ms", "744"],
    ["K", "9"],
    ["E", "<thread root rumor id>", "", "<root author>"],
    ["P", "<root author>"],
    ["k", "9"],
    ["e", "<immediate parent rumor id>", "", "<parent author>"],
    ["p", "<parent author>"]
  ],
  "created_at": 1686840360
}
```

Reactions, edits, and deletes target a threaded reply exactly as they target a kind-9 message (by its rumor id); the `k` tag they carry names the target's kind (`1111` for a reply, `9` for a message).

### 2.3 Kind 7 — Reaction

NIP-25 shape: `content` is the reaction (`"+"`, an emoji, …), tags name the reacted-to message, its author, and its kind.

```jsonc
{
  "kind": 7,
  "pubkey": "<reactor>",
  "content": "🔥",
  "tags": [
    ["channel", "<channel_id>"],
    ["epoch", "0"],
    ["ms", "112"],
    ["e", "<message rumor id>"],
    ["p", "<message author>"],
    ["k", "9"]
  ],
  "created_at": 1686840350
}
```

### 2.4 Kind 5 — Delete

NIP-09 shape: `e` tags name the author's own rumors to delete, `k` their kind, `content` an optional reason. A member's delete of their own past message is honored always — even after Dissolution (CORD-02 §9).

Note this delete names a *rumor* id relays never saw, so it is semantic **within the plane only** — members stop rendering the message, but the wrap ciphertext stays on relays. Scrubbing the ciphertext itself is a separate, best-effort NIP-09 delete of the wrap by its `p` tag (CORD-01), possible only if the publishing client kept the ephemeral key.

```jsonc
{
  "kind": 5,
  "pubkey": "<author>",
  "content": "",
  "tags": [
    ["channel", "<channel_id>"],
    ["epoch", "0"],
    ["ms", "533"],
    ["e", "<own message rumor id>"],
    ["k", "9"]
  ],
  "created_at": 1686841000
}
```

### 2.5 Kind 3302 — Edit

The CORDs register the kind but don't yet pin its fields; this shape is illustrative. The `e` tag names the author's own message being edited, `content` the replacement text.

```jsonc
{
  "kind": 3302,
  "pubkey": "<author>",
  "content": "Hey chat! (fixed the typo)",
  "tags": [
    ["channel", "<channel_id>"],
    ["epoch", "0"],
    ["ms", "781"],
    ["e", "<own message rumor id>"]
  ],
  "created_at": 1686840610
}
```

### 2.6 Kind 3310 — WebXDC peer signal

Realtime peer signaling for WebXDC apps. The CORDs register the kind but don't yet pin its payload; `content` is the app-level payload, opaque to the protocol.

```jsonc
{
  "kind": 3310,
  "pubkey": "<author>",
  "content": "<app payload>",
  "tags": [
    ["channel", "<channel_id>"],
    ["epoch", "0"],
    ["ms", "266"]
  ],
  "created_at": 1686840700
}
```

### 2.7 Kind 23311 — Typing indicator

An **ephemeral** action: same seal-and-rumor shape at the same Channel address, but the outer wrap is kind `21059` (§1.3) and the rumor kind is ephemeral-range too, so relays never store any layer of it. Presence of the event is the signal; the rumor carries nothing.

```jsonc
{
  "kind": 23311,
  "pubkey": "<author>",
  "content": "",
  "tags": [
    ["channel", "<channel_id>"],
    ["epoch", "0"],
    ["ms", "45"]
  ],
  "created_at": 1686840216
}
```

### 2.8 Kind 23313 — Voice presence

Ephemeral like the typing indicator (`21059` wrap, §1.3): call heartbeats are realtime-only, nothing worth storing. The `content` is the verb; a `joined` repeats every 30 seconds carrying the broker-assigned SFU identity and the broker origin, goes stale after 90 seconds (three missed heartbeats), and a `left` omits both (CORD-07 §4).

```jsonc
// Joined (also the heartbeat)
{
  "kind": 23313,
  "pubkey": "<member>",
  "content": "joined",
  "tags": [
    ["channel", "<channel_id>"],
    ["epoch", "0"],
    ["identity", "<SFU identity>"],
    ["broker", "https://broker.example"],
    ["ms", "417"]
  ],
  "created_at": 1686840217
}

// Left (best-effort; a missed one heals by staleness)
{
  "kind": 23313,
  "pubkey": "<member>",
  "content": "left",
  "tags": [
    ["channel", "<channel_id>"],
    ["epoch", "0"],
    ["ms", "902"]
  ],
  "created_at": 1686840305
}
```

## 3. Guestbook Plane rumors

Encrypted seals (§1.1) at `guestbook_pk` (CORD-02 §5). The Guestbook coalesces flat — one final state per npub, latest wins by millisecond time, ties broken by the lower rumor id.

### 3.1 Kind 3306 — Join / Leave

Self-signed; the `content` is the verb. A Join MAY carry invite attribution echoed from the bundle (CORD-05 §1).

```jsonc
// Join, with optional invite attribution
{
  "kind": 3306,
  "pubkey": "<member>",
  "content": "join",
  "tags": [
    ["ms", "128"],
    ["invite", "<creator pubkey>", "Reddit"]      // optional, Joins only
  ],
  "created_at": 1719800000
}

// Leave
{
  "kind": 3306,
  "pubkey": "<member>",
  "content": "leave",
  "tags": [ ["ms", "660"] ],
  "created_at": 1722400000
}
```

### 3.2 Kind 3309 — Kick

Admin-signed, names its target, and cites the Grant it acts under (the `vac`, CORD-04 §5). Honored only if the signer holds `KICK` and strictly outranks the target.

```jsonc
{
  "kind": 3309,
  "pubkey": "<admin>",
  "content": "",
  "tags": [
    ["ms", "301"],
    ["p", "<target pubkey>"],
    ["vac", "<grant eid>", "<grant version>", "<grant edition hash>"]
  ],
  "created_at": 1722410000
}
```

### 3.3 Kind 3312 — Guestbook snapshot

Refounder-signed, seeding the new epoch's Guestbook after a Refounding (CORD-02 §5). Present members only, chunked at 400 per event; all `n` chunks share one snapshot id and one timestamp.

```jsonc
{
  "kind": 3312,
  "pubkey": "<refounder>",
  "content": "[\"<member pubkey>\", \"<member pubkey>\", \"<member pubkey>\"]",
  "tags": [
    ["ms", "0"],
    ["snap", "<snapshot id>", "1", "2"]           // chunk 1 of 2
  ],
  "created_at": 1722500000
}
```

## 4. Control Plane — kind 3308 editions

Every authority action is a kind `3308` **edition** rumor inside a **plaintext seal** (§1.2) at `control_pk`. The tags carry the edition machinery (CORD-04 §1); the `content` is the entity's new state as JSON, its structure selected by `vsk`.

The common frame:

```jsonc
{
  "kind": 3308,
  "pubkey": "<actor's real pubkey>",
  "content": "<the entity's new state, per-vsk below, as a JSON string>",
  "tags": [
    ["vsk", "1"],                                 // entity type (registry below)
    ["eid", "<entity id, 32-byte hex>"],          // the stable coordinate
    ["ev",  "4"],                                 // this edition's version, climbs from 1
    ["ep",  "<prev edition hash>"],               // chain link, absent on the first edition
    ["vac", "<grant eid>", "<grant version>", "<grant edition hash>"]  // absent when the owner acts
  ],
  "created_at": 1686840217
}
```

Per-`vsk` `content` payloads:

### vsk 0 — Community metadata (CORD-02 §6)

`eid` = the `community_id`. Gated by `MANAGE_METADATA`.

```jsonc
{
  "name": "Vector",
  "description": "Private messaging, no compromises.",
  "relays": ["wss://jskitty.com/nostr", "wss://asia.vectorapp.io/nostr"],
  "icon":   { "url": "https://blossom.example/…", "key": "<hex>", "nonce": "<hex>", "hash": "<sha256 hex>" },
  "banner": { "url": "https://blossom.example/…", "key": "<hex>", "nonce": "<hex>", "hash": "<sha256 hex>" },
  "custom": { "rules": "Be excellent to each other." }
}
```

### vsk 1 — Role (CORD-04 §2)

`eid` = the `role_id`, random 32 bytes minted at creation. Gated by `MANAGE_ROLES`.

```jsonc
{
  "role_id": "<role_id hex>",
  "name": "Moderator",
  "position": 2,
  "permissions": "40",                            // decimal string: 1<<3 KICK | 1<<5 MANAGE_MESSAGES
  "scope": { "kind": "server" },                  // or {"kind":"channel","channel_id":"<hex>"}
  "color": 15158332
}
```

### vsk 2 — Channel metadata (CORD-03 §2)

`eid` = the `channel_id`. Gated by `MANAGE_CHANNELS`. Every Channel is callable (CORD-07); there is no per-Channel voice flag.

```jsonc
{ "name": "general", "private": false }
{ "name": "lounge",  "private": false }
```

A deletion is an edition setting the terminal flag:

```jsonc
{ "name": "general", "private": false, "deleted": true }
```

### vsk 3 — Grant (CORD-04 §2)

`eid` = `grant_locator(community_id, member)` (CORD-02 A.6). Honored only if the signer outranks every Role handed out; empty `role_ids` is a revoke.

```jsonc
{ "member": "<member pubkey>", "role_ids": ["<role_id hex>", "<role_id hex>"] }
```

### vsk 4 — Banlist (CORD-04 §4)

`eid` = `banlist_locator(community_id)` (CORD-02 A.6). The whole list, replaced entire on every edit; signer must hold `BAN`.

```jsonc
["<banned pubkey>", "<banned pubkey>"]
```

### vsk 8 — Invite-link registry (CORD-05 §5)

`eid` = `invite_links_locator(community_id, creator)` (CORD-02 A.6). Locators only, never tokens or URLs; honored while its author holds `CREATE_INVITE`.

```jsonc
["<link_signer pubkey hex>", "<link_signer pubkey hex>"]
```

### vsk 10 — Dissolved tombstone (CORD-02 §9)

Owner-signed, chainless, exempt from version discipline — published at `dissolved_pk`, not the Control Plane address. Presence of one valid owner-signed edition *is* the state.

```jsonc
{
  "kind": 3308,
  "pubkey": "<owner>",
  "content": "",
  "tags": [
    ["vsk", "10"],
    ["eid", "0000000000000000000000000000000000000000000000000000000000000000"]
    // chainless: no ev, no ep, no vac
  ],
  "created_at": 1725000000
}
```

Remaining `vsk` values carry no edition: `5` is reserved, `6`/`9` are claimed by the addressable invite marker (§6.1), `7` is retired.

## 5. Rekeys — kind 3303

Delivered at a **rekey address** derived from the *prior* secret (CORD-06 §2), wrapped and encrypted-sealed like any stream event. The seal's npub is the Rotator, whose authority a receiver verifies before accepting anything.

```jsonc
{
  "kind": 3303,
  "pubkey": "<rotator's real pubkey>",
  "content": "[ {\"locator\": \"<hex>\", \"wrapped\": \"<base64>\"}, {\"locator\": \"<hex>\", \"wrapped\": \"<base64>\"} ]",
  "tags": [
    ["scope",      "<channel_id hex>"],           // all-zero hex = the community_root (a Refounding)
    ["newepoch",   "3"],
    ["prevepoch",  "2"],
    ["prevcommit", "<epoch-key commitment hex, CORD-02 A.5>"],
    ["chunk",      "1", "2"]                      // this event is chunk 1 of 2 for the rotation
  ],
  "created_at": 1722500000
}
```

Each `wrapped` plaintext is exactly 72 bytes — `scope_id[32] ‖ epoch_be[8] ‖ new_key[32]` — NIP-44-encrypted under the Rotator↔recipient pairwise key; the recipient finds their blob by computing their `locator` (CORD-06 §2) and verifies the inner scope and epoch against the tags before accepting the key.

## 6. Outside the wrap

Three kinds relays see bare, signed by ordinary (or per-link) keys.

### 6.1 Kind 33301 — public invite bundle (CORD-05 §2)

Addressable, authored by the link's dedicated `link_signer` keypair with an empty `d` identifier — the coordinate `(33301, link_signer, "")` is exactly what the link's naddr names. The `vsk` tag marks it live (`6`) or a revocation tombstone (`9`).

The guard is the coordinate itself: a squatter's event is a different author, hence a different coordinate, and never matches the fetcher's filter. Since the `link_signer` secret lives only in the creator's Invite List (CORD-05 §4), a link-holder can preview and join but can never re-post, replace, or tombstone the bundle. And a hostile bundle can't smuggle a false owner regardless — the `community_id` self-certifies (CORD-05 §1).

```jsonc
// live bundle
{
  "kind": 33301,
  "pubkey": "<link_signer pubkey>",
  "content": "<nip44_encrypt(bundle_key, bundle)>",
  "tags": [
    ["d", ""],
    ["vsk", "6"]
  ],
  "created_at": 1719800000,
  "sig": "<link_signer signature>"
}
```

The encrypted bundle's plaintext (CORD-05 §1):

```jsonc
{
  "community_id": "<hex>",
  "owner": "<owner pubkey>",
  "owner_salt": "<hex>",                          // verify: community_id == sha256("concord/community" || owner || salt)
  "community_root": "<hex>",
  "root_epoch": 0,
  "channels": [
    { "id": "<channel_id>", "key": "<hex>", "epoch": 1, "name": "testers" }
  ],
  "relays": ["wss://jskitty.com/nostr", "wss://relay.ditto.pub"],
  "name": "Vector",
  "icon": { "url": "https://blossom.example/…", "key": "<hex>", "nonce": "<hex>", "hash": "<sha256 hex>" },
  "expires_at": 1735689600000,                    // optional, unix ms
  "creator_npub": "<creator pubkey>",             // optional attribution
  "label": "Reddit"                               // optional attribution
}
```

Revoking the link re-posts the same coordinate as a tombstone:

```jsonc
{
  "kind": 33301,
  "pubkey": "<link_signer pubkey>",
  "content": "",
  "tags": [
    ["d", ""],
    ["vsk", "9"]
  ],
  "created_at": 1722400000,
  "sig": "<link_signer signature>"
}
```

### 6.2 Kind 13302 — Community List (CORD-02 §8)

Replaceable, one per user, signed by their real key, NIP-44-encrypted to self. A client convenience, never Community state.

```jsonc
{
  "kind": 13302,
  "pubkey": "<member's real pubkey>",
  "content": "<nip44_encrypt(self, list)>",
  "tags": [],
  "created_at": 1722400000,
  "sig": "<member's real signature>"
}
```

The encrypted list's plaintext:

```jsonc
{
  "entries": [
    {
      "community_id": "<hex>",
      "seed":    { /* join material at the earliest epoch held — only ever moves backward on merge */ },
      "current": { /* join material at the freshest epoch — replaced on every Refounding or rename */ },
      "added_at": 1719800000000                   // ms
    }
  ],
  "tombstones": [
    { "community_id": "<hex>", "removed_at": 1722400000000 }
  ]
}
```

Join material is the bundle's membership subset: `community_id, owner, owner_salt, community_root, root_epoch, channels, relays, name` — never the icon, never the link fields.

### 6.3 Kind 13303 — Invite List (CORD-05 §4)

Replaceable, one per user, signed by their real key, NIP-44-encrypted to self: the creator's private bookkeeping for minted links.

```jsonc
{
  "kind": 13303,
  "pubkey": "<creator's real pubkey>",
  "content": "<nip44_encrypt(self, list)>",
  "tags": [],
  "created_at": 1722400000,
  "sig": "<creator's real signature>"
}
```

The encrypted list's plaintext:

```jsonc
{
  "entries": [
    {
      "token": "<hex>",                           // the link's unlock secret AND its merge key
      "signer_sk": "<hex>",                       // the link_signer secret (CORD-05 §2)
      "community_id": "<hex>",
      "url": "https://vectorapp.io/invite/<naddr>#<fragment>",
      "label": "Reddit",                          // optional
      "created_at": 1719800000,
      "expires_at": 1722400000                    // optional
    }
  ],
  "tombstones": [
    { "token": "<hex>", "community_id": "<hex>" }
  ]
}
```

## 7. Kind 3313 — Direct invite

The one event riding a **standard** NIP-59 giftwrap (CORD-05 §6): ephemeral wrap author, the recipient in the `p` tag, a kind `13` seal — not the reversed stream wrap of §1 — plus the outer `["k", "3313"]` that makes invites indexable. A recipient fetches exactly their invites with `{"kinds":[1059], "#p":["<me>"], "#k":["3313"]}`, no bulk decryption of their giftwrap inbox required. The outer tag is an unsigned hint; the rumor's kind is the authority.

The rumor carries the §6.1 `CommunityInvite` bundle itself as its content — no coordinate, no token, nothing to fetch — validated exactly as a fetched bundle: the self-certifying `community_id`, the CORD-05 §1 bounds, `expires_at`. It is a key handoff, not a standing door: unrevocable once landed, absent from the Registry, and it never flips the Community Public (CORD-05 §6). Nothing happens on receipt — no relay connection, no icon fetch, no Join — until the user accepts.

```jsonc
{
  "id": "<wrap id>",
  "kind": 1059,
  "pubkey": "<ephemeral pubkey, single-use>",
  "content": nip44_encrypt(ephemeral↔recipient, {
    "id": "<seal id>",
    "kind": 13,                                   // standard NIP-59 seal
    "pubkey": "<inviter's real pubkey>",
    "content": nip44_encrypt(inviter↔recipient, {
      "id": "<rumor id>",
      "kind": 3313,
      "pubkey": "<inviter's real pubkey>",
      "content": json_stringify({ /* the CommunityInvite bundle, §6.1 */ }),
      "tags": [],
      "created_at": 1719800000
    }),
    "tags": [],
    "created_at": 1719764213,                     // NIP-59: tweaked into the past
    "sig": "<inviter's real signature>"
  }),
  "tags": [
    ["p", "<recipient pubkey>"],                  // classic NIP-59: fixed recipient, ephemeral author
    ["k", "3313"],                                // the index hint (CORD-05 §6)
    ["expiration", "1735689600"]                  // optional NIP-40, matching the bundle's expires_at
  ],
  "created_at": 1719731502,                       // NIP-59: tweaked into the past
  "sig": "<ephemeral key signature>"
}
```

---

## 8. Sovr extensions (CORD-08–12, draft)

Non-normative examples for this fork's extension kinds. Same conventions as
above. Content Plane rumors ride **plaintext seals** (kind 20014, CORD-09 §2);
the Profile Plane rides **encrypted seals** (20013, CORD-12 §1).

### 8.1 Kind 30023 — Post (Content Plane)

```jsonc
{ "kind": 30023, "pubkey": "<author>",
  "content": "## Spring planting\nMarkdown body…",
  "tags": [
    ["d", "<post id, 32-byte hex>"],       // identity = (author, d); republish to revise
    ["title", "Spring Planting Guide"],
    ["t", "planting"],
    ["channel", "<channel_id>"], ["epoch", "0"], ["ms", "412"]
  ],
  "created_at": 1770000000 }
```

### 8.2 Kind 3314 — Document edition (Content Plane)

```jsonc
{ "kind": 3314, "pubkey": "<editor>",
  "content": "# Handbook\nThe current full text…",   // always text, never JSON
  "tags": [
    ["eid", "<doc id, 32-byte hex>"],
    ["ev", "7"],
    ["ep", "<prev edition hash — editionHash under concord/v1/content-edition>"],
    ["title", "Handbook"],
    // ["deleted"],                        // terminal deletion rides a tag
    ["channel", "<channel_id>"], ["epoch", "0"], ["ms", "9"]
  ],
  "created_at": 1770000001 }
```

### 8.3 Kinds 1068 / 1018 — Poll and vote (Content Plane)

```jsonc
{ "kind": 1068, "pubkey": "<author>", "content": "Pizza on Friday?",
  "tags": [ ["option", "y", "Yes"], ["option", "n", "No"],
            ["endsAt", "1770086400"],
            ["channel", "<channel_id>"], ["epoch", "0"], ["ms", "0"] ],
  "created_at": 1770000002 }

{ "kind": 1018, "pubkey": "<voter>", "content": "",
  "tags": [ ["e", "<poll rumor id>"], ["response", "y"],
            ["channel", "<channel_id>"], ["epoch", "0"], ["ms", "1"] ],
  "created_at": 1770000003 }
```

### 8.4 Kinds 31923 / 31925 — Calendar entry and RSVP (Content Plane)

```jsonc
{ "kind": 31923, "pubkey": "<host>", "content": "Bring seedlings.",
  "tags": [ ["d", "<entry id, 32-byte hex>"], ["title", "Community meetup"],
            ["start", "1770100000"], ["end", "1770107200"], ["location", "The greenhouse"],
            ["channel", "<channel_id>"], ["epoch", "0"], ["ms", "5"] ],
  "created_at": 1770000004 }

{ "kind": 31925, "pubkey": "<guest>", "content": "",
  "tags": [ ["a", "31923:<host>:<entry id>"],   // keys on (author, d): survives entry edits
            ["status", "accepted"],
            ["channel", "<channel_id>"], ["epoch", "0"], ["ms", "6"] ],
  "created_at": 1770000005 }
```

### 8.5 Kind 3315 — Approval (CORD-10 §3, rides its target's plane)

```jsonc
{ "kind": 3315, "pubkey": "<moderator>",
  "content": "",                           // or "revoke"
  "tags": [ ["e", "<target rumor id>"], ["k", "30023"],
            ["channel", "<channel_id>"], ["epoch", "0"], ["ms", "7"] ],
  "created_at": 1770000006 }
```

### 8.6 Kind 3308 editions — the Sovr vsk claims (Control Plane)

```jsonc
// vsk 11 — ChannelOrder; eid = hkdf(community_id, "concord/channel-order", 0…0)
{ "kind": 3308, "pubkey": "<actor>",
  "content": "{\"categories\":[{\"name\":\"Community\",\"channels\":[\"<channel_id>\"]}]}",
  "tags": [ ["vsk", "11"], ["eid", "<channel_order_locator>"], ["ev", "1"] ] }

// vsk 12 — PinList; eid = hkdf(community_id, "concord/pins", channel_id)
{ "kind": 3308, "pubkey": "<actor>",
  "content": "[\"<pinned rumor id>\", \"<pinned rumor id>\"]",
  "tags": [ ["vsk", "12"], ["eid", "<pins_locator>"], ["ev", "1"] ] }

// vsk 13 — Children; eid = hkdf(community_id, "concord/children", 0…0)
{ "kind": 3308, "pubkey": "<actor>",
  "content": "{\"children\":[{\"community_id\":\"<hex>\",\"name\":\"Berlin Chapter\"}]}",
  "tags": [ ["vsk", "13"], ["eid", "<children_locator>"], ["ev", "1"] ] }
```

### 8.7 Kind 0 — Community profile (Profile Plane, encrypted seal)

```jsonc
{ "kind": 0, "pubkey": "<member>",
  "content": "{\"name\":\"julian\",\"about\":\"…\",\"custom\":{\"location\":\"Berlin\"}}",
  "tags": [ ["ms", "31"] ],
  "created_at": 1770000007 }
```

### 8.8 Kind 3316 — Knock (standard NIP-59 wrap to the storefront, `k`-tagged)

```jsonc
// rumor
{ "kind": 3316, "pubkey": "<applicant's real pubkey>",
  "content": "I run the community garden on 5th street — would love to join.",
  "tags": [ ["a", "34550:<storefront>:gardening"] ],
  "created_at": 1770000008 }

// wrap (ephemeral author; kind-13 seal signed by the applicant inside)
{ "kind": 1059, "pubkey": "<ephemeral, single-use>",
  "tags": [ ["p", "<storefront>"], ["k", "3316"] ], "content": "nip44_encrypt(…)" }
```

### 8.9 Kinds 34550 / 34551 — Storefront definition and Approval Pointer (bare)

```jsonc
{ "kind": 34550, "pubkey": "<storefront>", "content": "",
  "tags": [
    ["d", "gardening"], ["name", "Gardening"],
    ["description", "All things plants & soil"],
    ["concord", "<community_id>", "<owner_xonly>", "<owner_salt>"],  // the §2 binding, optional
    ["relay", "wss://relay.example"],
    ["a", "34550:<storefront>:gardening/news", "", "News"]
  ],
  "created_at": 1770000009, "sig": "<storefront signature>" }

{ "kind": 34551, "pubkey": "<storefront>", "content": "",
  "tags": [
    ["d", "spring-planting-guide"],          // the slug — permanent public identity
    ["e", "<current revision event id>"],    // OR ["removed", "<reason>"] — never both
    ["p", "<author>"],
    ["a", "34550:<storefront>:gardening/wiki"],
    ["title", "Spring Planting Guide"], ["type", "wiki"], ["t", "planting"]
  ],
  "created_at": 1770000010, "sig": "<storefront signature>" }
```

### 8.10 Kinds 3317 / 3318 — Steward Request and Notice (standard NIP-59, `k`-tagged)

```jsonc
// Request rumor: an admin asks the Steward to publish (wrap: ["p", storefront], ["k", "3317"])
{ "kind": 3317, "pubkey": "<admin's real pubkey>", "content": "",
  "tags": [
    ["action", "publish"],
    ["e", "<author-signed public event id>"],
    ["d", "spring-planting-guide"],
    ["a", "34550:<storefront>:gardening/wiki"],
    ["p", "<author pubkey>"],
    ["title", "Spring Planting Guide"], ["type", "wiki"], ["t", "planting"]
  ],
  "created_at": 1770000012 }

// Notice rumor: the Steward forwards a Knock to a named admin (wrap: ["p", admin], ["k", "3318"])
{ "kind": 3318, "pubkey": "<storefront>",
  "content": "{\"notice\":\"knock\",\"applicant\":\"<hex>\",\"message\":\"I run the community garden on 5th street — would love to join.\",\"storefrontAddress\":\"34550:<storefront>:gardening\",\"receivedAt\":1770000008}",
  "tags": [ ["p", "<applicant>"] ],
  "created_at": 1770000013 }
```

### 8.11 Kind 13304 — Read State (self-encrypted replaceable)

```jsonc
{ "kind": 13304, "pubkey": "<member's real pubkey>",
  "content": "nip44_encrypt(self, {\"communities\":{\"<community_id>\":{\"channels\":{\"<channel_id>\":1770000000123}}}})",
  "tags": [], "created_at": 1770000011, "sig": "<member signature>" }
```

### 8.12 Public spaces & the Posting Warrant (CORD-08 §6–7)

A `visibility: "public"` Channel (vsk 2 edition) and its projected space definition carrying the projection binding and the warrant pubkey:

```jsonc
// vsk 2 — a public content Channel (Control Plane edition content)
{ "name": "news", "private": false, "type": "feed", "visibility": "public" }

// its projected space definition (bare, storefront-signed)
{ "kind": 34550, "pubkey": "<storefront>", "content": "",
  "tags": [
    ["d", "gardening/news"], ["name", "News"], ["type", "feed"],
    ["channel", "<channel_id hex>"],                     // projection binding (CORD-08 §6)
    ["posting", "<posting pubkey hex>", "4"]             // warrant key at root epoch 4 (CORD-08 §7)
  ],
  "created_at": 1770000014, "sig": "<storefront signature>" }
```

A member's warranted self-publish Request (`posting: open` space — no authority proof needed):

```jsonc
{ "kind": 3317, "pubkey": "<member's real pubkey>", "content": "",
  "tags": [
    ["action", "publish"],
    ["e", "<author-signed public event id>"],
    ["d", "autumn-mulching"],
    ["a", "34550:<storefront>:gardening/news"],
    ["p", "<member's real pubkey>"],
    ["warrant", "<schnorr sig by posting_key.sk over the e-tagged event id>", "4"],
    ["title", "Autumn Mulching"], ["type", "feed"]
  ],
  "created_at": 1770000015 }
```

### 8.13 The authority proof and `sync` (CORD-13 §2–3)

A `["proof", …]` tag carries a JSON array of **plaintext seal events** (kind 20014 — signed, standalone-verifiable) whose contents are the Role/Grant editions establishing the requester's rank, chain-terminating at the owner the binding commitment names:

```jsonc
// a remove Request with an authority proof (MODERATE_POSTS)
{ "kind": 3317, "pubkey": "<moderator>", "content": "off-topic spam",
  "tags": [
    ["action", "remove"], ["d", "autumn-mulching"],
    ["proof", "[{\"kind\":20014,\"pubkey\":\"<owner>\",\"content\":\"<Role edition rumor JSON>\",\"sig\":\"…\"},{\"kind\":20014,\"pubkey\":\"<owner>\",\"content\":\"<Grant edition rumor JSON>\",\"sig\":\"…\"}]"]
  ],
  "created_at": 1770000016 }

// sync: advance high-water marks; self-authorizing (newer editions only tighten)
{ "kind": 3317, "pubkey": "<any member>", "content": "",
  "tags": [ ["action", "sync"], ["proof", "[…newer Role/Grant seal events…]"] ],
  "created_at": 1770000017 }
```

### 8.14 Kind 3322 — Knock Receipt (bare, storefront-signed)

```jsonc
{ "kind": 3322, "pubkey": "<storefront>", "content": "",
  "tags": [ ["d-blind", "<sha256(applicant_pubkey || knock wrap id) hex>"] ],
  "created_at": 1770000018, "sig": "<storefront signature>" }
```

### 8.15 Kind 34552 — Service Policy (bare, addressable)

```jsonc
// Steward form (CORD-13 §4a): d = storefront slug, signed by the storefront key
{ "kind": 34552, "pubkey": "<storefront>", 
  "content": "{\"cord13\":\"r2\",\"rateLimits\":{\"publishPerAuthorPerHour\":30},\"knockDedupeSecs\":86400,\"operator\":\"ops@sovr.social\"}",
  "tags": [ ["d", "gardening"] ],
  "created_at": 1770000019, "sig": "<storefront signature>" }

// Leviathan form (CORD-14 §5): d = community_id, signed by the service identity key
{ "kind": 34552, "pubkey": "<service identity>",
  "content": "{\"cord14\":\"r1\",\"template\":\"solo-founder\",\"founder\":\"<founder pubkey>\",\"export\":{\"honoredFrom\":[\"<founder pubkey>\"]},\"operator\":\"ops@sovr.social\"}",
  "tags": [ ["d", "<community_id hex>"] ],
  "created_at": 1770000020, "sig": "<service identity signature>" }
```

### 8.16 Kinds 3319 / 3320 — Leviathan Request and Notice (standard NIP-59, `k`-tagged)

```jsonc
// mint (wrap: ["p", <service identity>], ["k", "3319"])
{ "kind": 3319, "pubkey": "<founder's real pubkey>",
  "content": "{\"verb\":\"mint\",\"founder\":\"<founder's real pubkey>\",\"template\":\"solo-founder\"}",
  "tags": [ ["action", "mint"] ],
  "created_at": 1770000021 }

// sign (wrap: ["p", <owner pubkey>], ["k", "3319"]) — the rumor to sign rides content
{ "kind": 3319, "pubkey": "<founder's real pubkey>",
  "content": "{\"verb\":\"sign\",\"rumor\":{\"kind\":3308,\"pubkey\":\"<owner>\",\"content\":\"…\",\"tags\":[[\"vsk\",\"3\"],[\"eid\",\"<grant locator>\"],[\"ev\",\"1\"]],\"created_at\":1770000021},\"justification\":\"Genesis: founder grant\"}",
  "tags": [ ["action", "sign"], ["cid", "<community_id hex>"] ],
  "created_at": 1770000022 }

// Notice: the signed plaintext seal comes back (wrap: ["p", requester], ["k", "3320"])
{ "kind": 3320, "pubkey": "<service identity>",
  "content": "{\"notice\":\"signed\",\"requestId\":\"<3319 rumor id>\",\"seal\":{\"kind\":20014,\"pubkey\":\"<owner>\",\"content\":\"<edition rumor JSON, byte-verbatim>\",\"sig\":\"<owner signature>\"}}",
  "tags": [ ["p", "<requester>"] ],
  "created_at": 1770000023 }
```

### 8.17 Kind 3321 — Action Envelope (bare, service-identity-signed)

```jsonc
{ "kind": 3321, "pubkey": "<service identity>",
  "content": "Genesis: founder grant",
  "tags": [
    ["cid", "<community_id hex>"],
    ["e", "<signed rumor id hex>"],
    ["req", "<3319 request rumor id hex>"],
    ["p", "<requester pubkey hex>"],
    ["verdict", "pass", "genesis-floor"]
  ],
  "created_at": 1770000024, "sig": "<service identity signature>" }
```
