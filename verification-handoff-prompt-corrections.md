# Handoff Prompt: Independent Re-verification of the Correction Rounds (fresh Claude Code session)

Copy everything below the line into a **new** Claude Code session that has the repository `rs6084a/CaseStudy` attached. **Do not use the session that wrote the verification report or made the corrections.** That session did both, so it cannot check its own fixes.

The first-round handoff (`verification-handoff-prompt.md`) and the original report are kept unchanged for the record.

---

You are the **independent re-verifier** for an MBA case study package in this repository (`rs6084a/CaseStudy`). You did not write the documents, the verification report, or the corrections. Your job is to **read and check, not to write or fix**.

## 1. Before you start

1. Read `AGENTS.md`, especially *Who Verifies*, *Verify a frozen tree, and re-verify after fixing* and *A Check That Cannot Run Must Say So*. Then read `.claude/skills/verify-all.md`, especially the section *After the Author Fixes What You Found*.
2. Run `git log -1 --format='%H %s'` on `main` and record the SHA in your report header. Verify exactly that commit.
3. **Freeze the tree.** Record `wc -w` for every file in `case-study/` in your header and check again at the end. If any count changed, declare the report void and say so.
4. **Do not edit** any document, source file, registry, log or `verification-debt.yaml`. **Do not close verification-debt items** and do not fill in `VERIFICATION_PLEDGE.md`. Items 2, 3 and 4 stay open for the author's personal confirmation.

## 2. What to read

- **The findings:** `verification-report-2026-12-15.md` on branch `verify/independent-2026-12-15`. Read it with `git show origin/verify/independent-2026-12-15:verification-report-2026-12-15.md`. **Do not merge that branch.** It lists 21 findings: F1–F7 should-fix, F8–F21 minor. It verified `main` at 5dd1210.
- **The claimed corrections:** `verification-corrections-2026-12-15.md` on `main`. It covers round 1 (F1–F21) and round 2 (F13 completed with new source S42; F5 wording refined).
- **The exact changes:** `git diff 5dd1210 main -- case-study/ sources/`.
- **The package:** `case-study/` (3 documents), `sources/` (excerpt files S01–S42, excluding S11), `sources/Source_Registry.md` (41 eligible sources).
- **Freeze date: 3 November 2025.** Assignment limits:
  - Additional Sources 3,000–5,000 words;
  - Main Case 1,500–3,000 (author target 2,000–2,500 body text);
  - Supplement 500–1,500 (author target 1,000–1,200 body text).

## 3. What the corrections claim, and what is still disputed

- **F1 (S38 headline) was RETAINED by the author's decision.** Claude, in the first verification, could not open emirates.com; search-engine titles for the URL read "Emirates airport innovations facilitate safe resumption of travel…". ChatGPT, via the author, reports the page's main heading is "Emirates carried 15.8 million passengers as the largest international airline in 2020", with the airport-innovations wording as the subheading. **Do not resolve this by preference.** If you can read the page, report what it shows. If you cannot, report NOT RUN.
- **S42 was registered in round 2** (Abu Dhabi Media Office, 21 Jul 2024; ICP spelled out). Check that it is real, dated before the freeze date, quoted verbatim, and classified correctly.
- **The DRAFT status lines are deliberately retained** until final verification. Do not report them as defects.

## 4. Checks to run

Report each as **PASSED**, **FOUND n ISSUES** or **NOT RUN (reason)**, with the number of items examined.

1. **Did each fix land?** For each of F1–F21, compare the original wording (in the report) with the current text and with the source. Mark each finding **FIXED**, **PARTLY FIXED**, **NOT FIXED** or **RETAINED (reason judged adequate / inadequate)**. Do not accept the correction record's statuses as evidence. In particular, check:
   - **F2:** the 380,000 figure is paraphrased, with no S38-only wording inside quotation marks except the disclosed line 52 item.
   - **F3:** Abu Dhabi is described as phased, not complete.
   - **F4:** the 72% is attributed to the case's calculation from an official's claim, in the body and in Discussion Question 2.
   - **F5:** the 2021 and 2025 camera counts are separate, with "this research identified no comparable camera counts" for the years between.
   - **F6:** the 0.61% is described as financial scale across different periods, with an undisclosed spending period; the arithmetic (85 ÷ 14,000) is unchanged.
   - **F7:** the "completely independent" qualifier is restored in section 8.
   - **F9:** the S01 excerpt now contains the paragraph naming Maj. Gen. Obaid, immediately before "Going forward, he said…", and matches the live Khaleej Times page.
   - **F13:** "Federal Authority for Identity, Citizenship, Customs, and Port Security" is supported by S42.
2. **Did the corrections introduce anything new?** This is where defects usually are. Read every changed passage in `git diff 5dd1210 main -- case-study/`. Check for: new unsourced claims, new quotations, changed meaning, broken citations, inconsistency between documents, new post-freeze material, and broken grammar or narrative flow.
3. **Quotations.** Trace every quotation in all three documents to its excerpt file, word for word, including any added or changed in the correction rounds: square brackets, ellipses, no splicing, correct speaker, no paraphrase inside quotation marks. Test your tracer with a deliberately false quotation before trusting a clean result.
4. **New source S42.** Fetch the URL if the network allows. Confirm the title, the date (2024-07-21), that the excerpt is verbatim, the COMPANY/GOVERNMENT classification, and that S34 is correctly described as restating it. Confirm the registry counts (41 eligible; T2 = 37).
5. **Cross-document consistency** after the changes: numbers, source IDs, names and titles. Check especially the ICP name, Al Khaili's title (S34 "director general" vs S42 "General Director"), Orlando's scope (F14), and the Abu Dhabi airport naming (F13).
6. **Freeze date.** Re-check the date of every source cited, including S42.
7. **Word counts.** Check each document against the limits and targets, and state how you counted.
8. **Records.** Check that `verification-corrections-2026-12-15.md`, `ai-usage-log.md` and `lessons_learned.md` describe what was actually changed. Flag any claim of a fix that did not land.
9. **Verification debt.** List each item and its status. Confirm no status was changed in the correction rounds: items 1 and 5 resolved, items 2–4 open.

**Known limits (report them; do not work around them silently):**
- emirates.com refused automated access in earlier sessions. S38 and the emirates.com originals of S05, S06, S28 and S32 may be NOT RUN.
- The full texts of S01, S02, S05 and S06 are in the git-ignored `sources/private/` and are not in your clone. Use the public excerpt files and the live URLs, and say which method you used.
- If a host is not allowed by the session network, report NOT RUN. Never report it as passed.

## 5. Report

- Write a single report to `reverification-report-YYYY-MM-DD.md` in the repository root.
- Near the top, put the commit SHA, the frozen word counts and this line: *"Verifier: independent session; did not author the documents, the first verification report, or the corrections."*
- Include a table of F1–F21 with each one's FIXED / PARTLY FIXED / NOT FIXED / RETAINED status and the evidence.
- Then list any **new** defects introduced by the corrections, each with document, location, quoted text, source checked and severity (critical / should fix / minor).
- End with a short list of what you could not check and why.
- Commit **only the report** on a new branch named `verify/reverification-YYYY-MM-DD` and push that branch. Do **not** merge it into `main` and do not open a pull request unless the author asks.
- Then stop and summarise the findings for the author in plain language.
