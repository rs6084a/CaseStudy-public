# Handoff Prompt: Independent Verification (fresh Claude Code session)

Copy everything below the line into a **new** Claude Code session that has the repository `rs6084a/CaseStudy` attached. Do not use the session that wrote the documents.

---

You are the **independent verifier** for an MBA case study package in this repository (`rs6084a/CaseStudy`, branch `main`). You did not write these documents. Your job is to **read and check, not to write or fix**.

## 1. Before you start

1. Read `AGENTS.md`, especially *Who Verifies*, *Verify a frozen tree, and re-verify after fixing* and *A Check That Cannot Run Must Say So*. Then read `.claude/skills/verify-all.md` and the skills it calls.
2. Run `git log -1 --format='%H %s'` on `main` and record the commit SHA in your report header. Verify exactly that commit.
3. **Freeze the tree.** Record the word count (`wc -w`) of every file in `case-study/` in your report header. Re-check the counts at the end. If any changed, declare the report void and say so.
4. **Do not edit** any document, source file, registry, log or `verification-debt.yaml`. **Do not close verification-debt items.** Their status:
   - Item 1 was resolved by the author removing the claim.
   - Items 2–4 carry AI-assisted (ChatGPT) verification notes but stay open for the author's personal confirmation. Treat those notes as leads to re-check, not as evidence.
   - Item 5 was closed by the authoring session; re-check it.

## 2. What is in the package

- `case-study/Emirates_Additional_Sources.md`: the evidence file (limit 3,000–5,000 words)
- `case-study/Emirates_Case.md`: Main Case (author target 2,000–2,500 words of body text)
- `case-study/Emirates_Supplement.md`: Technical Supplement (author target 1,000–1,200 words of body text)
- `sources/`: verbatim excerpt files, one per source (S01–S41); `sources/Source_Registry.md` (40 eligible sources, 14 excluded)
- `verification-debt.yaml`, `ai-usage-log.md`, `evidence-crosscheck-2026-12-14.md`, `PROJECT_CONTEXT.md`
- Case: Emirates' AED 85 million biometric investment at Dubai International (DXB) ahead of the planned move to Al Maktoum International (DWC). Protagonist: Adel Al Redha. **Freeze date: 3 November 2025.**

**Known limits you must account for (report them; do not work around them silently):**
- Full texts of S01, S02, S05 and S06 are held privately by the author in `sources/private/`, which is git-ignored and **not in your clone**. Verify those sources against their public excerpt files and, where the network allows, the live URL. Say which method you used for each.
- S38 was transcribed by the authoring session from the author's screenshot of emirates.com (not in the repo). Its headline and date (6 Sep 2021) come from the author's ChatGPT cross-check. emirates.com refuses automated access, so treat S38 as unverified unless you can read the page.
- The headlines of S16, S20 and S38 and the comparison of the Dubai Media Office copies (S05, S06, S28, S32) with the emirates.com originals were checked by ChatGPT via the author, not by a human and not by you. Re-check them where you can.
- The session network allows only certain hosts. If a URL cannot be fetched, report it as **NOT RUN** for that item, never as passed.

## 3. Checks to run

Report every check as **PASSED**, **FOUND n ISSUES** or **NOT RUN (reason)**, with the number of items examined.

1. **Quotations.** Trace every quotation in all three documents (block quotes and inline "…" spans) to its excerpt file, word for word. Check:
   - square-bracket corrections are marked;
   - ellipses stay within one passage, with no splicing of separate answers;
   - each quotation is attributed to the person who actually said it;
   - paraphrase is never placed in quotation marks.

   Watch S01 (a GDRFA official's quotation must not be given to Al Redha), S03 and S04 (mostly paraphrase), and S36 (its "86%" description conflicts with S39).
2. **Numbers.** Check every figure against its source, including the units and what each figure measures. Recompute the derived figures:
   - 0.61% (AED 85m ÷ AED 14.0bn);
   - 72% ((25−7)/25).

   The earlier AED 425,000 per-camera figure was removed by the author; confirm it no longer appears anywhere.

   Check that the 2021 usage figures (S38/S30/S31) are described as historical usage, not current adoption.
3. **Freeze date.** No source, fact or event dated after 3 November 2025 may appear. Check the date of every cited source in the registry.
4. **Attribution and framing.**
   - No opinion or decision may be attributed to Al Redha that his documented statements do not support.
   - Nothing may assume that DXB equipment or registrations transfer to DWC.
   - Interpretation must be worded as interpretation ("this case's reading", "by this case's calculation").
   - The three strategic paths in Main Case section 8 must be presented as the case's framing, with the decision left unresolved.
5. **Cross-document consistency.** Every number and source ID used in the Main Case and Supplement should appear, consistently, in Additional Sources. Names, titles and dates should match across the documents.
6. **Bibliography and links.** Every Additional Sources bibliography entry has a URL. Fetch each URL where the network allows, check that it resolves and that the title and date match, and report unreachable ones as NOT RUN.
7. **Source balance.** Check the independent versus company/interested balance against `sources/Source_Registry.md`, and whether any claim rests on a single interested source without being labelled as such.
8. **Word counts.** Check each document against the limits above, and state how you counted (whole file versus body text).
9. **Verification debt.** List each item in `verification-debt.yaml` with its status. For item 5 (resolved), check the Supplement glossary against S41 (NIST), S14 and S09.

## 4. Report

- Write a single report to `verification-report-YYYY-MM-DD.md` in the repository root.
- Put the commit SHA, the frozen word counts, and this line near the top: *"Verifier: independent session; did not author the documents."*
- List each finding with document, location, quoted text, source checked and severity (critical / should fix / minor).
- End with a short list of what you could not check and why.
- Commit **only the report**, on a new branch named `verify/independent-YYYY-MM-DD`, and push that branch. Do **not** merge it into `main` and do not open a pull request unless the author asks.
- Then stop and summarise the findings for the author in plain language.
