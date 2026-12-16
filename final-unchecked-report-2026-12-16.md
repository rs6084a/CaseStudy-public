# Targeted Check: Edits Not Yet Independently Checked (to b45b15b)

Date: 2026-12-16 (UTC)
Commit checked: `b45b15b3302d19fa48c8bd55414746a9d1d9aff8` ("Pledge: remove resolved open-items rows (records kept elsewhere)"), equal to `origin/main` at the start and end of this run.
Scope: `git diff 6b88824 b45b15b` and `git diff 8b57bb8 b45b15b`, plus the sections of `verification-corrections-2026-12-15.md` that follow "Targeted independent check of round 5". This is a targeted check, not a full `/verify-all`.

**Checker: separate session. I did not write the documents, the corrections or the records.**

I edited no document, source file or record on main, closed no item and merged nothing. The only file I wrote is this report, on branch `verify/final-unchecked-2026-12-16`. I did not access www.emirates.com.

## Frozen tree

Before starting, I took SHA-256 hashes of the four `case-study/*.md` files, the S07 file, `VERIFICATION_PLEDGE.md`, `verification-debt.yaml`, `PROJECT_CONTEXT.md` and the PDF export. I hashed them again at the end, and **all nine were identical**. HEAD stayed at b45b15b and `git status` was clean, so the report is valid for this commit.

| File | `LC_ALL=C wc -w` | `LC_ALL=C.UTF-8 wc -w` |
|---|---|---|
| Emirates_Additional_Sources.md | 4,954 | 4,982 |
| Emirates_Case.md | 2,891 | 2,894 |
| Emirates_Supplement.md | 1,357 | 1,361 |
| AI_Methodology_Note.md | 1,254 | 1,259 |

## Summary

| # | Check | Examined | Result |
|---|---|---|---|
| 1 | Round-5 follow-ups (1a, 1b, 3a, 3b, 3c) | 5 points; S21 excerpt file and live page | **PASSED.** Two minor records points (M2, M5) |
| 2 | DRAFT label removal | 3 case documents (word diff) and the PDF | **PASSED** |
| 3 | Methodology note in full | 9 verification items, 3 tool rows, 4 control bullets, 7 limitations (about 45 factual claims) | **FOUND 3 minor issues** (M1, M2, M3), plus one nit (M4) |
| 4 | "AI use." paragraphs | 3 paragraphs | **PASSED.** Identical in all three documents and supported by the records |
| 5 | S07 excerpt file | 5 verbatim segments, 3 omission marks, 3 uses in the case | **PASSED** against the live page (HTTP 200) |
| 6 | Records: pledge, debt file, PROJECT_CONTEXT | Pledge open-items table and notes; 5 debt items; PROJECT_CONTEXT status | **FOUND 3 should-fix issues** (S1, S2, S3) and 1 minor (M6) |
| 7 | PDF export vs current Markdown | 10,798 Markdown word tokens; 42 URLs | **PASSED.** 67 link annotations covering 42 unique URLs |
| 8 | Word counts | 4 files, 2 locales | **PASSED.** All match the last table and line of the correction record |

No critical issue was found, and no check was NOT RUN. Both live pages fetched in this run (S07 Arab News and S21 Khaleej Times) returned HTTP 200.

---

## 1. Round-5 follow-ups: PASSED

