# Re-verification Report: Emirates Biometrics Case Package (Correction Rounds 1 and 2)

**Date:** 2026-12-15
**Verifier: independent session; did not author the documents, the first verification report, or the corrections.**
**Commit verified:** `85b96b8f175397f168dae9a2ef0c737d8a036d60` ("Round 2 corrections: register S42 … add re-verification handoff prompt"), the tip of `main` at the start and the end of this run.
**Findings checked:** `verification-report-2026-12-15.md` on `origin/verify/independent-2026-12-15`, which verified `main` at 5dd1210. That branch was read and not merged.
**Changes checked:** `git diff 5dd1210 85b96b8` (commits c820a9c and 85b96b8), plus `verification-corrections-2026-12-15.md`.
**Procedure:** `AGENTS.md` (*Who Verifies*, *Verify a frozen tree, and re-verify after fixing*, *A Check That Cannot Run Must Say So*) and `.claude/skills/verify-all.md` (*After the Author Fixes What You Found*).

## Frozen tree

| File | `wc -w` at start | `wc -w` at end | SHA-256 (start = end) |
|---|---|---|---|
| `case-study/Emirates_Additional_Sources.md` | 4,989 | 4,989 | `cee71581…5be2c` |
| `case-study/Emirates_Case.md` | 2,779 | 2,779 | `b753378f…2bae` |
| `case-study/Emirates_Supplement.md` | 1,297 | 1,297 | `6eea934b…be2c` |

No count or hash changed during the run, so the report stands. I edited nothing in the package, the sources, the registry, the logs or `verification-debt.yaml`. I closed no debt item and did not touch `VERIFICATION_PLEDGE.md`. This report is the only file committed.

**How to read verdicts.** PASSED means the check examined the stated number of items and found nothing. It does not mean nothing is there. NOT RUN means the check could not execute, and it blocks whatever a failure would block.

---

## Summary

| # | Check | Items examined | Verdict |
|---|---|---|---|
| 1 | Did each fix land? | 21 findings (F1–F21) compared with the original text, the current text and the source | **17 FIXED, 1 PARTLY FIXED (F2), 2 RETAINED with mixed outcomes (F17, F21), 1 RETAINED (F1). F1's underlying fact is NOT RUN** |
| 2 | Did the corrections introduce anything new? | Every changed passage: 12 hunks in the Main Case, 8 in the Supplement and 10 in Additional Sources; 5 source and registry files | **FOUND 6 ISSUES** (0 critical, 0 should fix, 3 minor, 3 nits) |
| 3 | Quotations | 156 quoted fragments in all three documents, traced automatically. Every quotation added or changed in the correction rounds was checked by hand against the cited source | **PASSED for wording (0 unmatched). FOUND 1 ISSUE**, a residual of F2 (R1) that was there before the corrections |
| 4 | New source S42 | Live page, title, date, 6 excerpt paragraphs, classification, registry counts | **PASSED** |
| 5 | Cross-document consistency | ICP name, Al Khaili's title, Orlando, Abu Dhabi naming, cameras, 0.61%, 72%, Vision-Box; source IDs in all three documents against the bibliography and registry | **FOUND 2 ISSUES** (N2, N6; minor and nit) |
| 6 | Freeze date | 41 registry dates; live dates read for S42 and S01 | **PASSED** |
| 7 | Word counts | 3 documents, 5 counting methods | **PASSED against the limits**, with a caveat about the counting method (see check 7) |
| 8 | Records | Correction record, `ai-usage-log.md`, `lessons_learned.md`, `PROJECT_CONTEXT.md` | **FOUND 1 ISSUE** (N7, minor) |
| 9 | Verification debt | 5 items, compared at 5dd1210 and 85b96b8 | **PASSED.** No status changed |
| — | S38 page (F1, debt items 2 and 3) and emirates.com originals (debt item 4) | — | **NOT RUN.** emirates.com refused or failed every request |

**Overall:** the correction rounds landed. I found **no critical defect and nothing new at should-fix level**. There is one residual should-fix item (R1) that was there before the corrections: the first report's F2 named only the Main Case, so the same defect in Additional Sources Exhibit 1B was never in scope. The new defects are minor or nits. Publication is still blocked by the NOT RUN items, which depend on the author personally closing debt items 2–4.

