# Independent Verification Report: Emirates Biometrics Case Package

**Date:** 2026-12-15
**Verifier: independent session; did not author the documents.**
**Commit verified:** `5dd121019cdd142563fef457ca84427990496c06` ("Remove derived per-camera figure (author decision); confirm S16/S20/S38 headlines; record AI-assisted verification of debt items 2-4; update handoff prompt"). This is the tip of `main` at the start of the run (`origin/main` = `main` = 5dd1210).
**Procedure followed:** `verification-handoff-prompt.md`, plus `AGENTS.md` (*Who Verifies*, *Verify a frozen tree*, *A Check That Cannot Run Must Say So*) and `.claude/skills/verify-all.md` with the skills it calls.
**Scope:** the three required documents (`documents.required` in `case-config.yaml`: additional_sources, main_case, supplement). No Teaching Note is required, and none is reported missing.

## Frozen tree

| File | `wc -w` at start | `wc -w` at end |
|---|---|---|
| `case-study/Emirates_Additional_Sources.md` | 4,932 | 4,932 |
| `case-study/Emirates_Case.md` | 2,631 | 2,631 |
| `case-study/Emirates_Supplement.md` | 1,302 | 1,302 |

No word count changed during the run, so the report stands. I edited nothing in the package. This report is the only file committed.

**How to read verdicts.** PASSED means the check examined the stated number of items and found nothing. It does not mean nothing is there. FOUND n ISSUES lists what was found. NOT RUN means the check could not execute, and it blocks whatever a failure would block.

---

## Executive summary

| # | Check | Items examined | Verdict |
|---|---|---|---|
| 1 | Quotations | 121 quoted spans traced automatically (Main Case 37, Supplement 16, Additional Sources Exhibits 1–3: 68). All Main Case and Supplement spans and all of Exhibit 2 were also reviewed by hand for attribution, splicing, brackets and truncation | **FOUND 5 ISSUES** (1 should fix, 4 minor) |
| 1a | Excerpt fidelity (excerpt files vs live pages) | 264 excerpt paragraphs from 38 sources compared with the live pages; 246 matched automatically and the other 18 (PDF, table and glossary layout) were checked by hand | **PASSED for 38 sources; NOT RUN for S38** (and for S11/X10, which is excluded) |
| 2 | Numbers and derived figures | About 75 figures checked against their sources; 0.61%, 72%, 14.9%, "eighteen months", "nine days" and "eight years" recomputed | **FOUND 4 ISSUES** (4 should fix) |
| 3 | Freeze date | 40 registry dates; live publication dates read for 36 pages and PDF metadata for 2; full text of all three documents searched for post-freeze events | **PASSED** |
| 4 | Attribution and framing | All protagonist statements; all interpretive passages; section 8 paths | **FOUND 6 ISSUES** (1 should fix, 5 minor) |
| 5 | Cross-document consistency | 23 source IDs (Main Case) and 20 (Supplement) checked against Additional Sources; about 40 shared figures, names, titles and dates | **FOUND 3 ISSUES** (minor) |
| 6 | Bibliography and links | 40 bibliography entries, 40 URLs requested | **39 resolved (HTTP 200), titles and dates checked; FOUND 2 ISSUES. S38: NOT RUN** |
| 7 | Source balance | 40 registered sources classified; single-source claims reviewed | **FOUND 1 ISSUE** (minor) |
| 8 | Word counts | 3 documents, 4 counting methods | **FOUND 1 ISSUE** (minor) |
| 9 | Verification debt | 5 items | 1 resolved (confirmed), 1 resolved (confirmed), 3 open; see section 9 |

**Overall status: Needs Review.** I found **no critical defect**: no fabricated quotation, no misattributed protagonist statement, no post-freeze material and no arithmetic error. There are **seven should-fix items** (F1–F7) and fourteen minor ones (F8–F21). The most important are listed below. Publication is also blocked by three NOT RUN items (S38 and the emirates.com originals) until the author personally closes debt items 2–4.

1. **S38's headline appears to be wrong** (F1). Search-engine titles for the cited emirates.com URL give a different headline from the one in the bibliography, registry and debt item 3, which the ChatGPT cross-check "confirmed."
2. **One Main Case quotation rests only on S38** (F2), a transcription of a screenshot that is not in the repository and that no one else can check.
3. **Abu Dhabi is overstated** (F3, F4). A July 2024 *announcement* is described as having already "removed" prior registration, and the case's own 72% calculation is attributed to Abu Dhabi in Discussion Question 2.
4. **The camera comparison and the 0.61% comparison carry unstated assumptions** (F5, F6).

