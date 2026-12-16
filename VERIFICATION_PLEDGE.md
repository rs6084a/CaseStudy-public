# Verification Pledge

*Attach this signed checklist when sharing a case study built with this kit. It tells a colleague, department chair, or editor what checking was actually done and who is accountable for it — so they can weigh it themselves rather than take a tool's word for it.*

**Case**: Emirates at Dubai International: Investing in Biometrics Ahead of the Move to Al Maktoum (Main Case, Technical Supplement, Additional Sources)
**Author(s)**: Rafah Shlla (ITEC-617, Kogod School of Business, American University, Fall 2026)
**Date of last clean `/verify-all` run**: None. The latest formal `/verify-all` (independent session, 2026-12-15/16, commit aa089a0; `verify-all-2026-12-15.log` on branch `verify/verify-all-2026-12-15`) returned **Needs Review**: no critical defects, but three checks NOT RUN (emirates.com unreachable), which block a clean result.
**That run was against a frozen package** (no edits during the check): ☐ yes  
*Factual record for the author: the log records identical word counts and hashes at start and end. Tick only if you accept that record.*
**Corrections since that run were re-verified by someone who did not make them**: ☐ yes ☐ none made  
*Factual record for the author: corrections have been made since aa089a0 in two rounds, each checked by a separate session that did not make them: round 5 (warnings W1–W8; `verify/w-check-2026-12-16`) and round 6 (S16/S18 citations; `verify/citation-check-2026-12-16`). Some later edits were not independently checked: the five follow-up points after the round-5 check, removal of the DRAFT labels, the methodology note's updates, and the shortening of the S07 source file to excerpts (no case text changed). Tick the box that is true when you sign.*
**Template version**: 4.5.0

## The pledge

*This is a statement about **work I did and judgments I made** — not a certificate that
the package is error-free. Automated checks assist that work; they do not replace it,
and they miss things. What follows is what I personally stand behind.*

**0. I am responsible for this package.** I directed the AI tools that helped produce
it, I reviewed their output, and I decided what ships. Where something is wrong, that is
mine — "the AI generated it" is not an explanation I would offer and not one I would
accept.

1. **I checked the quotations against their sources.** Each quoted passage was traced to
a dated source in the Source Registry and attributed to the speaker I believe said it. I
did not rely on AI recall or on secondary aggregation. Where a source is an edited or
machine-generated transcript, the package says so and uses the appropriate convention.

2. **I checked the numbers.** Financial figures, dates, and metrics cite the document
they came from, and I reviewed the cross-document consistency results rather than only
noting that the check ran.

3. **Verification debt is zero or disclosed below.** Claims the AI produced from general
knowledge were logged, then verified, corrected, or removed. Anything still open is
listed, with why.

4. **The source base met the minimum gate, and I formed my own view of it.** At least one
primary source in the protagonist's voice, at least one primary financial source, and
independent coverage from more than one publication. I also judged whether that floor is
*adequate for this particular case*, which is a separate question the gate does not
answer.

5. **I assessed bias and named what is missing.** The source mix was analyzed for
perspective balance, and known gaps — missing employee, customer, regulator, or critic
voices — are acknowledged in the teaching materials rather than left for a reader to
discover.

6. **AI involvement is disclosed.** The package carries the methodology note describing
which tools were used and how their output was checked.

7. **A human made every judgment call.** AI drafted and cross-checked. I decided what
matters, what is true, what is fair, and what ships. Where my experience disagreed with
the tool, I followed my experience.

8. **Corrections were re-checked, not assumed.** Where verification findings were fixed,
the fixes were confirmed against the sources rather than taken on the word of whoever
made them, and the package was re-read afterwards for problems the corrections themselves
introduced. I know that "all fixed" is a claim and not a result.

**What this pledge does not claim:** that every sentence has been independently
confirmed, that the automated checks caught everything they could have, or that no error
remains. It claims that a named person did the work of looking, and is accountable for
the result.

## Open items disclosed (if any)

*Prepared by Claude Code from the records, for the author to review, edit and confirm. Remove any row you close before signing.*

