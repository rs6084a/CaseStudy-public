# Targeted Check: Round 5 corrections (`/verify-all` warnings W1–W8)

Date: 2026-12-16 (UTC)
Commit checked: `6b88824d5a6920420ce09c78f048a343c65e45df` ("Round 5: resolve /verify-all warnings W1-W8; update methodology note")
Scope: `git diff 3e93a48 6b88824 -- case-study/ sources/ verification-debt.yaml`, plus the "Round 5" section of `verification-corrections-2026-12-15.md`. Findings checked against: `verify-all-2026-12-15.log` on `origin/verify/verify-all-2026-12-15` (read only, not merged).

**Checker: independent session; did not author the documents or the corrections.**

This session edited no document, source, record, `verification-debt.yaml` or `VERIFICATION_PLEDGE.md`. It closed no item and merged nothing. The only file it wrote is this report.

## Frozen tree

| File | `wc -w` C (start = end) | `wc -w` C.UTF-8 (start = end) | Limit |
|---|---|---|---|
| case-study/Emirates_Additional_Sources.md | 4949 | 4977 | 5,000 |
| case-study/Emirates_Case.md | 2896 | 2899 | 3,000 |
| case-study/Emirates_Supplement.md | 1356 | 1360 | 1,500 |
| case-study/AI_Methodology_Note.md | 1014 | 1019 | — |

`git log -1` gave the same SHA at the start and at the end, and `git status` was clean at the end. **The tree did not move during the check, so the report is valid for this commit.**

## Summary

| Item | Result |
|---|---|
| 1. Each fix landed and is accurate | **FOUND 2 ISSUES (minor).** W1–W8 are all FIXED. Two residual records points are listed below. |
| 2. Nothing new introduced | **PASSED.** No other text changed, all word counts are within their limits, and no citation or quotation broke. |
| 3. Methodology note | **FOUND 3 ISSUES (1 should fix, 2 minor).** |
| 4. Quotations in changed lines | **PASSED.** 9 of 9 genuine spans were found; 5 of 5 false canaries were rejected. |

No critical issue was found. Live comparisons all ran: the S10, S07 and S21 pages returned HTTP 200 and the S14 PDF was downloaded. No check in this report was NOT RUN.

## 1. Each fix landed and is accurate

| ID | Verdict | Evidence |
|---|---|---|
| W1 | **FIXED** | Additional Sources l.234 now reads `Together initiative launched by…`, without quotation marks. The word-diff of the documents shows only `"Together"` → `Together` on that line. |
| W2 | **FIXED** | I fetched the live Khaleej Times page (HTTP 200). The restored S10 paragraph is identical to one `<p>` element on the page, starting at "As part of the move" and ending "most construction projects.". It is complete at both ends and keeps "during on the sidelines" as printed. Main Case l.70 and Additional Sources l.183 can now be checked against the committed excerpt. |
| W3 | **FIXED** | Main Case l.22 now reads "aircraft, facilities, equipment, companies and technology". S05 excerpt l.73: "new aircraft, facilities, equipment, companies, and the latest technologies". This matches Additional Sources l.37. The text is not in quotation marks. |
| W4 | **FIXED** | Supplement l.33 now opens "In this supplement's reading,". All four "Why it matters" paragraphs (l.22, 33, 47, 69) now use the label, as the l.10 convention requires. |
| W5 | **FIXED** | I fetched the live Arab News page (it redirected to the canonical path, HTTP 200). Its article body has seven `<p>` paragraphs, indices 1–7, with nothing between them: no other `<p>` and no other text node. Each of the seven excerpt paragraphs matches its live paragraph exactly and in order. The six omission marks were correctly removed, and no `[…]` remains in the file. |
| W6 | **FIXED** | In `pdftotext` output of the S14 PDF, page 1 reads "FACE THE / FUTURE" and then "Get it right: SITA biometrics white paper" as a separate printed line. The bibliography (l.315) now cites that line alone. |
| W7 | **FIXED (note accurate)** | Today's response header was `last-modified: Thu, 28 May 2026 17:51:42 GMT`. `pdfinfo` gives CreationDate and ModDate as 15 Oct 2025, and Pages as 50. I spot-checked two Supplement S14 quotations ("a 20-fold accuracy improvement between 2014 and 2018 alone"; "built-in biases – particularly concerning passengers of different ethnicities or ages") and both are present. The note's claim that byte identity cannot be established is correct. |
| W8 | **FIXED** | The `verification-debt.yaml` diff is a single line, the header comment. The six `status:` values are unchanged: the example line plus `resolved`, `flagged`, `unverified`, `unverified`, `resolved`. Items 2, 3 and 4 remain open. |