| Point | Current text | Evidence | Verdict |
|---|---|---|---|
| 1a | Additional Sources l.233: "Joint stakeholder approach launched by Emirates, GDRFA, Dubai Airports, Dubai Customs and Dubai Police \| S21" | S21 excerpt and live page (fetched today, `datePublished` 2017-06-27): "This unique collaborative approach involving Emirates airline, Dubai Customs, Dubai General Directorate of Residency and Foreigners Affairs (GDRFA), Dubai Police and Dubai Airports, was launched in May…". The five parties match, and "May" means May 2017 given the June 2017 date. "Together" occurs 0 times on the live page. | Supported. The name is gone from case text. |
| 1b | S07 is now a cut-back excerpt (see check 5) | The Processing row says "EXCERPT ONLY (selected passages; omissions marked […])" and gives the file's history. | Resolved by the later cut-back. The interim Tier note the record describes was superseded. |
| 3a | Note item 7 records the w-check's result | w-check report: W1–W8 FIXED; no critical issue; 1 should-fix (3a) and 4 minor points (3b, 3c, 1a, 1b) | Accurate, with one wording point (M2) |
| 3b | "two minor warnings, five nits and one observation" | verify-all log: W1, W2 minor; W3–W6 and W8 nits; W7 "observation" | Matches |
| 3c | "all 41 links it could request working; the 42nd (S38) could not be checked" | Log: "42 URLs: 41 requested (all HTTP 200), 1 skipped (emirates.com)" | Matches |

## 2. DRAFT label removal: PASSED

- `grep -i draft` across `case-study/` finds no status line. The only hits are ordinary uses ("drafted", "drafts", "AI-drafted") and the note's own mention of "removal of the DRAFT labels".
- I ran `git diff --word-diff=porcelain 6b88824 b45b15b` on the three case documents. Removing the three status lines is the only change that came with the DRAFT removal. Every other change in that range is a named edit:
  - the AI-use paragraph wording (×3);
  - the 1a rewording;
  - the two round-6 citation splits, which the citation check already covered.
- The PDF contains no DRAFT status line.

## 3. Methodology note: FOUND 3 minor issues and 1 nit

I checked each claim against the records on main and the reports on the eight `verify/` branches, which I fetched and read without merging.

| Note line | Claim | Source | Verdict |
|---|---|---|---|
| l.14 | Six rounds of corrections | Correction record: rounds 1–6 | ✓ |
| l.15 | ChatGPT located S39, S41, S42 and S43 | `ai-usage-log.md` (S39 ~00:50; S41 ~02:05; S42 round-2 step 5); S43 per the correction record | ✓ |
| l.29 | 121 spans; 264 paragraphs from 38 sources; 40 URLs, 39 resolved; 21 findings, none critical; F1 withdrawn after the author's screenshot | `verification-report-2026-12-15.md` (7 should-fix + 14 minor = 21); correction record "F1 settled by the author" | ✓ |
| l.30 | Four rounds before the formal run, plus two more (items 7 and 9) | Rounds 1–4 before aa089a0; round 5 = item 7; round 6 = item 9 | ✓ |
| l.31 | 17 complete, 1 incomplete, 7 new problems, all corrected | Re-verification: 17 FIXED, F2 PARTLY FIXED, N1–N7; round 3 corrected R1 and N1–N7 | ✓ |
| l.32 | Round-3 check found no critical or should-fix problems; round-4 sentence check passed | final-check: "no critical and no should-fix defect"; n3-check: N3 PASSED | ✓ |
| l.33 | S43 case text passed; three minor record issues corrected; verify-all re-checked them against the PDF | s43 report: 3 minor issues, MC passage PASSED; verify-all log l.137: "All match" | ✓ |
| l.34 | Needs Review; no clean run; no critical; 97 quotations, 95 verified, 2 against the excerpt only; 18 figures; 41 links; 3 NOT RUN; MEDIUM; 2 minor warnings, 5 nits, 1 observation | verify-all log executive summary, NOT RUN 1–3, warnings | ✓ **Described as Needs Review, not as clean, and not as re-run.** |
| l.35 | Item 7 (the w-check) | w-check report | ✓ except M2 |
| l.36 | Author's personal checks; ChatGPT's reports as AI-assisted; Claude never read the originals; Needs Review result not re-run | Debt items 2–4 (`author_confirmation*`, `ai_assisted_verification*`); checklist item 4 (10 passages: 5 for S06 + 3 for S05 + 1 + 1); usage log ~22:25, ~23:30, ~02:20 ("the AI (Claude) did not read the emirates.com originals") | ✓ except M1 and M4. **ChatGPT is described as AI-assisted only and as closing no item.** |
| l.37 | S16 lacks AED 128bn, which is in S18; citations split; separate check confirmed; the checklist was right and the walkthrough was wrong | Debt item 3 `author_finding`; citation-check report (all five PASSED); checklist item 3 asks only for "within the next 10 years" in S16 | ✓ |
| l.43 | Five sources checked against originals only by the author | S38, S05, S06, S28, S32 | ✓ |
| l.44 | List of unchecked edits | Correction record; usage log rows 26–35 | M3 |
| l.45 | About two-thirds Emirates-affiliated | verify-all: 26/38 = 68% | ✓ |

