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
  were re-estimated against the clock; the order of events is unchanged.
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
- `README.md` calls `VERIFICATION_PLEDGE.md` a required deliverable and `READING_A_CASE.md`
  required reading before drafting. Both are still to do.

### Closing summary

*To be completed at the end of the session.*