---

## 1. Did each fix land?

I took the "original wording" from the first report and the 5dd1210 tree, and the current wording from 85b96b8. Each one was checked against the source excerpt, and against the live page where noted. I did not rely on the statuses in the correction record.

| ID | Status | Evidence |
|---|---|---|
| F1 | **RETAINED.** As a disclosure, adequate. The underlying fact is **NOT RUN** | The headline "Emirates carried 15.8 million passengers…" is unchanged in Exhibit 4, the registry and the S38 excerpt header. The disagreement between the tools is now recorded in all three places and in debt item 3, which stays open. **I could not read the page.** curl got HTTP/2 INTERNAL_ERROR and, on HTTP/1.1, timed out. The WebFetch tool got HTTP 503 twice. archive.org is not allowed by this session's network. I did not use browser-like headers or any other workaround. I am therefore not resolving the dispute in either direction. The URL slug names the airport-innovations wording; that is consistent with either account, because a page can carry one slug and a different H1. |
| F2 | **PARTLY FIXED** | **Main Case line 56: FIXED.** The figures are now paraphrased ("more than 58,000 customers had used… and more than 380,000 had boarded through biometric gates [S30, S31, S38]"), with no quotation marks. Both figures appear in S30 and S31. **Line 52: RETAINED and disclosed.** "began testing and implementing biometric technology" [S38] is still quoted. The words also appear in S30, but there as reporter prose. The retention is disclosed and tied to open debt item 2, which I judge adequate as a disclosure. **Not covered by the correction:** the same S38-only wording sits inside quotation marks in Additional Sources Exhibit 1B (see R1). |
| F3 | **FIXED** | Main Case line 74: "In July 2024, Abu Dhabi announced a project, to be rolled out in three phases, to remove the need for prior registration…; in October 2025 it was still being rolled out in phases [S34, S36, S42]." Supported by S34 ("will be rolled out in three phases"), S36 ("being rolled out in phases") and S42 (three phases; "has begun implementing a further phase"). Nothing describes it as complete. |
| F4 | **FIXED** | Body: "Using the official's figures, this case calculates a 72% reduction; it is a government claim, not an independent measurement." DQ2: "an Abu Dhabi official claims a cut from 25 to 7 seconds (72% by this case's calculation)." Recomputed: (25 − 7) / 25 = 72%. |
| F5 | **FIXED** | Line 58: "Emirates reported over 30 cameras in 2021 [S38]; the 2025 release describes more than 200, installed with the new investment [S06]. This research identified no comparable camera counts for the years between." S06: "invested AED 85 million to install more than 200 biometrics-enabled cameras." The eligibility rules now cite S06 only. (See N2 on the [S38] citation.) |
| F6 | **FIXED** | Line 20 reads "…about 0.61% of the Group's 2024-25 investment. The comparison shows financial scale, not value, across different periods: the investment was announced in the following financial year, and its spending period is not disclosed." DQ1 reads "a comparison of scale across different periods." The arithmetic is unchanged: 85 ÷ 14,000 = 0.607%. S05 confirms that the financial year ended 31 March 2025, so a November 2025 announcement does fall in the following year. (Phrasing nit: N5.) |
| F7 | **FIXED** | Line 90: "…'will be completely independent of what we have here' [S02], a remark that does not explicitly establish whether DXB's biometric equipment or registrations could be used there." The qualifier has been restored. It assumes neither transfer nor non-transfer. |
| F8 | **FIXED** | Line 66: "Simple Flying reported in 2020, in paraphrase, that Emirates had chosen Vision-Box for its biometric path [S03]." S03 is dated 2020-11-06 and gives the choice in reporter prose ("Eventually, the airline went with … Vision-Box"). |
| F9 | **FIXED (verified on the live page)** | The S01 excerpt now has "Major General Obaid said technology will replace the human factor…" immediately before "Going forward, he said…". I fetched the live Khaleej Times page (HTTP 200, `datePublished` 2023-09-19). It shows the Leitmann paragraph, then the Obaid paragraph, then "Going forward…", consecutively. All 13 of 13 excerpt paragraphs match the live text. The comparer was tested: with one word altered in the Obaid paragraph, it reported 12 of 13. |
| F10 | **FIXED** | "The ring will be part of the infrastructure and design…" S02 continues "…design, so you just walk through it…", so the ellipsis is correct. |
| F11 | **FIXED** | "He described DXB as 'almost not at the limit,' but added: 'continuing here (DXB) will not allow us to offer the right service' [S08]." S08: "I would say almost not at the limit. … And continuing here (DXB) will not allow us to offer the right service." Same answer, so there is no splice. |
| F12 | **FIXED** | Supplement line 59: "in the words of IATA's Louise Cole, 'no large databases are being built that need protecting' [S19]." S19 attributes the sentence to Louise Cole. |
| F13 | **FIXED** | ICP is spelled out ("Federal Authority for Identity, Citizenship, Customs, and Port Security (ICP)") in Main Case line 74 and Additional Sources 1E. The name is verbatim in S42, which I read live. The airport naming is now "(Abu Dhabi International in 2023 coverage, Zayed International by 2024) [S33, S34]". S33 (Nov 2023) says "Abu Dhabi International Airport… new Terminal A", and S34 (Jul 2024) says "Zayed International Airport". No general-knowledge claim remains. |
| F14 | **FIXED** | The Supplement and 1E now agree: "$4 million, reported in 2019… 30 international departure gates and two federal inspection areas" [S15]. S15 says "two Federal Inspection Stations", which is a fair unquoted paraphrase. |
| F15 | **FIXED**, but the fix created N1 | The S27 row is now "Emirates boarding on US flights (US CBP system, not airport-wide)", the S36 row is marked "(reporter's description)", and the header no longer claims "all airlines". The new header, "Processing times", does not fit two of the rows (N1). |
| F16 | **FIXED** | "Two industry initiatives aim at this…" This matches S14 and the glossary. |
| F17 | **RETAINED** for the opening sentence (reason adequate); **FIXED** for the eligibility citation | Line 14 makes two claims: Dubai's decision (S16) and Emirates' confirmation (S08). The paired citation covers both, so the reason given is adequate. The eligibility citation now reads [S06] only. |
| F18 | **FIXED (live headlines re-read)** | S13 H1: "IPS and GDRFA – Dubai Sign Strategic Partnership for New Al Maktoum Airport", which matches. S18 H1: "Dubai Begins Work on 'World's Largest Airport' Project", which matches. S32 H1: "Emirates and GDRFA sign landmark biometric data", which matches, with "[sic; headline as published]". |
| F19 | **FIXED** | Note under 1D: "150 million (S10) versus 'nearly 160 million' (Sheikh Ahmed, S08)." Matches both sources. |
| F20 | **FIXED** | Main Case: "According to their joint announcement, in 2017…" (S21), "IDEMIA's own announcement…" (S13), "the 2024 Global Passenger Survey by IATA, the airline industry association" (S39). Supplement: "IATA reported that in its October 2024 Hong Kong–Tokyo trial…" (S20 matches: 21–22 Oct, Hong Kong–Narita, "integrated smoothly with existing biometric systems"). |
| F21 | **FIXED** for the word counts; **RETAINED** for the DRAFT lines (deliberate, so not a defect) | The Supplement body is 1,200 by the record's method (see check 7). One trimmed sentence shifted in meaning (N3) and another lost its referent (N4). |

