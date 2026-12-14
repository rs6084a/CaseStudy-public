# AI Usage Log

A running record of how AI tools were used to build this case study: the prompts used,
what the AI did, where it helped, and where its output was corrected or verified.
This log is a required deliverable (see `README.md`, and see the Assignment Instructions
PDF for how it is graded).

**Conventions**

- Times are recorded in **UTC**, taken from the session's system clock. The cloud
  session's clock has no local time zone, so convert to your own time zone if needed.
- **Tool:** Claude Code, running as a remote cloud session (the Claude Code path,
  `QUICKSTART-CLAUDE-CODE.md`).
- Times marked "~" are approximate. **Correction (22:09 UTC):** several rows were first
  logged with estimated times that ran ahead of the system clock (up to ~22:55). They
  were re-estimated against the clock; the order of events is unchanged. The same
  happened again in the 22:09–22:15 block and was corrected the same way.
- Each session has an opening entry, running notes added as we work, and a closing summary.
- "Corrected / verified" records changes that **the author** made or confirmed, kept
  apart from what the AI only reported.

---

## Session 1: 2026-12-14

**Started:** 2026-12-14, 21:10 UTC
**Where we left off:** This is the first session. The repository was just created from
the starter-kit template, and no case work has been done yet.

### Plan for today

1. Get the repository into this working session and confirm it contains the starter kit.
2. Have the AI read `README.md` and `CLAUDE.md` / `AGENTS.md` so it understands the project
   structure and its role.
3. Start this AI usage log.
4. *To confirm with the author:* choose the next workflow step. Following `README.md` and
   `WORKFLOW.md`, that is: read `READING_A_CASE.md` (required before drafting), then
   either scout candidate topics (`/scout-case`) or, if the topic is already chosen,
   configure the case (`/setup-case`).

### Running log

