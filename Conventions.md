---
aliases: [Conventions, Vault Conventions, Note Types, Structure]
tags: [oscp, meta, conventions]
---
# Conventions

> One rule set for the whole vault. Every section uses the same three note types, the same skeletons, the same frontmatter. If a note does not fit one of these types, it is a content note — and content notes have their own template.

## The three types

The axis is **what job the note does**:

```text
Index      → routing:      "I have this signal, where do I go?"   no commands
Playbook   → execution:    "I am on the box, walk me through it"  commands, order, proof
Checklist  → verification: "did I forget a check?"                tick-list
```

> A section almost always needs an `Index`. It needs a `Playbook` only when you are **on a live target, under a time-box, with a proof at the end**. It needs a `Checklist` only when enumeration is wide enough to forget something.

### `Index.md` — the router

```text
---
aliases: [<Section>, <Section> Index]
tags: [oscp, <section>, moc]
---
# Index

**Rule:** one line that says how to use this section.

## Exam            (optional: where to start, point values)

## <routing tables>   signal → note

## Related
```

- **No commands.** Only "signal → note". If you want to paste a command, it belongs in a content note.
- One per section. A sub-section gets its own `Index` only when it is large enough to need one (AD/Enumeration, Password Attacks).
- Reference implementation: [[OSCP/TTP/🗄️ Active Directory/Index|AD Index]].

### `Playbook.md` — the operational procedure

```text
# Playbook

## When
## Goal
## Rules that decide the exam     (optional: proof, time-box, restrictions)
## Order of work
## Step 1 — <name>
## Step 2 — <name>
## Step 3 — <name>
## Step 4 — <name>
## Common blockers
## Proof
## Next
## Related
```

- Only where there is a **sequence on a live target with a proof at the end**.
- `Proof` is mandatory **only where a proof file exists** (`proof.txt`, `local.txt`, a flag). Where the section has no proof file — pivoting, file transfer — the section is omitted and the playbook ends at `Common blockers`. Do not invent a proof to fill the skeleton.
- `Common blockers` is mandatory: symptom → cause → fix.
- Reference implementations: [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Linux/Playbook|Linux Playbook]], [[OSCP/TTP/🗄️ Active Directory/Playbook|AD Playbook]], [[OSCP/TTP/🔀 Lateral Movement/Playbook|Lateral Movement Playbook]] (no `Proof`: pivoting has no proof file).

### `Checklist.md` — the tick-list

```text
# Enumeration Checklist

## How to use
## 1. <area>
## 2. <area>
…
## Findings summary
## Next
## Related
## Seen in
```

- **Companion to a Playbook, never alone.** A checklist without a playbook is a list with no destination.
- Numbered areas, `- [ ]` boxes, one finding per box.
- **No duplicated commands.** Where a technique has its own note, the checklist routes to it and states only the point that makes it fail. A second copy of the commands drifts: the Chisel `R:socks` error had to be fixed twice because it lived in both places.
- Reference implementations: [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Linux/Checklist|Linux Checklist]], [[OSCP/TTP/🌐 Web Methodology/Checklist|Web Checklist]].

## Content notes

Everything else is a content note: a technique, a tool, a service, a CVE. They follow the section's own template.

### Service notes

Already defined in [[OSCP/TTP/🛰️ Network Services/Index|Network Services]]:

```text
Goal · Enumeration · Attacks · Dangerous Settings · Next · Seen in
```

### Technique and tool notes

```text
# <Name>

## When          the situation that brings you here
## Goal          what you want to achieve
## How it works   the mechanism, short
## Usage / Recon the commands
## Exploit / Attacks
## Common mistakes
## Next          finding → go to
## Related
## Seen in       (only if it appears in a lab you did)
## References
```

> `Seen in` is **optional and never invented**. If the technique does not appear in your PG, Challenge Lab or Assembling the Pieces notes, the section is omitted. An empty `Seen in` is worse than no `Seen in`.

### Where a CVE note goes

A CVE is not a section: it is a **content note**, and it lives where the thing it exploits lives. The rule is the same one used for duplicate tools — *the section that owns the technique keeps the note*.

| CVE exploits | Note goes in | Example |
| --- | --- | --- |
| Linux local privesc | `Post-exploitation/.../Linux/CVE/` | CVE-2021-3156 Baron Samedit |
| Windows local privesc | `Post-exploitation/.../Windows/` | — |
| A web application | `Web Methodology/Exploitation/` | CVE-2021-46367 RiteCMS |
| A network service | `Network Services/<service>/` | — |
| A user (client-side) | `Pre-exploitation/Client-side Attacks/` | — |

> A CVE that appears **inside a machine writeup** stays in the machine note. That is a different category: it documents what happened on that host, not the technique. `Nukem/CVE-2020-36847.md` and `Windows/Internal/CVE-2009-3103.md` are correct where they are.

> There is no `💥 Exploitation` section and there will not be one. Exploitation is always exploitation *of something*, and that something already owns the note. A section defined by exclusion — "whatever does not fit elsewhere" — becomes a dumping ground.

## Naming rules