## 2. New defects introduced by the corrections

| # | Severity | Document and location | Text | Source checked | Problem |
|---|---|---|---|---|---|
| N1 | Minor | Additional Sources, Table 1C header (line 60) | "### 1C. Processing times at DXB (mainly GDRFA and Dubai Airports figures)" | S23, S26 | The Dec 2018 row (S26: "10,684,980; 122 gates; 22.3%") contains no processing time, and the Feb 2018 row mixes gate counts and usage share with one time. The header written for F15 now mislabels part of the table. Something like "Immigration technology and processing times at DXB" would fit. |
| N2 | Minor | Main Case, line 58 | "Emirates reported over 30 cameras in 2021 [S38]" | S30, S31, S38 | "over 30" cameras appears in S30 and S31 as well as S38. Citing S38 alone makes the figure depend on the one source nobody can check, and it differs from Additional Sources 1B (line 49: S30, S31) and the Supplement (line 37: S38, S06). Line 56 cites [S30, S31, S38] for the same paragraph's figures. |
| N3 | Minor | Supplement, line 29 | "Accuracy has improved but remains contested." (was "remains a question") | S14 | The only source is SITA, a vendor, acknowledging concerns about "built-in biases". No source in the section shows a contest between parties. "Contested" is a stronger claim than the evidence, and it came in through a word-count trim. "Remains a question" or "raises concerns" matches the source. |
| N4 | Nit | Supplement, line 55 | "Its scope, country and date differ, so it cannot be used to estimate Emirates' costs." | — | The trim removed "from Emirates'", so "differ" has no stated comparison. The meaning is recoverable from context. |
| N5 | Nit | Main Case, line 20 | "The comparison shows financial scale, not value, across different periods:" | — | This can be read as "not value across different periods". A reordering ("…compares financial scale across different periods, not value:") would remove the ambiguity. The meaning and arithmetic are correct. |
| N6 | Nit | Main Case line 74; Additional Sources 1E (line 95) and Exhibit 2 (line 217) | "director general" / "director-general" / "Director General, ICP" | S34, S42 | Three stylings of Al Khaili's title. S34 says "director general" and S42 says "General Director". The correction record discloses the choice of S34's form. Exhibit 2 still uses the bare "ICP" (it is expanded earlier, in 1E). |
| N7 | Minor (records) | `lessons_learned.md` lesson 4 | "The fix was to paraphrase and cite all three copies: the number survives, the unverifiable wording goes." | Main Case line 52; Additional Sources lines 50–51 | This overstates the fix. S38-only wording is still inside quotation marks at Main Case line 52 (disclosed in the correction record) and in Exhibit 1B (not disclosed anywhere; see R1). |

