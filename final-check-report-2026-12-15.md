# Final Check Report: Correction Round 3 (Emirates Biometrics Case Package)

**Date:** 2026-12-15
**Checker: independent session; did not author the documents, the earlier verification reports, or the corrections.**
**Commit verified:** `474934ef52b712932d555831b2e2a92aa82cdc1c` Correction round 3: resolve R1 and N1-N7, update S38 note, trim Additional Sources (the tip of `origin/main` at the start and end of this run)
**Scope:** `git diff 773731f 474934e -- case-study/ sources/ lessons_learned.md`, plus the round-3 records (`verification-corrections-2026-12-15.md` "Round 3", `ai-usage-log.md` steps 11–14). Findings source: `reverification-report-2026-12-15.md` on `origin/verify/reverification-2026-12-15`, which I read but did not merge.
**Procedure:** `verification-handoff-prompt-round3.md`; `AGENTS.md` (*Who Verifies*, *Verify a frozen tree*, *A Check That Cannot Run Must Say So*, *Quoting Rules*).

## Frozen tree

| File | `wc -w` C locale (start = end) | `wc -w` UTF-8 (start = end) | SHA-256 prefix (start = end) |
|---|---|---|---|
| `case-study/Emirates_Additional_Sources.md` | 4,867 | 4,896 | `bb987200593f` |
| `case-study/Emirates_Case.md` | 2,784 | 2,787 | `10a33888df82` |
| `case-study/Emirates_Supplement.md` | 1,297 | 1,301 | `650ee7f24381` |

No count changed during the run, so the report stands. I edited no document, source, registry, log or `verification-debt.yaml`. I closed no debt item and did not touch `VERIFICATION_PLEDGE.md`. This report is the only file committed.

**How to read verdicts.** PASSED means the check examined the stated items and found nothing; it does not mean nothing is there. NOT RUN means the check could not execute.

## Summary

| # | Check | Items examined | Verdict |
|---|---|---|---|
| 1 | Did each fix land? | 11 items (R1, N1–N7, S38 note, 2 registry nits), each against the re-verifier's quoted wording, the current text and the source excerpt | **9 FIXED, 1 PARTLY FIXED (N3), 1 FIXED with a nit (S38 note)** → FOUND 1 ISSUE |
| 2 | Did round 3 introduce anything new? | Every changed line: 3 hunks in the Main Case, 4 in the Supplement, 29 changed lines in Additional Sources, 2 registry rows, 3 lesson passages | **FOUND 2 ISSUES** in the documents (both nits: N3 residual counted in check 1; S38 note wording). No source, citation, figure, quotation, exhibit row or bibliography entry was lost |
| 3 | Quotations in changed lines | 15 quoted fragments in changed lines (12 in documents, 3 in `lessons_learned.md`); plus a whole-document sweep of 153 fragments for S38-only wording | **PASSED** (12/12 document fragments verbatim; 0 S38-only spans in any document). Canary run caught 3/3 false quotations and 2/2 S38-only spans |
| 4 | Word counts | 3 documents, 5 methods | **PASSED against the limits.** Main Case figures in the record are 1 word low (nit, see D3) |
| 5 | Records | Round 3 section of the correction record; `ai-usage-log.md` steps 11–14 | **FOUND 3 ISSUES** (1 minor, 2 nits) |
| 6 | Unchanged by design | Discussion questions, Main Case headings, dilemma sentence, freeze date, debt statuses | **PASSED** |
| — | Live S38 page; live pages generally | — | **NOT RUN** (see the last section) |

**Overall.** Round 3 landed. R1 is fixed: no wording found only in S38 remains inside quotation marks in any of the three documents. I found **no critical and no should-fix defect**. One item (N3) is only partly fixed; the rest of what I found is minor or a nit, mostly in the records. Publication still depends on the author's personal checks of debt items 2–4, which this run does not touch.

---

## 1. Did each fix land?

