# Targeted check: analyst source S43 (2026-12-15)

**Checker: independent session; did not author the documents or the addition.**

| | |
|---|---|
| Commit checked | `2262bef30b3a4226ebeae22fc9ff3ebddf57d1b6` — "Add analyst source S43 (Frost & Sullivan, 2023) to the case" |
| Scope | `git diff c720f31 2262bef -- case-study/ sources/`, plus "Addition (2026-12-15): analyst source S43" in `verification-corrections-2026-12-15.md` |
| Mode | Read only. No document, source, record, `verification-debt.yaml` or `VERIFICATION_PLEDGE.md` was edited; no verification item was closed. This report is the only file committed. |
| Frozen tree | `git log -1` and `wc -w case-study/*.md` were recorded at the start and again at the end. Both were identical, so the report stands (it is not void). |

## Frozen word counts (start = end)

| Document | `wc -w` C locale | `wc -w` C.UTF-8 | Limit | Within limit? |
|---|---|---|---|---|
| Emirates_Additional_Sources.md | 4,952 | 4,981 | 3,000–5,000 | Yes (19 under 5,000 by the UTF-8 count) |
| Emirates_Case.md | 2,895 | 2,898 | 1,500–3,000 | Yes |
| Emirates_Supplement.md | 1,352 | 1,356 | 500–1,500 | Yes |
| AI_Methodology_Note.md | 723 | 728 | no limit given | — |

## Summary

| # | Item | Result |
|---|---|---|
| 1 | Source is real and correctly described | **FOUND 1 ISSUE** (minor) |
| 2 | Classification and commercial context | **FOUND 2 ISSUES** (minor) |
| 3 | Main Case passage | **PASSED** |
| 4 | Additional Sources bibliography entry | **PASSED** |
| 5 | Nothing else changed; registry totals | **PASSED** |
| 6 | Word counts | **PASSED** |

No critical issue and nothing that needs fixing before the S43 text can stand. The three minor issues are all in `sources/` (the excerpt file and the registry row), not in the case documents. Whether to act on them is the author's call.

---

## 1. Source is real and correctly described — FOUND 1 ISSUE (minor)

**What was done.** Fetched the PDF live from the given URL with curl (HTTP 200, `application/pdf`, 3,090,100 bytes). Read the metadata with `pdfinfo` (both the Info dictionary and the XMP stream). Extracted the text with `pdftotext` in raw and `-layout` modes, and word positions with `-bbox` for the cover.

- **Same file.** SHA-256 `925b0fe6dd3456c19ba7b066168eb7d4bfe53c9085187120da405ad90e3d341b`, identical to the hash recorded in the excerpt file. 18 pages, A4, as stated.
- **Title.** The cover reads "Future of Airports and / Growth Opportunities - / Sustainability & Digitization". The hyphen is a separate glyph on the cover (it shows in `-bbox` and `-layout` output; raw-mode extraction drops it). The recorded title "Future of Airports and Growth Opportunities - Sustainability & Digitization" is correct.
- **Author.** "Authored by: / Shantanu Gangakhedkar / Frost & Sullivan". Confirmed.
- **Pre-freeze (3 Nov 2025).** Confirmed on all three points:
  - Cover: "Exclusively produced for Airport Show 2023".
  - Text (p. 2): "As of Q1 2023, recovery is in full swing…", with recovery expected "by Q4 2023 to Q2 2024".
  - Metadata: CreationDate 2 May 2023 09:16:24 UTC and ModDate 09:17:07 UTC; XMP CreateDate `2023-05-02T17:16:24+08:00`. Created in InDesign 18.2. Nothing in the metadata postdates May 2023.
- **Excerpt is verbatim.** The excerpt file has seven block-quoted paragraphs. After normalising whitespace, each was searched for as an exact substring of the full extracted text.
  - Five match exactly: the "Exclusively produced" line, the p. 2 sentence, the p. 5 paragraph, the p. 5 "Contactless Recognition" box, and the p. 13 paragraph. The p. 13 paragraph keeps the PDF's curly apostrophe in "airports’".
  - The other two are cover lines. The title matches the `-layout` text once its three cover lines are joined.