**Checked and found clean:** new or changed quotations (all verbatim in the cited source); "introduced" (was "installed") at line 74, which S42 supports ("implemented the biometric systems"); the new [S42] citations at line 74, where S42 contains both the phased rollout and the exact 25-to-7-seconds sentence; no new post-freeze material; no broken citation (every ID cited in the three documents is in the bibliography and the registry; the bibliography has 41 entries, equal to the registry); and no new unsourced claim. The Additional Sources bibliography edits (the shortened S38 note and the shortened Perplexity sentence) remove detail but say nothing untrue, and the full detail is still in the registry and the correction record.

### Residual defect present before the corrections

| # | Severity | Location | Text | Source checked | Problem |
|---|---|---|---|---|---|
| R1 | Should fix (the same class as F2; blocks until debt item 2 is closed) | Additional Sources, Exhibit 1B, lines 50–51 | "over 58,000 customers" (cumulative, "Since implementation"); "more than 380,000 customers" (cumulative) [S38, S30, S31] | All excerpt files | "more than 380,000 customers" and "Since implementation" exist **only** in the S38 excerpt. S30 has "it has helped 380,000 board", and S31 has "over 380,000 people". ("over 58,000 customers" is in S30 and S31 too.) The first report's F2 named only the Main Case, so this was not in scope for the corrections. It is unchanged since 5dd1210. |

## 3. Quotations

- **Method.** A script extracted every span in straight or curly double quotation marks, single-quoted spans that open after a space, and every block quote, in all three documents. Bibliography lines were skipped. It split each span at ellipses and bracketed corrections, normalised punctuation and case, and searched all excerpt files in `sources/` plus the live S42 text. **156 fragments, 0 unmatched.** My first version also caught apostrophes (for example, "Emirates' … DXB's") as quotation marks and reported 9 false mismatches. I tightened the rule and re-ran it, and this is the result reported.
- **Is the tracer working?** I copied the Main Case and Supplement to a scratch folder and changed three quotations: "almost not at the limit" became "almost at the limit", "travellers" became "passengers" in the 25-second quotation, and "built" became "created" in the single-quoted Cole quotation. The tracer flagged **all three**. So a clean result is not a silent failure.
- **Limits.** The tracer shows that the words exist in *some* excerpt. It does not check the cited source, the speaker, splicing or context. I checked those by hand for every quotation added or changed in the correction rounds (F10, F11, F12, F13/S42, F20/S20, Exhibit 2 and 1E rows). All are correctly attributed, and none is spliced. For quotations unchanged since 5dd1210, I rely on the tracer plus the first report's hand review, and did not repeat the attribution review.
- **S38-only wording in quotation marks:** Main Case line 52 (disclosed and retained) and Additional Sources lines 50–51 (R1). No others.

