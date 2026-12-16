# Verification Correction Record: 2026-12-15

**Findings source:** `verification-report-2026-12-15.md`, on branch `verify/independent-2026-12-15` (commit 32ef7fe, verifying `main` at 5dd1210). The report was not merged into `main`.
**Second opinion:** the author's ChatGPT review of the seven should-fix findings, relayed by the author on 2026-12-15. Its instructions are marked *(ChatGPT)* below.
**Corrected by:** a Claude Code session acting on the author's instructions.

**Who made the corrections, and what that means.** The session that applied these corrections is the same session that wrote the verification report. That makes it independent of the *original authoring session*, but it is **not** independent of these corrections. Under `AGENTS.md` (*A correction round is a change round*), this round needs its own verification pass by a session that did not make these edits. That pass should check two things: that each fix landed, and that the round introduced nothing new.

**Self-check performed (same session; treat as a draft check only).** The quotation tracer was re-run on the corrected documents: 121 quoted spans, 0 unmatched. The excerpt-fidelity check was re-run on the S01 and S10 files: every paragraph matches the live pages.

Status key:
- **CORRECTED**: the text was changed.
- **RETAINED**: no change, for the reason given.
- **OPEN**: the item waits for the author's personal confirmation.

| ID | Severity | Document / location | Source checked | Original wording | Correction, or reason for retaining | Final status |
|---|---|---|---|---|---|---|
| F1 | Should fix | Additional Sources, Exhibit 4 [S38]; Source Registry S38; S38 excerpt notes | emirates.com page (unreachable to Claude); search-engine titles; ChatGPT's reported reading | Headline "Emirates carried 15.8 million passengers as the largest international airline in 2020" | **Headline retained (author decision).** *(ChatGPT)* reports reopening the page and finding the 15.8m wording as the main heading, with the airport-innovations wording as the subheading. Claude could not open the page; search titles for the URL show the airport-innovations wording. The disagreement is now recorded in the bibliography entry, the registry and the S38 excerpt notes. **Neither tool's reading has been confirmed by a human.** | RETAINED; debt item 3 **OPEN** for the author's personal check |
| F2 | Should fix | Main Case, section "Eight Years of Biometrics", para. 4 | S30, S31 (live pages), S38 | Emirates reported that "over 58,000 customers" had used biometric lounge access and "more than 380,000 customers have used biometric gates to board their flight" [S38] | *(ChatGPT)* Paraphrased: "Emirates reported that more than 58,000 customers had used biometric lounge access and more than 380,000 had boarded through biometric gates [S30, S31, S38]." The figures are now cited to all three copies; no wording that exists only in S38 is quoted. Line 52 ("began testing and implementing biometric technology", [S38]) is **retained**: it still rests on S38's wording, and that is covered by the open debt item 2. | CORRECTED (line 52 RETAINED pending debt item 2) |
| F3 | Should fix | Main Case, "Competitors and Industry Signals", para. 1 | S34, S36 | "A July 2024 project removed the need for prior registration for departing passengers." | *(ChatGPT)* "In July 2024, Abu Dhabi announced a project, to be rolled out in three phases, to remove the need for prior registration for departing passengers; in October 2025 it was still being rolled out in phases [S34, S36]." | CORRECTED |
| F4 | Should fix | Main Case, para. above and Discussion Question 2 | S34 | "By this case's calculation, that is a 72% reduction, as reported by a government official rather than measured independently." DQ2: "while Abu Dhabi reports a 72% cut in processing time." | *(ChatGPT)* Body: "Using the official's figures, this case calculates a 72% reduction; it is a government claim, not an independent measurement." DQ2: "while an Abu Dhabi official claims a cut from 25 to 7 seconds (72% by this case's calculation)." | CORRECTED |
| F5 | Should fix | Main Case, "Eight Years of Biometrics", para. 5 | S38, S06 | "The 2025 investment took the equipment from over 30 cameras to more than 200, though customers must be 18 or older, be Skywards members and register individually [S06, S38]." | *(ChatGPT)* "Emirates reported over 30 cameras in 2021 [S38]; the 2025 release describes more than 200, installed with the new investment [S06]. No camera count was published for the years between. Customers must be 18 or older… [S06]." (Round 2 softened the middle sentence; see below.) This also removes the [S38] citation for eligibility (F17). | CORRECTED |
| F6 | Should fix | Main Case, opening section, para. 4; Discussion Question 1 | S05, S06 | "the camera investment equals about 0.61% of that year's group investment. The comparison shows scale, not value." | *(ChatGPT)* "the AED 85 million equals about 0.61% of the Group's 2024-25 investment. The comparison shows financial scale, not value, across different periods: the investment was announced in the following financial year, and its spending period is not disclosed." DQ1 now begins "By this case's calculation… a comparison of scale across different periods." The arithmetic is unchanged (85 ÷ 14,000 = 0.607%). Exhibit 1A already labels the figure as the author's arithmetic and Exhibit 1B already says the scope is not stated, so Additional Sources was not changed. | CORRECTED |
| F7 | Should fix | Main Case, "The Decision", para. 1 | S02 | he has said the system at DWC "will be completely independent of what we have here" [S02]. | *(ChatGPT)* Added: "…a remark that does not explicitly establish whether DXB's biometric equipment or registrations could be used there." | CORRECTED |
| F8 | Minor | Main Case, "The Government Partner", para. 3 | S03 | "Emirates chose Vision-Box in 2020 [S03]" | Accepted. S03 is paraphrase and does not date the choice. Now: "Simple Flying reported in 2020, in paraphrase, that Emirates had chosen Vision-Box for its biometric path [S03]." | CORRECTED |
| F9 | Minor | `sources/transcripts/2023-09-19_khaleejtimes_alredha-ports-conference.md` | S01 live page | The excerpt jumped from the Leitmann paragraph to "Going forward, he said…" | Accepted, as the author also asked. Added the omitted paragraph verbatim from the live page ("Major General Obaid said technology will replace the human factor…"), plus a note explaining why. The re-run fidelity check matches all 13 paragraphs to the live page. The attribution in the documents was already correct and is unchanged. **Housekeeping:** the duplicated Al Zaffin paragraph in the S10 excerpt was removed. | CORRECTED |
| F10 | Minor | Main Case, "Planning a Move", para. 3 | S02 | "…The ring will be part of the infrastructure and design." | Accepted. The sentence continues in the source, so it now ends "…infrastructure and design…" to mark the omission. | CORRECTED |
| F11 | Minor | Main Case, opening section, para. 3 | S08 | He added: "continuing here (DXB) will not allow us to offer the right service" | Accepted, because the dropped context bears on the case's tension. Now: He described DXB as "almost not at the limit," but added: "continuing here (DXB)…" | CORRECTED |
| F12 | Minor | Supplement §5, "Where data is stored" | S19 | …so "no large databases are being built that need protecting" [S19] | Accepted (attribute to the speaker): "…so, in the words of IATA's Louise Cole, 'no large databases…'" | CORRECTED |
| F13 | Minor | Main Case, "Competitors", para. 1 | S33, S34 | "…when the new terminal at Zayed International opened in November 2023 [S34]"; "director general at the ICP, whose data the system uses" | Partly accepted. The airport is now named from the sources themselves: "(Abu Dhabi International in 2023 coverage, Zayed International by 2024) [S33, S34]", with no claim from general knowledge. **ICP is not spelled out**, because no registered source expands it; it is now described as "the authority whose data the system uses." The author may add the full name from a source. | CORRECTED in round 1; ICP expansion completed in **round 2** (see below) |
| F14 | Minor | Supplement §4; Additional Sources 1E | S15 | Supplement: "$4 million in 2019 … and two inspection areas"; 1E: "$4 million for 30 international departure gates" | Accepted. Both now read "reported in 2019", with "30 international departure gates and two federal inspection areas". | CORRECTED |
| F15 | Minor | Additional Sources, Table 1C | S27, S36 | Header "Airport-wide immigration technology at DXB (GDRFA and Dubai Airports figures; all airlines)" | Accepted. Header now reads "Processing times at DXB (mainly GDRFA and Dubai Airports figures)"; the S27 row is labelled "Emirates boarding on US flights (US CBP system, not airport-wide)" and the S36 row "(reporter's description)". | CORRECTED |
| F16 | Minor | Supplement §4 | S14, S19 | "Two industry standards aim at this: IATA's One ID and ICAO's Digital Travel Credential" | Accepted: "Two industry initiatives…" | CORRECTED |
| F17 | Minor | Main Case, opening section, para. 1; "Eight Years" para. 5 | S08, S16 | "…Dubai had decided to move … and Emirates had confirmed that it would move with them [S08, S16]" | **Opening sentence retained.** It makes two claims, the Dubai decision (S16) and Emirates' confirmation (S08), so the paired citation covers both. The second instance ([S38] for eligibility) was corrected under F5. | RETAINED (opening sentence); CORRECTED (eligibility citation) |
| F18 | Minor | Additional Sources, Exhibit 4 [S13], [S18], [S32] | live pages | S13 "…sign strategic partnership…"; S18 title without quotation marks and "title is reconstructed and must be confirmed"; S32 "…biometric data agreement" | Accepted. S13 and S18 now match the live headlines (S18 now carries a ⚑ "Restates the government announcement" note instead of the reconstruction warning). S32 is given as published, marked "[sic; headline as published]". | CORRECTED |
| F19 | Minor | Additional Sources, note under 1D | S08, S10 | (not disclosed) | Accepted. Added: "First-phase capacity also varies: 150 million (S10) versus 'nearly 160 million' (Sheikh Ahmed, S08)." | CORRECTED |
| F20 | Minor | Main Case (S21, S13, S39); Supplement §4 (S20) | registry independence labels | 2017 joint release narrated as fact; IDEMIA, IATA survey and IATA trial claims not labelled | Accepted. Main Case: "According to their joint announcement, in 2017…"; "IDEMIA's own announcement…"; "the 2024 Global Passenger Survey by IATA, the airline industry association". Supplement: "IATA reported that in its October 2024 Hong Kong–Tokyo trial…" | CORRECTED |
| F21 | Minor | All documents | `wc -w` | Supplement 1,203 body words against an author target of 1,200; the documents were near their limits | Supplement trimmed to **1,200** body words with wording changes only ("without repeating", "large revenues", "remains contested", and shorter Orlando and framework sentences); no content was removed. Main Case body is **2,467** excluding discussion questions (target 2,000–2,500), Additional Sources **4,972** (limit 5,000). The DRAFT status lines are **retained**, because declaring the documents final is the author's decision. | CORRECTED (word counts); RETAINED (status lines) |