**Issue 1.1 (minor).** The author line in the excerpt reads "Authored by: Shantanu Gangakhedkar**,** Frost & Sullivan". The cover has no comma: name and firm are on separate lines. The excerpt file says the cover lines "are joined here with wording unchanged". The wording is unchanged, but a punctuation mark has been added inside a block quote without saying so. It does not affect meaning, and the case documents do not quote this line.

**Method test.** The same substring matcher was run on two deliberately false quotations before its positive results were relied on. One changed a single word ("Cost remains the **main** concern…"); the other was invented ("Biometrics remains the major concern for Emirates"). Both returned no match in the PDF, the excerpt and the Main Case. The matcher therefore does report mismatches; it is not a check that always says yes.

## 2. Classification and commercial context — FOUND 2 ISSUES (minor)

**INTERESTED is a fair classification.** The PDF supports it on its own terms:

- p. 2 frames the airport transformation as "a strong growth opportunity across the airport ecosystem for suppliers of airport technologies".
- p. 13 says it is "crucial for technology providers to offer solutions…".
- p. 17 ("About Frost & Sullivan") and p. 18 ("Growth Pipeline Engine™ supports clients…", "To Speak to our Growth Expert") advertise the firm's services.
- p. 17 also reserves reproduction rights, which supports the decision to hold an excerpt only.

**Patronage statement checked live.** Fetched `https://www.theairportshow.com/en-gb.html` on 2026-12-15. It advertises the 11–13 May 2027 show and says "Held under the patronage of H.H. Sheikh Ahmed bin Saeed Al Maktoum, President of the Dubai Civil Aviation Authority, Chairman of Dubai Airports, Chairman and Chief Executive [of Emirates…]". Its structured data names the organiser as "RX Global", and the footer reads "© 2026 Reed Exhibitions Limited ("RX")". So the statement in the excerpt file is accurate, and it correctly says that a post-freeze page does not establish the 2023 arrangement. This check did not establish the 2023 arrangement either.

**Issue 2.1 (minor). The Independence field ends with a conclusion stronger than the sentence before it.** The field says this research "did not establish the 2023 arrangement". It then ends: "Not independent of Emirates' or Dubai's interests in that sense." That final sentence reads as a finding, but the evidence behind it is a 2027 web page. A reader could take it as established that the 2023 paper was produced under Emirates-linked patronage. Hedging it, for example to "may not be", would match the evidence.

The page also gives the patron's other roles: President of the Dubai Civil Aviation Authority and Chairman of Dubai Airports. The paper names "Dubai Airport", so these roles are arguably as relevant as the Emirates title. The field mentions only the Emirates title. This is an omission, not an overstatement, and is included here only for completeness.

**Issue 2.2 (minor). "Commissioned" (registry row and excerpt file) is not supported by the PDF.** The cover says "Exclusively produced for Airport Show 2023". It does not say the paper was commissioned or paid for, or by whom. "Supplier trade show" is also a characterisation: the PDF addresses suppliers, but it does not describe the show. "Paid growth-consulting services" is a fair reading of pp. 17–18, but the word "paid" does not appear there. None of this changes the INTERESTED classification, which the paper's own wording supports. "Produced for" would describe the relationship exactly.

## 3. Main Case passage — PASSED

**What was done.** Each claim in the S43 sentences (Main Case, "Competitors and Industry Signals") was checked against the full PDF text, not only against the excerpt.