**M1 (minor; overstates AI-assisted coverage).** Note l.36 says that before the author's checks "ChatGPT had reported opening the same emirates.com originals and confirming the same points". For S38, the recorded ChatGPT reports cover:

- the date;
- the headline;
- the 58,000, 380,000 and 568,000 figures (debt item 2, `ai_assisted_verification` and `_2`; debt item 3, `_2`).

No record shows ChatGPT reporting the 2019 testing statement or the "over 30 cameras" figure, both of which l.36 lists among the author's points. For item 4, the claim is supported (debt item 4, `ai_assisted_verification_2`: "all ten passages"). A suggested correction is "confirming most of the same points", or a list of them.

**M2 (minor).** Note l.35 says the w-check's four minor points were "about the records and this note's wording". Point 1a concerned a case document, the Additional Sources Exhibit 3 row, not a record or the note. "About the records, Exhibit 3 and this note's wording" would be exact.

**M3 (minor; becomes stale on this report).** Limitation l.44 lists three unchecked categories: the follow-up points, the DRAFT removal and the note's own updates. It leaves out the AI-use paragraph change in all three documents and the S07 cut-back. Pledge row l.75 lists both. This report is the independent check of those edits, so l.44 needs updating once the author accepts these findings. Any wording change made then is itself a small unchecked edit and should be named as one.

**M4 (nit).** l.36 says "The author's checks cover the three checks the formal run could not perform", and pledge l.72 says "personally checked all three". For the second NOT RUN item (Dubai Media Office copies vs originals), the author checked ten passages. The author's own words were "No discrepancies were identified in the passages reviewed"; this was not a full side-by-side comparison. l.36 does state "ten passages", so a careful reader can tell. "Cover" is slightly broader than the record.

Apart from M1, I found no overstated verification activity. Item 6 and the closing sentence of item 8 both keep the Needs Review result and say it was not re-run.

## 4. "AI use." paragraphs: PASSED

All three paragraphs are byte-identical: Main Case l.7, Supplement l.7, Additional Sources l.8 (`sort | uniq -c` gives 3). They say:

- the documents were drafted with Claude Code and revised by the author;
- ChatGPT and Perplexity were used for leads and cross-checks;
- citations point to sources the author or Claude read directly. This holds: S38 was read by the author, and Claude worked from the author's screenshot;
- separate sessions checked the package and its corrections;
- the author personally checked what automated checks could not reach. This matches debt items 2–4.

The paragraph claims no clean run. Its phrase "checked the package and its corrections" is broad, because some edits were unchecked until this report. The methodology note it points to discloses this (l.44; see M3).

## 5. S07 (Arab News sponsored content): PASSED

**Live page.** `https://www.arabnews.com/node/1396696/corporate-news` redirected to `/corporate-and-sponsored-content/emirates-unveils-first-integrated-biometric-path-1396696` with HTTP 200. The article body has seven `<p>` paragraphs (live 1–7).

**Method.** A script extracted the `<p>` text and normalised whitespace only; apostrophes and quotation marks were not normalised. It then searched for each excerpt segment as an exact substring. I ran a canary first: four near-miss false passages were all rejected.

