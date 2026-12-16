# Citation check: round 6 (S16/S18), 2026-12-16

**Verifier independence.** I am a separate Claude Code session. I did not write the case documents, the round-6 corrections, lesson 12 or the correction record. I read them cold for this check. I did not edit any document, source file or record, and this report is the only file I added.

**Scope.** This is a targeted check of round 6 (commit c18ecbd, with the wording follow-up in 8b57bb8). It is not a full `/verify-all`.

**Frozen tree.** I checked HEAD `8b57bb8d2964186a0fe17e4b5ec6666d375c4161` with a clean working tree. I took SHA-256 hashes of the four `case-study/*.md` files and the three source files (S16, S17, S18) at the start and checked them again at the end, and all seven were unchanged. Word counts were also identical at start and end:

| File | LC_ALL=C | LC_ALL=C.UTF-8 |
|---|---|---|
| Emirates_Case.md | 2,884 | 2,887 |
| Emirates_Additional_Sources.md | 4,947 | 4,975 |
| Emirates_Supplement.md | 1,350 | 1,354 |
| AI_Methodology_Note.md | 1,058 | 1,063 |

**Live pages.** I fetched them with curl on 2026-12-16. All three returned HTTP 200: VOA (S16) 59,521 bytes, Skift (S18) 262,330 bytes, Al Jazeera (S17) 208,945 bytes. I stripped the HTML and searched the text. I did not access www.emirates.com.

---

## Check 1: Main Case opening sentence (PASSED)

The current text reads: `…would move to DWC "within the next 10 years" [S16, S18], in a project valued at AED 128 billion ($35 billion) [S18].`

| Test | Repo file | Live page | Result |
|---|---|---|---|
| (a) "within the next 10 years" in S16 | Yes: `“within the next 10 years” in a project worth nearly $35 billion` | Yes, same wording | PASSED |
| (a) "within the next 10 years" in S18 | Yes: `"within the next 10 years."` | Yes, same wording | PASSED |
| (b) AED 128 billion ($35 billion) in S18 | Yes: `The project is expected to cost AED 128 billion ($35 billion).` | Yes, same wording | PASSED |
| (c) S16 does not support the AED figure | No "AED", "128" or "dirham" in the excerpt. S16 gives only "nearly $35 billion" | No "AED", "128" or "dirham" anywhere on the page | PASSED (S16 correctly left off the AED citation) |
| (d) Quoted words unaltered; comma outside the quotes | The quoted span is exactly the five words in both sources. The comma now sits after the closing quotation mark and bracket, outside the quotation. | Neither source has a comma after "years" (S16 has none; S18 has a period inside the quotes) | PASSED |

What I examined: 1 sentence, 2 citation groups, 1 quoted span, 3 figures (AED 128bn, $35bn, 10 years), in 2 repo files and 2 live pages.

**Minor note (pre-existing, not introduced by round 6).** S18 says the project is "expected to cost" AED 128 billion; the Main Case says "valued at". This is a slight paraphrase drift (cost estimate versus value). The author may prefer "expected to cost".

## Check 2: Additional Sources, Exhibit 3, row "28 Apr 2024" (PASSED, one minor note)

The current text reads: `Dubai approves the AED 128 billion DWC terminal [S18]; DXB operations to move "within the next 10 years" [S16, S18] | S16, S17, S18`

- The AED 128 billion figure is in S18 (repo and live) and is cited to S18 only. **PASSED.**
- The quoted span "within the next 10 years" is in both S16 and S18 and matches word for word. **PASSED.**
- S16 does not support the AED figure and is no longer cited for it. **PASSED.**
- S17 in the Source column. The S17 repo excerpt and the live page both say *"Dubai has started work on a $35bn airport terminal"*, and the live page title is *"Dubai announces $35bn construction of world's largest airport terminal"*. S17 also says DXB operations "will be transferred … over the coming years". So S17 supports the terminal and the start of construction, and it belongs in the row. **PASSED.**
  - **Minor note:** S17 never uses "approve". The verb "approves" rests on S18 alone ("approved the designs for the new terminals… greenlighted the commencement of construction"). The inline [S18] after that clause already says this, so nothing is wrong. S18 also says "terminals" (plural) and costs the whole *project*, not a single terminal, at AED 128bn. "The AED 128 billion DWC terminal" compresses that. This wording is unchanged by round 6.

What I examined: 1 table row, 3 sources (repo and live), 1 quoted span, 1 figure.

## Check 3: Other occurrences across the documents (PASSED)

I searched all four files for `128`, `128 billion`, `35 billion`, `$35`, `35bn`, `next 10 years`, `10 years` and `ten years`. There were **7 hits** in 2 files. The Supplement and the AI Methodology Note had **0 hits**.