| Time (UTC) | Action | Key prompt (paraphrased unless quoted) | AI contribution | Author correction / verification |
|---|---|---|---|---|
| ~21:00 | Repository setup | "Clone the repository rs6084a/CaseStudy into this session." | Attached the GitHub repo to the cloud session and made a shallow clone to `/home/user/casestudy` at commit `95e9d57` ("Initial commit"). Registered the repo so its `CLAUDE.md` instructions load automatically. | None needed. The clone worked on the first try. |
| ~21:05 | Repository inventory | "List all the files and folders in my CaseStudy repository and confirm whether it contains Professor Silverman's Agentic AI Case Study Starter Kit." | Listed every file and folder. Confirmed the repo is the **Agentic AI Case Study Development Starter Kit v4.5.0**, a fresh copy: `case-study/` and the `sources/` subfolders are empty, and `case-config.yaml` is not filled in yet. | **Resolved by the author (attribution).** The AI found that `CITATION.cff` and `LICENSE` credit the kit to **Leif Ulstrup** (built for ITEC-617 at American University's Kogod School of Business), not to Professor Silverman, and flagged this rather than confirming the request's wording. The author clarified that **Professor Silverman is the course instructor** and **Leif Ulstrup is the kit's author**. No discrepancy remains. |
| ~21:10 | Orientation | "Please read README.md and CLAUDE.md so you understand the project structure and your role." | Read `README.md`, `CLAUDE.md` and `AGENTS.md`. Main points: the AI acts as an assistant and the author stays accountable; the AI hands judgment calls back to the author; it logs unsourced claims in `verification-debt.yaml`; it follows the strict quotation rules; documents are written in the order set by `documents.required` in `case-config.yaml`; and a self-review is disclosed as such. | None yet. |
| ~21:10 | Created this log | Asked the AI to create `ai-usage-log.md`, add today's entry, keep it updated through the session, and summarize at the end. | Created this file, using the structure suggested in the quickstart's "running log" prompt. | Author to review the format and say if the course expects a different one. |
| ~21:15 | First save to GitHub | No prompt from the author. A session hook asked for untracked files to be committed and pushed. | Committed `ai-usage-log.md` on a new branch, `claude/ai-usage-log`, and pushed it to GitHub. `main` is unchanged. | Author to decide whether to merge this branch into `main` (via a pull request) or have later work pushed straight to `main`. |
| ~21:20 | Attribution resolved | "Professor Silverman is my instructor, and Leif Ulstrup is the starter kit's author. Please mark the attribution issue as resolved. Commit and push ai-usage-log.md…" | Updated the attribution row and the flagged-issues list, then committed and pushed this file. | **Author verified:** the kit's authorship versus the course instructor. Next step: the author is choosing the case company. The AI is waiting for that choice before running setup. |
| ~21:30 | Merged log into `main` | "Please merge the branch claude/ai-usage-log into main, preserving all commits. Confirm that the AI usage log is saved on main." | Fast-forwarded `main` to `cd6a39e`, so all three log commits are kept with no merge commit, and pushed. Confirmed through the GitHub API that `main` on GitHub points to `cd6a39e` and that its copy of `ai-usage-log.md` matches the local file byte for byte. | Merge chosen by the author. |
| ~21:35 | **Topic selected and scouted** | "Run /scout-case for Emirates Airlines, focusing on its biometric digital transformation at Dubai International Airport. Evaluate Adel Al Redha as the protagonist, available financial data, executive interviews, independent sources and strategic challenges… Wait for my approval before drafting." | Ran the `scout-case` procedure with about 10 web searches. Wrote `scouting-report-2026-12-14.md` with scores (Depth 2, Breadth 3, Reliability 3, Completeness 3, Tension 4), verdict **VIABLE WITH WORK**, two candidate framings, risks, and a 10-item starter source list. | **Author decision:** Emirates DXB biometrics, with Al Redha as protagonist. Scouting results are *estimates*; nothing has been checked against primary documents yet. |
| ~21:45 | **Research to close the gaps (Framing B)** | "Let's proceed with Framing B and close the research gaps before running /setup-case. Focus on whether Emirates should continue investing in biometric technology at Dubai International Airport given its planned relocation to Al Maktoum International Airport… Clearly distinguish verified facts from our strategic interpretation. Avoid attributing undocumented opinions or decisions to the protagonist…" | Ran 8 more web searches. Delegated full-page reads to 6 helper agents, which **all failed** because the session's network blocked news sites (recorded as NOT RUN, nothing substituted). With the author's approval, created a personal environment, "CaseStudy research", allowing 20 named sites. Then fetched and read **22 sources in full** and wrote `research-brief-2026-12-14.md`, which separates verified facts (section 2) from AI interpretation (section 5). | **Author approved** the network change. **Author's framing:** B. Brief not yet reviewed by the author. |
| ~21:55 | Automated quotation check | (No prompt. The AI checked its own brief.) | Wrote a script to trace every quotation in the brief to the fetched page text. **The first version was broken:** it matched across separate quotations and reported 73 of 95 spans "not found". The AI fixed the script rather than the brief. Second run: 52 quotations examined, 50 found verbatim, 2 false matches across separate quotations, and 1 title differing only in capitalisation (corrected). | **Self-check only:** the author and the verifier are the same AI session. |
| ~21:58 | Corrected the scouting report | — | Added a correction notice to the top of `scouting-report-2026-12-14.md`, leaving the original errors visible rather than silently rewriting them. | See "Corrections" below. |
| ~22:00 | **Author decisions recorded** | "I approve the research brief as the basis for /setup-case… Use November 3, 2025, as the case freeze date to avoid hindsight bias. Proceed with Framing B… Store relevant excerpts, complete citations, publication dates and URLs… Set documents.required to additional_sources, main_case and supplement only…" | — | **Author decided:** brief approved; freeze date 2025-11-03; Framing B with the dilemma in the narrator's voice; excerpts-only storage; Teaching Note skipped; word ranges 1,500–3,000 / 500–1,500 / 3,000–5,000 per the professor's updated instructions (2026-12-12). |
| ~22:02 | `/setup-case` | (as above, plus author name and course details) | Wrote `case-config.yaml` (company, topic, case question, protagonist and freeze-date title, freeze date, framing, course, instructor, author, required documents, word targets at the range midpoints, the ranges themselves, excerpt storage) and `PROJECT_CONTEXT.md`, and updated `verification-debt.yaml`. Session length is set to the kit default of 80 minutes because none was given. | The AI has **not** seen the professor's 2026-12-12 instructions; the settings follow the author's summary of them. The author should check `case-config.yaml` against the PDF. |
| ~22:04 | `/add-sources` | — | Checked two more industry sources for pre-freeze versions. The IATA One ID fact sheet is a **December 2026 edition** (excluded). The SITA biometrics white paper dates from about **October 2025** (added as S14, vendor/INTERESTED). Wrote **15 excerpt files** in `sources/transcripts`, `financial`, `news` and `reports`. Each has a provenance header (publisher, author, date, URL, access date, retrieval method, processing status, tier, independence, freeze-date status, usage notes) and paragraphs **copied by script from the captured text**, not retyped. Registered them as S01–S15 in `sources/Source_Registry.md` and listed **9 post-freeze exclusions** (X01–X09) with reasons. | The independence labels and the S11 freeze-date call are proposals for the author to confirm. |
| ~22:06 | Excerpt checks | — | The 3 SITA passages, re-joined by hand from a two-column PDF, were checked against a separate plain-text extraction: all 3 found verbatim. A cross-check confirmed every file named in the registry exists and every excerpt file is registered. | Self-check only. |
| ~22:08 | `/assess-sources` | — | Wrote `assess-sources-2026-12-14.log`. Depth 3, Breadth 3, Reliability 3, Completeness 3, so overall **3.0 YELLOW**. independent_share **67%** (no cap); **33% (YELLOW cap)** if the UAE dailies are treated as UNKNOWN. **The kit's T1 minimums are NOT MET** because of the excerpts-only decision, which the kit treats as blocking. | **Pending author decisions:** the T1 route (full press releases, annual report PDF, or a documented waiver); UAE press classification; S11; X05 background facts. |
| ~22:09 | **Author decisions 1–4** | "1. Choose option A. Retain the two official Emirates press releases in full for private verification… 2. Assess UAE newspapers individually… Include international independent reporting where available. 3. Exclude S11… 4. Find original IATA sources published between 2022 and November 3, 2025… Exclude unsupported dates." | — | **Author decided** all four items as quoted. |
| ~22:10 | IATA verification (decision 4) | — | Searched for IATA's own pre-freeze documents and read two in full: the **6 Dec 2022** release (Digitalization of Admissibility) and the **30 Oct 2024** release (digital identity proof of concept). Neither states the RP 1701p "effective Sep 2022" or RP 1701o "effective Oct 2023 / published Jun 2024" dates, and no other pre-freeze IATA source was found, so **both dates are excluded**. A search summary also called the fact sheet a "June 2025" edition; the copy actually retrieved is dated December 2026, and no June 2025 copy could be retrieved. | Supports correction 3 below. |
| ~22:11 | International coverage (decision 2) | — | Asked to add 4 news sites to the "CaseStudy research" environment (**author approved**). Read the AP report (via VOA), Al Jazeera and Skift, all from April 2024 on the DWC decision. CNBC refused access (HTTP 403). **No pre-freeze international coverage of Emirates' biometric programme itself was found** (searched for Reuters, Bloomberg, the FT, the BBC and CNN). | |
| ~22:12 | Private full texts (decision 1) | — | Wrote the full texts of S05 and S06 to `sources/private/` and added that folder to `.gitignore`. Confirmed with `git check-ignore` that both files are ignored. They have never been committed. | **Caveat:** this cloud session's disk is temporary. The author should keep their own copy (files sent in chat). |
| ~22:13 | Registry and excerpts updated | — | Regenerated the excerpt headers (tier, coverage type, freeze status) by script, and confirmed by checksum that all 15 existing excerpt bodies are unchanged. Added S16–S20. Renumbered S11 as X10 (excluded). Assessed each UAE news item individually: S01, S02, S08, S09 and S10 are ORIGINAL reporting; S07 (sponsored), S15, S17 and S18 are flagged as reproducing or restating releases or official statements. | Independence and coverage labels are AI proposals for the author to confirm. |
| ~22:14 | Reassessment | — | Wrote `assess-sources-2026-12-14-r2.log`: Depth 3, Breadth 4, Reliability 3, Completeness 4, so **3.5 YELLOW**. Independent original coverage 9/19 = **47%** (no cap). T1 financial: **MET**. T1 protagonist voice: **still NOT MET**; suggested fix: private full texts of S01 and S02. | Self-assessment. |
| ~22:15 | Lesson recorded | "Please add the suggested lesson about search summaries to lessons_learned.md." | Appended a section to `lessons_learned.md`: "Search summaries are not sources" (with the three incidents as evidence) and "Check the checker before believing its alarm". | Added at the author's request. |
| ~22:16 | Gap list and research questions | — | Gave the author 7 remaining evidence gaps and 9 specific questions for independent Perplexity research (keep only results dated on or before 3 Nov 2025; open each source rather than relying on the summary). Committed and pushed `af91ea5` to `main`. | |
| ~22:20 | Author decision: protagonist voice | "Keep private full-text copies of S01 and S02 for verification, excluding them from GitHub commits. Do not issue a waiver. Continue maintaining the AI usage log." | Wrote the full texts of S01 (651 words) and S02 (485 words) to `sources/private/` from the pages captured earlier. **Check:** compared every article line with the captured text: 20/20 and 15/15 lines found, 0 altered. `git check-ignore` confirms both are ignored. Updated the registry (T1: 4, T2: 15) and the tier lines of the two public excerpt files (bodies unchanged by checksum). | **Author decided; no waiver.** Same disk caveat as before: files sent to the author to keep. |
| ~22:22 | Reassessment r3 | — | Wrote `assess-sources-2026-12-14-r3.log`. All three kit minimums are now **MET**. Scores unchanged at **3.5 YELLOW**: the tier change improves access, not the evidence. Bias risk still MEDIUM (project facts rest on S06 alone). | Self-assessment. |
| ~22:23 | Pause for author research | "I will now conduct independent research using Perplexity and return with my findings." | No drafting started. Waiting for the author's findings. | |
| ~22:24 | Author's Perplexity evidence table received | "I have completed my Perplexity research and attached the evidence table. Please cross-check its findings against our existing source registry… independently verify these figures and distinguish historical usage from enrollment and adoption of the 2025 expansion… Identify discrepancies between Claude, Perplexity and ChatGPT… Exclude evidence published after November 3, 2025… Verify all quotations, dates, figures and speaker attributions. Avoid assuming that biometric equipment or passenger registrations will transfer to DWC." | Read the 9-page PDF (28 rows plus conflicts, international coverage and exclusions). The author also reported a ChatGPT finding: an Emirates release of 6 Sep 2021 with 58,000 lounge and 380,000 boarding users. | The author brought the ChatGPT discrepancy, which contradicted both Perplexity and the AI's own earlier gap list. |
| ~22:25 | 2021 usage figures verified | — | emirates.com refused access again. Read two copies published on 6 Sep 2021: **Khaleej Times** ("Over 58,000 customers… helped 380,000 board") and **Simple Flying** ("over 58,000… over 380,000 people… to date"). Both restate the same release. Classified as historical cumulative **usage** of the ~30-camera system, **not enrolment** and not adoption of the 2025 expansion. A KT figure of 568,000 is ambiguous (possibly kiosks), so it is not used. | **Corrects the AI's own earlier claim** that no pre-freeze adoption data existed. Two search summaries in this pass gave figures or attributions the pages did not support; neither was used. |
| ~22:26 | Rows 2–28 checked | — | Fetched each cited source, or a dated copy on a reachable outlet, and compared quotations and dates. Unreachable hosts: Gulf Business, Business Traveller, Future Travel Experience, Reuters, Zawya, Etihad, Wired ME, ADHRB, International Airport Review, Albawaba, VOA Learning English (proxy refused). Substitutes are named in `evidence-crosscheck-2026-12-14.md`. Results: 5 corrections to the table (rows 1, 6, 10, 12, 28), 3 quotations not found (rows 18, 19, 23), 4 items excluded as post-freeze or undated (X11–X14). | No network change was requested; the substitutes covered every row that could be verified. |
| ~22:27 | Sources registered | — | Built 17 excerpt files (S21–S37) by script from captured pages. **Check:** all 93 excerpt paragraphs matched the captured text exactly (0 not found). Registry ↔ files: 36 eligible, all present and registered. | Independence and coverage labels are AI proposals for the author to confirm. |
| ~22:28 | Reassessment r4 and cross-check report | — | Wrote `evidence-crosscheck-2026-12-14.md` (row-by-row verdicts and a Claude / Perplexity / ChatGPT discrepancy table) and `assess-sources-2026-12-14-r4.log`: 3.5 YELLOW unchanged; independent original 13/36 = 36% (no cap, marginal). | Self-assessment. |
| ~22:29 | Research committed | "Register credible new sources and update ai-usage-log.md… Commit and push the completed research." | Committed and pushed `c6b1455` to `main` before drafting. `sources/private/` is still absent from every commit. | |
| ~22:31 | Additional Sources drafted | "Once the source assessment is complete, begin drafting the Additional Sources document (3,000–5,000 words), including an annotated bibliography, attributed quotations organized by theme, a sourced data table and a chronological timeline… Stop after completing the Additional Sources document for my review." | Drafted `case-study/Emirates_Additional_Sources.md` (4,774 words, of which 3,119 are outside tables). It has four exhibits: a data table, quotations under six themes, a timeline and an annotated bibliography of 36 sources, plus a closing "What the evidence does not show" section. The kit's skill says to pause after each section; the author asked for the whole document and one review, so it was written in one pass. | **Deviation from the skill's section-by-section pauses, at the author's request.** The draft follows the four elements the author listed; the professor's 12 Dec instructions have not been seen by the AI. |
| ~22:33 | Draft self-checks | — | (1) Quotation tracer against the 37 public excerpt files: **first run found 5 problems.** These were the HRW quotation, where the AI had changed the inner quotation marks; a capitalised "Eliminating"; two bibliography titles; and a heading in quotation marks. All were fixed, and the re-run gave 104 spans checked, 0 not found (13 spans under 8 characters skipped). (2) Each Exhibit 2 quotation checked against **its cited source**: 34 spans, 0 mismatches. (3) Exhibit 1 numbers: 92 distinct numbers, all found in the sources except the labelled derived figure (AED 425,000). That check confirms presence, not context. (4) Self-review removed two items from general knowledge: "Doha" and an unqualified "only source" claim. | **Author and checker were the same session.** These checks are a draft check, not the publication gate. 4 verification-debt items recorded. |
| ~22:37 | Word count confirmed | "Please confirm the word count of the Additional Sources document and ensure it meets the required 3,000–5,000 words. Commit and push the completed draft… Keep the four outstanding personal verification checks open until I confirm them." | Recounted three ways: `wc -w` 4,744; Python whitespace split 4,774 (the figure reported earlier, which counts some Unicode characters as separators); letter-and-digit tokens 4,288. All are inside 3,000–5,000. **Without the tables the count is 3,005, just above the minimum**, which matters if the professor counts prose only. The draft was already committed and pushed (`2fd9a18`); GitHub's copy is identical to the local copy. | The four verification-debt items are marked to stay open until the author confirms each one. |
| ~22:38 | Main Case preparation | "We are now ready to begin the Main Case Narrative… present three compelling opening scene options… wait for my selection before writing the narrative section by section." | Read `READING_A_CASE.md`. Prepared three opening options, each built on a dated, sourced moment: 3 Nov 2025 announcement; 23 Jun 2025 ForsaTEK; 19 Sep 2023 ports conference. Between-document gate: one document exists, so no cross-document check is applicable yet. Verification debt: 4 open (2 flagged, 2 unverified). | Waiting for the author's choice. The professor's 12 Dec instructions are still not visible to the AI. |
| ~22:40 | Professor's instructions read | "I have attached my professor's updated December 12 assignment instructions. Please read all 12 pages carefully. These instructions take priority over the starter kit whenever there is a conflict." | Read all 12 pages. Confirmed: three required documents and their word ranges (config already matches); Main Case needs a named protagonist with background, an opening on tension, concrete verified numbers, strategic tensions, multiple perspectives (protagonist, leadership, industry analysts), an open ending and 4–6 discussion questions; section-by-section drafting with pauses. **Gaps found against the instructions:** (1) the Additional Sources bibliography must list "URLs, dates, and brief descriptions", but the draft points to the registry for URLs; (2) "industry analyst perspectives": no analyst-firm source (McKinsey, BCG, Gartner) is registered, only SITA, IATA and IDEMIA (vendor or industry body); (3) later steps still to do: the AI methodology disclaimer at PDF export, `VERIFICATION_PLEDGE.md`, and the two-page report. | Reported to the author; nothing changed in the Additional Sources draft without approval. |
| ~22:41 | Main Case: opening chosen; plan and section 1 | "I choose the 1+2 combination. Open with Option 1 and incorporate the ForsaTEK quotations into the second section… present the section plan and proposed word count, then draft the opening section for my review." | Proposed a 9-section plan (about 2,250 words). Drafted section 1 (328 words) in `case-study/Emirates_Case.md`. Narrator analysis is marked "**Narrator's analysis**". **Checks:** 5 quotations traced, 0 not found. The 0.6% figure is the author's arithmetic (85 / 14,000 = 0.61%), labelled as such. Noted that "(DXB)" inside Sheikh Ahmed's quotation is as printed (probably the reporter's insertion). | Author selected the opening. Verification debt still 4 open items, unchanged. |
| ~22:43 | **Author's editorial feedback on section 1** | "Strengthen the opening by introducing the tension… earlier… Remove the 'Narrator's analysis' label and integrate the strategic analysis naturally… Remove the statement 'The amount itself was not a strain,' since the financial comparison alone cannot establish that conclusion. Retain the 0.61% calculation… Rename Section 3… 'The Executive Behind the Transformation'… Include all relevant source URLs in the Additional Sources bibliography… Avoid overly complicated vocabulary and excessive headings. Preserve the distinction between verified facts and strategic interpretation." | Revised section 1. The tension now comes in the second sentence. The label was removed; interpretation is now signalled by wording ("By this case's calculation…", "The comparison shows scale, not value"), and the reading-conventions note explains this. Section 3 renamed in the plan. Added the URL read to all 36 bibliography entries in Additional Sources (now 4,795 words by `wc -w`; 104 quotations re-traced, 0 not found). | **Author correction:** "The amount itself was not a strain" was an unsupported conclusion the AI drew from a size comparison. The author caught it. |
| ~22:44 | Main Case section 2 drafted | "Please proceed with Section 2 according to the approved outline." | Drafted "Planning a Move Measured in Days" (287 words): ForsaTEK quotations, the "ring" vision, and what the remarks leave open. Linked to the S06 detail that registration relies on the GDRFA database, without claiming registrations will transfer. **Checks:** the tracer flagged 4 items (two example phrases in the conventions note, a heading that capitalised his words, and "whatever" lowercased inside a quotation); all fixed; re-run 11 spans, 0 not found. | Verification debt: still 4 open items (author to confirm). |
| ~22:55 | **Author's editorial feedback on section 2**; section 3 drafted | "For Section 2, remove any speculation about what Al Redha meant by 'system.' Clearly acknowledge that his statement does not explicitly establish whether existing biometric technology will transfer… For Section 3, make Al Redha feel like a compelling central figure. Connect his professional background, leadership responsibilities, and technology experience to the strategic challenge… Avoid making it read like a biography." | Section 2: deleted the sentence that guessed what "system" could mean, and added: "Al Redha's statement does not explicitly establish whether the cameras, software or customer registrations now in use at DXB will transfer to DWC." Section 3, "The Executive Behind the Transformation" (336 words): career and remit from S04 (paraphrase, not quoted), title from S06, the 2023 capacity quotation [S01] with the automaton [automation] bracket note, the 2023 collaboration quotation [S01], and the 2024 legacy-systems quotation [S04]. It ends with the case's own reading that his statements point two ways; no view is attributed to him. **Check:** 17 quoted spans traced, 0 not found (same-session check). | **Author correction:** the AI's reading of "system" in section 2 was speculation presented as a possibility; the author removed it. Section 3 is about 85 words over its 250-word plan. |
| ~23:10 | **Author's feedback on section 3**; section 4 drafted | "Keep Section 3 at its current length. Ensure that all interpretations remain clearly distinguishable from Al Redha's documented statements… tell the story of how Emirates' biometric transformation evolved from 2017 through November 2025… Incorporate the 2021 usage figures… Clearly distinguish historical usage figures from current adoption rates. Address conflicting implementation dates accurately… Avoid turning this section into a chronological list of announcements." | Section 3 kept unchanged (336 words). Section 4, "Eight Years of Biometrics at DXB": organised around motive (stakeholder collaboration in 2017; health in 2020), delay against the 12–18-month plan, the conflicting start dates (2017 / 2019 / "four years" in 2018) with no attempt to reconcile them, the 2021 usage figures labelled as cumulative use of the earlier 30-camera system, widening access (2022 agreement), and unresolved limits (no adoption data since 2021). The first draft was 604 words; the AI cut it to 449. **Checks:** 25 quoted spans traced, 0 not found (same-session check). The paraphrased 2021 "testing in 2019" is reporter prose, so it was kept out of quotation marks. | The case total is now 1,393 words; if sections 5–9 stay on plan (1,120), the total is about 2,510, slightly over the 2,500 target. Raised with the author. |

### Where AI helped

- It found the kit's real authorship and version quickly from metadata files
  (`CITATION.cff`, `LICENSE`, `TEMPLATE_VERSION`), which a skim of the README would miss.
- It confirmed the project state (an unstarted template) so we know where the workflow begins.
- Scouting turned up useful leads quickly: the AED 85m November 2025 rollout, the
  DXB-to-DWC move timeline (and a conflict over it between officials), and IATA One ID
  guidance that discourages location-only biometric enrolment. Together these suggest a
  real strategic tension.
- Reading full texts surfaced material the summaries missed entirely: Al Redha's
  June 2025 statement that the DWC "system there will be completely independent of what we
  have here"; Dubai Airports' CEO describing DXB as a test bed for DWC technology; the
  IATA FAQ advising airports not to pause biometric projects; and an arithmetic error in
  a GDRFA statistic (a "60 per cent" reduction that works out to about 73%).
- Building the excerpt files by script (copying paragraphs from captured text rather than
  retyping them) means each stored quotation traces byte for byte to a capture, the
  chain of custody the kit asks for.

### Issues flagged by the AI (for the author's judgment)

- ~~The kit's credited author (Leif Ulstrup) does not match the description in the request
  ("Professor Silverman's kit").~~ **Resolved:** Professor Silverman is the instructor and
  Leif Ulstrup is the kit's author (author's clarification, Session 1).
- **Scouting limits the author should know about:**
  - The search tool returns *summaries* of web pages, not full text. No source has
    been opened and read in full, so dates, titles and figures in the scouting report
    are as reported and must be checked when sources are added.
  - Al Redha's voice on biometrics comes mostly from Emirates press releases. Only one
    actual interview (around 2020) touches the topic.
  - No enrolment or adoption figures for Emirates' system were found. Processing-time
    figures found online refer to GDRFA border gates or come from unreliable blogs, so
    the AI excluded them.
  - The critical sources (HRW, IFEX, Euronews) cover UAE surveillance generally, not
    Emirates' system specifically.
  - The framing ("investing in an airport you are leaving") is the AI's synthesis.
    Al Redha has not been found linking biometrics to the DWC move himself, so the
    author must decide whether that link is his dilemma or the student's analysis.
- **Research corrections: original claim, correction and supporting source (Session 1)**

  | # | Original claim (where it came from) | Corrected information | Supporting source |
  |---|---|---|---|
  | 1 | Al Redha said: "If governments exchange data, then international passengers can use their own biometrics to move from one country to another." (web-search summary during scouting) | The quotation is by **Maj. Gen. Obaid Muhair bin Suroor, Deputy Director General, GDRFA**. Al Redha's own data-sharing quotation in the same article begins "If countries share data rather than relying on passengers…" | Khaleej Times, Waheed Abbas, 2023-09-19 (S01: `sources/transcripts/2023-09-19_khaleejtimes_alredha-ports-conference.md`) |
  | 2 | IATA considers systems needing location-specific enrolment "out of line" with One ID recommendations (search summary; repeated in `scouting-report-2026-12-14.md`) | The IATA One ID page contains no such wording. Its FAQ says: "Should airports pause biometric projects until standards are complete? No. Keep experimenting and implementing, while ensuring systems are adjustable to stay compatible with the One ID end-state." That page is undated and was later excluded (X04). The pre-freeze IATA position is supported instead by S19 (2022) and S20 (2024), which stress interoperability and keeping manual options. | IATA One ID page, accessed 2026-12-14 (X04); IATA releases 2022-12-06 (S19) and 2024-10-30 (S20) |
  | 3 | IATA's RP 1701p was "effective September 2022" and RP 1701o "effective October 2023, published June 2024" (search summaries; IATA fact sheet) | The only document stating these dates is the **December 2026** fact sheet (X05), which post-dates the freeze date. IATA's own pre-freeze release of 6 Dec 2022 confirms that the Digitalization of Admissibility Recommended Practice was **released** (announced) then, but gives no effective date. **Both dates are excluded as unsupported.** | IATA press release 2022-12-06 (S19); IATA fact sheet, Dec 2026 edition (X05, excluded) |
  | 4 | "No pre-freeze adoption data exists" (the AI's own gap list and r2/r3 assessments); "No enrollment or usage figures… have been published" (Perplexity, evidence table row 1) | Emirates published cumulative **usage** figures on 6 Sep 2021: over 58,000 customers used biometric lounge access and 380,000 (or "over 380,000") boarded biometrically, with 30+ cameras. These are historical usage of the earlier system, not enrolment, and not adoption of the 2025 expansion (still unpublished). | Khaleej Times, 2021-09-06 (S30); Simple Flying, 2021-09-06 (S31); both restate the Emirates release (emirates.com original not readable). Reported to the author by ChatGPT. |
  | 5 | Maj. Khalid Al Felasi's "within 15 seconds" quotation is from Gulf News, **October 2018** (evidence table row 6) | It is from Gulf News, **8 October 2017**, at a GITEX demonstration ("It is a future project"), so it is a target, not a result. | Gulf News, 2017-10-08 (S22) |
  | 6 | Al Redha: "The simpler and more reliable a system is, the more confident people are to use it." (Zawya, evidence table row 18) | No page containing this quotation could be found; undated. **Not attributed to Al Redha.** Rows 19 (Khaleej Times paraphrase) and 23 (Wired ME) were also not found. | None found |
  | 7 | Al Redha says "many passengers view the process as more efficient and faster" (shown in quotation marks, row 28) | This is Simple Flying's **paraphrase**, not his words; it must not appear in quotation marks. | Simple Flying, 2020-11-06 (S03) |
  | 8 | Smaller corrections to the table: July 2017 → **27 Jun 2017** (row 10); "biometrics data use" → "biometric data use" (row 12); the 30-second bag drop is from **Abu Dhabi Airports, Nov 2023** (row 26); "2014" start is an inference from "four years" (conflicts section) | As stated | S21; S32; S33; S24 |

  Corrections 4–8 came from cross-checking the author's Perplexity table (third pass); correction 4 was first raised by ChatGPT, via the author.

  Corrections 1 and 2 were caught **before any drafting**. Correction 3 was caught when
  the author asked for pre-freeze IATA sources. All three came from treating a search-tool
  summary as if it were a source (see `lessons_learned.md`).

- **Corrections to the AI's own earlier output (Session 1):**
  1. **Misattributed quotation.** A search summary credited Al Redha with "If governments
     exchange data, then international passengers can use their own biometrics…". The
     full article gives it to **Maj. Gen. Obaid Muhair bin Suroor (GDRFA)**. This was
     caught before anything was drafted.
  2. **Overstated industry position.** The scouting report said IATA considers
     location-only enrolment "out of line". **The IATA page does not say this**; it came
     from a search summary. The IATA page actually advises continuing biometric projects
     while keeping them adaptable.
  3. **Broken verification script.** The AI's first quote-checker reported 73 false
     "not found" results. Fixed and re-run (see the running log).
  4. **Search summaries are not sources.** Lesson: every summary-level "fact" needs the
     full text before use. Worth recording in `lessons_learned.md`.
- **Research limitations (Session 1):**
  - **Emirates publishes no adoption, enrolment or outcome data** for its biometric
    system. The only usage figures (9.0m Smart Gate users in H1 2026) are GDRFA's, cover
    all airlines, and post-date the proposed freeze date.
  - **No source documents whether the AED 85m of DXB equipment or customer enrolments
    will transfer to DWC.**
  - **No source shows Al Redha weighing DXB investment against the DWC move.** The
    Framing B dilemma is the analyst's framing.
  - **Relocation timeline:** 2032 (Phase 1 completion), 2033 (a reporter's "current
    plan") and 2034 (a headline built from "8 to 10 years") measure different things.
    Emirates' "in one go" (2024) and "1–3 days" (2025) conflict with Dubai Airports'
    "staged transition… over a period of months" (2026). **Unresolved.**
  - **Sites that could not be read:** emirates.com (refuses automated requests; the
    Dubai Media Office copies were used instead, and the original wording has not been
    compared), Aviation Week (login), Aviation Business ME (HTTP 403). The full annual
    report PDFs were not read.
  - **Inconsistencies in the sources:** Al Redha's title varies (Chief *Operating* versus
    *Operations* Officer). Biometric Update claims a planned expansion to "the entire
    facility", which the release does not say. The 2018 Arab News item is sponsored
    content.
  - **Self-verification:** every source was found, read and checked by the same AI
    session. An independent check is still needed.
  - **Freeze-date consequences:** setting the freeze date to 2025-11-03 excludes 9
    sources read in research. That removes the 2026 "staged transition" statement, the
    "DXB as test bed" argument, the 2026 Smart Gate statistics and the IATA material. The
    Technical Supplement now has only vendor sources (SITA, IDEMIA) and a US cost
    benchmark for industry context.
  - **Excerpts-only storage** makes every registered source T2 under the kit's
    definitions, so the T1 minimum-source checks fail on storage, not on evidence.
- **Gap status after the author's Perplexity research (r4):** gap 1 PARTLY CLOSED (2021 usage figures; no enrolment figures and nothing for the 2025 expansion); gap 8 CLOSED for context (Abu Dhabi S33/S34, Doha S35); gap 9 PARTLY CLOSED (2017 date in a dated stakeholder announcement, S21, but not independently corroborated); gap 5 unchanged (S37 only reproduces S06); gaps 2, 3, 4, 6 and 7 remain OPEN. AP 2021 (S29) adds independent critical coverage of the programme itself.
- **Open evidence gaps for the author to investigate independently (Perplexity), as of the r2 assessment:**
  1. Emirates enrolment, adoption or usage figures for biometrics at DXB before 3 Nov 2025.
  2. Who supplied and integrated the 2025 cameras, and on what contract terms.
  3. Any pre-freeze statement on whether DXB biometric equipment or enrolments will move to DWC.
  4. Al Redha's own words (before the freeze date) linking DXB investment to the DWC move.
  5. Independent coverage of the 3 Nov 2025 announcement that is more than a restatement.
  6. The UAE legal basis for airline use of GDRFA biometric data (consent, retention, PDPL scope).
  7. Passenger or staff perspectives before the freeze date.
  8. Biometric programmes at competing Gulf carriers and hubs before the freeze date.
  9. Independent corroboration of the "since 2017" partnership claim (S06, a company claim) and of the earlier launch dates (2018 trials, Oct 2020 reveal).
- `README.md` calls `VERIFICATION_PLEDGE.md` a required deliverable and `READING_A_CASE.md`
  required reading before drafting. Both are still to do.

### Closing summary

*Written 2026-12-14 ~22:24 UTC, when the author paused to research independently. If
work resumes in this session, later rows are added above and this summary is updated.*

**Completed in Session 1**
- Repository cloned; `ai-usage-log.md` created and merged into `main` (history preserved, fast-forward only).
- `/scout-case` (VIABLE WITH WORK), Framing B research brief, and three research corrections found and logged.
- `/setup-case`: `case-config.yaml` configured (freeze date 2025-11-03; three required documents; word ranges per the professor's 2026-12-12 instructions, as reported by the author).
- `/add-sources`: 19 eligible sources registered with verbatim excerpts; 10 excluded with reasons.
- Private full texts (git-ignored, never committed) for S01, S02, S05 and S06.
- `/assess-sources` three times: 3.0 YELLOW, then 3.5 YELLOW (r2), then 3.5 YELLOW with all kit minimums met (r3).
- Lessons added to `lessons_learned.md`.

**What the author decided or corrected:** attribution (instructor vs kit author); Framing B; the freeze date; option A storage; per-article assessment of UAE press; S11 exclusion; IATA dates excluded unless supported; private full texts of S01 and S02 with no waiver.

**Next session**
1. The author's Perplexity findings: register pre-freeze sources (excerpts plus registry), then reassess.
2. Read `READING_A_CASE.md`; confirm the reconstructed titles of S16, S18 and S20.
3. On the author's approval: `/write-document` for Additional Sources, then Main Case, then Supplement, with a gate check after each.
4. `VERIFICATION_PLEDGE.md` before submission, ideally verified by a fresh session (not this one).