| Item | Status | Reason it remains open |
|------|--------|------------------------|
| Debt item 2: S38 (Emirates release, 6 Sep 2021): date, the 2019 testing wording, "over 30" cameras, 58,000 / 380,000 figures, 568,000 = kiosks | Resolved 2026-12-16 by the author's personal check | The author opened the original emirates.com page and confirmed the date and all five passages; recorded in `verification-debt.yaml`. |
| Debt item 3: headlines of S16 (AP/VOA) and S20 (IATA) | Resolved 2026-12-16 by the author's personal check | Headlines, dates and attributions confirmed (S38 headline confirmed 15 Dec). The author found that the AED 128 billion figure is in S18, not S16; the Main Case citation for that sentence does not separate the two (citations split in round 6 on 16 Dec at the author's instruction; confirmed by a separate check, `verify/citation-check-2026-12-16`). |
| Debt item 4: Dubai Media Office copies of S05, S06, S28, S32 vs the emirates.com originals | Resolved 2026-12-16 by the author's personal check | The author opened all four originals and confirmed all ten checklist items (dates, figures, eligibility rules, quoted passages); no discrepancies. ChatGPT had earlier reported the same (AI-assisted). |
| `/verify-all` checks NOT RUN: S38 primary comparison; emirates.com originals; S38 link | NOT RUN as automated checks; covered by the author's personal checks | emirates.com refuses automated access, so no automated check could run. The author's personal checks of debt items 2 and 4 (16 Dec) cover all three. The formal `/verify-all` result remains Needs Review; it has not been re-run. |
| `/verify-all` warning W1: "Together" in quotation marks in Additional Sources Exhibit 3 has no source text | Corrected in round 5 (16 Dec 2026) | Quotation marks removed; confirmed FIXED by a separate targeted check (`verify/w-check-2026-12-16`). The later rewording to "Joint stakeholder approach" (check point 1a) was not independently re-checked. |
| `/verify-all` warning W2 and nits W3–W8 | Corrected in round 5 (16 Dec 2026) | All confirmed FIXED by the targeted check; its one should-fix and four minor points were then corrected without a further independent check (see `verification-corrections-2026-12-15.md`). The formal `/verify-all` result itself remains Needs Review. |
| Source balance (bias MEDIUM) | Disclosed | 68% of quoted spans in the Main Case are Emirates-affiliated; no named passenger or staff voice. Disclosed in Additional Sources ("What the Evidence Does Not Show") and the AI methodology note. |
| Round 6: S16/S18 citation split (Main Case; Additional Sources Exhibit 3) | Corrected and independently checked (16 Dec 2026) | All five checks PASSED (`verify/citation-check-2026-12-16`). Two pre-existing minor wording points left unchanged by the author's instruction against further revisions: "valued at" vs S18's "expected to cost"; Exhibit 3's "approves the AED 128 billion DWC terminal" compresses S18. |
| S07 full article in git history | Open (repository-level) | The S07 source file was cut back to excerpts on 16 Dec, but earlier commits and all verification branches still hold the whole short sponsored article. The repository stays private until the author decides how to handle the history. |
| Two-page summary report | Outside this package | Prepared by the author with ChatGPT; not in this repository and not checked by Claude. |

## Attachments

- [ ] Latest `/verify-all` quality report: `verify-all-2026-12-15.log`, on branch `verify/verify-all-2026-12-15` (not merged into main)
- [ ] Source Registry (`sources/Source_Registry.md`)

*Other verification reports, all on unmerged `verify/` branches: `verification-report-2026-12-15.md` (independent verification), `reverification-report-2026-12-15.md`, `final-check-report-2026-12-15.md`, `n3-check-report-2026-12-15.md`, `s43-check-report-2026-12-15.md`, `w-check-report-2026-12-16.md`, `citation-check-report-2026-12-16.md`. Author's personal checks: `personal-verification-checklist.md` and `verification-debt.yaml`. Correction history: `verification-corrections-2026-12-15.md`. AI use: `ai-usage-log.md` and `case-study/AI_Methodology_Note.md`.*

*Status: PREPARED, NOT SIGNED. Administrative fields and the open-items table were filled in by Claude Code from the records on 2026-12-16 and updated after the author's personal checks of debt items 2–4 the same day. Statements 0–8, every checkbox and the signature are the author's alone.*

**Signature**: ______________________________________