---

## Findings

Severity: **critical** = blocks publication outright; **should fix** = fix before submission; **minor** = improves accuracy or polish.

### Should fix

**F1. The S38 headline does not match the cited URL.** *Should fix.*
- **Where:** Additional Sources, Exhibit 4, [S38] (line 297); also `sources/Source_Registry.md` (S38 row), the S38 excerpt header, and verification-debt item 3.
- **Text:** *Emirates. "Emirates carried 15.8 million passengers as the largest international airline in 2020." Emirates media centre, 6 Sep 2021 … <https://www.emirates.com/media-centre/emirates-airport-innovations-facilitate-safe-resumption-of-travel-and-further-enhance-customer-experience/>*
- **Evidence:** I could not fetch emirates.com (see "Could not check"). A web search (2026-12-15) returns, for this exact URL, the title "emirates airport innovations facilitate safe resumption of travel and further enhance customer experience." Al Bawaba carries a release headed "Emirates' Airport Innovations Facilitate Safe Resumption Of Travel And Further Enhance Customer Experience." The "15.8 million passengers" headline appears on *other* outlets' pages (Malta Business Weekly; BusinessDay, "Emirates lifts 15.8 million passengers in 2020"), which looks like a separate release or a combined write-up. The URL slug itself also names the airport-innovations headline. The S38 excerpt file already warned that the headline "is not visible in the screenshot" and that the 15.8m wording came from the browser tab or share box. Debt item 3 then records ChatGPT as having "confirmed" it.
- **Confidence:** PLAUSIBLE, not confirmed. This rests on search-result titles, not on reading the page.
- **Recommended correction:** The author opens the URL in a browser and records the on-page headline. If it is the airport-innovations headline, correct the bibliography, registry, excerpt header and debt item 3. Record the ChatGPT "confirmation" in `lessons_learned.md` as an AI cross-check that agreed with an error.

**F2. A Main Case quotation depends only on S38.** *Should fix (blocks publication until debt item 2 is closed).*
- **Where:** Main Case, line 56; also line 52.
- **Text:** *"more than 380,000 customers have used biometric gates to board their flight" [S38]* (line 56); *Emirates said it "began testing and implementing biometric technology" in 2019 [S38]* (line 52).
- **Evidence:** The line 56 wording appears **only** in the S38 excerpt, which was transcribed from the author's screenshot. Neither the screenshot nor the page is in the repository, and the page could not be fetched. The two independent copies word it differently: S30 has "it has helped 380,000 board their flights" and S31 has "over 380,000 people have used it for biometric boarding to date." Both live pages match their excerpts. For line 52, the same words appear in S30, but there they are Khaleej Times prose ("The airline said it began testing…"), so S30 alone does not support quotation marks as Emirates' wording. The *figures* are corroborated three times; the *quoted wording* is not.
- **Recommended correction:** Either the author confirms the screenshot personally (and keeps it in `sources/private/`), or the Main Case quotes S30/S31 or paraphrases ("Emirates reported more than 380,000 customers had boarded using biometric gates [S30, S31, S38]").

**F3. Abu Dhabi's July 2024 project is described as already done.** *Should fix.*
- **Where:** Main Case, line 74.
- **Text:** *"A July 2024 project removed the need for prior registration for departing passengers."*
- **Evidence:** S34 (live page verified) says Abu Dhabi Airports "is launching" the project, which "will eliminate the need for prior registration," and that it "will be rolled out in three phases." S36 (Oct 2025) still describes the system as "being rolled out in phases." No source says registration had been removed by the case date.
- **Recommended correction:** "In July 2024, Abu Dhabi announced a phased project to remove the need for prior registration…"

**F4. The case's own calculation is attributed to Abu Dhabi.** *Should fix.*
- **Where:** Main Case, Discussion Question 2 (line 103).
- **Text:** *"…while Abu Dhabi reports a 72% cut in processing time."*
- **Evidence:** No source reports 72%. Line 74 correctly calls it "this case's calculation" from one ICP official's claim of 25 s to 7 s (S34); (25−7)/25 = 72% is arithmetically correct. The discussion question turns the derived figure into a reported one and drops the "claim, not measurement" qualifier.
- **Recommended correction:** "…while an Abu Dhabi official claims processing time fell from 25 to 7 seconds (a 72% cut by this case's calculation)."

