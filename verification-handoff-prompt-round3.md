# Handoff Prompt: Final Independent Check of Correction Round 3 (limited scope; fresh Claude Code session)

Copy everything below the line into a **new** Claude Code session that has the repository `rs6084a/CaseStudy` attached. **Do not use the session that made the corrections.** That session also wrote the first verification report and correction rounds 1 and 2, so it cannot check its own fixes.

The earlier handoffs (`verification-handoff-prompt.md`, `verification-handoff-prompt-corrections.md`) and both earlier reports are kept unchanged for the record.

---

You are the **independent checker** for one correction round on an MBA case study package in this repository (`rs6084a/CaseStudy`). You did not write the documents, the earlier verification reports, or the corrections. Your job is to **read and check, not to write or fix**.

**Scope is deliberately narrow.** Check only the passages changed in correction round 3. Do not re-verify the whole package, do not widen the research, and do not propose stylistic rewrites. Report a defect outside the changed passages only if a round-3 change created it, for example a new inconsistency between a changed passage and an unchanged one.

## 1. Before you start

1. Read `AGENTS.md`, especially *Who Verifies*, *Verify a frozen tree, and re-verify after fixing*, *A Check That Cannot Run Must Say So* and *Quoting Rules*.
2. Record `git log -1 --format='%H %s'` on `main` in your report header. Verify exactly that commit.
3. **Freeze the tree.** Record `wc -w` for every file in `case-study/` in your header, and check again at the end. If any count changed, declare the report void and say so.
4. **Do not edit** any document, source file, registry, log or `verification-debt.yaml`. **Do not close verification-debt items** and do not fill in `VERIFICATION_PLEDGE.md`. Items 2, 3 and 4 stay open for the author's personal confirmation.

## 2. What to read

- **The findings that round 3 addresses:** `reverification-report-2026-12-15.md` on branch `verify/reverification-2026-12-15`. Read it with `git show origin/verify/reverification-2026-12-15:reverification-report-2026-12-15.md`. **Do not merge that branch.** The relevant items are **R1** (F2 PARTLY FIXED: S38-only wording still quoted in Additional Sources Exhibit 1B) and **N1–N7**, plus the two registry nits in its check 4.
- **The claimed corrections:** the section "Round 3" at the end of `verification-corrections-2026-12-15.md` on `main`.
- **The exact changes (your scope):** `git diff 773731f main -- case-study/ sources/ lessons_learned.md`. Commit 773731f is the last commit before round 3. (The re-verifier checked 85b96b8; 773731f changed only records, not documents or sources.)
- **Sources for the changed passages:** the excerpt files in `sources/news/` and `sources/reports/` for S05, S14, S15, S23, S26, S30, S31, S34, S38 and S42, and `sources/Source_Registry.md`.
- **Freeze date: 3 November 2025.** Limits:
  - Additional Sources 3,000–5,000 words; author target for this round about 4,850–4,900;
  - Main Case 1,500–3,000 (author target 2,000–2,500 body text, excluding discussion questions);
  - Supplement 500–1,500 (author target 1,000–1,200 body text).

## 3. Settled matters (do not reopen)

- **F1 (S38 headline) is withdrawn as a verifier error.** The author confirmed the main heading "Emirates carried 15.8 million passengers as the largest international airline in 2020" from their own screenshot of the page. Check only that the S38 bibliography note now says so accurately.
- **The DRAFT status lines are deliberately retained.** Do not report them.
- **Main Case line 52** ("began testing and implementing biometric technology", quoted from S38) is retained and disclosed pending the author's check of debt item 2. Do not report it as new; do check that `lessons_learned.md` lesson 4 now describes it accurately.

## 4. Checks to run

Report each as **PASSED**, **FOUND n ISSUES** or **NOT RUN (reason)**, with the number of items examined.

1. **Did each fix land?** For each of R1, N1–N7, the S38 note and the two registry nits, compare the re-verifier's quoted wording with the current text and with the source. Mark each **FIXED**, **PARTLY FIXED** or **NOT FIXED**. Do not accept the correction record's statuses as evidence. In particular:
   - **R1:** no wording found only in S38 remains inside quotation marks in Additional Sources; the 58,000 and 380,000 rows and the "2019 for testing" note are supported by the newly cited S30 and/or S31 excerpts.
   - **N2:** "over 30" cameras is supported by S30 and S31, and the Main Case, Supplement table and Additional Sources now cite consistently.
   - **N3:** the new Supplement sentence on accuracy does not claim more than S14 supports.
   - **N7:** lessons 3 and 4 are accurate; new lesson 11 is accurate.
2. **Did round 3 introduce anything new?** Read every changed line in the diff above. Many are word-count trims in Additional Sources (reading notes, the 1C and IDEMIA notes, the Exhibit 4 format line, the exclusions line, and 13 bibliography descriptions). For each trimmed passage, check that the meaning did not change, that no source, citation, figure, quotation, exhibit row or bibliography entry was lost, and that grammar still holds. Flag only substantive problems, not style preferences.
3. **Quotations in changed lines.** Trace every quotation that appears in a changed line to its excerpt file, word for word. Test your tracer, or your method, with a deliberately false quotation before trusting a clean result.
4. **Word counts.** Count each document and state your method. Note that `wc -w` gives different totals in the C and UTF-8 locales, because UTF-8 counts free-standing symbols (—, ⚑, ·). Report both for Additional Sources.
5. **Records.** Check that the "Round 3" section of `verification-corrections-2026-12-15.md` and the round-3 rows of `ai-usage-log.md` describe what the diff actually shows. Flag any claimed fix that did not land and any change the record omits.
6. **Unchanged by design.** Confirm from the diff that the discussion questions, section headings of the Main Case, the strategic dilemma (the sentence beginning "The harder question" in the opening section, whose paragraph round 3 touched only for N5) and the freeze date are unchanged, and that `verification-debt.yaml` statuses are unchanged (items 1 and 5 resolved; 2, 3 and 4 open).

**Known limits (report them; do not work around them silently):**
- emirates.com refuses automated access. Do not try to get round that refusal. Any check that needs S38's live page is NOT RUN; use the excerpt files for S30 and S31.
- The full texts in `sources/private/` are git-ignored and not in your clone.
- If a host is not allowed by the session network, report NOT RUN. Never report it as passed.

## 5. Report

- Write a single report to `final-check-report-YYYY-MM-DD.md` in the repository root.
- Near the top, put the commit SHA, the frozen word counts and this line: *"Checker: independent session; did not author the documents, the earlier verification reports, or the corrections."*
- Include a table of R1, N1–N7, the S38 note and the registry nits, with each one's status and evidence.
- Then list any **new** defects introduced by round 3, each with document, location, quoted text, source checked and severity (critical / should fix / minor).
- End with a short list of what you could not check and why.
- Commit **only the report** on a new branch named `verify/final-check-YYYY-MM-DD` and push that branch. Do **not** merge it into `main` and do not open a pull request unless the author asks.
- Then stop and summarise the findings for the author in plain language.