## 4. New source S42: PASSED

- **Live page fetched** (HTTP 200): <https://www.mediaoffice.abudhabi/en/transport/abu-dhabi-airports-and-icp-partner-to-launch-the-worlds-first-of-its-kind-smart-travel-project/>
- **Title and H1:** "Abu Dhabi Airports and ICP partner to launch the world's first-of-its-kind Smart Travel project". This matches the bibliography, the registry and the excerpt header.
- **Date:** `datePublished` 2024-07-21T08:55:00Z. That is before the freeze date.
- **Excerpt:** all 6 of 6 paragraphs match the live text verbatim, using the same comparer that was tested under F9. The one omission is marked […]. The page contains the full name of the ICP, "three phases", "a further phase", and the 25-to-7-seconds sentence. The speaker is "Saeed Saif Al Khaili, General Director at the Federal Authority…".
- **Classification:** COMPANY/GOVERNMENT, ORIGINAL. This is appropriate: it is a government media office release about a government-owned operator's project and a federal authority's own project. S34 (The National, same day) closely tracks it, with the same quotations and the same "three phases" and "Next 50" detail, so "Restates S42" is accurate.
- **Registry counts:** 41 rows, 41 unique IDs (S01–S42 minus S11); 4 T1 and 37 T2. This matches the tier table ("T2 = 37; total eligible 41").
- **Nits:**
  - The S42 registry summary says "Terminal A biometrics at Zayed International from Nov 2023". S42 says "the new terminal at Zayed International Airport in November 2023", not "Terminal A".
  - The registry's S34 row still says "RESTATES government announcement" without naming S42. That is not wrong, but it differs from the bibliography's "Restates S42".

## 5. Cross-document consistency: FOUND 2 ISSUES (N2, N6)

- **ICP:** expanded in the Main Case and in 1E; bare in Exhibit 2, after the expansion in 1E. Consistent.
- **Al Khaili's title:** see N6. The choice is disclosed.
- **Orlando:** the scope, the "reported 2019" date and the $4 million are now identical in the Supplement and 1E (F14).
- **Abu Dhabi naming:** the Main Case links the two names. Additional Sources still says "Terminal A" (1E, timeline) and "Zayed" only in S34's title, without a linking clause. A reader of Additional Sources alone cannot connect the names, but the Main Case can. This is acceptable, and I have not counted it as a defect.
- **Cameras:** the figures are consistent everywhere ("over 30" in 2021; "more than 200" in 2025). The citations differ (N2).
- **0.61% and 72%:** consistent across the Main Case body, the DQs and 1A and 1E, and all are labelled as the case's own arithmetic.
- **Vision-Box:** "in paraphrase" in all three documents.
- **Source IDs:** the Main Case cites 27, the Supplement 20 and Additional Sources 40 (S41 appears only in the Supplement and the bibliography). All are present in the bibliography and the registry.

## 6. Freeze date: PASSED

- All 41 registry dates are on or before 3 Nov 2025. S06 and S37 fall on the date itself. S14 is "c. 2025-10" (the first report read the PDF metadata as 15 Oct 2025). S39 is 2024-10, and S41 is 2025.
- I re-read the live publication dates for **S42** (2024-07-21) and **S01** (2023-09-19). For the other 39 sources, none of which the corrections touched, I relied on the first report's live-date checks and did not repeat them.
- None of the passages changed in the correction rounds mentions an event after the freeze date.

## 7. Word counts: PASSED against the limits (with a caveat about method)

| Document | (a) `wc -w`, C locale | (b) `wc -w`, UTF-8 locale | (c) body after the header rule | (d) body excluding the DQs | (e) alphanumeric words only (excludes table pipes and symbols) | Limit / target |
|---|---|---|---|---|---|---|
| Additional Sources | 4,989 | **5,018** | 4,949 | — | 4,472 whole | 3,000–5,000 |
| Main Case | 2,779 | 2,782 | 2,666 | 2,478 | 2,468 body excl. DQs | 1,500–3,000; author target 2,000–2,500 body |
| Supplement | 1,297 | 1,301 | 1,200 | — | 1,147 body | 500–1,500; author target 1,000–1,200 body |