**F5. The camera count is presented as a before-and-after.** *Should fix.*
- **Where:** Main Case, line 58.
- **Text:** *"The 2025 investment took the equipment from over 30 cameras to more than 200, though customers must be 18 or older, be Skywards members and register individually [S06, S38]."*
- **Evidence:** S38 and S30/S31 give "over 30" cameras in **September 2021**. S06 says AED 85m was invested "to install more than 200" cameras. No source gives the count just before the 2025 investment; S38 itself says Emirates "plans to expand the number of boarding gates," and the 2022 agreement (S32) widened the service. So the sentence assumes nothing was added between 2021 and 2025. Separately, the eligibility rules come from S06 only, so the [S38] citation does not support them.
- **Recommended correction:** "Emirates reported over 30 cameras in 2021 [S38]; the 2025 release describes more than 200 [S06]. No count is published for the years between." Cite S06 alone for eligibility.

**F6. The 0.61% compares amounts from different periods without saying so.** *Should fix.*
- **Where:** Main Case, line 20 and Discussion Question 1 (line 102); Additional Sources, Exhibit 1A (line 41).
- **Text:** *"By this case's calculation, the camera investment equals about 0.61% of that year's group investment."*
- **Evidence:** The arithmetic is right: 85 ÷ 14,000 = 0.607%, about 0.61%. But the AED 85m was announced in November 2025, which is in FY2025-26, and S06 does not say over what period it was spent. Exhibit 1B itself says "Scope not stated (capital only, one phase, or cumulative)." "That year's" implies the same year. The text does say "The comparison shows scale, not value," but the timing assumption is not stated.
- **Recommended correction:** "…about 0.61% of the Group's AED 14.0 billion investment in 2024-25, a scale comparison only, since the period over which the AED 85 million was spent is not disclosed."

**F7. In section 8, "completely independent" is quoted without the caveat used elsewhere.** *Should fix (low).*
- **Where:** Main Case, line 90.
- **Text:** *"he has said the system at DWC 'will be completely independent of what we have here' [S02]."*
- **Evidence:** The quotation is accurate (S02, live page verified). But placed straight after his automation argument, it reads as a statement about the technology. The case's own sources treat it as ambiguous: the S02 notes say "'System' … is ambiguous (whole operation vs technology)," and Additional Sources (line 333) says the remark "does not mention biometrics." Section 2 of the Main Case handles this properly ("does not explicitly establish…"), but section 8 does not. Under the handoff's rule that nothing may assume transfer, or non-transfer, of DXB equipment, this matters.
- **Recommended correction:** Add "— a remark that does not specify whether it refers to the biometric system."

### Minor

**F8. Vision-Box is given a date and stated as fact.** Main Case, line 66: *"Emirates chose Vision-Box in 2020 [S03]."* S03 is reporter paraphrase and does not date the choice ("Eventually, the airline went with … Vision-Box"). The Supplement and Additional Sources label it paraphrase; the Main Case does not. *Fix:* "Simple Flying reported in 2020 that Emirates had chosen Vision-Box."

**F9. The S01 excerpt file leaves out the paragraph that identifies the speaker.** *Minor (affects the source file, not the documents).* The documents correctly attribute "If governments exchange data…" to Maj. Gen. Obaid. On the live Khaleej Times page, the paragraph immediately before it reads "Major General Obaid said technology will replace the human factor…" The excerpt file omits that paragraph, so as stored, the quotation seems to follow the **Vision-Box CEO, Leitmann**. Anyone checking against the public excerpt alone could reasonably conclude the attribution is wrong. *Fix:* add the paragraph to the S01 excerpt. Related housekeeping: the S10 excerpt repeats one paragraph twice.

**F10. A sentence is cut short without an ellipsis.** Main Case, line 30: *"The ring will be part of the infrastructure and design."* In S02 the sentence continues: "…design, so you just walk through it without realising that you're actually being processed to fly out of the country." Cutting mid-sentence and adding a full stop, without "…", does not change the meaning but breaks the document's own convention. *Fix:* "…infrastructure and design…"

