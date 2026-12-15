# Limited Check Report: N3 and D2 (Round 4)

**Date:** 2026-12-15
**Checker: independent session; did not author the documents or the corrections.**
**Commit checked:** `57d1fb28e2b22cd76003e4b993c908e1fcad008c` Round 4: resolve N3 and D1-D4, add AI disclaimers and methodology note

**Frozen tree.** Recorded at start and end; identical both times. The report is valid.

| Measure | Start | End |
|---|---|---|
| `git log -1 --format='%H %s'` | `57d1fb28e2b22cd76003e4b993c908e1fcad008c Round 4: …` | same |
| `wc -w case-study/Emirates_Supplement.md` | 1352 | 1352 |
| `wc -w case-study/Emirates_Additional_Sources.md` | 4912 | 4912 |

**Scope.** Only N3 and D2, plus confirming what changed in the Supplement. I did not assess the header "AI use" statement, `case-study/AI_Methodology_Note.md`, any other Round 4 item, or live web pages. No document, source, record or `verification-debt.yaml` was edited. This was a check against excerpt files in `sources/`, not against the full SITA PDF (S14 is held as an excerpt only, T2).

## Summary

| Item | Result |
|---|---|
| Supplement diff scope (474934e → 57d1fb2) | **PASSED**: two hunks only, the header "AI use" paragraph (added) and the N3 sentence |
| N3: wording supported by S14 | **PASSED** |
| N3: two quotations verbatim | **PASSED** (2/2; canary 2/2 caught) |
| D2: "screenshots" plural | **PASSED** |

## 1. Supplement diff scope: PASSED

`git diff 474934e 57d1fb2 -- case-study/Emirates_Supplement.md` has exactly two hunks: (a) one added paragraph beginning "**AI use.** Drafted with Claude Code…" plus a blank line, after the status line; (b) line 31, where "concerns remain" became "concerns have been raised". Nothing else in the Supplement changed. The other sentences in that paragraph, both quotations among them, are byte-identical on both sides.

## 2. N3: PASSED

**Text checked (Supplement line 31):** "Accuracy has improved, but concerns have been raised. SITA cites "a 20-fold accuracy improvement between 2014 and 2018 alone," while acknowledging concerns about "built-in biases – particularly concerning passengers of different ethnicities or ages" [S14]. These are a vendor's claims, not independent tests."

**Source:** `sources/reports/2025-10_sita-biometrics-white-paper.md` (Registry ID S14), excerpt section, "Added 2026-12-14" block:
- "Concerns have been voiced over the historical accuracy of biometric algorithms, and the potential for built-in biases – particularly concerning passengers of different ethnicities or ages."
- "But algorithms have improved dramatically in the past decade, with a 20-fold accuracy improvement between 2014 and 2018 alone."

**Support.** "Concerns have been raised" is the same claim as S14's "Concerns have been voiced". It says only that concerns were expressed, not whether they persist. That removes the inference the final check named ("remain" claims they persist, and S14 does not say so). "Accuracy has improved" matches S14's "algorithms have improved dramatically". The next two sentences (unchanged) attribute both points to SITA and label them "a vendor's claims, not independent tests". Read together, the paragraph does not overstate S14. If anything it understates SITA ("improved" rather than "improved dramatically"), which is not an overclaim.

*Observation, not a finding:* the opening clause "Accuracy has improved" is in the narrator's voice before the attribution arrives in the next sentence. The final check accepted this, and the "vendor's claims" sentence frames it. Whether to attribute it inside the clause is the author's choice and outside this check.

**Quotations.**
- *Method.* A script normalised Unicode (NFKC), curly apostrophes, en/em dashes and whitespace, then tested each span as a substring of the S14 excerpt section (text after `## Excerpts`). I also tested the raw, unnormalised strings.
- *Canary first.* Two deliberately false quotations: "a **25**-fold accuracy improvement between 2014 and 2018 alone" and "built-in biases – particularly concerning passengers of different **ages or ethnicities**" (words swapped). Both returned **NOMATCH**. So the method can fail.
- *Result.* "a 20-fold accuracy improvement between 2014 and 2018 alone" → MATCH. "built-in biases – particularly concerning passengers of different ethnicities or ages" → MATCH. On a raw byte comparison the second matches exactly, including the en dash (U+2013). The first matches exactly apart from the trailing comma, which the document places inside the closing quotation mark (the source has "alone."). That is the document's punctuation style, not a change to SITA's words.
- *Attribution and splicing.* Both spans come from SITA's own prose (the publisher of S14), each is quoted separately, and they are not joined inside one set of quotation marks. In the source the concerns sentence comes before the improvement sentence. The document reverses the order, but in separate quotations linked by "while acknowledging". That does not misrepresent either sentence.

## 3. D2: PASSED

**Text checked (Additional Sources, Exhibit 4, line 299):** "transcribed from, and headline confirmed by, the author's screenshots of the page." The word diff shows that "screenshot" → "screenshots" is the only change in this entry.

**Evidence of two images, both the author's:**
- S38 excerpt file (`sources/news/2021-09-06_emirates-release-airport-innovations-original.md`), Retrieval row: "The author opened the page and supplied a screenshot … The AI transcribed the paragraphs below from that screenshot by hand". Accessed 2026-12-14. Notes: "The headline is not visible in the screenshot."
- Same file, "Resolved 2026-12-15 by the author in person": "The author's own screenshot of the page shows the main heading "Emirates carried 15.8 million passengers…"".
- `verification-corrections-2026-12-15.md`, Round 4, D2 row: "The 14 Dec screenshot supplied the transcription; the 15 Dec screenshot confirmed the headline."

One screenshot supplied the transcription and a second confirmed the headline. Both were supplied by the author, so "the author's screenshots" is accurate. The correction record's later line "a transcription of the author's screenshot" (singular) correctly refers only to the transcription image and does not conflict.

## Not run / limits

- The full SITA PDF and the live S38 page were not consulted (outside scope; S14 is an excerpt-only T2 source, and emirates.com refuses automated access per the S38 file). This check confirms the document against the excerpt files only.
- The S38 transcription itself is still marked in its file as not independently checked; this check did not touch it.