| Claim in the case | Source | Verdict |
|---|---|---|
| "A 2023 Frost & Sullivan white paper" | Cover; metadata May 2023; the hosting file is named "Whitepaper of Frost and Sullivan.pdf" | Supported |
| "produced for Airport Show 2023" | Cover: "Exclusively produced for Airport Show 2023" | Supported |
| "described airport technology as a growth opportunity for suppliers" | p. 2: airports rethinking their strategies, "providing a strong growth opportunity across the airport ecosystem for suppliers of airport technologies" | Supported. A fair compression: in the source, the airports' transformation creates the opportunity. |
| "named Dubai and Abu Dhabi among airports that had begun deploying iris and facial recognition" | p. 5 box: "Abu Dhabi Airport, Singapore Changi Airport, and Dubai Airport amongst others have begun deploying iris and facial recognition for immigration and border control and other passenger processes." | Supported. "Among" correctly reflects "amongst others". The case does not equate "Dubai Airport" with DXB. |
| Quotation "Cost remains the major concern followed by the life span of the technologies deployed" | p. 13, second paragraph | **Exact match**, word for word, including the capital C. It is a complete sentence in the source, so nothing is spliced or truncated. Not the method-test strings above. |
| Scope "for airport digitization" | The sentence sits in a paragraph about challenges "that may deter the deployment and adoption of digitization", under the heading "Future of Digitization at Airports" | Correctly scoped. The source does not tie it to biometrics, and the case does not either, even though it follows the biometrics sentence. |

The source is VERBATIM published text, so direct quotation is permitted under *Quoting Rules*. The quotation is attributed to the publication, not to an interviewee, and no interviewer issue arises. The bracketed citation [S43] is present.

## 4. Additional Sources bibliography entry — PASSED

The entry was checked against the PDF and against the registry row.

- **Author and title.** "Gangakhedkar, Shantanu. 'Future of Airports and Growth Opportunities - Sustainability & Digitization.'" Matches the cover.
- **Publisher and date.** "Frost & Sullivan, for Airport Show 2023; PDF dated May 2023". Matches the cover and the metadata, and agrees with the registry ("2023 (PDF created 2023-05-02)").
- **Classification and coverage.** "(INTERESTED); no Emirates or adoption data". Agrees with the registry. A search of the full text found no occurrence of "Emirates", "DXB", "patron", "sponsor" or "commission". The only biometric adoption statement is the qualitative p. 5 box.
- **URL.** Identical to the URL fetched in item 1.

The entry sits among the industry sources, after S41. That list is not in numeric order elsewhere, so the position is not an inconsistency.

## 5. Nothing else changed; registry totals — PASSED

- **Case documents.** `git diff --stat c720f31 2262bef -- case-study/` shows two files: Main Case (1 insertion, 1 deletion) and Additional Sources (1 insertion). A word-level diff of the Main Case line shows that the only words added are the two S43 sentences, appended after the unchanged SITA sentence. No other sentence in any case document changed. The Supplement and the AI Methodology Note are untouched.
- **`sources/`.** The only changes are the new excerpt file and three changes to the registry: the S43 row and the two totals cells.
- **Registry totals.** Counted the `| Sn |` rows: 42 distinct IDs, no duplicates, 4 at T1 and 38 at T2. There are 14 `| Xn |` exclusion rows. "42 eligible; T2 = 38" (and T1 = 4, excluded = 14) is correct.
- **Outside scope.** The commit also changed `PROJECT_CONTEXT.md`, `ai-usage-log.md` and `verification-corrections-2026-12-15.md`. Only the S43 section of the last was in scope. The other two were not reviewed.

## 6. Word counts — PASSED

See the frozen table above. All three documents are within their limits in both locales.

Additional Sources has the least margin: 4,981 words by the UTF-8 count, 19 under the 5,000 ceiling. The corrections log reports the same figures, and this check reproduced them.

## What this check did not cover

- **Pages not in scope.** Pages 3–4, 6–12 and 14–16 were extracted with the rest of the file and searched for the terms listed in item 4, but they were not read for accuracy, because nothing in the case cites them.
- **The 2023 patronage arrangement** was not established; see item 2.
- **No other case content.** Text outside the S43 addition, and the other sources, were not checked.
- **One file version.** The live PDF fetched today is byte-identical to the one the author session recorded (same SHA-256). It is still a single copy from a single host.
