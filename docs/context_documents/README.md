# Context Documents

This directory contains **continuation-ready context documents** (Lab Notebook / LN files) for the **Back to Grad School** project. Project marker: `btgs` (provisional).

Adapted from Dave's [template_ctx_doc_README.md](https://github.com/bballdave025/dwb-ip-notes/blob/main/auxiliaries/template_ctx_doc_README.md) (blob `c454d4fbbe6fb2a4aa886cdb63b081305d965feb`). The template's main conventions are preserved; this adaptation is tailored to physics learning rather than software engineering.

These are not polished documentation. They are structured snapshots, continuation-ready checkpoints, design/learning records, and lab notebook entries.

## Purpose

> If I had to resume this work in a fresh environment, what would I need to know?

Preserve current project structure, terminology, naming decisions, constraints, learning status, important non-obvious insights, active questions, and immediate next steps. Think of these as checkpoint files for thinking, not summaries.

## Documentation hierarchy

```text
README.md
    ↓
Project Charter (if needed)
    ↓
Lab Notebook / Context Documents
    ↓
Discussion / Experiment Notes
```

## Context Document Header Template

Use double-brace placeholders rather than angle brackets.

```text
*BEGIN: Context Document Header*

# CONTEXT DOCUMENT — Continuation

## Project

**Name:**
{{Short project name}}

**Description:**
{{1–3 sentences: what this project is and what it produces}}

---

## Continuation Metadata

**Prepared at:**
{{ssssssssss_YYYY-mm-ddTHH:MM:SS±ZZZZ}}

**IANA timezone:**
{{DAVE_IANA_TIMEZONE}}

Generated via (Unix-like shell, after confirming Dave's current timezone):

TZ={{DAVE_IANA_TIMEZONE}} date +'%s_%Y-%m-%dT%H:%M:%S%z'

Use Dave's current local timezone at document-creation time. Record IANA name and numeric UTC offset. Do not infer timezone from the execution host. If unknown, ask before assigning authoritative metadata.

**Continued from chat:**
{{Exact chat title}}

**Also involving:**
- {{Related topic}}
- *(or: no other subjects specified)*

---

## Author / Source

**User (GitHub):**
@bballdave025

**User (ChatGPT):**
{{optional}}

---

## Intent for This Context

{{1–2 sentences describing what this continuation should enable}}

---

## Usage Instructions

- Treat this document as authoritative project state.
- Continue with minimal re-derivation unless the lesson calls for it.
- Reinterpret only when explicitly requested; verify physics claims as needed.

*ENDOF: Context Document Header*
```

## Pre-Context-Document Prompt (PCDP)

Before introducing an LN in a fresh chat, optionally send a short PCDP:

```text
## Current Work

Project:
{{Very short project description}}

Starting with:
- {{Step}}
- {{Step}}
- {{Step}}

## Upcoming Context Document

The next message will be a CONTEXT DOCUMENT for:
{{Full project name}}

This continues discussion begun in:
"{{Previous chat title}}"

## Timing

Use Dave's current local timezone at the time of each entry, with IANA timezone and numeric UTC offset; do not infer from host. If unknown, ask.

IANA timezone:
{{DAVE_IANA_TIMEZONE}}

Preparation:
{{YYYY-MM-DDTHH:MM:SS±ZZ:ZZ}}

(Optional) New chat:
{{YYYY-MM-DDTHH:MM:SS±ZZ:ZZ}}

## Instructions for Next Message

- Do not summarize, reformat, analyze, critique, extract bullets or optimize language.
- Treat the context document as authoritative project state.
- Respond only to confirm receipt and readiness to continue.

## Immediate Focus

Help me:
{{Concrete, task-oriented, ADHD-friendly next task}}

*End of PCDP*
```

The Instructions for Next Message are for the receiving chat, not the chat preparing the context document. Typical workflow: PCDP (optional) → LN → continue → update or create an LN before stopping.

## Naming convention

```text
LN_btgs_YYYY-MM-DD_{{optional-tag}}_-_{{short-slug}}.md
PCDP_btgs_YYYY-MM-DD_{{optional-tag}}_-_{{short-slug}}.md
```

`LN` = Lab Notebook. Omit optional tags when not useful. Choose slugs describing the main intellectual or engineering topic. Follow the source template's convention and timestamp practice.

## What belongs in an LN?

Current understanding, key equations and derivations, unresolved conceptual questions, decisions and their rationale, references, artifact locations, and concrete next actions. Distinguish completed learning from previews. Include enough context to resume without needing to rediscover a chat. An LN is authoritative about project state, not a claim that all scientific statements are beyond revision.

## Retrieval tip

Sort by filename, open the newest LN, read Immediate Next Steps, and resume. Save a new checkpoint before chat-length limits or interruptions.

*End of README*
