# Transcription guide — `extracts/transposition-nl/` (the Dutch implementing text)

This directory holds the **diffable operative text of the Dutch transposition** — the analogue of the
template's `extracts/council/` versioned compromise sets. Each **significant version** of the implementing
text gets one file per `extract_slices` entry, prefixed with the document id:

- `36924_<slice>.md` — the bill as it stands (gewijzigd voorstel van wet 36924, A, 6 October 2026). The section
  `Gewijzigd…` at the bottom (`#gewijzigd`) lists what changed since the bill as submitted (36924-2).
- The enacted Staatsblad text gets its own prefixed
  set (`stb-<nnnn>_<slice>.md`), structured identically so `git diff` shows what moved.

Slices (from [`tracker.yaml`](../../tracker.yaml)) follow the bill's own ARTIKEL structure:
`36924_artikel-I-wft`, `36924_artikel-II-bw7`, `36924_artikel-III-whc`, `36924_artikel-IV-overgangswet`,
`36924_slotbepalingen`, plus the draft `amvb_implementatiebesluit`.

## Status: transcribed
Files contain the **verbatim Dutch text** of the bill's amending articles (ARTIKEL I–V), transcribed from
the official Kamerstukken XML (`kst-36924-A`). The AMvB file is a **draft summary** (`[DRAFT]`) — refresh
from the Staatsblad once the Implementatiebesluit is published.

## Source & method
- **Source:** the Kamerstukken text (gewijzigd voorstel van wet 36924, A; MvT 36924-3);
  the AMvB from the internetconsultatie. These are **not tracked-change PDFs** — transcribe the
  consolidated statutory text manually. (The template's `pdf_changes.py` PyMuPDF driver does not apply and
  is unavailable on this host.)
- **Anchors:** anchor to the **Dutch provision** numbering — `<a id="wft-4-34a"></a>`, `<a id="bw-7-75-4"></a>`,
  `<a id="bgfo-advertising"></a>`, etc. — because `docs/provisions/*` and `data/positions.csv` link to
  these. Keep them stable across versions so links survive a nota van wijziging.
- **Faithfulness:** verbatim statutory wording (the amended article text as it would read); mark
  not-yet-final passages `[draft — verify against Staatsblad]`.

## Link check
`python3 ../../.claude/skills/transcribe-council-extract/linkcheck.py ../..` — must end "0 broken".