| Location | Text | Cited | Supported? |
|---|---|---|---|
| Case.md:19 | Check 1 sentence | S16, S18 / S18 | Yes (see Check 1) |
| AddlSources.md:78 | Project cost: AED 128 billion ($35 billion); "nearly $35 billion" | S18, S16 | Yes. The order matches: AED figure in S18, "nearly $35 billion" in S16 (verbatim) |
| AddlSources.md:79 | Relocation horizon: "within the next 10 years" | S16, S18 | Yes, in both |
| AddlSources.md:251 | Exhibit 3 row | see Check 2 | Yes |
| AddlSources.md:304 | S09 bibliography title "…$35 billion airport…" | S09 | This is a headline in a bibliography entry, not a claim. I did not open S09; out of scope |
| AddlSources.md:306 | S16 bibliography title "…$35B facility in 10 years" | S16 | Matches the live VOA headline |
| AddlSources.md:307 | S17 bibliography title "…$35bn construction…" | S17 | Matches the live Al Jazeera headline (the repo has a straight apostrophe where the live page has a curly one; not material) |

No place cites AED 128 billion, $35 billion or "within the next 10 years" to a source that lacks it.

## Check 4: Round 6 introduced nothing else (PASSED)

- `git diff 81148f2 8b57bb8 -- case-study/` shows exactly 2 files and 2 changed lines: Emirates_Case.md line 19 and Emirates_Additional_Sources.md line 251. Each change matches the Before/After table in the round-6 record character for character. The word "AED" and the quoted text are unchanged. Only the citation brackets and the comma moved.
- Stated word counts: Main Case 2,884 / 2,887 and Additional Sources 4,947 / 4,975. **These match my measurements exactly.**
- I examined 2 hunks in `case-study/`. In the whole 81148f2..8b57bb8 range, the other 6 changed files are records (pledge, ai-usage-log, lessons_learned, checklist, corrections record, debt yaml). They are outside this check's case-study scope, but Finding S1 below touches them.
- **Not re-run:** the record says "Quote tracer: 119/119 spans matched". I found no tracer script in the repo (`scripts/` holds only release tooling), so I could not re-run it. **That claim is NOT RUN by me.** I checked the one quoted span that round 6 touched by hand (Check 1d).

## Check 5: Lesson 12 and the round-6 record (PASSED with findings)

| Claim | Evidence | Verdict |
|---|---|---|
| S16 says "nearly $35 billion" and has no AED figure; AED 128bn is from S18 | Repo and live pages | Accurate |
| The written checklist asked only for "within the next 10 years" | `personal-verification-checklist.md:33`: "Check that 'within the next 10 years' appears in the article." | Accurate |
| The AI walkthrough asked for both AED 128bn and $35bn in S16, "from memory of the Main Case sentence" | That walkthrough is not in the repo; `verification-debt.yaml` item 3 records the same account | Cannot be checked from the repo; consistent with the debt record |
| "Three earlier verification passes had accepted the combined citation" | The corrections record has an independent verification, rounds 2–5 and a formal `/verify-all`. `evidence-crosscheck-2026-12-14.md:75` lists S16 beside AED 128bn as "Consistent" | Plausible. I did not count exactly which passes examined this sentence, so this is **not independently verified** |
| Record: "Wording is unchanged and no source was registered" | Diff shows wording unchanged; no new file under `sources/` in range | Accurate |
| Record: comma "was never part of the quoted words" | Neither source has it | Accurate |
| Record: word counts | Match | Accurate |
| Record: Before/After table | Matches the diff exactly | Accurate |

---

## Findings

**Critical:** none.

**Should-fix**

- **S1. Three records still say the correction was "proposed, not applied", after round 6 applied it.**
  - `VERIFICATION_PLEDGE.md:73`: "…does not separate the two (correction proposed, not applied)."
  - `verification-debt.yaml:51` (item 3, `author_finding`): "…correction proposed to the author, not applied."
  - `PROJECT_CONTEXT.md:54`: next action "decide on the proposed S16/S18 citation correction".

  This is the "fix one location, miss the others" pattern from an earlier lesson. As instructed, I did not touch the pledge or the debt file. The author should decide how to update them.
- **S2. The distributable PDF predates round 6.** `exports/Shlla_Rafah_CaseStudy_Documents.pdf` was last committed in 2d8632a. Its text still has the old sentence (`"within the next 10 years," … ($35 billion) [S16, S18]`) and the old Exhibit 3 row. It needs regenerating before anyone shares it.

**Minor (none introduced by round 6)**

- **M1.** Main Case "valued at" versus S18 "expected to cost" (Check 1).
- **M2.** Exhibit 3 says "approves the AED 128 billion DWC terminal". S18 approves designs for the "new terminals" and costs the whole project, and S17 says "started work", not "approved" (Check 2).
- **M3.** I could not re-run the quote tracer's 119/119 claim. It is NOT RUN here, not confirmed.
