# Evidence Cross-Check: the Author's Perplexity Evidence Table vs the Source Registry

Generated: 2026-12-14 (Session 1, third research pass) · Freeze date: 2025-11-03
Input: `Emirates_DXB_Biometrics_Evidence_Table.pdf` (the author's Perplexity research, 28 rows,
uploaded in conversation; not stored in the repository).
Checker: the same AI session (Claude Code) that built the registry. **Author and checker were
the same session for the registry side; findings should be treated accordingly.**

## Method

- Each row's source was fetched with curl through the session's network allowlist and the
  text extracted by script. Where the cited outlet could not be reached, a dated copy on a
  reachable outlet was used and the substitution is stated.
- Quotations were compared word for word with the captured text. Dates come from the page's
  `datePublished` metadata or its printed dateline.
- New pre-freeze sources were registered as S21–S37. All 93 excerpt paragraphs were then
  checked against the captured pages by script: **93 checked, 0 not found.**
- Search-engine summaries were used only to locate pages, never as evidence (lesson 1 in
  `lessons_learned.md`). Two search summaries in this pass contained claims that the
  captured pages did not support; they were not used.

## Headline finding: historical usage data exists (correction)

ChatGPT was right and both Perplexity (row 1) and Claude (earlier gap list, "no pre-freeze
adoption data exists") were wrong. Emirates published usage figures on **6 September 2021**.
The emirates.com original refused automated access. Two separately published copies were read:

| Item | Khaleej Times (S30) | Simple Flying (S31) |
|---|---|---|
| Date | 2021-09-06 | 2021-09-06 |
| Lounge | "Over 58,000 customers have used the verification option to access the Emirates Lounge" | "over 58,000 customers have used the system to access the Emirates lounge" |
| Boarding | "it has helped 380,000 board their flights" | "over 380,000 people have used it for biometric boarding to date" |
| Cameras | "over 30 biometric cameras in operation" | "over 30 biometric cameras in operations" |
| Start of testing | "began testing and implementing biometric technology in 2019" | "Following a testing program in 2019" |

**How to read these figures:**

1. **Historical usage, not enrolment.** They are cumulative uses of the 2019–2021 system
   (about 30 cameras). They are not enrolment numbers (no registration count was given).
   They are not adoption of the 2025 expansion (200+ cameras, AED 85m), for which **no
   figure was published before the freeze date**.
2. **Company figures, relayed.** Both outlets restate the same Emirates release. Two copies
   corroborate the *wording*, not the *numbers*.
3. **Units unclear.** "380,000" may count boardings or people; the copies differ ("helped
   380,000" vs "over 380,000 people").
4. **One figure not usable.** Khaleej Times adds "over 568,000 passengers used the service
   that helped them skip queues" (July–August 2021). The referent is ambiguous (it may mean
   self-service kiosks), so it is not treated as a biometric figure.
5. **Dating conflict.** The 2021 release dates testing to 2019, while dated sources show a
   2017 joint project (S21), a 2018 announcement of trials (S25) and an October 2020 launch
   (S28).

## Row-by-row verdicts

Key: ✔ verified · ✎ verified with a correction · ⇄ verified on a substitute copy ·
✖ not verified / not used · ⏱ after the freeze date, excluded

| Row | Claim | Verdict | Registry | Notes |
|---|---|---|---|---|
| 1 | No enrolment or usage figures published | ✎ **Wrong on usage** | S30, S31; X11 | 2021 usage figures exist (above). Correct for *enrolment* and for the 2025 expansion. The cited tracker is dated 16 Oct 2026, so it is **excluded** (X11). |
| 2 | 10.7m smart-gate users in 2018 | ⇄ | S26 | Gulf Business unreachable. Gulf News (25 Dec 2018) attributes the figure to GDRFA's director-general Al Merri: 10,684,980 users, **122 gates**, 22.3% of passengers. The "seven to 10 seconds" wording is unverified. Airport-wide, all airlines: not Emirates enrolment. |
| 3 | AED 85m for 200+ cameras | ✔ | S06 | Exact wording matches. The scope of the figure (capex only, one phase or cumulative) is not stated. |
| 4 | KT republished same day (Sahim Salim) | ⇄ | S37 | KT copy not read. Gulf News copy (Anupam Varma, same day) confirms a near-verbatim reproduction. |
| 5 | "reduces processing time significantly" | ✔ | S06 | Unquantified company claim. |
| 6 | "within 15 seconds", Al Felasi, Gulf News **Oct 2018** | ✎ **Wrong date** | S22 | The quotation is from Gulf News **8 Oct 2017** (GITEX demonstration; "It is a future project"). The Smart Tunnel trial launched on 10 Oct 2018 (S24, S25). A target, not a measurement. |
| 7 | Smart gates "from minutes to under 10-15 seconds"; 127 gates | ⇄ | S23 | Dubai Airports release not reached; Gulf News 7 Feb 2018 carries the same sentence. Airport-wide. |
| 8 | 2020 launch: face and iris | ✔ | S28 | Dubai Media Office copy dated 23 Oct 2020. |
| 9 | Consent and storage with GDRFA (Business Traveller 29 Oct 2018) | ⇄ | S25 (and S07) | Business Traveller unreachable. The same Emirates statement appears in Gulf News on 29 Oct 2018. "World's first" is the company's claim. |
| 10 | July 2017: two projects incl. UAE Wallet | ✎ **Date** | S21 | Earliest dated copy: Khaleej Times **27 Jun 2017**. The July 2017 items are later trade restatements. |
| 11 | "Since 2017…" (Al Redha) | ✔ | S06 | Consistent with S21. |
| 12 | Nov 2022 agreement; app consent in 2023 | ✎ **Wording** | S32 | Verified (15 Nov 2022). The release says "click to consent to **biometric** data use", not "biometrics data use". |
| 13 | DWC "completely independent" | ✔ quotation; **interpretation not adopted** | S02 | Quotation exact. The table infers "DXB hardware will not be reused"; the quotation does not mention hardware or biometrics. Treated as ambiguous (author's instruction: do not assume transfer, either way). |
| 14 | "ring" vision | ✔ | S02 | A stated vision, not a contracted design. |
| 15 | Profiles in the GDRFAD database; temporary profiles convert | ⇄ | S06, S37; X13 | The live Emirates page is undated (X13). The same mechanism is in the dated 3 Nov 2025 release, in third-person wording ("Emirates can match their facial image against their GDRFAD profile"). Quote that, not the page's "your facial image". Portability to DWC is **not** stated anywhere. |
| 16 | Reuters: AED 128bn ($34.85bn) | ⇄ | S16 (AP), S02 (KT "Dh128-billion"), S18 | Reuters unreachable. AP: "nearly $35 billion". Consistent. |
| 17 | Al Redha 2020 quotation | ✔ | S28 | The ellipsis stays within one sentence (no splice). |
| 18 | Zawya: "The simpler and more reliable a system is…" | ✖ **Not found** | — | No page found; undated. **Must not be attributed to Al Redha.** |
| 19 | KT paraphrase: "helped the airline optimise its operations…" | ✖ **Not found** | — | No page found. Not usable. |
| 20 | AP 2021 privacy concerns | ✔ | S29 | AP via VOA, 7 Mar 2021, byline "Associated Press". All three quoted phrases match. The retention wording is AP quoting Emirates' 2021 privacy statement. |
| 21 | ProPrivacy | ✖ derivative | — | Repeats AP; not registered. |
| 22 | "voluntary"; security "subject to GDRFAD's policies" | ✖ undated | X13 | Live FAQ, undated and unreachable. The 18+ rule and consent wording are in S06. |
| 23 | Wired Middle East on data security | ✖ **Not found** | — | Undated; not found. Related dated fact: for US-bound boarding, Emirates said it "does not store any biometric records" (S27, 2019). |
| 24 | ADHRB on PDPL (Nov 2025) | ⏱/✖ | X12 | Possibly after the freeze date; not found. The legal-basis question stays an **open gap**. |
| 25 | No reported breach found | — | — | Absence of evidence; recorded as a gap, not as a finding. |
| 26 | Etihad: 30 s bag drop (Etihad, Nov 2024); no prior registration (ADMO, Jul 2024) | ✎ / ⇄ | S33, S34 | The 30-second bag drop is stated by **Abu Dhabi Airports' CIO on 28 Nov 2023** (S33), not only by Etihad in 2024. "No need for prior registration" is verified (S34, 21 Jul 2024). |
| 27 | Qatar: 2016 SITA/HIA exit pilot | ⇄ | S35 | Biometric Update, 5 Oct 2017. "Industry-first" is the parties' claim. |
| 28 | "many passengers view the process as more efficient and faster" | ✎ **Not a quotation** | S03 | This is Simple Flying's **paraphrase** of Al Redha. The table's quotation marks must not be carried into the case. |
| §2 | "2014" start (al-Marri "four years") | ✎ | S24 | "Four years in development" (Oct 2018) is stated; "2014" is arithmetic, not a dated source. |
| §4 | Post-freeze items | ⏱ ✔ | X14 | Agree: excluded. Note that the DXB Red Carpet corridor itself existed **before** the freeze date (S36, 7 Oct 2025); only its 2026 statistics are excluded. |

## Discrepancies among Claude, Perplexity and ChatGPT

| # | Topic | Claude (earlier this session) | Perplexity (evidence table) | ChatGPT (as reported by the author) | Resolution and evidence |
|---|---|---|---|---|---|
| 1 | Pre-freeze usage data | "No pre-freeze adoption data exists" (gap list, r2/r3) | "No enrollment or usage figures… published" | Sep 2021 release: 58,000+ lounge, 380,000+ boarding | **ChatGPT correct** on usage (S30, S31). Claude and Perplexity both wrong. Enrolment and 2025-expansion figures remain unpublished. |
| 2 | Evidence date for row 1 | — | Cites a tracker dated 16 Oct 2026 | — | Post-freeze; excluded (X11). |
| 3 | Smart Tunnel "15 seconds" quote | — | Gulf News, Oct 2018 | — | Gulf News, 8 Oct 2017 (S22). |
| 4 | Start of the collaboration | "Since 2017" was an uncorroborated company claim (gap 9) | 2017 / 2014 / 2022 | — | 2017 corroborated by a dated 27 Jun 2017 source (S21; still a stakeholder announcement). "2014" is an inference. The Sep 2021 release says testing began "in 2019". The dates conflict by source type: collaboration (2017), trials (2018), launch (2020), formal agreement (2022). |
| 5 | Biometric modality | Face (2025); face and iris (2020) | Same | — | Agree (S28, S06). |
| 6 | DWC transferability | Ambiguous; not asserted | "DXB hardware will not be reused" (inference) | — | Claude's reading kept, per the author's instruction. No pre-freeze source states transfer or non-transfer of equipment or enrolments. |
| 7 | Al Redha "simpler and more reliable" quote | Not in registry | Zawya, undated | — | Not found; not attributed. |
| 8 | Passenger view (Simple Flying 2020) | Registered as paraphrase (S03) | Shown in quotation marks | — | Paraphrase only. |
| 9 | Gate count in 2018 | — | Gulf Business (DMO) | — | Gulf News: 122 gates (Dec 2018); 127 (Feb 2018). Figures differ by date and source; no single count is asserted. |
| 10 | Etihad 30-second bag drop | — | Etihad, Nov 2024 | — | Abu Dhabi Airports CIO, Nov 2023 (S33). |

## What remains unverified or open

- Enrolment counts for the Emirates biometric path, and any adoption data for the 2025
  expansion, before 3 Nov 2025.
- The vendor of the 2025 cameras.
- The UAE legal basis for airline use of GDRFA biometric data. No pre-freeze legal source has
  been registered; HRW (S12) and AP (S29) give critical context only.
- Whether DXB equipment or enrolments will carry over to DWC (no source either way).
- Independent passenger or staff evidence (none found; S36 gives global survey data only).
- The emirates.com originals of S06, S28, S30/S31 and S32 have not been compared. Dubai Media
  Office copies and press copies were used.