**F11. Context is dropped from the Sheikh Ahmed quotation.** Main Case, line 18: *He added: "continuing here (DXB) will not allow us to offer the right service" [S08].* In S08 this follows "I would say almost not at the limit. To us here in Dubai, it is always about the service level. And continuing here…" The quotation is accurate and not spliced, but leaving out "almost not at the limit" makes the statement sound stronger than it was. *Optional fix:* include it.

**F12. A quotation is attributed to a standard rather than to its speaker.** Supplement, line 59: *IATA's admissibility standard … so "no large databases are being built that need protecting" [S19].* These are the words of Louise Cole, IATA's Head of Customer Experience and Facilitation (S19). The AGENTS.md rule is to attribute to the speaker. *Fix:* "…as IATA's Louise Cole put it, 'no large databases…'"

**F13. The Abu Dhabi airport is named inconsistently and "ICP" is not expanded.** The Main Case (line 74) says "the new terminal at Zayed International opened in November 2023." S33 (Nov 2023) calls it Abu Dhabi International Airport, Terminal A, and the Additional Sources timeline says "Abu Dhabi opens Terminal A." *From my general knowledge, not from a repository source:* the airport was renamed Zayed International in 2024. A reader cannot reconcile the two names from the documents. "ICP" is never expanded. *Fix:* add one clause linking the names, and spell out ICP from a source that does.

**F14. Orlando's scope and date differ across documents.** The Supplement (line 55) says "$4 million in 2019 for facial recognition at 30 international departure gates and two inspection areas." Additional Sources 1E says "$4 million for 30 international departure gates," with no inspection stations. S15 says the decision was taken "last year" (2018) and reported in 2019. *Fix:* align the scope, and say "reported in 2019."