## Word counts after corrections

| Document | `wc -w` whole file | Body text (after the header rule) | Body excluding discussion questions | Limit / target |
|---|---|---|---|---|
| Additional Sources | 4,972 | — | — | 3,000–5,000 |
| Main Case | 2,768 | 2,655 | 2,467 | *(after round 1; see round 2 below for current counts)* Range 1,500–3,000; author target 2,000–2,500 body |
| Supplement | 1,297 | 1,200 | — | Range 500–1,500; author target 1,000–1,200 body |

## Not done in this round (deliberately)

- **No verification-debt item was closed** and no status was changed. Items 2, 3 and 4 remain open for the author's personal confirmation.
- **The verification pledge (`VERIFICATION_PLEDGE.md`) was not filled in.** That is the author's sign-off.
- **The verification report was not merged.** It stays on `verify/independent-2026-12-15`.
- **No source was fetched from emirates.com.** The S38 wording, the S38 headline, and the Dubai Media Office–emirates.com comparison (debt item 4) remain unverified by Claude.

---

## Round 2: author-requested follow-ups (2026-12-15)

Requested by the author after reviewing round 1. **Same session again**, so the same caveat applies: these changes need independent re-verification.

| ID | Document / location | Source checked | Wording before round 2 | Round 2 correction | Final status |
|---|---|---|---|---|---|
| F13 (completion) | Main Case, "Competitors and Industry Signals", para. 1; Additional Sources 1E, Exhibit 3 (21 Jul 2024 row), Exhibit 4; Source Registry | **New source S42**: Abu Dhabi Media Office, "Abu Dhabi Airports and ICP partner to launch the world's first-of-its-kind Smart Travel project", 21 Jul 2024. Located by the author's ChatGPT research; **fetched and read by Claude** after the author allowed the host (`www.mediaoffice.abudhabi`). Page metadata dates it 2024-07-21, before the freeze date. The excerpt file was compared paragraph by paragraph with the live page: 6 of 6 match | "Saeed Al Khaili, director general of the ICP, the authority whose data the system uses, said…" [S34] | "Saeed Al Khaili, director general of the Federal Authority for Identity, Citizenship, Customs, and Port Security (ICP), whose data the system uses, said…" [S34, S42]. The phased-rollout sentence now also cites S42, which says the project "will be rolled out in three phases" and that a "further phase" had begun. S42 is registered as COMPANY/GOVERNMENT (an official release about the parties' own project) and is the original that S34 restates. The S34 bibliography note now reads "Restates S42". The release gives Al Khaili's title as "General Director"; the case keeps S34's "director general". | CORRECTED |
| F5 (refinement) | Main Case, "Eight Years of Biometrics", para. 5 | Scope of this research | "No camera count was published for the years between." | "This research identified no comparable camera counts for the years between." The absolute claim about what was published is replaced by a claim about what this research found. | CORRECTED |
| Word budget | Additional Sources | — | 4,972 words, plus the new S42 bibliography entry | To stay under 5,000: the S38 disagreement note was shortened to "Headline disputed between AI tools; retained by author decision (see `verification-corrections-2026-12-15.md`)", and the list of three unlocated Perplexity quotations was shortened to a count. The full detail stays in `sources/Source_Registry.md` and in this record. | CORRECTED |