| ID | Status | Evidence |
|---|---|---|
| **R1** | **FIXED** | Exhibit 1B lines 50–51 now read "More than 58,000 (cumulative)" and "More than 380,000 (cumulative)", unquoted, cited S30, S31, S38. S30: "Over 58,000 customers have used the verification option to access the Emirates Lounge, while it has helped 380,000 board their flights." S31: "over 58,000 customers have used the system to access the Emirates lounge, and over 380,000 people have used it for biometric boarding to date." "Cumulative" is a fair reading of S30/S31's "have used" and S31's "to date" (S38's "Since implementation" is no longer quoted). The row labels ("Customers who used biometric gates to board") use S38's framing but are unquoted labels, which is acceptable. Dating note (line 262): "2019 for testing (S30, S38)"; S30: "began testing and implementing biometric technology in 2019" (S31 also: "Following a testing program in 2019"). A tracer sweep of all three documents found **no quoted span that matches only the S38 excerpt** (153 fragments). "Since implementation", "more than 380,000 customers" and "biometric gates to board their flight" no longer appear in quotation marks anywhere. |
| **N1** | **FIXED** | Heading now "1C. Immigration technology and processing times at DXB (mainly GDRFA and Dubai Airports figures)". It now fits the gate-count rows (S23, S26). The S27 row is DXB departures to the US (S27: "customers flying from Dubai… at the departure gates"), so "at DXB" holds. |
| **N2** | **FIXED** | Main Case line 58: "over 30 cameras in 2021 [S30, S31, S38]"; Supplement table line 37: "S30, S31, S38, S06". S30: "over 30 biometric cameras in operation"; S31: "over 30 biometric cameras in operations". Additional Sources 1B line 49 (unchanged): "over 30", S30, S31. The figure no longer rests on S38, and all three documents now cite S30 and S31. Observation only: the citation sets are not identical (1B line 49 omits S38; the timeline row 244 lists "S38, S30, S31"). I do not count that as a defect. |
| **N3** | **PARTLY FIXED** (minor) | Now: "Accuracy has improved, but concerns remain." "Contested" is gone, so the overclaim the re-verifier named is fixed. But S14 says only that "Concerns have been voiced over the historical accuracy of biometric algorithms, and the potential for built-in biases…" and then answers them: "But algorithms have improved dramatically in the past decade…". S14 does not say the concerns **remain**; the vendor frames them as historical and largely answered. "Remain" is the case's inference, stated in the narrator's voice. It is a small stretch, and the next sentence ("These are a vendor's claims, not independent tests") partly offsets it. Wording such as "but concerns have been raised" would match S14 exactly. Whether this matters is the author's call. |
| **N4** | **FIXED** | "Its scope, country and date differ from Emirates', so it cannot guide cost estimates." The comparison now has a referent. Orlando figures unchanged and match S15 ("30 international departure gates… two Federal Inspection Stations… $4 million"). |
| **N5** | **FIXED** | "The comparison is of financial scale across different periods, not of value:" The ambiguity is gone; arithmetic (85 ÷ 14,000 = 0.61%) and the rest of the paragraph are unchanged. |
| **N6** | **FIXED** | Al Khaili is "director general" in Main Case line 74, Additional Sources 1E (line 95) and Exhibit 2 (line 217). S34: "Saeed Al Khaili, director general at the ICP". The GDRFA title at Main Case line 52 was also aligned (S24 prints "director-general"; it is not quoted, so the styling is a free choice). Capitalised "Deputy Director General of GDRFA" (AS line 156) and "IATA's Director General" (Supplement line 14) remain; they are other people, titles before a name, and outside N6. ICP is spelled out in 1E above Exhibit 2. |
| **N7** | **FIXED** for lessons 3 and 4; new lesson 11 has an inaccuracy (see D1) | Lesson 3: "with the airport-innovations wording as the subheading" matches the S38 excerpt ("Its airport innovations facilitate safe resumption of travel…"). Lesson 4 now says the number survives "without the unverifiable wording", with a marked correction stating that Exhibit 1B still carried it until R1 and that Main Case line 52 ("began testing and implementing biometric technology") is still quoted from S38, retained and disclosed pending debt item 2. That is accurate: the quotation is at line 52 and is unchanged. |
| **S38 note** | **FIXED**, with a nit (D2) | Exhibit 4 now says the entry is "transcribed from, and headline confirmed by, the author's screenshot of the page. Verifier finding F1 was withdrawn as a verifier error." The substance (headline confirmed by the author; F1 withdrawn) matches the settled matter and `verification-debt.yaml` item 3. See D2 on "the author's screenshot". |
| **Registry nit: S42** | **FIXED** | "biometrics in the new terminal at Zayed International from Nov 2023". S42: "As part of the launch of the new terminal at Zayed International Airport in November 2023…". "Terminal A" is gone from the row. |
| **Registry nit: S34** | **FIXED** | "RESTATES government announcement (S42)". This now matches the bibliography's "Restates S42". |

## 2. New defects introduced by round 3

| # | Severity | Location | Text | Source / evidence checked | Problem |
|---|---|---|---|---|---|
| D1 | Minor (records) | `lessons_learned.md`, lesson 11 | "The same round's word-count trims introduced seven small new defects (N1–N7), among them 'remains a question' becoming 'remains contested'." | Re-verification report, section 2 | The re-verifier traced only N3 and N4 to word-count trims. N1 came from the F15 heading fix, N2 from the F5 citation change, N5 from the F6 rewording, N6 from the F13 title change, and N7 is a records finding. They came from rounds 1–2, not "the same round" as the one-place F2 fix. Three of the seven were nits, not "defects" of equal weight. The lesson's point (trims can change meaning) stands on N3 and N4, but the attribution is wrong. `ai-usage-log.md` step 11 repeats it ("mostly by word-count trims"); see check 5. |
| D2 | Nit | Additional Sources, Exhibit 4, S38 entry (line 297) | "transcribed from, and headline confirmed by, the author's screenshot of the page" | S38 excerpt file; `verification-corrections-2026-12-15.md` line 85; `verification-debt.yaml` item 3 | The singular implies one image. The S38 excerpt file says the transcription was from a screenshot accessed 2026-12-14 in which "The headline is not visible". The headline was confirmed from the author's own screenshot of 15 Dec (correction record, F1 row). Two images, so "the author's screenshots" or similar would be accurate. This does not affect the headline itself, which is settled. |

N3's residual ("concerns remain") is also a round-3 wording; it is counted under check 1, not repeated here.

**Trimmed passages checked and found clean** (meaning unchanged, grammar sound, nothing lost): introduction (line 13); both convention bullets (17–18); the 1C note (71); the interpretive caution (170; "No 2025 statement says…" is slightly broader than "None of the 2025 statements says…", but is consistent with "What the Evidence Does Not Show" item 3, "No source states…"); the IDEMIA lead-in (184; the dropped "On DWC biometrics" is supplied by the Theme D heading and the sentence after the quotation); the AP note (199); the Exhibit 4 format line (268); the exclusions line (326; all X IDs kept; the freeze date is still stated at line 6 and in the line 330 heading); "What the Evidence Does Not Show" item 3 (334); and the 13 bibliography descriptions (S01–S04, S06, S21, S29, S30, S32, S36–S39). S39's "Located by the author's ChatGPT research" is now only in the registry (row S39), as the record says.

**Mechanical comparison of Additional Sources, 773731f vs 474934e:** 41 bibliography entries both times; 100 table rows both times; 25 block-quote lines both times; 197 source-ID mentions both times; 41 distinct URLs both times; the same X IDs. S30 mentions rose by 1 (line 262), and S06 mentions fell by 1. The S06 change is the S37 description ("Reproduces S06; confirms its wording"), a cross-reference, not a citation. The only numbers removed are from the deleted file name `verification-corrections-2026-12-15.md` and the "3 November 2025" in the exclusions line.

## 3. Quotations in changed lines: PASSED

- **Method.** A script took every `+` line of the scoped diff, extracted spans in straight or curly double quotation marks and block quotes, split them at ellipses and bracketed text, normalised case, punctuation and dashes, and searched the excerpt sections (text after `## Excerpts`) of every file in `sources/`. It also flagged spans found **only** in the S38 excerpt. Bibliography title lines were skipped (titles unchanged in round 3). Single-word quotations (for example "(DXB)", "goes") were below the fragment threshold and were checked by eye.
- **Result.** 12 of 12 document fragments matched verbatim, each in the cited source: "from 25 seconds to just seven seconds" (S34, S42); "as long as it is reasonably necessary for the purposes for which it was collected" and "can be processed in other Emirates' systems" (S29); "completely independent" (S02); "Since 2017" (S06); "began testing and implementing biometric technology" (S30 as reporter prose and S38; the retained, disclosed line 52); "pre-populated biometric database" (S32); "a 20-fold accuracy improvement between 2014 and 2018 alone" and "built-in biases – particularly concerning passengers of different ethnicities or ages" (S14); "integrated smoothly with existing biometric systems" (S20); "where Smart Path exists" (S14). The 3 unmatched fragments are in `lessons_learned.md` and quote the case's own former wording ("remains a question", "remains contested") or the S38 headline (which is in the excerpt header, not its excerpt section). They are expected.
- **Whole-document sweep (for R1).** 153 fragments across all three documents, 0 unmatched, **0 found only in S38**.
- **Is the tracer working?** I wrote a scratch file with three falsified quotations ("25-fold" for "20-fold"; "reasonably needed" for "reasonably necessary"; "just six seconds" for "just seven seconds") and the two old R1 spans. It flagged all three false quotations as UNMATCHED and both R1 spans as S38-ONLY.
- **Limits.** The tracer proves the words exist in some excerpt. I checked by hand that each round-3 quotation is attributed to the right source and speaker and is not spliced. I did not re-check unchanged quotations.

## 4. Word counts: PASSED against the limits

| Document | `wc -w` C | `wc -w` UTF-8 | Body after header rule (whitespace split, Unicode) | Body excl. discussion questions | Alphanumeric tokens only (whole file) | Limit / target |
|---|---|---|---|---|---|---|
| Additional Sources | **4,867** | **4,896** | 4,827 | — | 4,350 | 3,000–5,000; author target ≈4,850–4,900 |
| Main Case | 2,784 | 2,787 | 2,671 | **2,483** | 2,771 | 1,500–3,000; target 2,000–2,500 body |
| Supplement | 1,297 | 1,301 | **1,200** | — | 1,243 | 500–1,500; target 1,000–1,200 body |

Method: `LC_ALL=C wc -w` and `LC_ALL=C.UTF-8 wc -w`; body counts with Python `str.split()` on the text after the first `---` line, and up to `## Discussion Questions` for the Main Case. Additional Sources is inside 5,000 by every method, and inside the 4,850–4,900 target by both `wc` locales. The Supplement body is exactly at 1,200. The Main Case is inside the target only with the discussion questions excluded, as before. The record's Main Case figures are one word low (D3).

## 5. Records: FOUND 3 ISSUES

| # | Severity | Location | Problem |
|---|---|---|---|
| D1 (records part) | Minor | `ai-usage-log.md` step 11 | "Seven new minor findings (N1–N7), all introduced by rounds 1–2, mostly by word-count trims." Only N3 and N4 came from trims (see D1 above), and the re-verifier graded N4–N6 as nits. The closing "Cross-tool note" ("seven small defects from 21 corrections") is accurate. |
| D3 | Nit | `verification-corrections-2026-12-15.md`, Round 3 word-count table; `PROJECT_CONTEXT.md` | Main Case recorded as 2,783 (C) / 2,786 (UTF-8) / 2,670 body / 2,482 excluding DQs. Actual at 474934e: 2,784 / 2,787 / 2,671 / 2,483. Round 3's Main Case changes add exactly 5 words to the re-verifier's 2,779 (director-general → director general +1; [S38] → [S30, S31, S38] +2; the N5 rewording +2), so 2,784 is right. Still within every limit. Additional Sources and Supplement figures reproduce exactly. |
| D4 | Nit | `verification-corrections-2026-12-15.md`, "Word budget" row | The list of trimmed passages omits two that changed: the AP note in Theme E (line 199, "AP was quoting the privacy statement as it stood in 2021" → "AP quoted the 2021 version") and "What the Evidence Does Not Show" item 3 (line 334, "does not mention biometrics" → "omits biometrics"). Both keep their meaning. |

Otherwise, every claimed fix in the Round 3 table matches the diff. The "before" wording matches 773731f and the "after" wording matches 474934e for R1, N1–N7, the S38 note and both registry rows. The claim that "No source, citation, figure, quotation, exhibit row or bibliography entry was removed" holds (see the mechanical comparison in check 2), apart from the intended removal of the R1 quotation marks. The record correctly says the corrector and the self-checker were the same session. `ai-usage-log.md` steps 12–14 match what the diff and the handoff prompt show.

## 6. Unchanged by design: PASSED

- **Discussion questions:** the Main Case diff has three hunks (lines 19–21, 51–53, 57–59). Nothing at or after `## Discussion Questions` (line 100) changed.
- **Main Case section headings:** no heading line in the diff; the nine `##` headings are as before.
- **Strategic dilemma:** the sentence beginning "The harder question is how much Emirates should keep investing…" is byte-identical on both sides of the hunk. Only the N5 sentence in that paragraph changed.
- **Freeze date:** "3 November 2025" is unchanged at Additional Sources line 6 and the line 330 heading, and in the Main Case. Its only removal is in the reworded exclusions line, which still says "post-freeze". No changed passage introduces post-freeze material.
- **`verification-debt.yaml`:** no diff between 773731f and 474934e. Item 1 resolved, item 2 flagged, items 3 and 4 unverified, item 5 resolved. `VERIFICATION_PLEDGE.md` unchanged.

---

## What I could not check, and why

1. **S38 live page (emirates.com): NOT RUN, by instruction.** emirates.com refuses automated access, and the handoff said not to work around that. I made no attempt. R1 and N2 were checked against the S30 and S31 excerpts, and the S38 wording against the S38 excerpt file (a hand transcription from the author's screenshot, which is not in the repository). The S38 figures remain open under debt item 2 for the author.
2. **Live pages generally: NOT RUN.** I compared changed passages with the excerpt files only and fetched no live page. Excerpt fidelity rests on the earlier reports' live comparisons.
3. **Private full texts** in `sources/private/` are git-ignored and not in this clone. No round-3 change needed them.
4. **The author's screenshots** (14 Dec transcription and 15 Dec headline confirmation) are not in the repository, so D2 rests on the records' description of them.
5. **Unchanged passages** were outside scope and were not re-verified, except for the whole-document sweep for S38-only quotations (R1).
6. **The professor's word-counting method** is not in the repository. The package is inside the limits by every method I tried.
