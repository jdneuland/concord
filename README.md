<img width="1280" height="400" alt="Concord-Protocol-Banner" src="https://github.com/user-attachments/assets/5e5faea8-86b6-4af8-82d1-9414fd8855cc"/>

---

> ### concord &nbsp; `/kŏn′kôrd″, kŏng′-/` &nbsp; *noun*
> 1. Harmony or agreement of interests or feelings; accord.
> 2. A treaty establishing peaceful relations.
> 3. *(Grammar)* Agreement between words in person, number, gender, or case.

---
# Concord 

**End-to-end encrypted communities and channels, built on open infrastructure.**

Concord is a protocol for running communities and channels over [Nostr](https://github.com/nostr-protocol/nostr), with no company, no central server, and no intermediary holding your messages or deciding who is in charge. Think of the familiar structure of a platform like Discord, channels, roles, and communities, but where the encryption is real and no single entity controls the room.

## Why Concord?

Every group chat you have ever used has a computer in the middle. It holds every message, knows every member, and is the final authority on who can do what. You trust it to stay online, keep your data private, and never turn on you. It can be subpoenaed, hacked, sold, or switched off. And when it is, your community dies with it.

Concord deletes that computer. The three jobs a central server does get split into pieces that need to trust nobody:

- **Storage & delivery** → dumb, interchangeable **relays** that only ever see encrypted blobs addressed to rotating, meaningless labels. One misbehaves? Use the others.
- **"Who's a member?"** → **key possession.** If you can decrypt the room, you're in it. There is no list to enforce.
- **"Who's in charge?"** → a **signed roster** rooted in the owner's identity. Authority is math every member re-checks for themselves, not a power a server grants.

The result: full Discord-style moderation with owners, admins, roles, kicks, and bans, but authority is a signed list everyone can verify, and messages are sealed so that relays, network observers, and non-members see only noise.

## The Specs

Concord is defined by a series of **CORD** documents. Like Nostr's NIPs, each is a small, self-contained piece that composes into the whole.

| CORD | Title | What it does |
|---|---|---|
| [01](01.md) | Private Streams | The base primitive: a shared-key stream of NIP-59 giftwraps, readable by anyone holding the key, invisible to everyone else. |
| [02](02.md) | Communities | Ties channels into one membership and authority model. Defines the self-certifying `community_id`, the `community_root` access key, epochs, and the Control/Chat/Guestbook planes. |
| [03](03.md) | Channels | Public and Private rooms, each its own sealed plane with its own key derived from the community. |
| [04](04.md) | Roles | Granular, ranked, owner-rooted permissions (Admin, Mod, custom) — validated by every client, enforced by rejection, not by a server. |
| [05](05.md) | Invites | Shareable links whose keys live in an encrypted bundle on relays; the link carries only a locator and an unlock token, so invites revoke without re-keying. Or skip the URL: giftwrap the keys straight to an npub as a Direct Invite. |
| [06](06.md) | Rekeys & Refoundings | Post-removal secrecy: rotate a channel's key to cut off a removed member, or re-found the whole community at a new epoch to ban someone for real. |
| [07](07.md) | Audio/Video | Voice, video, and screenshare in any channel: a blind token broker and an SFU that only ever forward ciphertext, membership proven by key possession, participants verified by signed presence. |

For a non-normative, at-a-glance reference, [examples.md](examples.md) shows example JSON for every event kind in the registry (CORD-02, Appendix B).

## Extensions (this fork — Sovr, draft)

This fork extends Concord from encrypted chat communities toward a full community platform (Circle-style spaces: feeds, forums, wikis, calendars, plus a public face). CORD-01–07 are untouched upstream documents; everything below is additive, drafted for eventual upstream contribution, with provisional numbering.

| CORD | Title | What it adds |
|---|---|---|
| [08](08.md) | Storefronts | An optional public presence: a plaintext definition, public spaces, slug-addressed approved content, and the Knock (a giftwrapped join request) — bound bidirectionally to the private Community. |
| [09](09.md) | Content Channels | Channel types, and the Content Plane: durable typed content (long-form posts, wiki documents, polls, calendar events, pins) that survives Refoundings via plaintext seals + compaction, the Control Plane's own trick. |
| [10](10.md) | Posting Policy | The third permission axis: authorship. Restricted (announcement) channels via `SEND_MESSAGES`, curated channels via `MODERATE_POSTS` and the Approval event — enforced by rejection, like all authority. |
| [11](11.md) | Organization | Channel categories with authoritative ordering, and linked sub-communities: mutual attestation, no shared keys, unilateral exit in both directions. |
| [12](12.md) | Community Profiles & Read State | Per-community member profiles on an encrypted Profile Plane (no public kind 0 required), and cross-device read-state sync. |
| [13](13.md) | The Storefront Steward | The lane for operating the Storefront key on the community's behalf: Steward Requests (member→storefront), Notices (storefront→member, including forwarded Knocks), authorization derived per-Request from presented grant-chain proofs and Posting Warrants (never a config list), Knock Receipts against silent drops, the published Service Policy, and the cooperation-free eject path. |
| [14](14.md) | The Owned Community (Leviathan) | The owner key as a service under published policy, from genesis: mint + remote-sign lanes (the service never holds `community_root` and reads no plane), policy templates with hard floors, and a public Action Envelope for every owner signature — an owner act with no envelope is proof of breach. |

### Registry delta (consolidated)

Everything the extensions claim against the frozen registries in CORD-02, in one place:

| Registry | Claim | By |
|---|---|---|
| Kinds (33xx block) | `3314` Document edition · `3315` Approval · `3316` Knock · `3317` Steward Request · `3318` Steward Notice · `3319` Leviathan Request · `3320` Leviathan Notice · `3321` Action Envelope (bare) · `3322` Knock Receipt (bare) | 09, 10, 08, 13, 14 |
| Kinds (reused standard shapes) | `30023`, `1068`, `1018`, `31922`, `31923`, `31925` (Content Plane rumors) · `0` (Profile Plane rumor) | 09, 12 |
| Kinds (bare, public plane) | `34550` Storefront/space definition (NIP-72 shape) · `34551` Approval Pointer · `34552` Service Policy | 08, 13, 14 |
| Kinds (self-encrypted replaceables) | `13304` Read State | 12 |
| Permission bits | `1<<11` PIN_MESSAGES (claimed from reservation) · `1<<12` MANAGE_EVENTS (claimed from reservation) · `1<<13` SEND_MESSAGES · `1<<14` MODERATE_POSTS | 09, 10 |
| Control Plane entities (vsk) | `11` ChannelOrder · `12` PinList · `13` Children — each at a derived keyless coordinate (the Banlist pattern), never a raw `community_id`/`channel_id` | 11, 09, 11 |
| Entity fields | vsk 0: `storefront`, `parent` · vsk 2: `type`, `description`, `icon`, `posting`, `replies`, `moderated`, `visibility` | 08, 11, 09, 10 |
| HKDF labels | `concord/content` (Content Plane) · `concord/profiles` (Profile Plane) · `concord/channel-order`, `concord/pins`, `concord/children` (coordinate locators) · `concord/public-posting` (Posting Warrant keypair) | 09, 12, 11, 08 |
| Hash labels | `concord/v1/content-edition` (Document edition hash) | 09 |

## How it works, at the simplest level

<img width="1920" height="1080" alt="Concord-Protocol-Infographic" src="https://github.com/user-attachments/assets/0482c5c8-973f-4f98-9937-0838e587a7d8" />

A community is just a **shared key** (holding it *is* membership), a **signed roster** anyone can verify, and a handful of **relays** that only ever carry sealed blobs.

Authority is a signature, not a switch. A forged "ban" is simply dropped because it doesn't trace to the owner. And removing someone for real means changing the locks: the community rolls to a new key handed only to who's left.

## Compared to other solutions

Concord isn't the only way to do private messaging on Nostr. It's built for one specific shape, large, Discord-style communities, that the others don't target.

- **[NIP-17](https://github.com/nostr-protocol/nips/blob/master/17.md) (private DMs).** Can't do communities. Multi-member rooms are an afterthought, and it's vulnerable to DoS issues. Concord is built for communities from the ground up.
- **[NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) (relay-based groups).** You have to self-host an entire server just to start a community, and messages are not end-to-end encrypted. Concord needs no server: relays see only noise, and authority is a signed roster every member verifies.
- **[Marmot](https://github.com/marmot-protocol/marmot) (MLS on Nostr).** Uses [MLS](https://www.rfc-editor.org/rfc/rfc9420.html) for forward secrecy and post-compromise security, ideal for small, high-stakes groups. But MLS advances in lockstep (ordered commits, per-device key packages, O(log n) cost per change), which is heavy for large, casual, high-churn rooms. Concord trades those ratcheting guarantees for asynchronous, fold-anytime state that scales to a public community.
- **[Iris Chat](https://irischat.org/) (Double Ratchet chats).** For much the same reasons as Marmot, it aims to replace Signal more than Discord, pairwise ratcheted chats rather than owner-rooted communities.

In short: **NIP-17 is for DMs, NIP-29 trusts the relay, Marmot and Iris Chat secure the small ratcheted group. Concord is built for the scale and shape of a public community.**

## Status

Concord is an evolving specification. The CORD documents above are the source of truth. Contributions, questions, and review are welcome.

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).

You are free to use, copy, modify, merge, publish, distribute, sublicense, and build upon this project for any purpose, commercial or personal, as long as the original license notice is included in all copies or substantial portions of the software. This project is provided as-is, without warranty of any kind. Contributions are welcome and will be released under the same license.