| Rule | Why |
| --- | --- |
| `Index.md`, `Playbook.md`, `Checklist.md` — exact names, capitalised | the name is the type |
| Never `Procedure.md` | it was ambiguous: router in one place, playbook in another |
| One `Index` per section, at the section root | the entry point is predictable |
| `Playbook` and `Checklist` live in the section they serve | `Privilege Escalation/Linux/Playbook.md`, not a global one |
| Content notes are named after the thing, not the action | `Kerberoasting`, not `How to Kerberoast` |
| CVE notes: `CVE-YYYY-NNNNN - "Name"` | sortable, greppable |

## Frontmatter

Only a minority of notes have frontmatter (29 of 261). The rule is: **frontmatter on entry notes and on notes you link by alias; optional elsewhere.**

```yaml
---
aliases: [<what you would type to find it>]
tags: [oscp, <section>, <type>]
---
```

| Type | `tags` |
| --- | --- |
| Index | `[oscp, <section>, moc]` |
| Playbook | `[oscp, <section>, playbook]` |
| Checklist | `[oscp, <section>, checklist, enumeration]` |
| Content | `[oscp, <section>, <topic>]` |

> `moc` = map of content, the Obsidian convention for an index note. Keep it: it is how you find every router in one search.

## Link rules

```text
1. Full path in every wikilink — [[OSCP/TTP/<section>/<note>|Label]]
2. Alias the label to what the reader needs, not to the filename
3. A link must resolve to a note that exists — verify before saving
4. Do not link to a note that does not cover the topic
5. Every note must be reachable from a router, directly or through another note
```

> Rule 4 is the one that gets broken. A link to `Docker` for an `lxd` question is worse than no link: it sends the reader to a page that does not answer them.

> Rule 5 is checked by walking the graph from every `Index`/`Playbook`/`Checklist`. Two notes were once unreachable: `Uploader.php` had no inbound link at all, and the RiteCMS CVE was cited only as an example in this note.

## Verify before you write

A command that looks right is not the same as a command that is right. Every technical claim in a note should be checked against the tool's own documentation — `--help`, the man page, the project README — not against memory.

```text
Wrong in this vault, found by checking the source:
  socat TCP-LISTEN:<ip>        → it takes a port; the bind address is bind=
  Plink "has no -D"            → it does; what it lacks is the remote dynamic form
  GatewayPorts for -L          → it governs -R; for -L the socket is on the client
  dnscat2 listen from main     → it runs inside a command session
  Chisel R:socks for a shell   → R: makes Kali listen; a reverse shell needs the pivot
```

> The pattern is always the same: plausible syntax, never executed. When a note cannot be tested — no Windows host, no DNS server — say so in the note rather than presenting the command as verified.

## Current state

| Section | Notes | Index | Playbook | Checklist |
| --- | --- | --- | --- | --- |
| 🛰️ Network Services | 61 | ✅ | — | — |
| 🌐 Web Methodology | 51 | ✅ root + Enum + Expl | ✅ | ✅ |
| 🔐 Post-exploitation | 41 | ✅ root | ✅ Linux/Windows | ✅ Linux/Windows |
| 🗄️ Active Directory | 40 | ✅ root + Enum | ✅ | ✅ |
| 🧩 Pre-exploitation | 26 | ✅ root + Pwd | — | — |
| Tool | 6 | ✅ | — | — |
| 🔀 Lateral Movement | 17 | ✅ | ✅ | ✅ |

> **All seven sections have a root `Index`.** The four with a real sequence — Web, Post-exploitation, AD, Lateral Movement — also have a Playbook and a Checklist. The three catalogues do not, by decision (see below).

## When a section needs a Playbook

```text
Yes  → you are on a live target, under a time-box, and a proof file decides the points
       (privesc Linux/Windows, AD assumed breach, lateral movement, web)
No   → the section is a catalogue of techniques you pick from, with no sequence
       (Network Services, Pre-exploitation, Tool)
Maybe → the section is a single long procedure with no proof
       (File Transfer, Client-side Attacks)
```

> A Playbook that is not a sequence is a lie: it promises "follow these steps" and delivers a list. If the section has no order, it gets an `Index`, not a `Playbook`.

> The test is not "is the section important?" but **"is there an order?"**. Network Services is the largest section in the vault and still does not need a Playbook: the order depends on which port is open.

### The catalogues are closed, not pending

`Network Services` and `Pre-exploitation` will **not** get a Playbook or a Checklist. This is a decision, not a backlog item.

```text
Network Services    open port → service note → attack
                    no sequence: the order depends on the port
Pre-exploitation    hash, login, shell, file transfer
                    no sequence: the entry point is the situation
```

> Both are served by their `Index`, which is the right type: a router that answers "I have this, where do I go?".

> If one of them ever grows a real sequence — a "first 15 minutes on an unknown host" flow, for example — that flow belongs in [[OSCP/TTP/Exam Playbook|Exam Playbook]], the one global playbook, not in a section Playbook.

## Related

- [[OSCP/TTP/Exam Playbook|Exam Playbook]] — the one global playbook, outside the sections
- [[OSCP/TTP/Notes|Notes]] — scratchpad
- [[OSCP/TTP/🛰️ Network Services/Index|Network Services Index]] — reference router
- [[OSCP/TTP/🗄️ Active Directory/Index|AD Index]] — reference router
- [[OSCP/TTP/🔐 Post-exploitation/Privilege Escalation/Linux/Playbook|Linux Playbook]] — reference playbook
- [[OSCP/TTP/🌐 Web Methodology/Checklist|Web Checklist]] — reference checklist