**Self-check (same session; draft only).** The quotation tracer still matches all 121 spans. The new S42 excerpt matches the live page (6/6 paragraphs).

### Word counts after round 2

| Document | `wc -w` whole file | Body text | Body excluding discussion questions | Limit / target |
|---|---|---|---|---|
| Additional Sources | 4,989 | — | — | 3,000–5,000 |
| Main Case | 2,779 | 2,666 | 2,478 | Range 1,500–3,000; author target 2,000–2,500 body |
| Supplement | 1,297 | 1,200 | — | Range 500–1,500; author target 1,000–1,200 body |

**Status after round 2:** 19 findings CORRECTED (two with a part retained: F2 line 52, and F17's opening sentence); F1 RETAINED by author decision; F21's DRAFT status lines RETAINED until final verification. Debt items 2, 3 and 4 remain OPEN for the author's personal confirmation. No debt status changed and the pledge was not completed. **Next step:** independent re-verification of rounds 1 and 2 using `verification-handoff-prompt-corrections.md`.

---

## Post-correction update: F1 settled by the author (2026-12-15)

| ID | Evidence | Outcome | Final status |
|---|---|---|---|
| F1 | **The author's own screenshot** of the emirates.com page (Safari, 15 Dec 2026), kept privately by the author. Main heading: "Emirates carried 15.8 million passengers as the largest international airline in 2020". Subheading: "Its airport innovations facilitate safe resumption of travel and further enhance customer experience". The page's "Share this page" box repeats the main heading. | **Finding withdrawn as a verifier error.** The independent Claude verifier could not open the page and relied on search-engine titles, which reflected the URL slug and the subheading, not the on-page main heading. ChatGPT's reading, reported via the author, was correct. The headline used in the case is correct and no document change is needed. | **WITHDRAWN (verifier error).** Debt item 3: S38 headline personally confirmed by the author; S16 and S20 still await the author's personal confirmation, so the item stays OPEN |

**Additional AI-assisted verification (2026-12-15, ChatGPT via the author):** the author reports that ChatGPT independently accessed the original S16, S20 and S38 pages and confirmed their headlines and publication dates, the S38 biometric usage figures (58,000 lounge; 380,000 boarding), and that the 568,000 figure refers to self-service kiosks, not biometrics. This is recorded in `verification-debt.yaml` as AI-assisted evidence. It is **not** the author's personal confirmation: debt items 2 and 3 stay open until the author confirms the remaining points (the S38 date and figures; the S16 and S20 headlines). Item 4 is unchanged.

**Stale wording in the package (flagged, not changed).** The Additional Sources bibliography entry for S38 still reads "Headline disputed between AI tools; retained by author decision". That is now out of date: the headline is confirmed. Changing it is an edit to a case document after the re-verification of commit 85b96b8, so it is left for the author to approve. **Resolved in round 3** at the author's instruction (see below).

---

## Round 3 (2026-12-15): final targeted corrections

**Input.** The independent re-verification of commit 85b96b8 (`reverification-report-2026-12-15.md` on branch `verify/reverification-2026-12-15`, commit 19f77da, not merged) found 17 findings FIXED, F2 PARTLY FIXED (R1), F1/F17/F21 RETAINED, and seven new minor findings (N1–N7) introduced by rounds 1 and 2. **Author's instructions:** resolve R1 and N1–N7, update the stale S38 note, bring Additional Sources to about 4,850–4,900 words without losing evidence, and keep the structure, dilemma, discussion questions and research cutoff unchanged. Corrector: the same Claude session that wrote the first report and rounds 1–2. **These corrections therefore need their own independent check** (see "Next step").

| ID | Document / location | Source checked | Wording before round 3 | Round 3 correction | Status |
|---|---|---|---|---|---|
| R1 | Additional Sources, Exhibit 1B (Sep 2021 lounge and boarding rows) and Exhibit 3 dating note | S30, S31 (excerpts); S38 | Quotation marks around wording found only in the S38 screenshot transcription; rows cited S38 alone | Paraphrased: "More than 58,000 (cumulative)" and "More than 380,000 (cumulative)", both citing **S30, S31, S38**. S30 ("Over 58,000 customers… 380,000 board") and S31 ("over 58,000… over 380,000… to date") carry the figures. The dating note now reads "2019 for testing (S30, S38)"; S30 says testing began "in 2019". No S38-only wording remains in quotation marks in Additional Sources. | CORRECTED |
| N1 | Additional Sources, Table 1C heading | S23, S26 | "1C. Processing times at DXB (mainly GDRFA and Dubai Airports figures)" | "1C. Immigration technology and processing times at DXB (mainly GDRFA and Dubai Airports figures)" | CORRECTED |
| N2 | Main Case, "Eight Years of Biometrics" (camera counts); Supplement §3 table | S30, S31, S38 | Main Case: "over 30 cameras in 2021 [S38]"; Supplement table: "S38, S06" | Main Case: "[S30, S31, S38]"; Supplement table: "S30, S31, S38, S06". S30 ("over 30 biometric cameras") and S31 ("over 30 biometric cameras") both carry the figure. | CORRECTED |
| N3 | Supplement §2 | S14 | "Accuracy has improved but remains contested." | "Accuracy has improved, but concerns remain." The only source is a vendor acknowledging concerns, not a contest between parties. | CORRECTED |
| N4 | Supplement §4 (Orlando) | S15 | "Its scope, country and date differ, so it cannot be used to estimate Emirates' costs." | "Its scope, country and date differ from Emirates', so it cannot guide cost estimates." | CORRECTED |
| N5 | Main Case, opening (0.61%) | S05 | "The comparison shows financial scale, not value, across different periods:" | "The comparison is of financial scale across different periods, not of value:" Arithmetic unchanged. | CORRECTED |
| N6 | Additional Sources 1E and Exhibit 2; Main Case, timeline paragraph | S34, S42 | "director-general of the Federal Authority…" (1E); "Saeed Al Khaili, Director General, ICP" (Exhibit 2); Main Case "the GDRFA's director-general" | One styling throughout: "director general". Exhibit 2: "Saeed Al Khaili, director general, ICP, as reported July 2024 [S34]"; ICP is spelled out in 1E, above it. The GDRFA title in the Main Case was aligned too. | CORRECTED |
| N7 | `lessons_learned.md`, lessons 3 and 4 | — | Lesson 4: "the number survives, the unverifiable wording goes"; lesson 3: "with that wording as the subheading" | Lesson 4 now says the number survives without the unverifiable wording, with a marked round-3 correction noting that Exhibit 1B still carried it until R1 and that Main Case line 52 ("began testing and implementing biometric technology", S38) is retained and disclosed pending debt item 2. Lesson 3 now reads "with the airport-innovations wording as the subheading". New lesson 11 records R1. | CORRECTED |
| S38 note | Additional Sources, Exhibit 4, S38 entry | Author's screenshot | "Headline disputed between AI tools; retained by author decision (see `verification-corrections-2026-12-15.md`)" | "transcribed from, and headline confirmed by, the author's screenshot of the page. Verifier finding F1 was withdrawn as a verifier error." | CORRECTED |
| Registry nits | `sources/Source_Registry.md`, S42 and S34 rows | S42 (live page) | S42: "Terminal A biometrics at Zayed International from Nov 2023"; S34: "RESTATES government announcement" | S42: "biometrics in the new terminal at Zayed International from Nov 2023" (S42's own words are "the new terminal"); S34: "RESTATES government announcement (S42)". | CORRECTED |
| Word budget | Additional Sources | — | 4,989 words | Trimmed to **4,867** (C-locale `wc -w`) by tightening the introduction, reading notes, one interpretive caution, the 1C and IDEMIA notes, the Exhibit 4 format line, the exclusions line, the AP note in Theme E ("AP quoted the 2021 version") and "What the Evidence Does Not Show" item 3 ("omits biometrics") *(these two added after the final check, D4)*, and the descriptive notes of 13 bibliography entries (S01–S04, S06, S21, S29, S30, S32, S36–S39). No source, citation, figure, quotation, exhibit row or bibliography entry was removed. One provenance note moved out of the document: S39's "Located by the author's ChatGPT research" now appears only in the registry. To keep the Supplement body at 1,200 after N2–N4, "which ties portability" became "tying portability". | CORRECTED |

**Unchanged by design.** The narrative structure, section order, strategic dilemma, discussion questions and research cutoff (3 Nov 2025) are untouched; the Main Case discussion questions were not edited. DRAFT status lines are kept. `verification-debt.yaml` statuses are unchanged (items 2, 3 and 4 open for the author). `VERIFICATION_PLEDGE.md` is not completed.

**Self-check (same session; draft only, not a verification).** The quote tracer matched all 118 quoted spans to excerpt files or live pages (121 before; the three removed are the R1 paraphrases). A canary run, with a planted false quotation, was caught. All four new citations (S30 and S31 for the cameras and for the 1B figures) were checked against the excerpt text.

### Word counts after round 3

| Document | `wc -w` whole file (C locale) | `wc -w` whole file (UTF-8) | Body text | Body excluding discussion questions | Limit / target |
|---|---|---|---|---|---|
| Additional Sources | 4,867 | 4,896 | — | — | 3,000–5,000; author target 4,850–4,900 |
| Main Case | 2,784 | 2,787 | 2,671 | 2,483 | Range 1,500–3,000; author target 2,000–2,500 body. *(Corrected after the final check, D3: first recorded as 2,783 / 2,786 / 2,670 / 2,482, counted before the last "director general" edit.)* |
| Supplement | 1,297 | 1,301 | 1,200 | — | Range 500–1,500; author target 1,000–1,200 body |

The UTF-8 count is higher because it counts free-standing symbols (—, ⚑, ·) as words; body counts use the record's earlier method (whitespace-separated tokens after the header rule).

**Next step.** A final independent check, limited to the passages changed in this round, using `verification-handoff-prompt-round3.md`. Report due on branch `verify/final-check-2026-12-15`.

---

## Round 4 (2026-12-15): final-check follow-ups and AI disclaimers

**Input.** The final independent check of round 3 (`final-check-report-2026-12-15.md` on branch `verify/final-check-2026-12-15`, verifying 474934e, not merged) found no critical or should-fix defects. It left N3 PARTLY FIXED and reported four small issues, D1–D4. The author asked for N3 and D1–D4 to be resolved, for AI disclaimers to be added to all three documents, and for a brief independent check limited to the revised N3 sentence. Corrector: the same Claude session as rounds 1–3.

| ID | Location | Source checked | Before | After | Status |
|---|---|---|---|---|---|
| N3 | Supplement §2 | S14: "Concerns have been voiced over the historical accuracy of biometric algorithms…" | "Accuracy has improved, but concerns remain." | "Accuracy has improved, but concerns have been raised." (the author's wording) | CORRECTED; sent for a limited independent check |
| D1 | `lessons_learned.md` lesson 11; `ai-usage-log.md` step 11 | Re-verification report | Attributed all or most of N1–N7 to word-count trims | Only N3 and N4 came from trims; the rest came from the fixes themselves. N1–N7 are four minor findings and three nits. Each passage carries a marked correction. | CORRECTED |
| D2 | Additional Sources, Exhibit 4, S38 entry | Correction record (F1 row); S38 excerpt file | "the author's screenshot of the page" | "the author's screenshots of the page". The 14 Dec screenshot supplied the transcription; the 15 Dec screenshot confirmed the headline. | CORRECTED; one word, included in the limited check |
| D3 | Round 3 word-count table; `PROJECT_CONTEXT.md` | `wc -w` | Main Case 2,783 / 2,786 / 2,670 / 2,482 | 2,784 / 2,787 / 2,671 / 2,483, with the original figures kept in a note | CORRECTED |
| D4 | Round 3 "Word budget" row | Diff 773731f..474934e | Omitted two trims | Adds the AP note and "What the Evidence Does Not Show" item 3, marked as added after the final check | CORRECTED |

**AI disclaimers (new).**
- **Each document** now has a 53-word "AI use" statement in its header block, above the header rule. It names Claude Code, ChatGPT and Perplexity, the verification by separate sessions, and the fact that some checks remain open. It points to a new file, `case-study/AI_Methodology_Note.md`, which covers the tools' roles, how AI output was controlled, the verification performed and the limitations.
- **Additional Sources:** its status line's "Compiled with AI assistance (Claude Code); see `ai-usage-log.md`" is replaced by the new statement. The DRAFT label is kept in every document.
- **Departure from the kit's default.** `add-disclaimers.md` places the methodology note inside Additional Sources. That would push Additional Sources over 5,000 words, so the note is a separate file. Footer blocks were not added, for the same reason.
- **Integrity claims audited.** No document asserts that all quotations are verbatim or independently verified. Additional Sources says each source code "points to a verbatim excerpt file"; the S38 excerpt is a transcription of the author's screenshot, which the methodology note discloses.
- **Not independently checked.** The disclaimers and the methodology note were not included in the limited check, as the author instructed.

**Self-check (same session; draft only).** The tracer matched all 118 quoted spans in the three documents. Debt statuses and DRAFT labels are unchanged.

### Word counts after round 4

| Document | `wc -w` C locale | `wc -w` UTF-8 | Excluding the 53-word AI statement (C / UTF-8) | Body after header rule | Body excluding discussion questions | Limit / target |
|---|---|---|---|---|---|---|
| Additional Sources | 4,912 | 4,941 | 4,859 / 4,888 | 4,827 | — | 3,000–5,000; author target ≈4,850–4,900 |
| Main Case | 2,837 | 2,840 | 2,784 / 2,787 | 2,671 | 2,483 | Range 1,500–3,000; author target 2,000–2,500 body |
| Supplement | 1,352 | 1,356 | 1,299 / 1,303 | **1,202** | — | Range 500–1,500; author target 1,000–1,200 body |
| AI Methodology Note | 723 | 728 | — | — | — | No limit set |

**Two counts are outside the author's own targets, though within the assignment limits:**
- **Supplement body: 1,202.** The N3 wording adds two words; the author's target is 1,200 and the limit 1,500.
- **Additional Sources: 4,912 (C) / 4,941 (UTF-8) with the AI statement.** That is above the 4,850–4,900 target but under 5,000. Without the statement it is 4,859 / 4,888.

These are the author's decisions; nothing was trimmed to compensate.

**Limited independent check of round 4 (2026-12-15).** A separate session checked N3 and D2 at 57d1fb2. Its report, `n3-check-report-2026-12-15.md`, is on branch `verify/n3-check-2026-12-15` (c2b90b2, not merged). It found **all items PASSED**, with the tree frozen:
- the Supplement diff has only two changes, the AI statement and the N3 sentence;
- "concerns have been raised" matches S14's "Concerns have been voiced";
- both quotations in the paragraph are verbatim, and the canary run caught 2 of 2 planted errors;
- "screenshots" (plural) is accurate.

The AI statement, the methodology note and the record fixes were outside its scope and have not been independently checked.

---

## Addition (2026-12-15): analyst source S43

**Input.** The author asked for an industry-analyst source, located by their ChatGPT research, to be verified and added concisely to the Main Case and Additional Sources. This closes the "industry analyst perspectives" gap noted when the professor's instructions were read on 14 Dec. Author: the same Claude session as rounds 1–4.

**Source verification.**
- **Fetching.** The PDF was refused by the session network at first. With the author's approval, `www.theairportshow.com` was added to the environment's allowed hosts. Claude then fetched and read all 18 pages.
- **Date.** The cover says "Exclusively produced for Airport Show 2023", the text refers to "Q1 2023", and the PDF metadata gives 2 May 2023, so it is pre-freeze. The server's file date of 30 Nov 2026 reflects hosting, not authorship.
- **Excerpt.** The author is confirmed as Shantanu Gangakhedkar, Frost & Sullivan. The excerpt file holds pages 1, 2, 5 and 13 verbatim, matched to the extracted PDF text; the two cover lines are joined because the PDF splits them.

**Credibility and commercial context.**
- **Classified INTERESTED.** It is analyst content produced for a supplier trade show, organised by RX, a commercial exhibition company. It presents airport technology as "a strong growth opportunity … for suppliers of airport technologies", and it advertises Frost & Sullivan's consulting services. *(Wording corrected after the independent S43 check: "commissioned" and "paid" were not supported by the PDF.)*
- **Patronage.** The show's current website, which postdates the freeze date, says it is held under the patronage of Emirates' chairman. This is recorded in the registry as context only, because the 2023 arrangement was not established.
- **Content is general.** Page 5 offers no data and no Emirates-specific information. The cost and life-span sentence on page 13 concerns airport digitization in general.

| Location | Change |
|---|---|
| Main Case, "Competitors and Industry Signals", after the SITA sentence | Added: "A 2023 Frost & Sullivan white paper, produced for Airport Show 2023, described airport technology as a growth opportunity for suppliers. It named Dubai and Abu Dhabi among airports that had begun deploying iris and facial recognition, and said that for airport digitization "Cost remains the major concern followed by the life span of the technologies deployed" [S43]." |
| Additional Sources, Exhibit 4 (industry sources) | New S43 entry naming the commercial context and stating that it holds no Emirates or adoption data |
| `sources/` | New excerpt file `reports/2023-05_frostsullivan_future-of-airports-whitepaper.md`; registry row S43; totals now 42 eligible (T2 = 38) |

**Self-check (same session; draft only).** The tracer matched 119 of 119 quoted spans, including the new S43 quotation against the excerpt file and the extracted PDF.

### Word counts after the addition

| Document | `wc -w` C locale | `wc -w` UTF-8 | Body after header rule | Body excluding discussion questions | Limit |
|---|---|---|---|---|---|
| Additional Sources | 4,952 | 4,981 | — | — | 3,000–5,000 |
| Main Case | 2,895 | 2,898 | 2,729 | 2,541 | 1,500–3,000 |
| Supplement | 1,352 | 1,356 | 1,202 | — | 500–1,500 (unchanged) |

All counts are within the assignment limits, which is the standard the author set on 15 Dec. The Main Case body excluding discussion questions (2,541) now exceeds the author's earlier 2,000–2,500 target. Additional Sources is 19 words under 5,000 by the UTF-8 count. **Next step:** a targeted independent check of the addition (branch `verify/s43-check-2026-12-15`).

**Targeted independent check of S43 (2026-12-15).** A separate session checked the addition at 2262bef, with the tree frozen. Report: `s43-check-report-2026-12-15.md` on branch `verify/s43-check-2026-12-15` (not merged).
- **Same file:** byte-identical to the recorded hash.
- **Passed:** the Main Case passage (every claim supported; the quotation exact; "for airport digitization" correctly scoped), the bibliography entry, the "nothing else changed" check, the registry totals and the word counts.
- **Three minor issues, all in `sources/` and none in the case documents.** These await the author's decision; nothing has been changed.
  1. The excerpt's joined cover line adds a comma ("Shantanu Gangakhedkar, Frost & Sullivan") that the cover does not have.
  2. The excerpt file's Independence field ends "Not independent of Emirates' or Dubai's interests in that sense". That is stronger than its evidence, a 2027 web page.
  3. "Commissioned", in the registry row and the excerpt file, is not supported by the PDF, which says only "Exclusively produced for".

  The same word "commissioned" also appears in this record's S43 section and in `ai-usage-log.md` step 20.

**S43 source-record corrections (2026-12-15, on the author's instruction).** All three issues are now corrected, each with an in-place note:
1. The comma is removed from the excerpt's cover line, and the note now says line breaks were replaced by spaces with no punctuation added.
2. The Independence field no longer concludes that the paper is "not independent". It now says that whether its context was linked to Emirates' or Dubai's interests is unknown, and it names all three of the patron's roles.
3. "Commissioned" is replaced by "produced for" in the excerpt file, the registry row, this record and the AI usage log, and "paid" is removed.

No case document was changed. **These record corrections were not independently re-checked.**

**AI methodology note updated.** It now covers four correction rounds, the S43 addition, ChatGPT's identification of S43, the independent S43 check, and ChatGPT's help with the author's separate two-page summary report.

**Disclaimer review (same session).** I reread the 53-word "AI use" statement against the record. Each sentence is supported:
- drafting by Claude Code and revision by the author;
- ChatGPT and Perplexity used for leads and cross-checks;
- citations to sources read directly by the author or Claude;
- checks by separate sessions;
- some checks still open.

It does not claim that the package is verified, and so it was not changed.

---

## Formal `/verify-all` (2026-12-15/16)

A separate session ran `.claude/skills/verify-all.md` against commit aa089a0, with the tree frozen. Report: `verify-all-2026-12-15.log` on branch `verify/verify-all-2026-12-15` (commit 222560f, not merged).

**Overall status: Needs Review.** No critical defects were found, but three checks were **NOT RUN** because they need emirates.com, and under the kit's rules they block publication:
1. the S38 primary comparison;
2. the Dubai Media Office copies against the emirates.com originals;
3. the S38 link.

These coincide with debt items 2 and 4.

**Units examined:**
- **Quotations:** 97 traced; 95 verified, and 2 (the same S38 phrase, also found in S30) verified against the excerpt with the primary comparison NOT RUN. The canary run caught 4 of 4 false quotations.
- **Figures:** 18 recomputed and 26 matched to source, with 0 errors.
- **Consistency:** 31 data points, 0 inconsistencies.
- **Links:** 41 of 42 return HTTP 200 with the expected text.
- **Cross-document:** 11 alignments checked.
- **Bias:** MEDIUM. 68% of the Main Case's quoted spans are Emirates-affiliated, and passengers and staff have no named voice; both are disclosed in the documents.

It also re-checked the S43 record corrections and found that they match the PDF.

**Warnings, not acted on; for the author to decide:**
- **W1 (minor).** The word "Together" is in quotation marks in Additional Sources Exhibit 3, but no source text contains it.
- **W2 (minor).** Al Zaffin's full name and title are not in the committed S10 excerpt, though they are on the live page.
- **W3–W8 (nits).**

The author instructed that there be no further substantive revisions, so nothing has been changed. Any change made in response would be a change round needing its own independent check.

---

## Round 5 (2026-12-16): `/verify-all` warnings W1–W8

The author instructed these changes; they alter wording and source records only, and no substantive content. Corrector: the same Claude session as the earlier rounds. The formal report (`verify-all-2026-12-15.log`, status **Needs Review**) is preserved unchanged on its branch.

| ID | Location | Before | After |
|---|---|---|---|
| W1 | Additional Sources, Exhibit 3 (May 2017) | `"Together" initiative launched by…` | `Together initiative launched by…`. The quotation marks are removed because no source text contains the word. |
| W2 | S10 excerpt file | The second paragraph stopped mid-sentence ("…a second runway at DWC") without an omission mark | The full paragraph is restored verbatim from the live Khaleej Times page, including "The announcement was made by Khalifa Al Zaffin, Executive Chairman of Dubai Aviation City Corporation, during on the sidelines of The Airport Show" (as printed), with a note added. |
| W3 | Main Case, opening section | "invested AED 14.0 billion in aircraft, facilities, equipment and technology" | "…aircraft, facilities, equipment, companies and technology", matching S05's categories |
| W4 | Supplement §2, "Why it matters" | "Where the identity record sits…" | "In this supplement's reading, where the identity record sits…", matching the label used in the other three "Why it matters" paragraphs |
| W5 | S07 excerpt file | Six "[…]" marks between paragraphs | Removed. All seven excerpt paragraphs are consecutive on the live Arab News page (checked 2026-12-16), and the Processing note now says so. |
| W6 | Additional Sources, S14 bibliography entry | "Face the Future — Get it right: SITA biometrics white paper." | "Get it right: SITA biometrics white paper." This is the printed cover line. The excerpt file now explains the old title, which joined two cover elements. |
| W7 | S14 excerpt file | — | A note records that the served file is dated 2026-05-28, that the internal PDF dates are 2025-10-15, and that byte identity with the pre-freeze file cannot be established |
| W8 | `verification-debt.yaml`, header comment | Status list omitted "resolved" | "resolved" added to the list. **No item's status changed**; items 2, 3 and 4 remain open. |
| Methodology note | `case-study/AI_Methodology_Note.md` | Said the S43 record corrections "were not themselves re-checked"; did not report `/verify-all` | It now says `/verify-all` re-checked the S43 corrections, reports the `/verify-all` result as **Needs Review** with the three NOT RUN checks, adds the targeted check of this round, and adds a source-balance limitation |

**Self-check (same session; draft only).** The tracer matched 119 of 119 quoted spans. Debt statuses are unchanged.

| Document | `wc -w` C | `wc -w` UTF-8 | Limit |
|---|---|---|---|
| Additional Sources | 4,949 | 4,977 | 5,000 |
| Main Case | 2,896 | 2,899 | 3,000 |
| Supplement | 1,356 | 1,360 | 1,500 |
| AI Methodology Note | 1,014 | 1,019 | — |

**Next step:** a targeted independent check of these changes (branch `verify/w-check-2026-12-16`). The author approved removing the DRAFT labels once that check is complete.

**Targeted independent check of round 5 (2026-12-16).** A separate session checked commit 6b88824, with the tree frozen. Report: `w-check-report-2026-12-16.md` on branch `verify/w-check-2026-12-16` (not merged). **W1–W8: all FIXED**, with no critical issue and no NOT RUN item; live S10, S07 and S21 pages and the S14 PDF were fetched, and its canary run caught 5 of 5 planted errors. It raised five further points:
- **3a (should fix).** Methodology note item 7 reported its own check as completed and pointed to a result that had not yet been recorded.
- **3b (minor).** The note's "six nits" should read "five nits and one observation".
- **3c (minor).** "41 of 42 links working" read as one broken link; the 42nd (S38) was not checked.
- **1a (minor).** "Together" remained as an unsourced name.
- **1b (minor).** S07 now holds the whole article body but was labelled excerpt-only.

**Post-check edits (2026-12-16; NOT independently checked).** These were made after the check, at the author's instruction to resolve the corrections and remove the DRAFT labels:
- **Item 7** now records this check's actual result (3a).
- **Wording:** "two minor warnings, five nits and one observation" (3b), and "all 41 links it could request working; the 42nd (S38) could not be checked" (3c).
- **Exhibit 3:** "Together initiative launched by" became "Joint stakeholder approach launched by" (1a). S21 calls it "This unique collaborative approach".
- **S07 Tier row:** a note now says the file in effect holds the whole short sponsored article, for the author to weigh against the excerpts-only decision (1b).
- **Methodology note status:** "Submission version… as of 16 December 2026".
- **DRAFT status lines** removed from the Main Case, Supplement and Additional Sources, as the author approved once the round-5 corrections were checked.

The `/verify-all` status remains **Needs Review**; no clean run has been achieved. Debt items 2–4 stay open.

| Document | `wc -w` C | `wc -w` UTF-8 | Limit |
|---|---|---|---|
| Additional Sources | 4,944 | 4,972 | 5,000 |
| Main Case | 2,883 | 2,886 | 3,000 |
| Supplement | 1,350 | 1,354 | 1,500 |
| AI Methodology Note | 1,058 | 1,063 | — |

## S07 cut back to excerpts (2026-12-16, author instruction)

The author asked for S07 to hold only the verbatim passages the case relies on. The file now keeps:
- the opening announcement paragraph and the face-and-iris paragraph;
- the first sentence on the Smart Tunnel trial date;
- Al Redha's attribution line and the GDRFA-collaboration quotation used in Additional Sources.

Omissions are marked […]. Attribution, URL, the sponsored-content labels, and the coverage and independence flags are unchanged. The Processing row records the file's history. No case document changed. The quote tracer still matches all 119 quoted spans. This edit was not independently checked.

**History.** The full article body (all seven paragraphs) has been in the file since its first commit (bc046fa), with omission marks between paragraphs until 6b88824. It therefore remains in git history on main and on every verification branch. The repository is private with no forks. Removing it from history would mean rewriting main and all verification branches, which would break the commit references in the verification reports. Left for the author to decide; history has not been rewritten.

## Round 6: S16/S18 citation clarification (2026-12-16, author instruction)

The author's personal check of S16 found that it says "nearly $35 billion" and has no AED figure; AED 128 billion is in S18 only. On the author's instruction, citations were split so each wording sits beside its source. Wording is unchanged and no source was registered.

| Location | Before | After |
|---|---|---|
| Main Case, opening section | …"within the next 10 years," in a project valued at AED 128 billion ($35 billion) [S16, S18]. | …"within the next 10 years" [S16, S18], in a project valued at AED 128 billion ($35 billion) [S18]. |
| Additional Sources, Exhibit 3, 28 Apr 2024 | Dubai approves the AED 128 billion DWC terminal; DXB operations to move "within the next 10 years" \| S16, S17, S18 | Dubai approves the AED 128 billion DWC terminal [S18]; DXB operations to move "within the next 10 years" [S16, S18] \| S16, S17, S18 |

The comma after "years" moved outside the quotation in the Main Case; it was never part of the quoted words. Word counts: Main Case 2,884 C / 2,887 UTF-8; Additional Sources 4,947 / 4,975. Quote tracer: 119/119 spans matched. A separate session is to check this round.

**Independent check of round 6 (2026-12-16).** A separate session checked 8b57bb8 with the tree frozen. Report: `citation-check-report-2026-12-16.md` on branch `verify/citation-check-2026-12-16` (not merged). All five checks PASSED against the repository sources and the live VOA, Skift and Al Jazeera pages; no critical findings. The verifier could not re-run the quote tracer (it is not in the repository), so the 119/119 claim is NOT RUN by that check.
- **S1 (should-fix):** three records still said the correction was "proposed, not applied". Updated in the pledge open-items row, the debt file (item 3 note) and PROJECT_CONTEXT. These record updates were not independently checked.
- **S2 (should-fix):** the PDF export predates round 6. To be regenerated with the final package.
- **M1, M2 (minor, pre-existing):** "valued at" vs S18's "expected to cost"; Exhibit 3's "approves the AED 128 billion DWC terminal" compresses S18's approval of designs for the terminals and its project-wide cost. Left for the author; not changed.

## Author's personal checks complete; final records (2026-12-16)

The author personally confirmed debt items 2 (S38), 3 (S16, S20 headlines) and 4 (S05, S06, S28, S32 against the emirates.com originals; ten passages). All matched; the author's check of item 3 found the S16/S18 citation issue fixed in round 6. All debt items are now resolved, each closed on the author's instruction.

Updates made afterwards (not independently checked):
- **AI methodology note:** status line; "six rounds"; item 8 (personal checks complete) and new item 9 (the author's citation finding and its check); limitations updated. The formal `/verify-all` result is still recorded as Needs Review; it has not been re-run.
- **AI-use paragraph** in all three documents: "Some checks remain open" became "and the author personally checked what automated checks could not reach". 
- **Pledge:** open-items rows for debt item 4 and the NOT RUN checks; new rows for round 6 and the S07 git-history issue; the factual note on corrections since aa089a0; attachments list. Statements, checkboxes and signature untouched.

| Document | `wc -w` C | `wc -w` UTF-8 | Limit |
|---|---|---|---|
| Additional Sources | 4,954 | 4,982 | 5,000 |
| Main Case | 2,891 | 2,894 | 3,000 |
| Supplement | 1,357 | 1,361 | 1,500 |
| AI Methodology Note | 1,207 | 1,212 | — |

Quote tracer (Claude's own script, not in the repository): 119/119 spans matched.

**Methodology note, item 8 (2026-12-16, author instruction):** added that ChatGPT had reported opening the emirates.com originals (14–16 Dec), that those reports were recorded as AI-assisted evidence only and closed no item, and that Claude never read the originals. The Needs Review result is unchanged. Not independently checked. Note: 1,254 words (C) / 1,259 (UTF-8). PDF regenerated.

## Final check of previously unchecked edits (2026-12-16)

A separate session checked b45b15b with the tree frozen. Report: `final-unchecked-report-2026-12-16.md` on branch `verify/final-unchecked-2026-12-16` (not merged). Nothing NOT RUN; no critical issues. Checks 1 (round-5 follow-ups), 2 (DRAFT removal), 4 (AI-use paragraphs), 5 (S07 excerpts against the live page), 7 (PDF) and 8 (word counts) PASSED. Check 3 (methodology note) found minor points M1–M3 and nit M4; check 6 (records) found should-fix S1–S3 and minor M6. M5 (pre-existing "Together" in the S21 file's records) was left as a historical record.

Corrections made afterwards (methodology note and records only; no case text; **not independently checked**):
- **S1:** pledge note beside the "re-verified" checkbox and the open-items row now include the AI-use paragraphs and record updates, and this check's result.
- **S2:** PROJECT_CONTEXT status line and word counts brought up to date.
- **S3:** debt-file header comment no longer says item 4 is open.
- **M1:** note item 8 now says ChatGPT confirmed "most of the same points" and lists which.
- **M2:** note item 7 now names the Additional Sources exhibit row among the four minor points.
- **M3:** the limitation on unchecked edits now names only the corrections made after this check.
- **M4:** item 8 says "address" rather than "cover", and that the four releases were checked by the ten listed passages.
- **New item 10** in the note records this check.
- **M6:** checklist item 3 notes that its quoted Main Case text predates round 6.

Methodology note: 1,372 words (C) / 1,377 (UTF-8). Case documents unchanged.

## Cleaned-history copy and its check (2026-12-16, author instruction)

On the author's instruction a cleaned copy of this repository was made in the private repository `rs6084a/CaseStudy-public`. Older versions of the S07 file hold only excerpts there; all commits, messages, authors, dates and branches are kept; commit IDs change and signatures are removed (explained in the copy's `HISTORY_REWRITE.md`, with `history-commit-map.tsv`). This repository is unchanged and stays the authoritative record. The author holds a private backup bundle of it (SHA-256 86dca007…819fbf).

A separate session checked the copy (report `clean-copy-check-report-2026-12-16.md`, branch `verify/clean-copy-check-2026-12-16`, not merged): all eight checks PASSED except the accuracy of `HISTORY_REWRITE.md` (one should-fix: its last line claimed a check before one existed; three minor points), plus one minor observation (two rewritten S07 versions keep header notes describing the pre-cleanup text). Corrections: `HISTORY_REWRITE.md` rewritten to fix all four points and to warn about the stale header notes; the clean-up script limited to the S07 file. The copy is re-synced from the commit containing this entry; a short re-check of the sync and the revised note is requested. Both repositories stay private until the author approves publication.

**Re-check of the cleaned copy (2026-12-16).** A separate session re-checked the copy after the final sync (report `clean-copy-recheck-report-2026-12-16.md`, branch `verify/clean-copy-recheck-2026-12-16`, not merged). All six checks PASSED; the four earlier points in `HISTORY_REWRITE.md` are fixed; no critical or should-fix findings. Minor: (1) `research-brief-2026-12-14.md` quotes about 29 words of the removed S07 Al-Redha passage, with attribution; left for the author's judgement; (2)–(3) two wording points in `HISTORY_REWRITE.md`, corrected in the last sync without a further check.

**Pledge (author instruction):** attachments list now names the three newest reports; the S07 row records both checks of the copy; qualifications prepared under Statements 1 and 8 for the author to confirm or edit. Statements' own text, checkboxes and signature untouched. Not independently checked.