Methods (c) and (d) split on whitespace, which is the same as the record's method. They reproduce the correction record's figures exactly: 4,989; 2,779 / 2,666 / 2,478; 1,297 / 1,200.

**Caveat.** Additional Sources is under 5,000 by `wc -w` only in the C locale. In a UTF-8 locale, `wc` also counts standalone symbols such as "—", "·", "→" and "⚑", which gives 5,018. Both counts are inflated by 405 Markdown table pipes. Counting only tokens that contain a letter or digit gives about 4,472, well within the limit. In my judgment, no reader-relevant count puts it over. Even so, the "under 5,000" claim depends on the counting tool, and the author may want to know how the professor counts.

The Main Case is within the author's target only with the discussion questions excluded (2,478), as in the first report. The Supplement is exactly at the 1,200 target by method (c).

## 8. Records: FOUND 1 ISSUE (N7)

- **`verification-corrections-2026-12-15.md`.** I found no claimed fix that had not landed. The record's original wordings match 5dd1210, its new wordings match 85b96b8, and its word counts reproduce. It discloses that the corrector was the same session as the first verifier, and it marks its self-check as a draft check. The record does not mention Exhibit 1B (R1). That is consistent with F2's stated scope, but it means its "no wording that exists only in S38 is quoted" is true of the Main Case paragraph only.
- **`ai-usage-log.md`.** Steps 1–7 match the diff. "ICP spelled out in the Main Case and Additional Sources" is accurate (1E).
- **`lessons_learned.md`.** See N7. Also, lesson 3, "with that wording as the subheading", is ambiguous: "that wording" should read "the airport-innovations wording".
- **`PROJECT_CONTEXT.md`.** Registry counts (41; T2 37) and status match.

## 9. Verification debt: PASSED (no status changed)

| Item | Claim | Status at 5dd1210 | Status at 85b96b8 | Change in the rounds |
|---|---|---|---|---|
| 1 | AED 425,000 per camera | resolved | resolved | none |
| 2 | 58,000 / 380,000 usage (S38/S30/S31) | flagged (open) | flagged (open) | `independent_verification_note` added |
| 3 | Headlines of S16, S20, S38 | unverified (open) | unverified (open) | note added |
| 4 | Dubai Media Office copies vs emirates.com | unverified (open) | unverified (open) | note added |
| 5 | Glossary definitions | resolved | resolved | none |

Besides the three notes, the only other change in the file is `last_updated`, from 2026-12-14 to 2026-12-15. Items 2–4 remain open for the author's personal confirmation.

---

## What I could not check, and why

1. **S38 (emirates.com, 6 Sep 2021): NOT RUN.** curl failed (HTTP/2 INTERNAL_ERROR; HTTP/1.1 timed out), and the WebFetch tool got HTTP 503 twice. The archive.org host is not allowed by this session's network, and I did not test other hosts. I used no browser-like headers or other workaround of the site's refusal. **F1 (the headline dispute), the S38 wording at Main Case line 52 and Exhibit 1B, and debt items 2 and 3 therefore remain unverified by me.** Only a person opening the page can settle F1.
2. **emirates.com originals of S05, S06, S28 and S32: NOT RUN**, for the same reason (debt item 4).
3. **Private full texts of S01, S02, S05 and S06** are in git-ignored `sources/private/` and are not in this clone. For S01 I used the **live Khaleej Times page** (F9). For S02, S05, S06 and S08, I used the **public excerpt files** for the passages touched by the corrections and did not re-fetch those live pages. The first report had matched them live.
4. **Live pages re-fetched in this run:** S01, S10, S13, S18, S32 and S42 only. For the other sources, which the corrections did not change, excerpt fidelity rests on the first report's live comparison.
5. **Attribution review of unchanged quotations** was not repeated. I relied on the tracer (wording) and the first report's hand review (speaker, context).
6. **The author's screenshot of the S38 page** is not in the repository.
7. **The professor's word-counting method** is not in the repository, so the 5,000-word question (check 7) cannot be settled here.
