# Verification Pledge

*Attach this signed checklist when sharing a case study built with this kit. It tells a colleague, department chair, or editor what checking was actually done and who is accountable for it — so they can weigh it themselves rather than take a tool's word for it.*

**Case**: Emirates at Dubai International: Investing in Biometrics Ahead of the Move to Al Maktoum (Main Case, Technical Supplement, Additional Sources)
**Author(s)**: Rafah Shlla (ITEC-617, Kogod School of Business, American University, Fall 2026)
**Date of last clean `/verify-all` run**: None. The latest formal `/verify-all` (independent session, 2026-12-15/16, commit aa089a0; `verify-all-2026-12-15.log` on branch `verify/verify-all-2026-12-15`) returned **Needs Review**: no critical defects, but three checks NOT RUN (emirates.com unreachable), which block a clean result.
**That run was against a frozen package** (no edits during the check): ☐ yes  
*Factual record for the author: the log records identical word counts and hashes at start and end. Tick only if you accept that record.*
**Corrections since that run were re-verified by someone who did not make them**: ☐ yes ☐ none made  
*Factual record for the author: corrections have been made since aa089a0 in two rounds, each checked by a separate session that did not make them: round 5 (warnings W1–W8; `verify/w-check-2026-12-16`) and round 6 (S16/S18 citations; `verify/citation-check-2026-12-16`). The edits made after those checks (the round-5 follow-ups, removal of the DRAFT labels, the methodology note, the AI-use paragraph in all three documents, the shortened S07 source file and record updates) were then checked by a further separate session (`verify/final-unchecked-2026-12-16`): no critical issues; three should-fix points in the records and minor wording points in the methodology note, all then corrected. Those last corrections (methodology note and records only; no case text) were not independently checked. Tick the box that is true when you sign.*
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

   *Qualification (prepared for the author to confirm or edit before signing): independent Claude Code sessions, which did not write the documents, traced every quotation in the package to its registered source excerpt and, where the page could be reached, to the live page (independent verification, re-verification and the formal `/verify-all`). The author personally checked, against the original pages, the passages listed in `personal-verification-checklist.md`: the S38 release (date, wording and figures); the S16, S20 and S38 headlines, dates and attributions; and ten passages in four Emirates releases (S05, S06, S28, S32). Other quotations rest on the independent AI-assisted tracing, not on the author's own re-reading of each source. ChatGPT's reports of reading originals were recorded as AI-assisted only.*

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

   *Qualification (prepared for the author to confirm or edit before signing): every correction round that changed case text was checked by a separate session that did not make it, most recently `verify/final-unchecked-2026-12-16`. The following later edits were administrative and were not independently reviewed: the wording corrections made after that final check to the methodology note and the verification records (no case text changed); updates to this pledge's administrative fields, open-items table, attachments list and these qualifications; updates to the project records (`PROJECT_CONTEXT.md`, `ai-usage-log.md`, `verification-corrections-2026-12-15.md`); and the final synchronisation of the cleaned copy, with two wording fixes to its `HISTORY_REWRITE.md` after the re-check, which was confirmed by Claude's own scripts only.*

**What this pledge does not claim:** that every sentence has been independently
confirmed, that the automated checks caught everything they could have, or that no error
remains. It claims that a named person did the work of looking, and is accountable for
the result.

## Open items disclosed (if any)

*Prepared by Claude Code from the records, for the author to review, edit and confirm. Remove any row you close before signing.*

| Item | Status | Reason it remains open |
|------|--------|------------------------|
| Formal `/verify-all` result: Needs Review (three checks NOT RUN: S38 primary comparison; emirates.com originals; S38 link) | Disclosed; not re-run | emirates.com refuses automated access, so these checks could not run and no clean `/verify-all` has been achieved. The author personally checked all three against the original pages on 16 Dec 2026; that does not change the recorded result. |
| Source balance (bias MEDIUM) | Disclosed | 68% of quoted spans in the Main Case are Emirates-affiliated; no named passenger or staff voice. Disclosed in Additional Sources ("What the Evidence Does Not Show") and the AI methodology note. |
| S07 full article in git history | Resolved in a cleaned copy; publication not yet approved | This private original keeps the full history, including the whole short sponsored article in older versions of the S07 file. A cleaned copy (`rs6084a/CaseStudy-public`, private) removes it from every version. Two separate sessions checked the copy: `verify/clean-copy-check-2026-12-16` (all content checks passed; one should-fix and three minor points in `HISTORY_REWRITE.md`, then corrected) and `verify/clean-copy-recheck-2026-12-16` (all six checks passed; no critical or should-fix findings; three minor points: two wording points in `HISTORY_REWRITE.md`, then corrected without a further check, and an attributed quotation of about 29 words from the removed passage in `research-brief-2026-12-14.md`, left for the author's judgement). Both repositories stay private until the author approves publication. |
| Last corrections not independently checked | Disclosed | The final separate check (`verify/final-unchecked-2026-12-16`, 16 Dec 2026) covered all edits not previously checked and found no critical issue. Its three should-fix record points and minor methodology-note wording points were then corrected; those corrections (no case text) were not checked again. |
| Two-page summary report | Outside this package | Prepared by the author with ChatGPT; not in this repository and not checked by Claude. |

*Resolved items removed from this table on 16 Dec 2026 at the author's instruction: verification debt items 2–4 (author's personal checks), `/verify-all` warnings W1–W8 (round 5) and the S16/S18 citation split (round 6). Their records are kept in `verification-debt.yaml`, `personal-verification-checklist.md` and `verification-corrections-2026-12-15.md`.*

## Attachments

- [ ] Latest `/verify-all` quality report: `verify-all-2026-12-15.log`, on branch `verify/verify-all-2026-12-15` (not merged into main)
- [ ] Source Registry (`sources/Source_Registry.md`)

*Other verification reports, all on unmerged `verify/` branches: `verification-report-2026-12-15.md` (independent verification), `reverification-report-2026-12-15.md`, `final-check-report-2026-12-15.md`, `n3-check-report-2026-12-15.md`, `s43-check-report-2026-12-15.md`, `w-check-report-2026-12-16.md`, `citation-check-report-2026-12-16.md`, `final-unchecked-report-2026-12-16.md` (final check of previously unchecked edits), `clean-copy-check-report-2026-12-16.md` and `clean-copy-recheck-report-2026-12-16.md` (checks of the cleaned copy). Author's personal checks: `personal-verification-checklist.md` and `verification-debt.yaml`. Correction history: `verification-corrections-2026-12-15.md`. AI use: `ai-usage-log.md` and `case-study/AI_Methodology_Note.md`.*

*Status: PREPARED, NOT SIGNED. Administrative fields and the open-items table were filled in by Claude Code from the records on 2026-12-16 and updated after the author's personal checks of debt items 2–4 the same day; resolved rows removed at the author's instruction. Statements 0–8, every checkbox and the signature are the author's alone.*

**Signature**: ______________________________________
