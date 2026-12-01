# OSCP — Tactics, Techniques & Procedures

A practical knowledge base of penetration testing techniques, methodologies and procedures, primarily focused on OSCP+ preparation.

This repository contains a structured collection of technical notes designed to support the penetration testing workflow — from initial enumeration and service discovery to exploitation, privilege escalation and lateral movement.

The goal is not simply to collect commands, but to document **when to use a technique, how to apply it, what to look for in the results, and where to go next.**

---

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [How to Use](#how-to-use)
- [Note Types](#note-types)
- [Recommended Workflow](#recommended-workflow)
- [Using with Obsidian](#using-with-obsidian)
- [Scope and Philosophy](#scope-and-philosophy)
- [Disclaimer](#disclaimer)

---

## Overview

The repository is organized around practical penetration testing activities rather than individual tools or disconnected command references.

Each section groups related techniques and provides navigation between enumeration, exploitation and post-exploitation procedures.

The material is intended to be useful in two different situations:

- **During preparation:** learning techniques, understanding attack paths and building a consistent methodology.
- **During practical engagements:** quickly locating relevant procedures, commands and troubleshooting information.

Although primarily developed with the OSCP+ certification in mind, the techniques and methodologies can also serve as a general penetration testing reference.

## Repository Structure

The knowledge base is divided into the following sections:

| Section | Description |
|---|---|
| 🧩 **Pre-exploitation** | Initial access, authentication, credentials, shells and related techniques. |
| 🛰️ **Network Services** | Enumeration and attack techniques organized by network service and port. |
| 🌐 **Web Methodology** | Web application enumeration, discovery and exploitation methodology. |
| 🗄️ **Active Directory** | Active Directory enumeration, authentication attacks and domain exploitation. |
| 🔐 **Post-exploitation** | Linux and Windows privilege escalation and post-compromise activities. |
| 🔀 **Lateral Movement** | Pivoting, tunneling and movement between systems. |

Additional resources:

- **[Exam Playbook](./Exam%20Playbook.md)** — A compact operational reference for the OSCP exam, covering initial setup, enumeration, service checks and common procedures.
- **[Conventions](./Conventions.md)** — Documentation standards, note types, naming conventions and navigation rules.

## How to Use

The recommended approach is to navigate the knowledge base through its section indexes rather than browsing individual files randomly.

### 1. Start with the relevant section

Identify what you know about the target and use the corresponding section as your entry point.

Examples:

- Discovered an open port? Start with **Network Services**.
- Found a web application? Follow **Web Methodology**.
- Obtained credentials or an initial shell? Explore **Pre-exploitation** and **Post-exploitation**.
- Working in a domain environment? Start with **Active Directory**.
- Already have access to another machine and need to move through the network? Consult **Lateral Movement**.

### 2. Follow the technique

Once you identify the relevant topic, use its documentation to understand:

- **When:** the conditions or findings that make the technique relevant.
- **Goal:** what you are trying to achieve.
- **How it works:** the underlying mechanism.
- **Usage / Recon:** commands and enumeration procedures.
- **Exploitation / Attacks:** practical exploitation approaches.
- **Common mistakes:** typical issues and troubleshooting.
- **Next:** possible follow-up actions based on your findings.

Not every note contains every section. The structure depends on the type of technique being documented.

### 3. Follow related notes

Techniques are interconnected. A finding from one stage may lead to another technique or an entirely different section.

Use the internal links and `Next` / `Related` references to follow these connections instead of treating each note as an isolated resource.

---

## Note Types

The repository uses three main documentation types, each serving a different purpose.

### Index — Navigation

An index is the entry point to a section.

It maps findings, services or situations to the relevant documentation.

**Use it when:** you have identified something on a target and need to decide where to investigate next.

### Playbook — Execution

A playbook describes an ordered operational procedure.

It provides a sequence of actions, relevant commands, common blockers and, where applicable, the expected proof of successful exploitation.

**Use it when:** you are working on a target and need to follow a structured workflow.

### Checklist — Verification

A checklist helps ensure that relevant enumeration and exploitation steps have not been overlooked.

It complements the corresponding playbook rather than duplicating its commands.

**Use it when:** performing systematic enumeration or verifying that all relevant areas have been investigated.

For more details about the documentation standards, see [Conventions](./Conventions.md).

---

## Recommended Workflow

The following is a simplified representation of how the knowledge base can be used during a penetration test.

1. **Reconnaissance:** identify hosts, open ports and exposed services.
2. **Enumeration:** investigate each service and identify potentially interesting findings.
3. **Initial Access:** identify and exploit a viable entry point.
4. **Post-exploitation:** enumerate the compromised system and investigate privilege escalation opportunities.
5. **Lateral Movement:** where applicable, investigate access to additional systems and network segments.
6. **Documentation:** record findings, commands, evidence and relevant attack paths throughout the engagement.

The repository is designed to support this workflow, not to enforce a rigid sequence. Actual attack paths depend on the target and the information discovered during enumeration.

---

## Using with Obsidian

These notes are written in Markdown and are intended to be used with [Obsidian](https://obsidian.md/).

For the best experience, clone the repository and open it locally in Obsidian.

```bash
git clone https://github.com/ggrit/OSCP.git
```

Then:

1. Open Obsidian.
2. Select **Open folder as vault**.
3. Select the cloned `OSCP` directory.
4. Navigate through the notes using the internal links and section indexes.

Obsidian provides a more convenient way to explore interconnected notes, search across the knowledge base and build your own annotations.

You can also browse the Markdown files directly on GitHub without installing anything.

---

## Scope and Philosophy

This project follows a few principles:

- **Practical over theoretical:** prioritize actionable procedures and relevant technical details.
- **Methodology over command collections:** understand why and when a technique is useful, not just which command to execute.
- **Structured navigation:** connect findings to techniques and techniques to subsequent actions.
- **OSCP-oriented:** prioritize methodologies and attack paths relevant to the certification's practical environment.
- **Focused documentation:** avoid unnecessary duplication and keep each technique in its appropriate section.

This is an evolving personal knowledge base. Notes may be refined, expanded or corrected as techniques are tested and documentation improves.

The repository is not intended to replace official course material, hands-on lab practice or independent research.

## Disclaimer

This repository is intended for educational purposes and authorized security testing only.

The techniques documented here must only be used against systems for which you have explicit permission to perform security assessments.

The presence of a technique in this repository does not imply that it is permitted or applicable within the OSCP+ examination scope. Always verify the current examination rules and restrictions.

---

**Author:** [ggrit](https://github.com/ggrit)  
**License:** [GNU General Public License v3.0](./LICENSE)