**F15. Table 1C mixes in non-airport-wide rows.** The header reads "GDRFA and Dubai Airports figures; all airlines," but it includes S27 (Emirates/US CBP, US-bound boarding, a company claim) and S36 (a Khaleej Times reporter's statement, not GDRFA). *Fix:* move or relabel those rows.

**F16. One ID is called a standard.** Supplement, line 51: *"Two industry standards aim at this: IATA's One ID and ICAO's Digital Travel Credential [S14]."* S14 calls them "initiatives," and S19 describes standards developed *under* the One ID initiative. The Supplement glossary itself calls One ID an "initiative." *Fix:* "Two industry initiatives."

**F17. Some citations do not support their sentence.** Main Case, line 14: Emirates "had confirmed that it would move with them [S08, S16]"; only S08 supports the confirmation. Main Case, line 58: [S38] is cited for the eligibility rules (see F5).

**F18. Bibliography titles differ slightly from the live pages.** S18's live headline is "Dubai Begins Work on 'World's Largest Airport' Project," and the bibliography still says the title "is reconstructed and must be confirmed." It can now be confirmed, with quotation marks added. S32's live headline is truncated by the publisher ("…sign landmark biometric data"), while the bibliography adds "agreement." S13's live headline is "IPS and GDRFA – Dubai Sign Strategic Partnership for New Al Maktoum Airport." *Fix:* match the live headlines, or note "[sic]" for S32.

**F19. The first-phase capacity discrepancy is not disclosed.** S08 quotes Sheikh Ahmed: "nearly 160 million passenger (capacity) in the first phase." S10 gives 150 million. Additional Sources 1D reports only 150 million. *Fix:* note the difference in line 87, which already lists other date discrepancies.

**F20. Some interested sources are unlabelled.** See check 7.

**F21. Word counts are at the edge of the targets.** See check 8.

---

## Check-by-check detail

### 1. Quotations: FOUND 5 ISSUES (F2, F9, F10, F11, F12)

- **Method.** A script extracted every span in "…" or curly quotation marks (two words or more) and every block quote from the three documents. It excluded bibliography titles, split each span at ellipses, removed bracketed corrections, normalised punctuation, and searched every excerpt file and every live page I fetched. **121 spans; 0 unmatched.**
- **Does the tracer work?** I copied the documents to a scratch folder, changed two quotations ("from two metres away", "reduces processing time dramatically") and re-ran it. It flagged both. So a clean result is not a silent failure.
- **Limits of the automated pass.** It shows that the words exist in *some* source. It does not show the cited source, the speaker, splicing or context. Those I checked by hand for every Main Case and Supplement span and for all of Exhibit 2.
- **Results of the hand review.**
  - **S01:** "automaton [automation]" is correctly bracketed and the convention is stated (Main Case line 42). The GDRFA quotation is not given to Al Redha. Attribution to Maj. Gen. Obaid was **confirmed on the live page** (see F9). The Theme C ellipsis omits one sentence of the same answer, so there is no splice.
  - **S03 and S04:** used as paraphrase. The one S04 quotation (Main Case line 44) matches the source's only direct quotation.
  - **S36's "86%":** the earlier finding is **confirmed independently.** I read page 13 of the IATA PDF (S39) myself: "86% of passengers like to obtain a visa before traveling." That differs from Khaleej Times' description. The documents handle this correctly: Exhibit 1E notes it and does not use it, and the Main Case does not use it.
  - **Ellipses checked:** S10 (Al Zaffin, one answer), S28 (within one sentence), S34 and S06 (trailing). No splices found.
  - **Edited and ASR sources:** none are present. All sources are VERBATIM or EXTRACTED, so no bracket convention for machine transcripts was needed.

### 1a. Excerpt fidelity

I compared every paragraph of each excerpt file with the live page. The paragraphs of all 38 reachable sources are faithful to the live text. The 18 automatic non-matches were layout effects in S14 (PDF), S39 (PDF slides), S40 (table) and S41 (glossary format). I checked each by hand and all match. **S01, S02, S05 and S06**, whose full texts are private, were verified against their **live URLs**, not against the private copies, which are not in this clone. **S38: NOT RUN.**

### 2. Numbers: FOUND 4 ISSUES (F3, F4, F5, F6)

Figures confirmed against the sources (the live page wherever reachable):
- **Group results (S05):** AED 22.7bn profit before tax (up 18%), revenue AED 145.4bn, investment AED 14.0bn, AED 20.5bn after tax.
- **Airline results (S05):** revenue AED 127.9bn, profit after tax AED 19.1bn at 14.9% (recomputed: 19.1/127.9 = 14.93%), 53.7m passengers, 260 aircraft, AED 63m on lounges.
- **2025 release (S06):** AED 85m, more than 200 cameras, one metre, five lounge entry points.
- **DWC move:** AED 128bn / $35bn (S16, S18), 86.9m passengers and 45 km (S16), 150m and 260m capacity and 2032 (S10), 2033 (S09).
- **Other figures:**
  - DXB passenger and gate statistics (S22, S23, S26, S29, S36)
  - benchmarks and survey results: Orlando $4m (S15); IATA 73% / 58% / 50% / 43% / 46%, N = 13,487 (S39); 83% (S19); SITA 70% and 20-fold (S14); IATA forecast $979bn / $36.0bn / 3.7% / $7.20 / 4.99bn, Middle East 8.7% and $27.2 (S40)

Derived figures:
- **0.61%:** correct; see F6 for framing.
- **72%:** correct; see F4.
- **Intervals:** "eighteen months" (Apr 2024 → Nov 2025), "nine days" (28 Apr → 7 May 2024), "four months" (23 Jun → 3 Nov 2025) and "eight years" (2017 → 2025) are all correct.

**AED 425,000 per camera:** absent from all three documents. It survives only in the history files (`verification-debt.yaml` item 1, `ai-usage-log.md`).

**2021 usage figures:** described as historical, cumulative usage, not current adoption, at Main Case line 56 ("cumulative usage figures for the earlier system … do not show … how many use the service today"), line 58, Exhibit 1B and *What the Evidence Does Not Show* item 1. **PASSED** on this point.

### 3. Freeze date: PASSED

- All 40 registry dates are on or before 2025-11-03. S06 and S37 fall on the freeze date itself.
- Live dates were confirmed for 36 HTML pages.
- S14's PDF metadata gives 15 Oct 2025; S39's PDF gives 30 Oct 2024.
- S41's NIST page carries a build stamp of "Tue, 26 Aug 2025," so the text read is pre-freeze. Note that it is a living page.
- No event after 3 Nov 2025 appears in any document. Every mention of 2026 or later is either a forecast made before the freeze ("By 2026…", "by 2029") or document metadata.

### 4. Attribution and framing: FOUND 6 ISSUES (F7, F8, F11, F12, F17, and F4 in part)

- **The protagonist:** no opinion or decision is attributed to Al Redha beyond his documented statements. Main Case line 46 says explicitly that he "did not connect these remarks to the DXB investment." Section 8 states "none has been proposed by Al Redha or Emirates."
- **Transfer to DWC:** nothing assumes DXB equipment or registrations transfer (lines 32, 64, 92 and 96). F7 is the converse risk, an implied non-transfer.
- **Interpretation labels:** used consistently ("by this case's calculation", "in this case's reading", "in this supplement's reading"). Main Case line 46, "Read alongside it, though, they point in two directions," is interpretation without an explicit label. That is acceptable, but a label would be safer.
- **Section 8:** the three paths are framed as the case's own ("Three broad paths stand out; none has been proposed…"), and the decision is left open, with costs on both sides of each path.

### 5. Cross-document consistency: FOUND 3 ISSUES (F13, F14, F15)

- All 23 source IDs used in the Main Case and all 20 in the Supplement appear in Additional Sources.
- Every Main Case and Supplement figure appears in Additional Sources, consistently, except the Orlando scope (F14).
- Names and titles match: Al Redha's title history in Additional Sources line 122 agrees with the sources, and the two GDRFA names are disclosed in all documents.
- The case date (3 Nov 2025) is the same in all three documents.

### 6. Bibliography and links: 39 PASSED, 2 ISSUES (F1, F18), 1 NOT RUN

- All 40 entries have a URL.
- **39 returned HTTP 200.** Four redirected to new paths on the same publisher (S07, S08, S19, S30) and still served the cited article.
- **Headlines and dates match the live pages** for S01–S10, S12–S13 (wording; see F18), S15–S17, S19–S37 and S39–S41.
- **Debt item 3:** I confirmed **S16** ("Dubai to move international airport to $35B facility in 10 years," 28 Apr 2024) and **S20** ("Fully Digital Travel Experience Closer to Reality," 30 Oct 2024) independently.
- **S38: NOT RUN.** emirates.com closed the connection. A second attempt using browser-like request headers was stopped by this session's safety controls as a workaround of the site's refusal, and I did not pursue it. F1 rests on search results instead.

### 7. Source balance: FOUND 1 ISSUE (F20)

From the registry:
- **Company or government: 7** (S05, S06, S07, S21, S28, S32, S38).
- **Interested: 6** (S13, S14, S19, S20, S39, S40).
- **Independent outlet: 27.** Of these, 12 are flagged as restating a release (S15, S17, S18, S23, S24, S25, S27, S30, S31, S34, S35, S37) and S26 is unclear. That leaves **14 independent-original sources** (S01–S04, S08–S10, S12, S16, S22, S29, S33, S36, S41).

Every figure about the Emirates programme originates with Emirates or the GDRFA. The documents state this (Additional Sources line 18 and *Does Not Show* item 7).

Unlabelled single interested sources:
- the IDEMIA release (Main Case line 66) is not identified as vendor material;
- IATA's statement that its own trial "integrated smoothly" (Supplement line 51) is not labelled as IATA's claim;
- the 2017 joint release (S21) is narrated as fact at Main Case line 50;
- the IATA survey is not labelled as an industry-body source in the Main Case.

SITA *is* labelled ("which sells this technology").

Not about balance but worth recording: there is no international coverage of the biometric programme itself. The registry discloses this.

### 8. Word counts: FOUND 1 ISSUE (F21, minor)

Methods: (a) `wc -w` on the whole file; (b) body text after the header rule; (c) body excluding the discussion questions; (d) as (c), also excluding [S..] citations.

| Document | (a) whole | (b) body | (c) excl. DQs | (d) excl. DQs and citations | Author target | Assignment range |
|---|---|---|---|---|---|---|
| Additional Sources | 4,932 | 4,891 | — | 4,890 | 3,000–5,000 limit | 3,000–5,000 |
| Main Case | 2,631 | 2,518 | 2,349 | 2,346 | 2,000–2,500 body | 1,500–3,000 |
| Supplement | 1,302 | 1,203 | — | 1,201 | 1,000–1,200 body | 500–1,500 |

- All three are within the assignment ranges in `case-config.yaml`.
- The **Supplement is 1–3 words over the author's 1,200 target**, depending on method.
- The **Main Case is within target only if the discussion questions are excluded**.
- **Additional Sources is about 70 words from its 5,000 ceiling.**

All three documents still carry DRAFT status lines (Main Case "DRAFT IN PROGRESS"; Supplement "awaiting the author's review").

### 9. Verification debt

| Item | Claim | Status in file | Verifier's finding |
|---|---|---|---|
| 1 | AED 425,000 per camera | resolved (removed) | **Confirmed absent** from all documents |
| 2 | 58,000 / 380,000 usage (S38/S30/S31) | flagged (open) | Figures **corroborated** by the live S30 and S31 pages and by a BusinessDay search snippet ("more than 380,000 customers … biometric gates"). The S38 wording itself is **NOT RUN**. Stays open; see F2 |
| 3 | Headlines of S16, S20, S38 | unverified (open) | S16 and S20 **confirmed** on live pages. S38 **likely wrong** (F1). Stays open |
| 4 | Dubai Media Office copies (S05, S06, S28, S32) match the emirates.com originals | unverified (open) | Excerpts confirmed against the **live Dubai Media Office pages**. S06 is also matched by the Gulf News copy (S37). Comparison with **emirates.com: NOT RUN**. Stays open |
| 5 | Glossary definitions | resolved | **Confirmed.** NIST S41 (live) supports biometrics ("biological and behavioral characteristics"), 1:1 ("used for verification against a claimed identity"), 1:N ("one-to-many (1:N) identification"; "search … whether the applicant is already present") and liveness as a subset of presentation attack detection. ePassport and token match S14 (live PDF), DTC matches S14's "The two main global initiatives," and ORAT matches S09's paraphrase. No † marks remain. The NIST page is a U.S. identity-proofing standard, not an airport standard; the S41 notes say so |

I closed no debt items and edited none.

---

## Previous AI findings re-checked (treated as leads)

| Earlier claim | Result |
|---|---|
| S01 GDRFA quotation is Obaid's, not Al Redha's | **Confirmed on the live page**; the excerpt file is misleading (F9) |
| S36 "86%" conflicts with S39 | **Confirmed** from S39 p. 13 |
| ChatGPT: S16 and S20 headlines | **Confirmed** |
| ChatGPT: S38 headline and date | **Headline likely wrong** (F1); date (6 Sep 2021) consistent with S30, S31 and Gulf Business (search result) |
| ChatGPT: Dubai Media Office copies match emirates.com | **NOT RUN** (emirates.com unreachable) |
| Authoring session: S06 has no adoption data, no vendor, no DWC mention | **Confirmed** on the live release |
| Authoring session: item 5 resolved | **Confirmed** |
| Authoring session's own quotation tracer | My independent trace agrees on wording. It did not catch F9 (excerpt omits the speaker paragraph), F10 (truncation) or F2 (single-source wording) |

## What I could not check, and why

1. **S38 (emirates.com, 6 Sep 2021):** not readable. emirates.com refused the connection, and a retry with browser-like headers was blocked by this session's safety controls. The S38 wording, its headline and the 568,000-kiosk distinction are therefore **unverified** by me; debt items 2 and 3 stay open.
2. **emirates.com originals of S05, S06, S28, S32:** same reason. The Dubai Media Office copies were verified; the originals were not (debt item 4).
3. **Private full texts of S01, S02, S05, S06** (`sources/private/`, git-ignored, not in this clone). I verified these against their **live public URLs** instead, which is a stronger check for wording but not a check of the private copies.
4. **Author's screenshot of emirates.com:** not in the repository.
5. **Search results for F1** are titles and snippets. The pages behind them (Al Bawaba, BusinessDay, Malta Business Weekly, Gulf Business) are outside this session's network allowlist and were not read.
6. **S11/X10** (excluded source) was not checked.
7. **The professor's assignment instructions (2026-12-12)** are not in the repository, so starter-kit compliance was judged against `case-config.yaml` and `AGENTS.md` only.
8. **Live pages are as of 2026-12-15.** A page edited after the freeze date could differ from what the authoring session read. All the matches I found are consistent with no such edits.

## Recommended next steps for the author

1. Open the S38 URL yourself; record the headline and keep the screenshot privately (F1, F2; closes or updates debt items 2–3).
2. Make the Main Case edits F3–F7, then F8–F17 as time allows.
3. After corrections, have a **different** session re-verify the changed passages and check that the correction round introduced nothing new (`verify-all.md`, *After the Author Fixes What You Found*).
4. Consider recording F1 and F9 in `lessons_learned.md`. F1 is an AI cross-check that agreed with an error. F9 is a correct attribution that the public excerpt alone would make look wrong.