- a straight apostrophe for the curly one;
- "fingerprint" for "iris";
- "Oct. 11" for "Oct. 10";
- "programme" for "program".

| Excerpt segment | Live | Result |
|---|---|---|
| "Emirates is gearing up…" | para 1 | exact, whole paragraph |
| "Utilizing the latest biometric technology…" | para 2 | exact, whole paragraph |
| […] | para 3 omitted | marked |
| "Trials for the Smart Tunnel… was launched on Oct. 10." | para 4, first sentence | exact; the rest of para 4 is omitted |
| […] | rest of para 4 and para 5 omitted | marked |
| "Adel Al-Redha, Emirates’ executive vice president and chief operations officer, said: […]" | para 6 | exact; the in-line […] marks his omitted first quotation |
| "These ground breaking initiatives…" | para 7 | exact, whole paragraph. It follows para 6 directly, so no mark is needed |

**Labels and links.**

- The URL is unchanged.
- The Publisher row ("labelled 'corporate and sponsored content'"), the Coverage row (FLAGGED: REPRODUCES), the Independence row (COMPANY — sponsored) and the bibliography's ⚑ are intact.
- The live h1 "Emirates unveils first integrated ‘biometric path’" matches the bibliography title.

**Uses of S07 in the case (3).**

1. Additional Sources l.143–145, Al Redha's "These ground breaking initiatives…" quotation, attributed through the kept attribution line. Supported.
2. Exhibit 3 l.238, 29–30 Oct 2018 "biometric path" (face and iris) [S25, S07]. S07 supports "biometric path", face and iris, and the date. The data-storage and consent wording is in S25 ("All biometric data will be stored with GDRFA…").
3. Additional Sources l.123, Al Redha's 2018 title, supported by the kept attribution line.

I searched the three documents for content found only in the removed paragraphs: equipment locations, the chauffeur service, "without human intervention", "Guided by our chairman", "live trials" and similar. No sentence cited to S07 depends on it. The Concourse B and check-in rows cite S28 and S06. The 10 Oct 2018 Smart Tunnel row cites S24 and S25.

## 6. Records: FOUND 3 should-fix issues and 1 minor

**Pledge.** Statements 0–8 and every checkbox are unchanged: the section hash is identical at aa089a0, 6b88824 and b45b15b, and the diff touches no ☐ or Signature line. The open-items rows are accurate against the records:

- Needs Review, not re-run;
- 68% = 26/38;
- the S07 history. The repository is private with 0 forks (`gh api`), and the record says the full article is in history from bc046fa;
- the "in progress" row;
- the Attachments list names all seven reports, and each one exists on its branch.

**S1 (should-fix; pledge factual note for the "Corrections since that run were re-verified" checkbox, l.11).** The list of edits "not independently checked" omits the AI-use paragraph change in all three case documents, which is case text, and the record updates. Row l.75 includes both, so the factual record beside the checkbox is incomplete in the direction that matters for that box. Both l.11 and l.75 also need this report's result before the author signs.

**S2 (should-fix; PROJECT_CONTEXT.md).**

- l.19 ends "**Next: the author's personal checks of debt items 2–4 and the pledge (author only).**" This contradicts l.37 ("Open Items: 0. Items 2, 3 and 4 closed 2026-12-16") and Next Steps l.54.
- The l.19 history stops at the round-5 follow-ups. It does not mention round 6, its citation check or the S07 cut-back.
- *Minor, same file:* the l.22–25 word counts are stale. It records 4,944 / 2,883 / 1,350 / 1,058 (C); the current counts are 4,954 / 2,891 / 1,357 / 1,254.

**S3 (should-fix; `verification-debt.yaml` header comment, l.22–24).** It reads: "Items 2, 3 and 4 were closed on 2026-12-16 by the author's personal confirmation. Item 4 earlier carry AI-assisted (ChatGPT) verification notes but remain open for the author's personal check." The second sentence is ungrammatical and says an item is open when its status is `resolved`.

The statuses themselves are correct:

