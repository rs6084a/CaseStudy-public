# AI Development Methodology Note

**Applies to:** *Emirates at Dubai International* — Main Case, Technical Supplement and Additional Sources
**Author:** Rafah Shlla · ITEC-617 Information and Technology · American University, Kogod School of Business · Fall 2026 · Instructor: Professor Silverman
**Methodology:** Agentic AI Case Study Development Starter Kit, v4.5.0
**Status:** Submission version. This note describes the package as of 16 December 2026, after the author's personal checks.

---

## What the AI tools did

| Tool | Role |
|---|---|
| **Claude Code** (Anthropic) | Assessed and registered sources, wrote verbatim excerpt files, drafted all three documents, applied the author's revisions and six rounds of verification corrections, verified and registered the sources ChatGPT located, and ran the verification checks described below. |
| **ChatGPT** (OpenAI), used by the author | Located candidate sources, among them the IATA 2024 passenger survey (S39), the NIST guideline (S41), the Abu Dhabi Media Office release (S42) and the Frost & Sullivan analyst white paper (S43). Reviewed drafts and verification findings, and reported reading original pages that Claude could not open. Separately, helped the author develop the two-page summary report from the author's own reflections; that report is not part of this repository and was not checked by Claude. |
| **Perplexity**, used by the author | Gathered early research leads and an evidence table, which Claude cross-checked against the source registry. Three quotations from this research could not be located in any source and were excluded. |

The author chose the topic, framing and protagonist, decided every disputed point, and revised the drafts. No interviews were conducted.

## How AI output was controlled

- **A lead is not a source.** Material from ChatGPT or Perplexity entered the package only after the original source was read and registered with a dated, verbatim excerpt. Where only ChatGPT could read a page, its report is recorded as AI-assisted evidence, not as confirmation.
- **Quotation rules.** Quotation marks enclose only words found in a registered excerpt. Square brackets mark corrections and an ellipsis marks an omission. Paraphrase is never placed in quotation marks.
- **Unsourced content is logged.** Claims written from the AI's general knowledge were recorded in `verification-debt.yaml`, and none remain in the documents unsourced.
- **Freeze date.** Nothing published after 3 November 2025 is used. Fourteen items published after that date, or undated, were excluded.

## Verification performed

1. **Independent verification** (15 Dec 2026) by a Claude Code session that had not drafted the documents. It traced 121 quoted spans, compared 264 excerpt paragraphs from 38 sources with the live pages and checked 40 bibliography URLs, of which 39 resolved. It reported 21 findings, none critical. Its finding F1, on a headline, was later shown to be wrong by the author's own screenshot and was withdrawn.
2. **Corrections** in four rounds before the formal run (items 7 and 9 describe two more), each recorded in `verification-corrections-2026-12-15.md`.
3. **Re-verification** of rounds 1 and 2 by a separate Claude Code session. It found 17 fixes complete, one fix incomplete and seven small new problems introduced by the corrections, all of which were then corrected.
4. **Final checks**, each by a separate session limited to the changed passages: one of round 3, which found no critical or should-fix problems, and one of the round-4 sentence correction in the Supplement, which passed.
5. **Analyst source S43** (Frost & Sullivan, 2023), located by ChatGPT, was fetched and read in full by Claude, then added in one Main Case passage and one bibliography entry. A separate session checked the addition: the case text passed, and three minor wording issues in the source records were then corrected. The formal `/verify-all` run (item 6) re-checked those corrections against the PDF and found them accurate.
6. **Formal `/verify-all`** (15–16 Dec 2026) by a separate session, against a frozen package. **Result: Needs Review. No clean run has been achieved.** It found no critical defects. It traced 97 quotations, of which 95 were verified and 2 (the same S38 phrase) were verified against the excerpt only. It recalculated 18 figures with no errors and found all 41 links it could request working; the 42nd (S38) could not be checked. Three checks could not run because emirates.com refuses automated access: the S38 original, the emirates.com originals of four Dubai Media Office copies, and the S38 link. Under the methodology these block a clean result until the author's personal checks are completed. It rated source balance MEDIUM and reported two minor warnings, five nits and one observation.
7. **Corrections to the `/verify-all` warnings**, made afterwards in wording and source records only, were checked by a separate session limited to those changes (16 Dec 2026). It found all eight fixed and no critical issue. It raised one should-fix and four minor points about the records, one Additional Sources exhibit row and this note's wording. Those points were then corrected without a further independent check.
8. **The author's personal checks** (15–16 Dec 2026). The author opened the original pages and personally confirmed every item reserved for a human: the S38 release (date, the 2019 testing statement, camera count and usage figures), the headlines, dates and attributions of S16, S20 and S38, and ten passages in the emirates.com originals of four releases (S05, S06, S28, S32). All matched. Before this, ChatGPT had reported opening the same emirates.com originals and confirming most of the same points (14–16 Dec 2026): for S38, the date, headline and usage figures, but not the 2019 testing statement or the camera count; for the four releases, all ten passages. Those reports were recorded as AI-assisted evidence only and closed no item; each item was closed only on the author's own reading. Claude never read the emirates.com originals. The author's checks address the three checks the formal run could not perform (for the four releases, by the ten passages listed, not a full side-by-side comparison), but that run's result is still recorded as Needs Review; it was not re-run.
9. **A citation correction found by the author.** While checking S16, the author found that it does not contain the AED 128 billion figure; that figure comes from S18. The citations in the Main Case and Additional Sources Exhibit 3 were split so each wording sits beside its own source, and a separate session confirmed the change against the sources and live pages (16 Dec 2026). The written checklist was correct; Claude's walkthrough had wrongly asked the author to look for both figures in S16.
10. **A final targeted check** (16 Dec 2026) by a separate session covered the edits not checked before: the follow-up points after item 7, removal of the DRAFT labels, this note, the AI-use paragraphs in all three documents, the shortened S07 source file and the verification records. It found no critical issue; three should-fix points in the records and four minor wording points in this note, all then corrected.

Full reports are kept on the repository's `verify/` branches. Every step and every tool is logged in `ai-usage-log.md`.

## Limitations

- **Some source text could not be read by machine.** emirates.com refused automated access, so the S38 excerpt is a transcription of the author's screenshot, and five sources were checked against their originals only by the author in person. No automated check covers them.
- **The last corrections were not independently checked.** The wording corrections made after the final check (item 10) to this note and to the verification records were not checked again. No case text changed in them.
- **Source balance is weighted toward Emirates.** About two-thirds of the quotations in the Main Case come from Emirates or its executives, and no passenger or staff member is quoted by name.
- **Program figures are company or government claims.** Every number about Emirates' biometric program comes from Emirates or the GDRFA. No independent audit was found.
- **The evidence base is public and partly paraphrased.** Several interviews are reported mostly in paraphrase and are not quoted as the speaker's words.
- **AI checks are not proof.** A passed check means that check found nothing in what it examined. AI-drafted text may carry biases from the tools' training data.
- **Word counts depend on the method.** Counts are recorded in `verification-corrections-2026-12-15.md` using two methods, because the course's counting method was not specified.
