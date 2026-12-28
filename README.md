# CCD2 (Directive (EU) 2023/2225) & its Dutch implementation — tracker

A personal, open tracker for the **Consumer Credit Directive II (CCD2)** — *Directive (EU) 2023/2225* —
and, principally, its **transposition in the Netherlands** (Implementatiewet herziene richtlijn
consumentenkrediet, Kamerstuk **36924**, + the Implementatiebesluit AMvB). Strand: consumer credit —
BNPL / credit cards / authorised overdrafts brought into scope, the creditworthiness test recast, a ban
on credit to minors, and tighter advertising rules.

**The directive applies since 20 November 2026, but the Dutch act is not in force.** The Tweede Kamer adopted bill
36924 on 6 October 2026; the Eerste Kamer is still in written preparation. The minister expects entry into force
in early 2027. Full snapshot: **[`STATUS.md`](STATUS.md)**.

> **Scope.** Only **CCD2 / Directive (EU) 2023/2225** and its Dutch transposition. Not Directive 2008/48/EC (CCD1),
> repealed since 20 November 2026, and not the adjacent Dutch files (NPL Implementatiewet kredietservicers en
> kredietkopers; Wetsvoorstel kredietregistratie WGK025409). See [`tracker.yaml`](tracker.yaml).
>
> The adopted directive is the base text; the Dutch instruments are the versioned layer. Built from the EU
> legislative-tracker template, see [`CLAUDE.md`](CLAUDE.md).

---

## How this repo is organised

The repo deliberately separates three layers so that links stay stable over time:

| Layer | Folder | What it is | Mutable? |
|---|---|---|---|
| **Primary sources** | [`sources/`](sources/) | Register of every official document, with links to authoritative copies | append-only |
| **Operative-text extracts** | [`extracts/`](extracts/) | Diffable plain-text of the operative articles — [`directive/`](extracts/directive/) is the adopted CCD2 base text, [`transposition-nl/`](extracts/transposition-nl/) the Dutch implementing text across bill stages | versioned |
| **Analysis** | [`docs/`](docs/) | The human-readable analysis that links *to* the layers above | living |

### Navigation

- **[`STATUS.md`](STATUS.md)** — where transposition stands right now (one screen).
- **[`TIMELINE.md`](TIMELINE.md)** — full chronology, every entry linked to a source.
- **[`docs/summary.md`](docs/summary.md)** — the plain-language summary.
- **[`docs/directive.md`](docs/directive.md)** — digest of the adopted CCD2 (identification, key dates, scope).
- **[`docs/transposition/nl-pipeline.md`](docs/transposition/nl-pipeline.md)** — the Dutch parliamentary pipeline (bill 36924).
- **[`docs/transposition/implementatiebesluit.md`](docs/transposition/implementatiebesluit.md)** — the decree (AMvB) and the ministerial regulation.
- **[`docs/transposition/supervision-afm.md`](docs/transposition/supervision-afm.md)** — AFM as supervisor, scope interpretation, BNPL market.
- **[`docs/infringement.md`](docs/infringement.md)** — EU enforcement (letter of formal notice).
- **[`docs/fault-lines.md`](docs/fault-lines.md)** — the contested issues.
- **[`docs/stakeholders.md`](docs/stakeholders.md)** — sector / industry / NGO positions.
- **[`docs/provisions/`](docs/provisions/)** — one file per tracked substantive change.
- **[`docs/instruments/`](docs/instruments/)** — CCD1 + the national laws the transposition amends.
- **[`docs/what-changed.md`](docs/what-changed.md)** — provision-by-provision: current law → CCD2 → Dutch bill.
- **[`sources/README.md`](sources/README.md)** — the document register.
- **[`extracts/directive/`](extracts/directive/)** — base-text extracts of CCD2 (the diff baseline).
- **[`extracts/transposition-nl/`](extracts/transposition-nl/)** — operative-text extracts of the Dutch implementing instruments.

---

## Linking conventions

1. **Relative links only.** Never link to `github.com/...` absolute URLs inside the repo — relative
   paths survive renames, forks and a move to a private mirror.
2. **Deep-link into extracts, not PDFs.** GitHub's PDF viewer does not support reliable `#page=`
   anchors, so to point at a specific article use the markdown extract's heading anchor, e.g.
   `extracts/directive/general-provisions.md#article-2` or `extracts/transposition-nl/36924_artikel-I-wft.md#wft-4-34a`.
3. **Source documents are committed in `sources/`.** The register records the document number, the
   authoritative URL, and any national-parliament record or mirror so provenance stays traceable. See
   [`NOTICE`](NOTICE) §2. The markdown extracts remain the *linkable* working copies.

## Naming convention for documents

`<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — the stable document number first, ISO date
last, so chronological sort always works (e.g. `36924-6_verslag_2026-05-21.pdf`,
`32023L2225_directive_2023-10-30.pdf`).

## Contributing / adding a document

Open an issue using [`.github/ISSUE_TEMPLATE/new-document.md`](.github/ISSUE_TEMPLATE/new-document.md),
or run the `register-document` skill: it adds the entry to [`data/documents.yaml`](data/documents.yaml)
and regenerates the register row in [`sources/README.md`](sources/README.md).

---

## Disclaimer & licence

This is a **personal project** published in a personal capacity. It is **not legal advice** and does
**not** represent the views of any employer. See **[`DISCLAIMER.md`](DISCLAIMER.md)**.

- Original analysis and commentary in this repo: licensed under **CC BY 4.0** — see [`LICENSE`](LICENSE).
- EU documents and third-party works are **not** covered by that licence — see [`NOTICE`](NOTICE).