- 1: `resolved` (removed);
- 2, 3, 4: `resolved`, each with an `author_confirmation` in the author's words and marked "Closed on the author's instruction";
- 5: `resolved`.

The `ai_assisted_*` notes stay separate from the author's confirmations.

**M6 (minor; `personal-verification-checklist.md` item 3, S16 "Case claims").** It still quotes the pre-round-6 Main Case sentence ("…'within the next 10 years,' in a project valued at AED 128 billion ($35 billion) [S16, S18]"). The checklist is a historical record and its instruction was correct; only the quoted case text is out of date.

**M5 (minor, pre-existing; S21 records).** "Together" now appears in no case text. It remains in the S21 excerpt file's Independence row ("text attributed to the 'Together' stakeholder group"), the registry row title ("KT: Together initiative") and the file name. The live page contains the word 0 times.

## 7. PDF export: PASSED

- **File.** `pdfinfo` gives 25 pages, A4, created 2026-12-16 01:28 UTC. It was last committed in 7a23c11, which is also the last commit to touch `case-study/`. b45b15b changed only the pledge.
- **Word comparison.** I extracted the text with `pdftotext -enc UTF-8` and compared it, as alphanumeric tokens, against the four Markdown files concatenated in PDF order (Main Case, Supplement, Additional Sources, Methodology Note). There were 10,798 Markdown tokens and 11,169 PDF tokens, with a difflib ratio of 0.978. Of the 55 non-equal regions, **none is a deletion or a wording change**. Each one is one of:
  - cover-page text;
  - running headers and footers ("Page n of 25");
  - repeated table headers on new pages;
  - two words joined at a line wrap in `pdftotext` output (for example "biometricsenabled", "airportto").
- **Spot checks.** All matched the Markdown:
  - the AI-use paragraph, three times (PDF lines 27, 256, 428);
  - note items 8 and 9 (1606–1618);
  - the Main Case sentence "…'within the next 10 years' [S16, S18], in a project valued at AED 128 billion ($35 billion) [S18]" (48–49);
  - the Exhibit 3 28 Apr 2024 row "Dubai approves the AED 128 billion DWC terminal [S18]; DXB operations to move 'within the next 10 years' [S16, S18] | S16, S17, S18" (1286–1290);
  - "Joint stakeholder approach" (1156).
- **Links.** There are 67 `/Link` annotations, all URI. They point to 42 unique URLs, which match exactly the 42 unique URLs in the Markdown (none missing and none extra). The surplus is from wrapped URLs, which produce one annotation per line.

## 8. Word counts: PASSED

The current counts (see the table above) match the correction record's last table for Additional Sources (4,954 / 4,982), Main Case (2,891 / 2,894) and Supplement (1,357 / 1,361). They also match its closing line for the note: "1,254 words (C) / 1,259 (UTF-8)". The table's own note row (1,207 / 1,212) was superseded by that line, as the record states. All counts are within their limits in both locales. PROJECT_CONTEXT's counts are stale (S2).

## What I did not check

- I did not re-run a whole-document quotation trace, and I did not re-fetch S16, S18 or S20. Round 6 and those pages were covered by the citation check at 8b57bb8, and no quotation changed after that commit.
- `lessons_learned.md` (lesson 12) and the rows of `ai-usage-log.md` beyond those cited above.
- The `exports/preview-*.png` images.
- The emirates.com originals (excluded by instruction) and the author's private screenshot.

## For the author

The edits checked here are accurate in substance. The methodology note keeps the formal `/verify-all` at Needs Review, says it was not re-run, and keeps ChatGPT's reports as AI-assisted only. I found nothing critical.

Before you sign, these items are yours to decide:

- the three record fixes S1–S3;
- the note's wording points M1–M3;
- recording this report's result in pledge rows l.11 and l.75 and in limitation l.44.

Any wording you change in response is a new edit that no one has checked yet. Under AGENTS.md, either have a separate session check it or name it in the note.
