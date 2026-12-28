# Reporting standard — how the status pages are written

The spec for [`STATUS.md`](../STATUS.md) and the pages in `docs/`. The trackers in this family share one principle:
**current state first, history elsewhere**. A reader must be able to see where the file stands in one screen, without
reading how it got there. [`STATUS.template.md`](../STATUS.template.md) is the blank copy.

The directive is **adopted**, so this repo uses the **post-adoption profile**: the actors are those who transpose, enforce and
supervise the rules, not those who negotiated them.

## Writing rules

1. **Current state first.** The first sentence of every field, section and page says what is true now.
2. **One or two sentences per field.** Key fact in bold, then the date, then the links.
3. **Replace, do not append.** New information overwrites the old. No "update:", no chains of dates, no "previously".
4. **History has its own place.** The superseded state moves to [`TIMELINE.md`](../TIMELINE.md) or to `## History` at the bottom of the page.
5. **Remove expectations once they are met or missed.** "Expected in Q3" does not survive Q3.
6. **Event date, not detection date.** Use the date on the document. The day the tracker noticed it belongs in `docs/triage/`.
7. **Mark what is not confirmed:** "reported, not confirmed", with the source.
8. **No provenance stories.** How a document was found or downloaded belongs in the register or in `docs/triage/`.
9. **Say what is not decided.** "No date set" and "none adopted" are useful facts.
10. **Plain words, short sentences.** Explain an abbreviation on first use. One fact per bullet.
11. **Same claim, same words.** The status line in `README.md`, `STATUS.md` and `docs/summary.md` must agree.

## What goes where

| Place | Holds |
|---|---|
| [`STATUS.md`](../STATUS.md) | Now, in one screen |
| [`TIMELINE.md`](../TIMELINE.md) | Every dated event, with a source |
| [`docs/transposition/nl-pipeline.md`](transposition/nl-pipeline.md) | The Dutch bill, step by step, with moties and amendments |
| [`docs/transposition/implementatiebesluit.md`](transposition/implementatiebesluit.md) | The decree (AMvB) and the ministerial regulation |
| [`docs/transposition/supervision-afm.md`](transposition/supervision-afm.md) | The AFM: licences, interpretation, expectations, market |
| [`docs/infringement.md`](infringement.md) | The Commission's procedure and notified national measures |
| [`docs/stakeholders.md`](stakeholders.md) | Positions of sector, consumer organisations and others |
| [`docs/provisions/`](provisions/) | One page per tracked change |
| [`docs/what-changed.md`](what-changed.md) | The full comparison; `STATUS.md` holds the headline rows |
| [`docs/fault-lines.md`](fault-lines.md) | What is contested, by whom, why it matters |
| [`docs/triage/`](triage/) | How a tracker finding was judged |

## `STATUS.md`: fixed section order

1. `# Status snapshot — …` with the **dashboard table** and the not-legal-advice note
2. `## One-line status`: at most three lines, ending with a link to `TIMELINE.md`
3. `## Where each institution stands`
4. `## Next milestones to watch`
5. `## What changed in the latest text vs earlier reporting`

**Dashboard.** Six rows: **Instruments** · **Status** · **Legal basis** · **Applies / transposes from** ·
**Latest live workstream** · **As of**.

**Institutions.** One block each, in this order, always with the same five fields:
**European Commission** (enforcer) · **Netherlands, government and parliament** (the act) · **Netherlands, Implementatiebesluit and
Implementatieregeling** (the lower rules) · **AFM** (supervisor).

- **Stage** — where this actor is now
- **Latest act** — its newest document or event, with links
- **Owner** — who is responsible
- **Position** — its stance in one line
- **Next** — its next expected step

Advisory bodies and Member States follow in a table: `Body | Latest act (date) | Position`.

**Milestones.** Forward-looking only, one line each, date in bold at the start. Remove a line once it has happened and add the event to
`TIMELINE.md`.

**What changed.** One table with the headline rows: `Provision | Current law → CCD2 directive | Dutch implementation (36924 / AMvB)`.
Never put a rule that is current law in the column for the new text. Say which version of the Dutch text is described (now: 36924, A).
Link the provision to its page and the text to its extract.

## Provision pages: fixed shape

`**Tracked because:**` one sentence → `## Where it stands` → `## Current law` → `## What the directive requires` →
`## Dutch implementation` → `## Open questions` → `## History` (only if there is any) → `Related:`.

- Say in `Where it stands` whether the rule is Dutch law yet, and in which text it stands: act, decree or regulation.
- Keep adopted text, draft text and requests from parliament apart. A motie is a request, not a rule.
- A claim from a law firm or a stakeholder is marked as such until the primary text confirms it.

## Headings and columns that scripts read

Keep these exactly as they are. The deadline radar and the daily tracker look for them.

- `## Next milestones to watch`, with unchecked `- [ ]` items and full dates (`25 February 2027`).
  Never put a **past** date in an open milestone, not even as provenance: the script reads it as an overdue deadline
- the dashboard row `| **As of** | **DD Month YYYY** (= …) |`
- explicit anchors (`<a id="…">`), because other pages link to them

## Linking

- **Internal** link first: a `docs/` page or an `extracts/` anchor, otherwise the row in [`sources/README.md`](../sources/README.md).
  Relative paths only. Do not link to a page inside a PDF; GitHub cannot open it there.
- **External** link second: the authoritative URL from [`data/documents.yaml`](../data/documents.yaml). Do not invent URLs.
- CI checks links with lychee; hosts that block bots are listed in [`lychee.toml`](../lychee.toml).

## "As of"

**As of** is the date of `last_run` in [`data/tracker-state.yaml`](../data/tracker-state.yaml). The daily tracker keeps it in sync. It
says when the sources were last checked, **not** that the text was reviewed that day.

## Where each update lands

| New information | `STATUS.md` | Also update |
|---|---|---|
| A step in the bill (report, reply, debate, vote) | Netherlands **Stage**, **Latest act**, **Next**; milestones | `nl-pipeline.md`, `documents.yaml` → `sources/README.md`, `TIMELINE.md` |
| New text of the act (Staatsblad) | Dashboard; one-line status; Netherlands block; what-changed table | extracts under `extracts/transposition-nl/`, provision pages, `what-changed.md`, `positions.csv`, `TIMELINE.md` |
| The royal decree on entry into force | Dashboard; one-line status; milestones, including deferred-debit cards (six months later) | `harmonisation-penalties-transitional.md`, `deferred-debit-cards.md`, `Where it stands` on every provision page |
| A step in the decree or regulation | Block on the Implementatiebesluit | `implementatiebesluit.md`, its extract, `creditworthiness.md`, `cost-caps.md`, `advertising.md`, `TIMELINE.md` |
| An AFM publication | AFM **Latest act**, **Position** | `supervision-afm.md`, `TIMELINE.md` |
| A step by the Commission, or a Dutch measure in the NIM list | Commission **Stage**, **Position** | `infringement.md`, `member-state-positions.md`, `TIMELINE.md` |
| An opinion or position | Advisory table | `stakeholders.md` or `fault-lines.md` |

Any change to a count or a stage: check `README.md` and `docs/summary.md` too.