**Issues (minor, records; the author's call):**

- **1a. W1 leaves an unsourced name in place.** The quotation marks are gone, as the log recommended. The prose still names the initiative "Together", however, and the corrections table itself says "no source text contains the word". I re-fetched the live S21 page: "Together" occurs 0 times. The page calls it "This unique collaborative approach involving Emirates airline, Dubai Customs, [GDRFA], Dubai Police and Dubai Airports, was launched in May". The convention breach is fixed, but an unsupported proper name now stands as plain fact. The log offered two ways to fix this: remove the marks, or source the name. If the author wants it, a neutral description ("Joint stakeholder approach launched by…") would remove the dependency.
- **1b. S07 is now arguably the full article, not an excerpt.** As served today, the seven paragraphs are the whole article body. The page holds nothing before paragraph 1 except the byline and date, and nothing after paragraph 7 except "Related" links. The Processing row still says "**EXCERPT ONLY** (seven consecutive paragraphs…)" and the Tier row says "full text not stored". These statements are not false about the 2018 original, which I cannot see, but they understate what the file holds. This matters only for the author's "excerpts only, repository will be public" decision.

## 2. Nothing new introduced

- **Documents.** I ran `git diff --word-diff=porcelain` on the three case documents. It shows exactly four changes, W1, W3, W4 and W6, and nothing else.
- **Sources.** The diff touches only the S07 Processing row and its six `[…]` lines, the S10 note and paragraph, and two S14 notes.
- **verification-debt.yaml.** One comment line changed.
- **Word counts.** They agree with the Round 5 table. The changes explain them:
  - Additional Sources falls by 3 (C) and 4 (UTF-8). This is because "Face the Future —" was removed, and GNU wc 9.4 does not count "—" as a word in the C locale.
  - Main Case rises by 1, for "companies".
  - Supplement rises by 4, for "In this supplement's reading,".
  - All counts are within the limits in both locales.
- **Citations.** Every changed line keeps its citation: S21, S05 and S14. The S14 bibliography title is a substring of the excerpt-file heading, so title tracing still resolves.
- **Meaning.** Only W3 changes meaning: it adds a category that S05 contains. That change makes the text more accurate.
- **Corrections file (nit).** The Round 5 table's W2 "Before" cell says the paragraph "stopped mid-sentence". It actually ended at a full sentence that lacked its period ("…a second runway at DWC"). The S10 note's "mid-paragraph" is the accurate wording. This is trivial and is not counted as an issue.

## 3. Methodology note (changed passages, l.33–36 and l.44)

I compared the note's claims with the log:

| Claim in the note | Log | Verdict |
|---|---|---|
| Needs Review; no clean run | "Overall Status: Needs Review" | ✓ |
| no critical defects | "I found no critical defect" | ✓ |
| 97 quotations, 95 verified, 2 (same S38 phrase) excerpt-only | Quotes verdicts: 95 VERIFIED, 2 NOT RUN primary (MC l.54, MN l.41) | ✓ |
| 18 figures recalculated, no errors | "18 recomputations … Arithmetic errors: 0" | ✓ |
| "41 of 42 links working" | 41 requested, all HTTP 200; 1 (S38) NOT RUN | see 3c |
| three NOT RUN checks (S38 original, DMO originals, S38 link) | NOT RUN items 1–3 | ✓ |
| block a clean result until personal checks complete | "Blocks until debt item #2 / #4 is closed" | ✓ |
| bias MEDIUM | "Risk level: MEDIUM" | ✓ |
| "two minor warnings and six nits" | W1, W2 minor; W3–W6 and W8 nits (5); W7 "observation". Executive summary: "one minor defect … seven nits or observations" | see 3b |
| S43 re-check: corrections re-checked against the PDF and accurate | Detailed report §1: cover line, p.2/p.5/p.13 excerpts, PDF dates and registry row: "All match" | ✓ |
| "About two-thirds of the quotations in the Main Case come from Emirates or its executives" | 26/38 quoted spans = 68% (Al Redha 15, company copy 8, Sheikh Ahmed 3), counting short spans | ✓ (the log counts "quoted spans", not quotations, but "about two-thirds" is fair) |
| "no passenger or staff member is quoted by name" | "Passengers and staff have no named voice" | ✓ |

**Issues:**

- **3a (should fix): item 7 reports a check that had not happened.** Item 7 (l.35) says the Round 5 corrections "were checked by a separate session limited to those changes. See `verification-corrections-2026-12-15.md` for the result." At commit 6b88824 that check had not taken place: this report is that check. The cited file contains no result, and its Round 5 section ends "**Next step:** a targeted independent check". The sentence states as completed a check that was still pending, and it points readers to a result that is not there. That makes it the one overstatement of verification in the changed passages. Once this report exists, the sentence can be made true by recording this report's actual result, including the issues it found, in the corrections file, and by wording item 7 to match.
- **3b (minor): the warning count does not match the log's own labels.** The log labels W7 an "observation", not a nit, and its executive summary counts "one minor defect … seven nits or observations". "Two minor warnings, five nits and one observation" would match the Warnings section exactly.
- **3c (minor): the link count could be misread.** "Found 41 of 42 links working" can be read as one broken link. The 42nd (S38) was not checked: it is NOT RUN, which the next sentence then lists. "Found all 41 links it could request working; the 42nd (S38) could not be checked" would remove the ambiguity.
- **Not counted as an issue (outside the changed lines):** l.6 still says the note "describes the package as of 15 December 2026", while items 6 and 7 now describe events of 16 December. The author may want to update it when the DRAFT label is removed.

Apart from 3a, nothing in the note overstates verification. Item 6 states plainly that no clean run has been achieved, and the limitations section is unchanged except for the new, accurately supported, source-balance bullet.

## 4. Quotations in changed lines

**Method.** A script normalises Unicode, typographic quotes, dashes and whitespace, strips HTML tags and scripts, and searches for exact substrings of the live page text or the `pdftotext` output. For S07, a separate script compared each excerpt paragraph with each live `<p>` exactly.

**Canary test, run first.** Each false quotation was a near-miss of a real span. All five were reported NOT-FOUND:
- "Dh2-billion" for "Dh1-billion" (S10)
- "on the sidelines" with "during" silently smoothed out (S10)
- "Chairman" for "Executive Chairman" (S10)
- "biometric white paper" for "biometrics white paper" (S14)
- "30-fold" for "20-fold" (S14)

The true controls were found.

**Results.** Spans in changed lines: 9. Spans verdicted: 9. All were found.

- **S10 page:** the full restored paragraph; "Khalifa Al Zaffin, Executive Chairman of Dubai Aviation City Corporation" (note); "during on the sidelines" (note); the "The announcement was made by … The Airport Show" span in the corrections table, which lies inside the matched paragraph.
- **S14 PDF:** "Get it right: SITA biometrics white paper" (bibliography and note); "FACE THE FUTURE" (note).
- **S07 page:** all seven paragraphs match exactly.

Two further spans are not quotations of a source and were not traced: "Together" in the corrections table, which is quoted as the document's own former text, and "resolved" in the debt comment.

## For the author

W1–W8 have all landed correctly. Before the methodology note is final, item 7 (3a) should be made true: record this report's result in the corrections file and word item 7 to match. Points 1a, 1b, 3b and 3c are minor, and whether to act on them is your call. Any edit made in response is itself a change round. Under AGENTS.md, a separate session should check it.
